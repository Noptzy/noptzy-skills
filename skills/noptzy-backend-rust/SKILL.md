---
name: noptzy-backend-rust
description: Rust backend for a Noptzy project (backend Rust, scaffold API Rust, tambah endpoint, Axum, SeaORM, utoipa, argon2). Workspace crates enforcing hexagonal boundaries, Axum + utoipa OpenAPI, SeaORM + Postgres, Valkey, argon2id sessions, outbox worker, sized for the standar (1.500 RPM) or tinggi (500 RPS) tier. Load noptzy-backend-common first; this skill adds only what is Rust-specific.
---

# Noptzy Backend Rust

Read `noptzy-backend-common` first — the code rules, error contract, OpenAPI contract, auth flows, authorization, list contract, failure design, security baseline, testing rules and data operations come from there. This skill is the Rust realisation.

Frontend rules are in `noptzy-web-core`. This skill does not cover the web app.

| Layer | Tech |
|---|---|
| HTTP | **Axum 0.8** on Tokio |
| API contract | **utoipa** + `utoipa-axum` → OpenAPI 3.1; `utoipa-scalar` for the docs UI |
| ORM | **SeaORM 1.1** (PostgreSQL via sqlx + rustls) |
| Migrations | `sea-orm-migration` |
| Cache / sessions / rate limit | **Valkey** via `fred` |
| Object storage | S3-compatible via `aws-sdk-s3` |
| Auth | argon2id + opaque session tokens; JWT only where §5 allows |
| Middleware | `tower` + `tower-http` (trace, timeout, body limit, concurrency, CORS), `tower-governor` |
| Jobs | explicit outbox table + worker binary, or **apalis** with Postgres storage |
| Observability | `tracing` + `tracing-subscriber` + `tracing-opentelemetry` |
| Test | `cargo test` + hand-written fakes + `testcontainers` + `axum-test` |

Crate-wide: `#![forbid(unsafe_code)]` in every crate, `clippy::pedantic` with path-scoped allows in `Cargo.toml`, never inline.

## 1. Naming — the one exception to kebab-case

Rust module paths must be identifiers, and a hyphen is not valid in one. So:

- **Module files and folders use `snake_case`** because the language requires it: `ban_user.rs`, `use_cases/`, `session_store.rs`. This is the same kind of exception the Go skill makes for Go identifiers.
- **Everything that is not a module stays kebab-case:** crate names in `Cargo.toml` (`noptzy-domain`), migration files, config files, CI files, Docker files.
- Struct and enum names are `UpperCamelCase`, functions and fields `snake_case`, constants `SCREAMING_SNAKE_CASE`.

Every other code rule from `noptzy-backend-common` §1 applies unchanged, including fewer than 200 lines per file, one responsibility per file, and **zero comments** — Rust doc comments (`///`) are comments and are not written either; `#[derive]`, `#[instrument]` and other attributes are syntax, not comments, and are expected.

## 2. Layout — boundaries enforced by the compiler

A workspace, not one crate. The dependency direction is then checked by Cargo at compile time, which is stronger than any lint: `noptzy-domain` simply cannot see SeaORM because it does not depend on it.

```
Cargo.toml
crates/
  noptzy-domain/        depends on: nothing but std, uuid, chrono
    src/
      lib.rs
      user/ mod.rs entity.rs repository.rs org_member_listing.rs
      member/ organization/ role/ session/ activity/ file/
      ports/ mod.rs cache.rs password_hasher.rs object_storage.rs clock.rs outbound_http.rs
      errors.rs
  noptzy-application/   depends on: domain
    src/
      lib.rs
      shared/ authed_context.rs app_error.rs require_active_org.rs
              assert_not_self.rs assert_outranks_target.rs resolve_date_range.rs
      user/ use_cases/ create.rs ban.rs list.rs set_role.rs
      auth/ role/ activity/ file/ jobs/
      use_cases.rs
    tests/ user_ban.rs user_ban_authorization.rs user_ban_failures.rs
  noptzy-infrastructure/  depends on: domain, application
    src/
      config/ env.rs validate_env.rs
      db/ connection.rs in_tx.rs map_db_err.rs entities/ repository/ list_queries/
      cache/ valkey_cache.rs
      storage/ s3_client.rs s3_object_storage.rs object_key.rs
      auth/ argon2_hasher.rs argon2_parameters.rs hashing_limiter.rs
            session_store.rs session_token.rs
      http/ safe_outbound_client.rs
      observability/ logger.rs tracer.rs
    tests/ repository_user.rs storage_s3.rs
  noptzy-presentation/  depends on: application, infrastructure
    src/
      state.rs error.rs error_mapping.rs router.rs openapi.rs
      middleware/ session.rs require_permission.rs rate_limit.rs load_shedding.rs
                  idempotency.rs origin_check.rs
      user/ mod.rs dto.rs handlers/ ban.rs list.rs set_role.rs
    tests/ authorization_matrix.rs user_handlers.rs
  noptzy-api/           the binary
  noptzy-worker/        the job worker binary
  noptzy-migration/     sea-orm-migration
  noptzy-bootstrap/     idempotent system data
  noptzy-testkit/       fakes, fixtures, assertions, containers
```

