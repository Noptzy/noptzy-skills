---
name: noptzy-backend-common
description: The backend contract every Noptzy service follows, whatever the language (aturan backend, kontrak API, auth, keamanan, pagination, error format, testing). Code rules, RFC 9457 errors, mandatory OpenAPI, session auth with full flows, two-layer RBAC, list contract, failure design, security baseline, data operations. Always loaded before noptzy-backend-go, noptzy-backend-ts or noptzy-backend-rust.
---

# Noptzy Backend Common

One contract, three runtimes. The language skills add only what is language-specific; everything here holds in all of them, so a frontend written against one backend works against another.

**Every rule here blocks a merge.**

## 1. Code rules

Apply to every file you create or edit, including files the user did not mention and samples shown in chat.

1. **Fewer than 200 non-blank lines per file.** Exempt: generated code, DB schema files, seed files, migrations, and `design/prototype/`. Over the limit → split by responsibility, never by line count (no `user-part-2`).
2. **One file, one responsibility.** One use-case per file, one HTTP operation per file, one middleware per file, one guard per file, one adapter per port. A use-case's input and output types live in its own file.
3. **Zero comments.** No doc comments, no TODOs, no commented-out code, no inline lint suppressions. If something needs explaining, rename or restructure. The only exceptions are toolchain directives the build requires (Go `//go:`, sqlc and goose annotations, Rust attributes) — those are syntax, not comments. Lint exceptions go in the config file, path-scoped.
4. **kebab-case file and folder names.** Language-required suffixes keep their form (`_test.go`). Identifiers follow the language's own convention.
5. **Self-documenting code.** Names state intent (`RevokeAllSessionsForUser`, not `Revoke2`). No abbreviations beyond the language's standard ones. No magic values — named constants with units in the name (`sessionCacheTTL = 10 * time.Minute`). Booleans read as questions, functions as verbs. Errors describe what failed. Test names are specifications.
6. **Tests live in their own folder, never beside the source.** One test file per source file, same name, in a test folder inside the same directory. A `*.test.ts` sitting next to its source is wrong even when an existing repo does it that way:

   ```
   infrastructure/auth/session-store.ts
   infrastructure/auth/__tests__/session-store.test.ts        correct

   infrastructure/auth/session-store.ts
   infrastructure/auth/session-store.test.ts                 wrong
   ```

   The folder name is whatever the language's toolchain actually runs: `__tests__/` for TypeScript, `tests/` for Go and Rust. **Never a name the toolchain silently skips** — Go ignores any directory starting with `_`, so `_test/` or `_tests/` means those tests never run and nobody is told.
7. **No temporary scripts anywhere** — no `test.sh`, `debug`, `fix-data`, `scratch/`, `tmp/`, no checker scripts for these rules, no `*.bak` / `*-old` / `*-v2` / `*-copy`, no unused files or empty folders. One-off work goes through a migration, a job, the seed command, or a task that already exists. Checking your own work must not leave a file behind.
8. **Do not invent catch-all folders** (`utils/`, `helpers/`, `common/`, `misc/`). A new folder is a new responsibility and is added to the layout.

Functions stay short too: roughly 60 lines / 40 statements, cognitive complexity ≤ 15.

## 2. Architecture

Hexagonal, four layers, the same in every language:

- **domain** — entities, repository interfaces, port interfaces. Imports nothing but the standard library. Enforced by a lint rule, not by hope.
- **application** — one use-case per file, holding its dependencies, with one `execute` method. Authorization guards, audit, and failure behaviour live here.
- **infrastructure** — concrete adapters: database, cache, storage, hashing, clock, logger. One file per adapter.
- **presentation** — one file per HTTP operation. Thin: decode, validate, call one use-case, return. Plus middleware, one per file, and a single error-mapping file.

The composition root builds everything once at boot and is the only place that knows concrete types.

