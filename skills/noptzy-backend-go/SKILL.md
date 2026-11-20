---
name: noptzy-backend-go
description: Go backend for a Noptzy project (backend Go, scaffold API Go, tambah endpoint Go, chi, Huma, pgx, sqlc, River). Hexagonal layout, Huma OpenAPI on chi, pgx + sqlc + goose, Valkey, argon2id sessions, River jobs, sized for the standar (1.500 RPM) or tinggi (500 RPS) tier. Load noptzy-backend-common first; this skill adds only what is Go-specific.
---

# Noptzy Backend Go

Read `noptzy-backend-common` first — the code rules, error contract, OpenAPI contract, auth flows, authorization, list contract, failure design, security baseline, testing rules and data operations all come from there and are not repeated here. This skill is the Go realisation of that contract.

Frontend rules are in `noptzy-web-core`. This skill does not cover the web app.

| Layer | Tech |
|---|---|
| Monorepo | moon (Go + Node toolchains) + `go.work` |
| HTTP | Go 1.25+, `net/http` + **chi v5** |
| API contract | **Huma v2** on chi (`humachi`) → OpenAPI 3.1 |
| DB | PostgreSQL 17/18, **pgx v5 + pgxpool**, **sqlc**, **goose** |
| Cache / sessions / rate limit | **Valkey** via **valkey-go** |
| Object storage | S3-compatible via **aws-sdk-go-v2/s3** |
| Auth | in-house session cookies, argon2id, opaque tokens |
| Jobs | **River** (Postgres-backed, so a job insert is the outbox) |
| Logging / tracing | `log/slog` JSON + OpenTelemetry |
| Config | `caarlos0/env` + explicit `Validate()` |
| Format / lint | **golangci-lint v2** (`gofumpt`, `gci`) |
| Test | `go test` + **testify** + hand-written fakes + **testcontainers-go** + `humatest` + **goleak** |

## 1. Layout

```
apps/api/
  go.mod  moon.yml  sqlc.yaml  .golangci.yml  Dockerfile  .dockerignore
  cmd/
    api/main.go  migrate/main.go  openapi/main.go  worker/main.go  seed/main.go
  internal/
    domain/
      user/ user.go repository.go org-member-listing.go
      member/ organization/ role/ session/ activity/ file/
      ports/ cache.go password-hasher.go object-storage.go clock.go outbound-http.go
    application/
      shared/ authed-context.go app-error.go error-constructors.go
              require-active-org.go assert-not-self.go assert-outranks-target.go
              resolve-date-range.go
      user/ create-user.go ban-user.go list-users.go set-role.go
            tests/ create-user_test.go ban-user_test.go list-users_test.go set-role_test.go
      auth/ role/ activity/ file/ jobs/
      use-cases.go
    infrastructure/
      config/ env.go validate-env.go
      db/ pool.go in-tx.go map-pg-error.go migrations/ queries/ sqlc/
          repositories/ list-queries/
      cache/ valkey-cache.go
      storage/ s3-client.go s3-object-storage.go object-key.go
      auth/ argon2-hasher.go argon2-parameters.go hashing-limiter.go
            session-store.go session-token.go
      http/ safe-outbound-client.go
      observability/ logger.go tracer.go
    testkit/
      fakes/ fixtures/ assertions/ containers/
    presentation/rest/
      server.go graceful-shutdown.go error-mapping.go register-routes.go
      middleware/ session.go require-permission.go rate-limit.go load-shedding.go
                  idempotency.go request-logger.go origin-check.go
      handlers/
        user/ register.go ban-user.go list-users.go list-users-request.go set-role.go
```

Everything under `internal/` so nothing leaks outside the module. `sqlc/` is generated — never edit.

## 2. Domain

Imports only the standard library, enforced by `depguard`.

```go
package user

type User struct {
	ID        string
	Name      string
	Email     string
	Role      string
	Banned    bool
	CreatedAt time.Time
}
```

```go
package user

type Repository interface {
	FindByID(ctx context.Context, userID string) (User, error)
	ListOrgMembers(ctx context.Context, organizationID string, page Page) ([]OrgMemberListing, error)
	SetBanned(ctx context.Context, userID string, banned bool, banReason *string) error
}
```

## 3. Application — one use-case per file

A struct holding its dependencies plus one `Execute`. Its input type lives in the same file.