Tests live in each crate's own `tests/` directory, one file per source file it covers, which is also Rust's natural integration-test location — they see only the crate's public API, which is the point. Split by concern when a test file nears 200 lines (`user_ban.rs`, `user_ban_authorization.rs`, `user_ban_failures.rs`).

## 3. Domain and application

```rust
pub trait UserRepository: Send + Sync {
    fn find_by_id(&self, user_id: Uuid)
        -> impl Future<Output = Result<User, RepositoryError>> + Send;
    fn set_banned(&self, user_id: Uuid, banned: bool, ban_reason: Option<String>)
        -> impl Future<Output = Result<(), RepositoryError>> + Send;
}
```

Edition 2024, so `impl Future` in traits rather than `#[async_trait]`. Use cases are generic over the port traits and hold their dependencies:

```rust
pub struct BanUserCommand {
    pub user_id: Uuid,
    pub ban_reason: Option<String>,
}

pub struct BanUserUseCase<U, M, S, A> {
    users: U,
    members: M,
    sessions: S,
    audit: A,
}

impl<U: UserRepository, M: MemberRepository, S: SessionRevoker, A: AuditRecorder> BanUserUseCase<U, M, S, A> {
    pub async fn execute(&self, actor: &AuthedContext, command: BanUserCommand) -> Result<(), AppError> {
        assert_not_self(actor.user_id, command.user_id, "ban")?;
        let organization_id = require_active_org(actor)?;
        assert_outranks_target(&self.members, actor.org_role, command.user_id, organization_id).await?;
        self.users.set_banned(command.user_id, true, command.ban_reason.clone()).await?;
        self.sessions.revoke_all_for_user(command.user_id).await?;
        self.audit.record(user_banned(actor, organization_id, command.user_id, command.ban_reason)).await
    }
}
```

UUIDv7 is generated in the use case, not the repository. Time comes from the `Clock` port, never `Utc::now()` inside a use case.

## 4. Errors — read the SQLSTATE, never the message

The current practice of detecting a unique violation by searching the error string for `"unique"` is fragile: it breaks on a localised server, on a different constraint wording, and it silently misclassifies. SeaORM exposes the typed error, so use it:

```rust
pub fn map_db_err(error: DbErr) -> RepositoryError {
    if let Some(sql_error) = error.sql_err() {
        return match sql_error {
            SqlErr::UniqueConstraintViolation(_) => RepositoryError::Conflict,
            SqlErr::ForeignKeyConstraintViolation(_) => RepositoryError::InvalidReference,
            _ => RepositoryError::Database,
        };
    }
    if matches!(error, DbErr::RecordNotFound(_)) {
        return RepositoryError::NotFound;
    }
    error!(error = %error, "database operation failed");
    RepositoryError::Database
}
```

`AppError` carries the codes from `noptzy-backend-common` §3 with `From` impls from `RepositoryError`, `AuthError` and `TokenError`. `error_mapping.rs` is the only place that turns a code into a status and an `application/problem+json` body:

```rust
impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, code) = status_and_code(&self);
        if status.is_server_error() {
            error!(code = %code, cause = ?self, "request failed");
        }
        (status, Json(ProblemDetails::new(status, code, current_request_id()))).into_response()
    }
}
```

A 5xx body carries only `status`, `code`, `title` and `requestId`. The old shape `{ "error": "..." }` is replaced, because it leaked internal strings and the web cannot map it.

## 5. Auth — session cookies by default

A bare access-plus-refresh JWT pair with no revocation is the largest gap in a typical Axum setup: a stolen token keeps working until it expires, and logout and ban cannot take effect. So:

**Default: opaque session token in a cookie**, exactly as `noptzy-backend-common` §5.1 — 32 random bytes, SHA-256 stored in Postgres, the resolved session cached in Valkey, deleted on logout, ban, role change and password change. `middleware/session.rs` resolves it into an `AuthedContext` request extension.