Rules:
- `ctx` (or the language's equivalent cancellation handle) is the first parameter of anything that can block.
- Use-cases take dependencies as parameters; they never import the database, cache or auth directly.
- Time comes from a `Clock` port, never the system clock, so expiry and TTL edges are testable.
- Repositories never leak ORM or driver types; they return domain shapes.
- The presentation layer calls use-cases only — never a repository.

## 3. Error contract

Typed application errors with these codes, and nothing else:

`UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `BAD_REQUEST`, `VALIDATION_FAILED`, `CONFLICT`, `TOO_MANY_REQUESTS`, `UNAVAILABLE`, `INTERNAL_ERROR`

Over the wire, every error is **RFC 9457 problem details** (`application/problem+json`) extended with a stable machine code:

```json
{
  "status": 422,
  "title": "Unprocessable Entity",
  "code": "VALIDATION_FAILED",
  "requestId": "01JD...",
  "errors": [
    { "location": "body.email", "code": "EMAIL_TAKEN" }
  ]
}
```

- **Nothing internal ever reaches the client.** A 5xx carries only `status`, `code: "INTERNAL_ERROR"`, and the request ID — never the error text, SQL, driver messages, stack traces, file paths, or dependency names. The real cause is logged against the same request ID.
- 4xx carries stable codes and field locations. Messages are for logs, not users; the web maps codes to Indonesian (`noptzy-web-core` §10).
- There is **no `message` field in the success or error envelope.** Success is `{ data }` for one resource, `{ data, meta }` for a page.
- **One file maps code → HTTP status.** No status choice anywhere else. The framework's default validation text is replaced by our codes there.
- Database errors are translated at the repository boundary: no-rows → `NOT_FOUND`, unique violation (SQLSTATE `23505`) → `CONFLICT`, serialization failure (`40001`) and deadlock (`40P01`) → retried by the transaction helper. **Detect by SQLSTATE, never by matching words in the message.** Use-cases never see driver errors.

## 4. API contract and documentation

**Every backend publishes an OpenAPI 3.1 document. This is not optional** — it is how the frontend gets its types and how the three languages stay interchangeable.

- Written from the code, not by hand: the framework derives it from request and response types.
- **`operationId` is mandatory and stable.** Renaming one is a breaking change for the generated client.
- Validation lives in the request type's constraints (min, max, format, enum), so invalid input is rejected before any code runs. Unknown enum, sort, filter or view values are a 422 — never ignored, never interpolated into SQL.
- A command writes the document **and** a permission catalog generated from the permission enum, which the web consumes as `permission.gen.ts`. Both are committed; CI regenerates and fails on drift.
- The API is mounted under `/api`, which is also the document's server URL, so operation paths are written without the prefix.
- **The docs UI and the raw document are not public in production.** `/api/docs` and `/api/openapi.json` return 404 at the edge there; they are available in local and staging. Metrics live on an internal-only port.
- Request body limit is 1 MB by default, raised only on the routes that need it.

## 5. Authentication

### 5.1 Default: session cookie with an opaque token

The default for all three languages, because it can be revoked instantly and keeps no secrets in the browser.

- 32 random bytes, base64url, in an `HttpOnly; Secure; SameSite=Lax` cookie.
- The database stores **SHA-256 of the token**, never the token.
- The cache holds `hash → {userID, role, activeOrgID, orgRole, expiresAt}` with TTL = min(remaining, 10 min), so the happy path never touches the database.
- Ban, logout, role change, org switch and password change delete that user's cache keys and session rows.
- CSRF: `SameSite=Lax`, mutations require `Content-Type: application/json`, **and the `Origin` header is checked against the allowed origin** on every mutation. A missing or mismatched `Origin` on a mutation is a 403.

### 5.2 Passwords

- **argon2id**, OWASP minimum: 19 MiB memory, 2 iterations, parallelism 1, 32-byte key, 16-byte salt. Parallelism stays at 1 so one hash never takes more than one core. Measure on the real machine before raising anything.
- Constant-time comparison. Hashing happens only on register, login and password change — never per request.
- **A per-replica concurrency limiter in front of every hash.** Slots = cores − 1, minimum 1, configurable. When all slots are busy for ~2 s, return `TOO_MANY_REQUESTS` with `Retry-After: 2`. Without this, one login burst occupies every core and all other requests wait.
- Password policy: minimum 12 characters, no maximum below 128, rejected against a known-breached list where available. No composition rules.
- Never log a password, a token, a cookie, an authorization header, or a presigned URL. The logger redacts those keys by name.

### 5.3 Flows that must exist before launch

| Flow | Rules |
|---|---|
| Register | Open or invite-only, from `.claude/keputusan-proyek.md`. Multi-tenant open: creates the organization **and** its first `owner` in one transaction. Invite-only: requires a valid invitation token, enforced on the server — hiding the link is not enforcement |
| Invitation | Single-use hashed token, expires, bound to the email and the organization, revocable by an admin |
| Email verification | Single-use token (random bytes, only its SHA-256 stored), valid 24 h; unverified accounts are restricted |
| Password reset | Single-use hashed token valid 30 min. **Identical response whether the email exists or not.** Success revokes all sessions and sends a notification |
| Password change | Requires the current password; revokes all other sessions |
| Lockout | After 5 failed attempts per account, progressive delay (1 → 5 → 15 min) in the cache; notify the user. Never a permanent lock an attacker can trigger |
| Session rotation | New token on login and on privilege change, to prevent fixation |
| Logout everywhere | List active sessions (device, IP, last seen) and revoke one or all |
| Idle timeout | 30 min without user activity (configurable 5–240 min per organization) plus 12 h absolute. The server decides, from `last_active_at` refreshed by a throttled touch. Only real user activity extends it — background polling, SSE and query refetches never do. The web warns 2 minutes ahead and shares the outcome across tabs |

Every one of these is a security-critical audit entry written in the same transaction as the change.

### 5.4 JWT — opt-in only

Session cookies cover a browser SPA. Choose JWT **only** for a public API or a native mobile client, and then:

- Algorithm pinned in the verifier (never read from the token header), `iss` and `aud` checked, `exp` short (≤ 15 min), secret ≥ 32 bytes from the environment.
- Access plus refresh, with a `type` claim checked on use. **Refresh tokens rotate on every use and are stored hashed**; a reused refresh token revokes the whole family and is logged as a security event.
- A revocation list in the cache keyed by token ID, consulted on every request, so logout and ban work immediately. A JWT you cannot revoke is not acceptable.
- Never in `localStorage` when a cookie is possible.

## 6. Authorization

- **Two layers.** Platform role (`super-admin` bypasses org checks) and organization role (`owner` / `admin` / `member`), with the role → permission matrix stored in the database, edited from a UI, cached and invalidated on edit. Platform `super-admin` resolves to `owner` in the session middleware.
- **Enforcement is declarative, in middleware or a route guard — never a function the handler remembers to call.** A handler that forgets a manual check is an open endpoint, and nothing catches it. Routes declare the permission they need; the framework enforces it.
- Guards that recur get their own file: `assert-not-self`, `assert-outranks-target`, `require-active-org`.
- **Authorization matrix test**: one table-driven test per aggregate that calls every endpoint as anonymous, member, admin, owner, other-org admin and super-admin, and asserts the exact expected status. **A route with no matrix row fails the test**, so a new endpoint cannot ship unguarded.
- Tenant isolation has a second layer: application scoping (`WHERE organization_id = ?`) is primary, and **Postgres Row-Level Security** is the net for the query that forgets it — `ENABLE` + `FORCE ROW LEVEL SECURITY` on every org-scoped table, policy against a transaction-local setting, app connecting as a non-owner role. Super-admin work uses a separate role with `BYPASSRLS`, only in explicitly named use-cases.

## 7. List endpoints

Every list follows this, so the frontend's list component works against any of the three backends.

**Request**

| Param | Values | Default |
|---|---|---|
| `page` | ≥ 1 | 1 |
| `pageSize` | `10`, `20`, `50`, `100`, `500`, `1000` only; 500 and 1000 only with `view=compact` | 10 |
| `sort` | per-endpoint allowlist, index-backed columns only | `createdAt` |
| `order` | `asc`, `desc` | `desc` |
| `range` | `1d`, `7d`, `30d`, `365d`, `all`, `custom` (+ `from`, `to`) | `all`; **`7d` for audit and other time-series lists** |
| `q` | text, max 100 chars, `%` and `_` escaped, minimum 2 chars | — |
| filters | per-endpoint enums | — |
| `view` | per-endpoint allowlist (`compact`, `default`; `full` only for roles allowed to see it) | `default` |

**Response**

```json
{ "data": [], "meta": { "page": 1, "pageSize": 10, "totalPages": 681, "isTotalExact": true, "hasNext": true } }
```

**Only what the screen needs.** Each list has its own response type per view. Never serialize a database row or a domain entity directly, or a new column leaks to clients by accident. Never in a list: password hashes, tokens, internal flags, raw metadata, soft-delete columns, other orgs' IDs. Detail-only fields belong to the detail endpoint. Role-based shaping: a `member` sees masked PII, an `admin` the full default view.

**Query shape.** Each `view` maps to a fixed explicit column list — no `SELECT *`, ever. Use a deferred join: find the page's IDs on a covering index, then fetch display columns for those IDs. Fetch `pageSize + 1` rows to set `hasNext`. Every allowed `sort` has a composite index starting with the tenant scope and ending with a unique tiebreaker. Date ranges filter on the indexed timestamp. Text search uses a trigram GIN index, never unindexed `ILIKE '%…%'`. No N+1 — batch with `= ANY(...)`. Dynamic `ORDER BY` and optional filters come from a **map of allowed values**, with every value still a bind parameter.

**Page numbers without a per-request `COUNT(*)`.**
1. No filter beyond tenant scope → exact total from a counter table maintained in the same transaction as inserts and deletes.
2. Any other filter → a **bounded** count (`LIMIT 10001` inside a subquery) on the same index, cached 60 s under a hash of the filter, not the page. If it hits the cap, return `isTotalExact: false`.
3. Page jumps use offset on the covering index, capped at 10 000 rows; beyond that return 422 asking the user to narrow the filter.
4. The last page is fetched by reversing the order with offset 0, so it costs the same as page 1.
5. Infinite scroll, exports and jobs use keyset pagination, never offset.

Lists send `Cache-Control: private, max-age=0` with an `ETag`.

## 8. Design every feature for failure

A feature is not done until its failure behaviour is written and tested.

**Timeouts.** Every external call has a deadline: database 5 s (`statement_timeout`), cache 500 ms, object storage 5 s, outbound HTTP 3–5 s. No call without a bound. Respect cancellation in loops and before expensive steps. The HTTP server sets read-header, read, write and idle timeouts — at thousands of concurrent clients, idle connections otherwise exhaust file descriptors.

**Degradation.**

| Down | Behaviour |
|---|---|
| Cache | Sessions fall back to the database behind a small concurrency cap; caches bypassed; read rate limits fail open, **login and register rate limits fail closed** (503) so hashing cannot be abused |
| Database | Readiness false; requests fail fast with 503, never hang; recovers by itself when the database returns |
| Object storage | Upload and download URL endpoints 503; everything else works |
| Outbound HTTP | Circuit breaker opens after repeated failures; work goes through the outbox and retries later |

**Writes that cannot half-succeed.** Multi-statement writes run in one transaction. Side effects outside the database (email, storage delete, webhook) use a **transactional outbox**: the job or outbox row is inserted in the same transaction, and a worker delivers it with retries. Never "commit, then call the external service and hope". Mutating endpoints accept `Idempotency-Key` and store the key and response for 24 h. Concurrent updates use optimistic locking (`version` column; zero rows affected → `CONFLICT`). Counters use atomic SQL, never read-modify-write in code. The transaction helper retries serialization failures and deadlocks up to 3 times with jittered backoff; nothing else retries inside a transaction.

**Retries.** Idempotent operations only, max 3, exponential backoff with jitter, inside the request deadline. Never on validation, auth, or 4xx.

**Overload.** A semaphore on in-flight requests per replica; when full, return 503 with `Retry-After` immediately instead of queueing. Plus the hashing limiter, per-dependency pool limits, and the body limit.

**Rate limits.** Sliding window in the cache: per IP and per account on login and register, per user on mutations, per IP globally. The edge adds a coarser layer (`noptzy-env-deploy`).

**Worst-case input.** Validate empty, maximum length, unicode and emoji, whitespace-only, negative and zero, page size over the cap, duplicate IDs in batches, unknown enum values, malformed JSON, and `%` / `_` in search terms. Every list has a hard upper bound; every batch input a maximum size.

**Background work.** Every goroutine, task or thread has an owner, stops on shutdown, and recovers panics with a log and a metric. Audit batching may drop low-value events with a metric; security-critical events are in the transaction and never dropped.

**Graceful shutdown.** Readiness false → wait for the load balancer to drain → stop accepting → finish in-flight work within a timeout → close pools.

## 9. Security baseline

Beyond auth and authorization:

- **Secrets** never in the repo, the image, or logs. Separate credentials per environment and per service (API, worker, migrate, backup each get their own database role and storage key with minimal rights). A documented rotation procedure for the session secret, database passwords, storage keys and third-party keys. **CI scans for committed secrets**, and the scan blocks the merge.
- **Dependencies:** the language's vulnerability scanner plus a licence and advisory check on every PR, base images pinned by digest, automated grouped updates weekly. Builds strip paths and debug info; images run as a non-root user.
- **SSRF:** any outbound HTTP to a user-supplied or tenant-configured URL (webhooks, imports, avatar fetch) resolves the host first and rejects private, loopback, link-local and metadata addresses, rejects redirects to them, pins the port set, and runs with a short timeout and a response size cap. Never pass a user URL straight to an HTTP client.
- **Incoming webhooks** verify an HMAC signature over the raw body with a constant-time compare, enforce a timestamp window to stop replay, and are idempotent by event ID.
- **Uploads:** content type and size validated before signing, verified again from the object's real metadata on confirm, and the user's file name never becomes the object key. Serve downloads with `Content-Disposition: attachment` and a fixed content type for anything user-supplied.
- **Cache and queue** require authentication and are never reachable from outside the internal network. Nothing lives only in the cache: sessions fall back to the database, counters may reset. Losing the cache is a performance event, never a data-loss event.
- **Logs** carry a request ID, redact the keys listed in §5.2, and never contain request bodies of auth endpoints or PII in span fields. An email address is PII — log the user ID.
- Security headers, TLS, edge rate limits, firewall and host hardening are `noptzy-env-deploy`.

## 10. Object storage

**File bytes never pass through the API.**

1. Client asks for an upload URL with file name, content type, size.
2. API validates against an allowlist and a maximum, inserts a `file` row with `status = 'pending'`, returns a presigned `PUT` valid 5 min.
3. Browser uploads straight to storage.
4. Client confirms; the API reads the object's real size and type and marks it `ready`, or deletes the object and rejects.
5. Downloads are presigned `GET` with a short TTL. Only genuinely public assets sit in a public bucket behind a cache or CDN.
6. A scheduled job deletes `pending` rows and objects older than 24 h.

Object key is `org/{organizationID}/{entity}/{uuidv7}.{ext}`. Metadata lives in the database; storage holds bytes only. Thumbnails, resizing and virus scanning run in the worker. Bucket CORS allows only the web origin. Two clients: an internal one for `HeadObject` and `DeleteObject`, and a public one used only to sign URLs — a URL signed for the internal host will not work in a browser, and this is the most common mistake.

## 11. Testing

- Tests live in their own folder next to the code they test, **one test file per source file, same name.** Never a directory name the toolchain skips.
- Shared test code in a `testkit`: hand-written fakes (one per port, with error injection and call recording), fixtures for actors and entities, domain assertions, and container helpers. No mocking framework — small interfaces make fakes a few lines.
- Levels: **use-cases** are unit-tested with fakes, no network, no containers (most tests live here). **Repositories** run against a real Postgres in a container, migrations applied once per package, each test in a rolled-back transaction. **Storage** runs against a real S3-compatible container. **Handlers** use the framework's test client with fake use-cases, covering status codes, validation, error mapping and the authorization matrix.
- Integration tests are behind a build flag or feature so the default test run stays fast and container-free.

The frontend has the same obligation in `noptzy-web-core` §22. **Neither half is exempt because the other is covered** — an API with a full worst-case matrix and a web app tested only on the success path fails at exactly the moment the matrix was written for.

**Worst cases every test file covers**, not just the happy path:

1. Happy path, including side effects (rows, audit, cache invalidation).
2. Every validation rule: empty, too long, wrong format, exactly at the limit and one past it.
3. Every authorization rule: wrong role, wrong org, acting on yourself, acting on someone who outranks you.
4. Not found, and already exists or conflict.
5. **Every dependency failing in turn**, asserting the right error code **and that no partial side effect remains**.
6. Cancellation and deadline exceeded: the use-case stops and does not continue to the next step.
7. Concurrency, with the race detector or equivalent: idempotent creates create once, optimistic locking returns conflict for the loser, counters stay exact.
8. Retries: a fake that fails twice then succeeds, and one that always fails.
9. Time edges via the fake clock: exactly at expiry, one second either side.
10. Fuzz tests for parsers, normalizers and key builders.

Integration tests add what fakes cannot show: a real unique violation mapped to conflict, a statement timeout, a serialization failure retried, and a container stopped mid-test giving a fast 503 and recovering on restart.

## 12. Data operations

- **Migrations are source-controlled, applied as a separate deploy step**, never on API startup with multiple replicas. Each has a tested down migration, and CI runs up → down → up on an empty database.
- **Zero downtime: expand → migrate → contract.** Release N adds the nullable column and writes both; a batched background job backfills; N+1 reads the new shape; N+2 drops the old. Never rename or drop something the running code still uses. Every migration sets a short lock timeout so it fails fast instead of blocking traffic. Indexes are created concurrently. `NOT NULL` arrives via a `NOT VALID` check, then validate, then set. Foreign keys on big tables the same way.
- **Backups:** continuous WAL archiving plus full and differential backups to an **off-site, encrypted** bucket — not the object store on the same machine. RPO ≤ 5 min, RTO ≤ 1 h. A **monthly timed restore drill** into staging; a backup never restored is not a backup. Alert when the last success is older than 26 h or WAL lag exceeds 15 min.
- **Audit table is partitioned by month**, with a job creating partitions three months ahead, 12 months kept online, older partitions exported and verified before being detached and dropped. Dropping a partition is instant; deleting millions of rows is not.
- **Soft delete only where restoring is a real product need.** `deleted_at`, partial unique indexes, exclusion in the query rather than in code, and a purge job that hard-deletes after 30 days and handles account-deletion requests completely.
- Timestamps are `TIMESTAMPTZ`, UTC in code, RFC 3339 on the wire; the web formats in `id-ID` / `Asia/Jakarta`. Money is `numeric(19,2)` in the database, a decimal type in code, a **string** in JSON — never a float.
- IDs are UUIDv7. Every foreign key is indexed. `organization_id` leads composite indexes on org-scoped tables. Every hot query has a reviewed `EXPLAIN (ANALYZE, BUFFERS)` with no sequential scan on a large table.

## 13. Load tiers

From `.claude/keputusan-proyek.md`. Numbers are checked, not assumed — see `noptzy-load-chaos`.

| Tier | Target | Translation |
|---|---|---|
| Standar | ≥ 1.500 RPM (25 RPS) | ~100–300 concurrent users; 25 RPS × 5 ms database time ≈ 0.2 busy connections, so a pool of 5 per replica is ample |
| Tinggi | ≥ 500 RPS | ~3.000–5.000 concurrent users; ~2.5 busy connections; in-flight = RPS × latency, so at 50 ms ≈ 25 requests in flight |

What actually decides whether the target is met, in order: session lookups never touch the database on the happy path; hashing is limited and only on auth routes; audit writes are batched off the request path; no per-request or unbounded `COUNT(*)`, no uncapped offset, no unindexed lookup, no N+1 on hot endpoints; hot reads cached with explicit invalidation; timeouts everywhere; rate limiting; static assets served by the edge with immutable cache headers.

## 14. Adding a feature

1. Migration → queries → regenerate database types.
2. Domain types and repository interface, one file each.
3. Repository adapter, with database errors mapped by SQLSTATE.
4. Use-case file **with its failure behaviour** (§8) and its test file covering §11's worst cases; audit inside the use-case.
5. Wire into the use-case registry.
6. Handler file with a stable `operationId`, declared validation, and a **declared permission** — plus its authorization matrix row.
7. Regenerate the OpenAPI document and the permission catalog; the web regenerates its types.
8. Frontend, per `noptzy-web-core` §21.
9. Self-check (§15), then formatter and linter clean.
10. If the endpoint is hot, add or update its load-test flow and threshold (`noptzy-load-chaos`); add a chaos experiment if the feature introduces a new dependency.

## 15. Self-check before you finish

Go through every file you touched:

```
[ ] under 200 non-blank lines, or exempt
[ ] does one thing, and its name says what
[ ] zero comments, zero inline lint suppressions, zero commented-out code, zero TODOs
[ ] kebab-case file and folder names
[ ] names alone explain it; no magic values
[ ] failure behaviour implemented: timeouts, degradation, no half-done writes, idempotency, worst-case input
[ ] the matching test file covers the worst cases, not only the happy path
[ ] authorization is declared on the route and has an authorization-matrix row
[ ] no internal detail in any response; errors are problem+json with a stable code
[ ] the list contract is followed: explicit columns, allowlisted sort, 10/20/50/100/500/1000 (500 and 1000 compact only), no per-request COUNT(*)
[ ] OpenAPI document and permission catalog regenerated and committed
[ ] secrets, PII and tokens absent from logs and from spans
[ ] no temporary files anywhere, and every new file sits in a folder the layout defines
```

If any item fails, fix it before replying. Do not report it as a known issue.