```go
package user

type BanUserInput struct {
	UserID    string
	BanReason *string
}

type BanUser struct {
	Users    user.Repository
	Members  member.Repository
	Sessions session.Revoker
	Audit    activity.Recorder
}

func (useCase BanUser) Execute(ctx context.Context, actor shared.AuthedContext, input BanUserInput) error {
	if err := shared.AssertNotSelf(actor.UserID, input.UserID, "ban"); err != nil {
		return err
	}
	organizationID, err := shared.RequireActiveOrg(actor)
	if err != nil {
		return err
	}
	if err := shared.AssertOutranksTarget(ctx, useCase.Members, actor.OrgRole, input.UserID, organizationID); err != nil {
		return err
	}
	if err := useCase.Users.SetBanned(ctx, input.UserID, true, input.BanReason); err != nil {
		return err
	}
	if err := useCase.Sessions.RevokeAllForUser(ctx, input.UserID); err != nil {
		return err
	}
	return useCase.Audit.Record(ctx, activity.UserBanned(actor, organizationID, input.UserID, input.BanReason))
}
```

Security-critical audit entries are written in the same transaction; high-volume events go through a batched recorder (buffered channel → `pgx.CopyFrom` every ~200 ms) so requests never wait on audit inserts. `use-cases.go` builds the single `*UseCases` struct — the only thing handlers can call.

## 4. Errors

`shared.AppError` carries `Code`, `Message` and `Cause`, with one constructor per code and `Unwrap`. `db/map-pg-error.go` is the only place that reads pgx errors:

```go
func MapPgError(err error) error {
	if errors.Is(err, pgx.ErrNoRows) {
		return shared.NotFound("not found")
	}
	var pgErr *pgconn.PgError
	if errors.As(err, &pgErr) {
		switch pgErr.Code {
		case pgerrcode.UniqueViolation:
			return shared.Conflict("already exists")
		case pgerrcode.ForeignKeyViolation:
			return shared.BadRequest("related record missing")
		}
	}
	return shared.Internal(err)
}
```

`Cause` is logged, never returned. `rest/error-mapping.go` is the only place mapping `ErrorCode` → HTTP status and building the problem+json body.

## 5. Presentation — chi + Huma, one operation per file

```go
package user

type banUserRequest struct {
	UserID string `path:"userId" format:"uuid"`
	Body   struct {
		BanReason *string `json:"banReason,omitempty" maxLength:"500"`
	}
}

func registerBanUser(api huma.API, useCases *application.UseCases) {
	huma.Register(api, huma.Operation{
		OperationID: "banUser",
		Method:      http.MethodPost,
		Path:        "/admin/users/{userId}/ban",
		Tags:        []string{"admin"},
		Middlewares: huma.Middlewares{middleware.RequirePermission(api, permission.UsersBan)},
	}, func(ctx context.Context, request *banUserRequest) (*struct{}, error) {
		actor := middleware.MustAuthed(ctx)
		return nil, useCases.User.Ban.Execute(ctx, actor, appuser.BanUserInput{
			UserID:    request.UserID,
			BanReason: request.Body.BanReason,
		})
	})
}
```

- `register.go` per handler package only wires the operations.
- The Huma API is mounted on a chi sub-router at `/api` with `/api` as the OpenAPI server URL, so paths are written without the prefix.
- `RequirePermission` is declarative middleware taking a typed permission constant — never a call the handler body makes.
- Middleware order: `RequestID → RealIP → RequestLogger → Recoverer → CORS → OriginCheck → LoadShedding → Session → RateLimit → Idempotency → Huma`.
- `cmd/openapi` writes the document and the permission catalog: `go run ./cmd/openapi --spec-out openapi.json --permissions-out ../web/src/libs/api/permission.gen.ts`.
- In production the edge returns 404 for `/api/docs` and `/api/openapi.json`.

## 6. Composition root and server

`cmd/api/main.go`: load and validate config → build pgx pool and Valkey client → repositories from `sqlc.New(pool)` → `*UseCases` once → chi router and middleware → `humachi.New` → `rest.RegisterRoutes` → `/healthz` and `/readyz` (pool and Valkey ping, false while draining) → run with timeouts → graceful shutdown on SIGTERM.

```go
package rest

const (
	readHeaderTimeout = 5 * time.Second
	readTimeout       = 15 * time.Second
	writeTimeout      = 30 * time.Second
	idleTimeout       = 120 * time.Second
	maxHeaderBytes    = 1 << 20
)

func NewServer(address string, handler http.Handler) *http.Server {
	return &http.Server{
		Addr:              address,
		Handler:           handler,
		ReadHeaderTimeout: readHeaderTimeout,
		ReadTimeout:       readTimeout,
		WriteTimeout:      writeTimeout,
		IdleTimeout:       idleTimeout,
		MaxHeaderBytes:    maxHeaderBytes,
	}
}
```

Shutdown sets readiness false, waits `loadBalancerDrainDelay` (5 s), then `server.Shutdown` with a 25 s timeout on a context detached from cancellation, then closes the pool. Never run a server without timeouts.

## 7. Database