**JWT only for a public API or a native client**, and then all of these, not some:

- Algorithm pinned in the `Validation` struct, never taken from the token header; `iss` and `aud` validated; `exp` ≤ 15 minutes; secret ≥ 32 bytes from the environment.
- A `token_type` claim checked on use, so a refresh token cannot be used as an access token.
- **Refresh tokens rotate on every use, are stored hashed, and reuse revokes the whole family** and is logged as a security event.
- A `jti` denylist in Valkey consulted on every request, so logout and ban work immediately.

**argon2id** parameters from the common skill in `argon2_parameters.rs`. Hashing is CPU- and memory-bound, so it runs on `spawn_blocking` behind a semaphore:

```rust
pub struct HashingLimiter {
    slots: Arc<Semaphore>,
    wait_timeout: Duration,
}

impl HashingLimiter {
    pub async fn run<F, T>(&self, work: F) -> Result<T, AppError>
    where
        F: FnOnce() -> Result<T, PasswordError> + Send + 'static,
        T: Send + 'static,
    {
        let permit = timeout(self.wait_timeout, self.slots.clone().acquire_owned())
            .await
            .map_err(|_| AppError::TooManyRequests)?
            .map_err(|_| AppError::Unavailable)?;
        let result = spawn_blocking(move || {
            let _permit = permit;
            work()
        })
        .await
        .map_err(|_| AppError::Internal)?;
        result.map_err(AppError::from)
    }
}
```

**Rust-specific trap:** Tokio's blocking pool defaults to 512 threads. Each argon2 hash holds 19 MiB, so without the semaphore a login burst can ask for gigabytes and get the container OOM-killed. Cap `max_blocking_threads` in the runtime builder **and** keep the semaphore; the semaphore is what returns a clean 429 instead of queueing.

All the flows in `noptzy-backend-common` §5.3 are implemented as ordinary use cases in `application/auth/`, each with its own tests: registration (open or invite-only, enforced server-side), invitation, email verification, password reset with an identical response either way, password change, lockout with progressive delay, session rotation, logout everywhere, and the 30-minute idle timeout.

## 6. Authorization — declared, not remembered

Calling `ensure_permission(&state, &actor, "users:write").await?` from inside the handler body means one forgotten line is an open endpoint, and nothing catches it. Replace it with a layer applied where the route is declared:

```rust
pub fn routes(state: AppState) -> OpenApiRouter<AppState> {
    OpenApiRouter::new()
        .routes(routes!(list))
        .layer(require_permission(Permission::UsersRead))
        .merge(
            OpenApiRouter::new()
                .routes(routes!(ban, set_role))
                .layer(require_permission(Permission::UsersWrite)),
        )
        .with_state(state)
}
```

- `Permission` is an enum. Its variants generate the permission catalog the web consumes, so a raw string never appears on either side.
- The handler reads `Extension(actor)` and calls one use case. It performs no permission check of its own.
- Guards that depend on the target row (`assert_outranks_target`) stay in the use case, because only it knows the row.
- **The authorization matrix test lives in `noptzy-presentation/tests/authorization_matrix.rs`** and iterates every route in the router against every role, failing when a route has no expected-status entry. That is what makes a new unguarded endpoint impossible to merge.
- Row-Level Security is the second layer; `in_tx` sets the transaction-local organization id before any org-scoped query.

## 7. Presentation — handlers, DTOs, spans

```rust
#[utoipa::path(
    post,
    path = "/admin/users/{user_id}/ban",
    operation_id = "banUser",
    tag = "admin",
    params(("user_id" = Uuid, Path)),
    request_body = BanUserRequest,
    responses((status = 204), (status = 403, body = ProblemDetails), (status = 404, body = ProblemDetails))
)]
#[instrument(skip_all, fields(actor_id = %actor.user_id, target_id = %user_id))]
pub async fn ban(
    State(state): State<AppState>,
    Extension(actor): Extension<AuthedContext>,
    Path(user_id): Path<Uuid>,
    Json(request): Json<BanUserRequest>,
) -> Result<StatusCode, AppError> {
    let use_case = BanUserUseCase::new(
        state.user_repository.clone(),
        state.member_repository.clone(),
        state.session_store.clone(),
        state.audit_recorder.clone(),
    );
    use_case.execute(&actor, request.into_command(user_id)).await?;
    Ok(StatusCode::NO_CONTENT)
}
```