```go
const (
	minIdleConnections       = 2
	connectionLifetime       = 30 * time.Minute
	connectionLifetimeJitter = 5 * time.Minute
	connectionIdleTimeout    = 5 * time.Minute
	healthCheckInterval      = 30 * time.Second
	statementTimeout         = "5s"
	idleInTransactionTimeout = "10s"
)
```

`MaxConns` comes from `DB_MAX_CONNS` (see §11). `statement_timeout` and `idle_in_transaction_session_timeout` are set as runtime params on the pool config. Behind PgBouncer in transaction mode, use PgBouncer ≥ 1.21 with `max_prepared_statements > 0`; on older versions set `DefaultQueryExecMode = pgx.QueryExecModeExec`. Migrations connect directly.

```go
func InTx(ctx context.Context, pool *pgxpool.Pool, work func(queries *sqlc.Queries) error) error {
	return pgx.BeginFunc(ctx, pool, func(transaction pgx.Tx) error {
		return work(sqlc.New(transaction))
	})
}
```

Keep transactions short; no HTTP calls inside one. Org-scoped work runs `SELECT set_config('app.organization_id', $1, true)` first, so RLS applies.

`sqlc.yaml`: `engine: postgresql`, `sql_package: pgx/v5`, `emit_interface: true`, `emit_pointers_for_null_types: true`, with `sqlc vet` in CI. goose migrations are embedded with `//go:embed` and applied by `cmd/migrate`. Dynamic `ORDER BY` and optional filters live in `db/list-queries/`, picking column and direction names from a Go map and binding every value; everything else stays in sqlc.

## 8. Auth

```go
const (
	argon2MemoryKiB   = 19 * 1024
	argon2Iterations  = 2
	argon2Parallelism = 1
	argon2KeyLength   = 32
	argon2SaltLength  = 16
)
```

```go
func (limiter *HashingLimiter) Run(ctx context.Context, hash func() error) error {
	waitContext, cancel := context.WithTimeout(ctx, limiter.waitTimeout)
	defer cancel()
	select {
	case limiter.slots <- struct{}{}:
		defer func() { <-limiter.slots }()
		return hash()
	case <-waitContext.Done():
		return shared.TooManyRequests("sign-in is busy, retry shortly")
	}
}
```

Slots per replica = `GOMAXPROCS − 1`, minimum 1, from `PASSWORD_HASHING_SLOTS`; wait timeout ~2 s. One hash is roughly 15–40 ms of one core, so one slot carries ~25–65 sign-ins per second — far above either tier.

Sessions, flows and revocation follow `noptzy-backend-common` §5. Valkey client-side caching is on for hot keys (sessions, permission matrix). OAuth uses `golang.org/x/oauth2` + `coreos/go-oidc`.

## 9. Jobs and outbound calls

**River** workers run in `cmd/worker`; the API only inserts jobs, and `InsertTx` in the business transaction **is** the outbox, so no separate outbox table is needed. One job type per file. Jobs are idempotent, retried with backoff, and unique where they must not run twice. River uses `LISTEN/NOTIFY`, which needs a session connection — give the worker a direct connection when PgBouncer is in front.

`infrastructure/http/safe-outbound-client.go` is the only HTTP client used for user- or tenant-supplied URLs: it resolves the host and rejects private, loopback, link-local and metadata addresses via a `DialContext` hook, refuses redirects to them, caps the response size, and has a 3–5 s timeout. Plain outbound calls to our own fixed third parties use a normal client with a timeout and `sony/gobreaker`.

## 10. Lint

`.golangci.yml`: `gofumpt` and `gci` formatters; linters `gosec`, `revive`, `bodyclose`, `contextcheck`, `errorlint`, `exhaustive`, `depguard`, `sqlclosecheck`, `noctx`, `funlen` (60/40), `gocognit` (15). `revive` rules are listed explicitly and **leave out `exported` and `package-comments`**, which would demand doc comments and contradict the zero-comment rule. `depguard` denies pgx and any framework inside `internal/domain`. Lint exceptions live here, path-scoped — never inline.

## 11. Tier profiles

From `.claude/keputusan-proyek.md`. Go already uses every core it is given through goroutines, so replicas exist for zero-downtime deploys and crash isolation, not for parallelism. Two explicitly named services (`api-1`, `api-2`) rather than `replicas: 2`, so the edge can list them and a rolling deploy restarts one at a time.

### Standar — ≥ 1.500 RPM, 2 vCPU / 4 GB