- **No PII in span fields.** `fields(email = %req.email)` on every handler puts email addresses into every log line and every trace; log `actor_id` and the target id instead. This is a change from the usual Axum pattern and it is not optional.
- `operation_id` is set explicitly and is stable. `201` for create, `204` for delete, `200` otherwise.
- DTOs: request structs derive `Deserialize` plus the validation schema and `ToSchema`; response structs derive `Serialize` and `ToSchema` only. **A response struct never contains `password_hash`,** and list responses follow the view rules in the common skill — one response type per view, never the ORM model.
- `AppState` holds concrete types (cheap to clone, `DatabaseConnection` is `Arc`-backed) and is injected with `State`, not `Extension`, so the type is checked at the route.

### Router assembly and layers

```rust
pub fn build_router(state: AppState) -> Router {
    let (router, api) = OpenApiRouter::with_openapi(ApiDoc::openapi())
        .nest("/users", user::routes(state.clone()))
        .nest("/roles", role::routes(state.clone()))
        .split_for_parts();

    let router = router
        .merge(docs_routes(&api, state.config.expose_docs))
        .layer(middleware::from_fn(idempotency))
        .layer(middleware::from_fn_with_state(state.clone(), session))
        .layer(GovernorLayer::new(rate_limit_config()))
        .layer(LoadShedLayer::new())
        .layer(ConcurrencyLimitLayer::new(max_in_flight))
        .layer(middleware::from_fn_with_state(state.clone(), origin_check))
        .layer(cors_layer(&state.config.web_origin))
        .layer(TimeoutLayer::new(request_timeout))
        .layer(DefaultBodyLimit::max(max_body_bytes))
        .layer(TraceLayer::new_for_http())
        .layer(SetRequestIdLayer::x_request_id(MakeRequestUuid));

    Router::new().nest("/api", router).route("/healthz", get(healthz)).route("/readyz", get(readyz))
}
```

Each of these closes a gap a bare `Router::new().layer(Extension(state))` leaves open: `TimeoutLayer` stops a slow dependency holding a connection forever, `DefaultBodyLimit` stops a large-body memory attack, `ConcurrencyLimitLayer` plus `LoadShedLayer` return an immediate 503 instead of queueing under overload, `GovernorLayer` rate-limits per IP, and `origin_check` rejects a cross-site mutation. `expose_docs` is false in production, where the edge also returns 404 for the docs paths.

`readyz` pings Postgres and Valkey and returns false while draining. Shutdown uses `axum::serve(...).with_graceful_shutdown(...)`: readiness false, drain delay, then finish in-flight work within a timeout, then close the pool.

## 8. Jobs and the outbox

The Rust job ecosystem is younger than River or pg-boss, so **the outbox is explicit here**: an `outbox` table written inside the business transaction, and `noptzy-worker` claiming rows with `SELECT ... FOR UPDATE SKIP LOCKED`, retrying with exponential backoff and jitter, and recording completion in the same transaction as the delivery's effect where possible. One job type per file, idempotent by event id. `apalis` with Postgres storage is a reasonable alternative; verify its maturity and its transactional insert story before choosing it, and record the choice.

`in_tx` wraps a SeaORM transaction and retries serialization failures and deadlocks up to three times with jittered backoff.

`http/safe_outbound_client.rs` is the only client used for user- or tenant-supplied URLs: it resolves the host and rejects private, loopback, link-local and metadata addresses, refuses redirects to them, caps the response body, and uses a short timeout. Fixed third parties use a normal `reqwest` client with a timeout and a circuit breaker.

## 9. Bootstrap — no default credentials

`noptzy-bootstrap` seeds idempotent system data: permissions, roles, and the first administrator. The dangerous part is the administrator.

- The password comes from an environment variable with no default, and the binary **exits with an error when it is missing** rather than inventing one. There is no hard-coded or well-known default password, ever.
- The seeded account is flagged `must_change_password`, and the API refuses every route except password change until it is changed.
- It refuses to run against a database that already has an administrator unless explicitly forced, and it logs the action as a security-critical audit entry.
- Existence is checked before every insert, so re-running changes nothing.

## 10. Database

- `sea-orm-migration`, file names `m{YYYYMMDD}_{seq}_{description}.rs`, every migration with a tested `down`, applied by the migration binary as a separate deploy step. Each sets a short `lock_timeout`, creates indexes concurrently in its own non-transactional migration, and follows expand → migrate → contract.
- Connection options: `max_connections` from the environment, `min_connections`, `connect_timeout`, `idle_timeout`, `max_lifetime`, `sqlx_logging(false)` in production, and `statement_timeout` plus `idle_in_transaction_session_timeout` set on connect.
- SeaORM entities live in `db/entities/`, one file per table, and `impl From<Model> for DomainEntity` is in the repository, never in the domain.
- Pagination follows the common contract rather than a generic paginator default: page size restricted to 10, 50 or 100; sort from an allowlist map; explicit column selection per view (`.select_only().columns([...])`); deferred join for the page's ids; bounded count cached for 60 s; offset capped; keyset for exports. A paginator that happily accepts `page_size=100000` is a denial-of-service endpoint.

## 11. Tier profiles

Tokio uses every core it is given, so replicas exist for zero-downtime deploys and crash isolation, not for parallelism. Name them explicitly (`api-1`, `api-2`).

### Standar — ≥ 1.500 RPM, 2 vCPU / 4 GB

| Service | Replicas | CPU | Memory | Settings |
|---|---|---|---|---|
| edge | 1 | 0.3 | 128 MB | |
| web | 1 | 0.2 | 64 MB | |
| api | 2 | 0.5 | 256 MB | `TOKIO_WORKER_THREADS=1`, `max_blocking_threads=4`, `DB_MAX_CONNS=5`, `PASSWORD_HASHING_SLOTS=1` |
| postgres | 1 | 0.7 | 1.5 GB | `shared_buffers=384MB`, `max_connections=25` |
| valkey | 1 | 0.2 | 192 MB | `maxmemory 128mb`, `allkeys-lru` |

### Tinggi — ≥ 500 RPS, 6 vCPU / 8 GB

| Service | Replicas | CPU | Memory | Settings |
|---|---|---|---|---|
| edge | 1 | 0.5 | 192 MB | |
| web | 1 | 0.25 | 64 MB | |
| api | 2 | 1.5 | 448 MB | `TOKIO_WORKER_THREADS=2`, `max_blocking_threads=8`, `DB_MAX_CONNS=12`, `PASSWORD_HASHING_SLOTS=1` |
| worker | 1 | 0.5 | 192 MB | `DB_MAX_CONNS=3` |
| postgres | 1 | 2.0 | 3 GB | `shared_buffers=2GB`, `max_connections=40` |
| valkey | 1 | 0.5 | 512 MB | `maxmemory 384mb`, `allkeys-lru` |

Rust needs the least memory of the three runtimes, but **blocking-pool threads and argon2 memory are the thing to watch**: `max_blocking_threads × 19 MiB` must fit inside the container limit with room to spare, which is why the numbers above are small and the semaphore is mandatory.

## 12. Testing

Each crate's `tests/` directory, one file per source file, exercising the public API. Hand-written fakes from `noptzy-testkit` implement the port traits with error injection and call recording, and return a cancellation error when the token is cancelled.

```rust
#[tokio::test]
async fn keeps_sessions_when_saving_the_ban_fails() {
    let fixture = BanUserFixture::new();
    fixture.users.fail_next_with(RepositoryError::Database);
    assert!(fixture.ban_user_two().await.is_err());
    assert!(fixture.sessions.revoked_user_ids().is_empty());
    assert!(fixture.audit.recorded().is_empty());
}
```

Cover the worst-case matrix in `noptzy-backend-common` §11. Repository and storage tests use `testcontainers` behind a feature flag (`--features integration`) so the default run needs no Docker, each test inside a rolled-back transaction. Handler tests use `axum-test` with fake use cases. `proptest` or `cargo fuzz` for key builders and normalizers.

```bash
cargo clippy --all-targets -- -D warnings
cargo test --workspace
cargo test --workspace --features integration
```

## 13. CI additions

On top of `noptzy-backend-common` §9: `cargo fmt --check`; `cargo clippy -D warnings`; **`cargo audit`** for advisories and **`cargo deny`** for licences, bans and duplicate versions; the OpenAPI document and permission catalog produce no diff; migrations up → down → up; a release build with LTO and a non-root distroless or `scratch` image with a health-check subcommand.

## 14. Adding a feature

Follow `noptzy-backend-common` §14. In Rust: migration → domain entity and repository trait in `noptzy-domain` → use case in `noptzy-application` plus its `tests/` file → SeaORM entity and repository in `noptzy-infrastructure` with `map_db_err` → add to `AppState` → DTOs with `ToSchema` → handler with `#[utoipa::path]`, a stable `operation_id` and no PII in the span → route declared with `require_permission` plus its authorization-matrix row → regenerate the OpenAPI document and permission catalog → frontend per `noptzy-web-core` §21 → self-check → clippy and tests green.