| Service | Replicas | CPU | Memory | Settings |
|---|---|---|---|---|
| edge | 1 | 0.3 | 128 MB | |
| web | 1 | 0.2 | 64 MB | |
| api | 2 | 0.5 | 384 MB | `GOMAXPROCS=1`, `GOMEMLIMIT=320MiB`, `DB_MAX_CONNS=5`, `PASSWORD_HASHING_SLOTS=1` |
| postgres | 1 | 0.7 | 1.5 GB | `shared_buffers=384MB`, `effective_cache_size=1GB`, `work_mem=8MB`, `max_connections=25` |
| valkey | 1 | 0.2 | 192 MB | `maxmemory 128mb`, `allkeys-lru` |

Connections: 2 × 5 = 10 of 25, leaving room for migrations and admin. No worker unless the project has background jobs; no PgBouncer.

### Tinggi — ≥ 500 RPS, 6 vCPU / 8 GB

| Service | Replicas | CPU | Memory | Settings |
|---|---|---|---|---|
| edge | 1 | 0.5 | 192 MB | |
| web | 1 | 0.25 | 64 MB | |
| api | 2 | 1.5 | 640 MB | `GOMAXPROCS=2`, `GOMEMLIMIT=540MiB`, `DB_MAX_CONNS=12`, `PASSWORD_HASHING_SLOTS=1` |
| worker | 1 | 0.5 | 256 MB | `GOMAXPROCS=1`, `DB_MAX_CONNS=3` |
| postgres | 1 | 2.0 | 3 GB | `shared_buffers=2GB`, `effective_cache_size=5GB`, `work_mem=16MB`, `max_connections=40` |
| valkey | 1 | 0.5 | 512 MB | `maxmemory 384mb`, `allkeys-lru` |

Connections: 2 × 12 + 3 = 27 of 40. CPU limits are caps and deliberately sum above the host, so idle services lend headroom.

**Set `GOMAXPROCS` explicitly.** Go ≥ 1.25 reads the cgroup limit, but being explicit removes surprises — and never leave it at the host's core count, because two replicas each spawning threads for every core on a box that also runs Postgres causes throttling and latency spikes. `GOMEMLIMIT` is ~85% of the container limit so the GC works before the container is OOM-killed.

When to change the profile — from the load test, not from guessing: API CPU throttled while Postgres is under 50% → more replicas or more CPU per replica. Postgres above 70% → fix queries first, then move Postgres to its own machine. 429s on sign-in during normal traffic → raise hashing slots only after confirming the rest still meets p95.

## 12. Testing

Tests live in `tests/` inside the package they test, one file per source file, same name. **Never name it `_test/` or `_tests/`** — the Go tool silently ignores directories starting with `_`, so those tests never run. `tests/` is its own package and imports the package under test, so tests exercise the exported API. Coverage must be attributed with `-coverpkg=./internal/...`.

```go
func TestBanUser_KeepsSessionsWhenSavingTheBanFails(t *testing.T) {
	fixture := newBanUserFixture()
	fixture.users.FailNextWith(errors.New("connection reset by peer"))
	require.Error(t, banUserTwo(t, fixture))
	require.Empty(t, fixture.sessions.RevokedUserIDs())
	require.Empty(t, fixture.audit.Recorded())
}

func TestBanUser_StopsWhenTheRequestIsCanceled(t *testing.T) {
	fixture := newBanUserFixture()
	canceledContext, cancel := context.WithCancel(t.Context())
	cancel()
	err := fixture.useCase.Execute(canceledContext, fixtures.OrgAdmin("user-1", "org-1"), appuser.BanUserInput{UserID: "user-2"})
	require.ErrorIs(t, err, context.Canceled)
	require.Empty(t, fixture.sessions.RevokedUserIDs())
}
```

Fakes support error injection and call recording (`FailNextWith`, `FailAlwaysWith`, `RevokedUserIDs`) and return `ctx.Err()` when the context is done. Table-driven tests for the validation and authorization matrices. `goleak` in `TestMain` for packages that start goroutines. Integration files carry `//go:build integration`. Fuzz tests for key builders and normalizers.

```bash
go test -race -shuffle=on -count=1 ./...
go test -race -tags=integration ./...
go test -coverpkg=./internal/... -coverprofile=coverage.out ./...
```

## 13. CI additions

On top of `noptzy-backend-common` §9: `golangci-lint fmt` diff and `golangci-lint run`; `sqlc generate` and the OpenAPI command produce no diff; `sqlc vet`; `govulncheck ./...`; migrations up → down → up; build with `-trimpath -ldflags="-s -w"`; distroless non-root image with a `healthcheck` subcommand, because distroless has no shell or curl.

## 14. Adding a feature

Follow `noptzy-backend-common` §14. In Go that reads: goose migration → sqlc queries → `sqlc generate` → domain types and repository interface → repository adapter with `MapPgError` → use-case file plus `tests/<same-name>_test.go` → wire into `use-cases.go` → handler file with `OperationID` and `RequirePermission` plus its matrix row → `cmd/openapi` → web types → self-check → `moon check --all` green.
