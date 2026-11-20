---
name: noptzy-backend-ts
description: TypeScript backend for a Noptzy project (backend TS, backend TypeScript, scaffold API Node, tambah endpoint, Hono, oRPC, Drizzle, better-auth). Hexagonal layout, Hono + oRPC publishing OpenAPI, Drizzle + Postgres, Valkey, argon2id sessions, Postgres-backed jobs, sized for the standar (1.500 RPM) or tinggi (500 RPS) tier. Load noptzy-backend-common first; this skill adds only what is TypeScript-specific.
---

# Noptzy Backend TypeScript

Read `noptzy-backend-common` first — the code rules, error contract, OpenAPI contract, auth flows, authorization, list contract, failure design, security baseline, testing rules and data operations come from there. This skill is the TypeScript realisation.

Frontend rules are in `noptzy-web-core`. This skill does not cover the web app.

| Layer | Tech |
|---|---|
| Monorepo | moon + pnpm |
| HTTP | Hono |
| API contract | **oRPC's OpenAPI handler** → OpenAPI 3.1 |
| DB | PostgreSQL 17/18, **Drizzle ORM**, `pg`, drizzle-kit migrations |
| Cache / sessions / rate limit | **Valkey** via `iovalkey` or `ioredis` |
| Object storage | S3-compatible via `@aws-sdk/client-s3` |
| Auth | **better-auth** with argon2id via `@node-rs/argon2` |
| Jobs | **pg-boss** or **Graphile Worker** (Postgres-backed, so a job insert is the outbox) |
| Validation | Zod, at the boundary and on the environment |
| Logging / tracing | `pino` JSON + OpenTelemetry |
| Format / lint | Biome: tabs, double quotes, semicolons as-needed |
| Test | **Vitest** + hand-written fakes + **testcontainers** + MSW |

## 1. The contract is OpenAPI, not the RPC link

This is the main change from a plain oRPC setup, and it is deliberate.

- `/api/*` is served by oRPC's **OpenAPI handler** with `SmartCoercionPlugin`, and that document is what the web generates `schema.d.ts` from. The web therefore talks to a TypeScript backend exactly as it talks to a Go or Rust one, and the backend can be replaced without touching the frontend.
- The RPC handler (`/rpc/*`) is optional. Keep it only for internal service-to-service calls, never as the web's contract.
- **The web imports no runtime symbol and no type from the API package.** Types come from the generated document. Losing oRPC's end-to-end inference is the price of one frontend across three languages; it is paid on purpose.
- `operationId` is set explicitly on every procedure and is stable.
- A script writes the document and the permission catalog: `pnpm gen:api` → `openapi.json` plus `apps/web/src/libs/api/permission.gen.ts`, generated from the permission enum. Both committed; CI fails on drift.
- **`OpenAPIReferencePlugin` (the docs UI) is mounted only when `NODE_ENV !== "production"`,** and the edge returns 404 for `/api/docs` and `/api/openapi.json` in production.

## 2. Layout

```
apps/api/
  package.json  moon.yml  biome.json  drizzle.config.ts  Dockerfile
  drizzle/
  src/
    main.ts
    migrate.ts
    openapi.ts
    worker.ts
    seed.ts
    domain/
      user/ user.ts repository.ts org-member-listing.ts
      member/ organization/ role/ session/ activity/ file/
      ports/ cache.ts password-hasher.ts object-storage.ts clock.ts outbound-http.ts
    application/
      shared/ authed-context.ts app-error.ts error-constructors.ts
              require-active-org.ts assert-not-self.ts assert-outranks-target.ts
              resolve-date-range.ts
      user/ create-user.ts ban-user.ts list-users.ts set-role.ts
            __tests__/ create-user.test.ts ban-user.test.ts list-users.test.ts
      auth/ role/ activity/ file/ jobs/
      use-cases.ts
    infrastructure/
      config/ env.ts validate-env.ts
      db/ client.ts schema.ts in-tx.ts map-pg-error.ts
          repositories/ list-queries/
      cache/ valkey-cache.ts
      storage/ s3-client.ts s3-object-storage.ts object-key.ts
      auth/ better-auth.ts auth-service.ts argon2-hasher.ts hashing-limiter.ts
      http/ safe-outbound-client.ts
      observability/ logger.ts tracer.ts
    testkit/ fakes/ fixtures/ assertions/ containers/
    presentation/
      orpc/ context.ts middleware.ts schemas.ts error-mapping.ts
      middleware/ origin-check.ts rate-limit.ts load-shedding.ts idempotency.ts
      routers/ user.ts role.ts activity.ts auth.ts index.ts
```

`schema.ts` (Drizzle schema), `seed.ts` and `drizzle/` are exempt from the 200 LOC rule.

**Tests live in a `__tests__/` folder inside the same directory as the source, one file per source file** — never colocated:

```
src/infrastructure/auth/session-store.ts
src/infrastructure/auth/__tests__/session-store.test.ts     correct
src/infrastructure/auth/session-store.test.ts               wrong
```

This holds in every folder that has logic, on both halves of the repo: `application/user/__tests__/ban-user.test.ts`, `infrastructure/db/repositories/__tests__/user-repository.test.ts`, `libs/errors/__tests__/extract-message.test.ts`. Vitest's default `include` already picks up `__tests__/*.test.ts`, so nothing else has to change; set `include` explicitly anyway so the pattern is stated rather than inherited.

## 3. Environment — nothing fails open

The single most common way a TypeScript service ships insecure is a convenient default. So:

```ts
const envSchema = z
	.object({
		NODE_ENV: z.enum(["development", "production", "test"]),
		PORT: z.coerce.number().int().positive().default(3001),
		DATABASE_URL: z.string().url(),
		VALKEY_URL: z.string().url(),
		SESSION_SECRET: z.string().min(32),
		WEB_ORIGIN: z.string().url(),
		PUBLIC_API_URL: z.string().url(),
		PASSWORD_HASHING_SLOTS: z.coerce.number().int().min(1).default(1),
		S3_INTERNAL_ENDPOINT: z.string().url(),
		S3_PUBLIC_ENDPOINT: z.string().url(),
	})
	.superRefine((value, context) => {
		if (value.NODE_ENV !== "production") {
			return
		}
		for (const key of ["WEB_ORIGIN", "PUBLIC_API_URL", "S3_PUBLIC_ENDPOINT"] as const) {
			const url = new URL(value[key])
			if (url.hostname === "localhost" || url.hostname === "127.0.0.1" || url.protocol !== "https:") {
				context.addIssue({ code: "custom", path: [key], message: "must be an https non-localhost url in production" })
			}
		}
	})
```

- `NODE_ENV` has **no default**. A missing one is a boot failure, not "development".
- No localhost or http defaults for anything that must be real in production, and `validate-env.ts` collects **every** issue and exits with the full list.
- `SESSION_SECRET` is at least 32 bytes; generate with `openssl rand -hex 32`. A validator that allows 16 characters while the message suggests 32 is a hole — the validator is what runs.
- Paired variables are both-set-or-both-empty (OAuth client id and secret), checked in the same refine.

## 4. Domain and application

Domain imports nothing but the standard library and Zod-free types; no Drizzle, Hono, better-auth or Valkey imports, enforced by a Biome or dependency-cruiser rule.

Use-cases are factories taking their dependencies, one per file:

```ts
export function makeBanUser(deps: TBanUserDeps) {
	return async (input: TBanUserInput, actor: TAuthedContext): Promise<void> => {
		assertNotSelf(actor.userId, input.userId, "ban")
		const organizationId = requireActiveOrg(actor)
		await assertOutranksTarget(deps.members, actor.orgRole, input.userId, organizationId)
		await deps.inTx(async (tx) => {
			await tx.users.setBanned(input.userId, true, input.banReason)
			await tx.activity.record(userBanned(actor, organizationId, input.userId, input.banReason))
		})
		await deps.sessions.revokeAllForUser(input.userId)
		await deps.cache.del(`permissions:${input.userId}`)
	}
}
```

`use-cases.ts` builds one `UseCases` object — the only thing routers may call. All side effects go through deps, which makes the fakes in `testkit/` trivial.

**Multi-statement writes run in `inTx`.** This is the gap a plain oRPC setup usually has: a use-case that writes the row, then the audit entry, then invalidates the cache, with no transaction, can leave a banned user with no audit trail. Anything outside Postgres (email, storage delete, webhook) goes through a job inserted **inside** the same transaction.

```ts
export function makeInTx(db: TDatabase) {
	return async <T>(work: (tx: TTxRepositories) => Promise<T>): Promise<T> =>
		db.transaction(async (transaction) => work(buildTxRepositories(transaction)))
}
```

## 5. Errors

`AppError` carries a `code` from `noptzy-backend-common` §3, a log message, and a `cause`. `map-pg-error.ts` reads the **driver error code**, never the message text:

```ts
export function mapPgError(error: unknown): AppError {
	if (error instanceof DatabaseError) {
		if (error.code === "23505") {
			return conflict("already exists")
		}
		if (error.code === "23503") {
			return badRequest("related record missing")
		}
	}
	return internal(error)
}
```

`presentation/orpc/error-mapping.ts` is the only place mapping `code` → HTTP status and building `application/problem+json`. A 5xx body carries `status`, `code: "INTERNAL_ERROR"` and `requestId` and nothing else; `cause` goes to the logger. **The success envelope has no `message` field** — `{ data }` or `{ data, meta }`.

## 6. Presentation

- `orpc/context.ts`: `{ headers, session, orgRole, useCases, requestId }`.
- `orpc/middleware.ts`: `publicProcedure`, `protectedProcedure`, and **`requirePermission(permission)`** built from the typed permission constants. Routers declare the permission; no handler body calls a check function.
- `routers/<aggregate>.ts`: `buildXRouter(useCases.x)`, thin handlers, flat file per aggregate.
- Hono middleware order: `requestId → logger → cors({ origin: WEB_ORIGIN, credentials: true }) → originCheck → loadShedding → bodyLimit → session → rateLimit → idempotency → handlers`.

The pieces a plain setup usually lacks, all of which are mandatory here:

| Concern | Implementation |
|---|---|
| Timeouts | every outbound call has an `AbortSignal.timeout`; the HTTP server sets `requestTimeout` and `headersTimeout`; Postgres `statement_timeout` 5 s |
| Body limit | Hono `bodyLimit` at 1 MB, raised per route where needed |
| Rate limit | Valkey sliding window: per IP and per account on login and register (**fail closed**), per user on mutations |
| Load shedding | in-flight counter per replica; over the cap, 503 with `Retry-After` |
| Origin check | every mutation compares `Origin` against `WEB_ORIGIN`; mismatch or missing is 403 |
| Idempotency | `Idempotency-Key` stored with its response for 24 h |
| Security headers | at the edge (`noptzy-env-deploy`), not in Hono |

`/healthz` is liveness, `/readyz` pings Postgres and Valkey and goes false while draining. On SIGTERM: readiness false, drain delay, stop accepting, finish in-flight, close pools.

## 7. Auth

better-auth owns the session and the standard flows; this skill fixes the configuration so the flows in `noptzy-backend-common` §5.3 actually exist.

- **Session cookie, `HttpOnly; Secure; SameSite=Lax`**, with the hash cached in Valkey and the row in Postgres. Never cache a session anywhere better-auth does not own.
- **argon2id via `@node-rs/argon2`**, with the OWASP parameters from the common skill. better-auth's default hash is replaced by a custom password hasher.
- **Node-specific trap:** always use the **async** argon2 API. A synchronous hash blocks the event loop and stalls every other request on that replica. The async API runs on the libuv threadpool, so set `UV_THREADPOOL_SIZE` to at least the number of hashing slots plus a margin, and put the concurrency limiter in front of it anyway:

```ts
export function makeHashingLimiter(slots: number, waitMs: number) {
	let active = 0
	const waiting: Array<() => void> = []
	return async <T>(work: () => Promise<T>): Promise<T> => {
		if (active >= slots) {
			const admitted = await waitForSlot(waiting, waitMs)
			if (!admitted) {
				throw tooManyRequests("sign-in is busy, retry shortly")
			}
		}
		active += 1
		try {
			return await work()
		} finally {
			active -= 1
			waiting.shift()?.()
		}
	}
}
```

- Enable and configure, rather than assume: email verification, password reset (identical response whether the email exists or not), password change revoking other sessions, account lockout with progressive delay, session rotation on privilege change, listing and revoking sessions, and the **30-minute idle timeout** with a 12-hour absolute cap.
- The permission matrix is one source of truth shared by the API and the web, generated into `permission.gen.ts`.
- Anything better-auth does not cover is implemented in `application/auth/` as ordinary use-cases with their own tests — not left out.

## 8. Jobs and outbound calls

`worker.ts` runs the job worker; the API only enqueues, inside the business transaction. One job type per file, idempotent, retried with backoff, unique where it must not run twice. Scheduled jobs: audit partitions, purge of soft-deleted rows, cleanup of pending uploads, active-user snapshot.

`infrastructure/http/safe-outbound-client.ts` is the only client used for user- or tenant-supplied URLs: resolve the host and reject private, loopback, link-local and metadata addresses, refuse redirects to them, cap the response size, short timeout. Calls to our own fixed third parties use a normal client with a timeout and a circuit breaker.

## 9. Database

- Drizzle schema in `infrastructure/db/schema.ts`; migrations generated into `drizzle/` and **committed**. `db:push` is local only; staging and production run `migrate.ts` as a standalone entrypoint, never on server boot. CI runs drizzle-kit generate and fails on a non-empty diff, and runs up → down → up on an empty database.
- `seed.ts` is the one authoritative seed, idempotent, and refuses to run in production.
- Repositories return domain shapes and never leak Drizzle types.
- Pool: `max` from `DB_MAX_CONNS`, `idleTimeoutMillis`, `connectionTimeoutMillis`, and `statement_timeout` plus `idle_in_transaction_session_timeout` set as connection options.
- List queries follow the common contract: explicit column lists per view, deferred join, allowlisted sort from a map, bounded count cached 60 s, offset capped at 10 000, keyset for exports.
- Cache keys are namespaced and lowercase-dashed (`org:permissions:${orgId}:${role}`), invalidated inside the same use-case that writes.

## 10. Tier profiles

A Node process is single-threaded for JavaScript, so unlike Go, **replicas are how a TypeScript API uses more than one core.** Size by cores, not only by deploy convenience. Name the services explicitly (`api-1`, `api-2`, …) so a rolling deploy restarts one at a time.

### Standar — ≥ 1.500 RPM, 2 vCPU / 4 GB

| Service | Replicas | CPU | Memory | Settings |
|---|---|---|---|---|
| edge | 1 | 0.3 | 128 MB | |
| web | 1 | 0.2 | 64 MB | |
| api | 2 | 0.5 | 512 MB | `--max-old-space-size=384`, `UV_THREADPOOL_SIZE=4`, `DB_MAX_CONNS=5`, `PASSWORD_HASHING_SLOTS=1` |
| postgres | 1 | 0.6 | 1.5 GB | `shared_buffers=384MB`, `max_connections=25` |
| valkey | 1 | 0.2 | 192 MB | `maxmemory 128mb`, `allkeys-lru` |

### Tinggi — ≥ 500 RPS, 6 vCPU / 8 GB

| Service | Replicas | CPU | Memory | Settings |
|---|---|---|---|---|
| edge | 1 | 0.5 | 192 MB | |
| web | 1 | 0.25 | 64 MB | |
| api | 3 | 1.0 | 640 MB | `--max-old-space-size=512`, `UV_THREADPOOL_SIZE=6`, `DB_MAX_CONNS=8`, `PASSWORD_HASHING_SLOTS=1` |
| worker | 1 | 0.5 | 384 MB | `DB_MAX_CONNS=3` |
| postgres | 1 | 1.8 | 3 GB | `shared_buffers=2GB`, `max_connections=40` |
| valkey | 1 | 0.5 | 512 MB | `maxmemory 384mb`, `allkeys-lru` |

Connections: 3 × 8 + 3 = 27 of 40. Expect a TypeScript service to need roughly 1.5× the memory and more replicas than Go for the same tier; that is the trade for the ecosystem, and it is cheaper than a rewrite.

Watch, from the load test: event-loop lag (if it climbs, something synchronous is on the hot path — usually hashing, JSON over a large payload, or work that belongs in the worker), replica CPU, and Postgres CPU.

## 11. TypeScript conventions

- `strict`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`, `verbatimModuleSyntax`, `allowImportingTsExtensions`, `noEmit`.
- **Absolute imports through the `@api/*` alias**, symmetrical with the web's `@web/*` (`noptzy-web-core` §13). Use it for anything outside the current folder; relative imports only within one folder and its direct siblings, always with the `.ts` extension. Never `../../..`.

```json
{ "compilerOptions": { "baseUrl": ".", "paths": { "@api/*": ["./src/*"] } } }
```

```ts
import { mapPgError } from "@api/infrastructure/db/map-pg-error.ts"
import { conflict, forbidden } from "@api/application/shared/error-constructors.ts"
import type { TAuthedContext } from "@api/application/shared/authed-context.ts"
```

Three things have to agree or the alias works in the editor and fails at run time: `tsconfig.json` `paths`, the Vitest config (via `vite-tsconfig-paths`, so it is not declared twice), and whatever runs or builds the API — `tsx` reads `tsconfig` paths, a bundler needs the same alias in its own config. Add the alias in all of them in one change, then import something across folders and actually run it.

**The two aliases never cross the app boundary.** `@api/*` resolves only inside `apps/api`, `@web/*` only inside `apps/web`. The web does not import `@api/...` for anything, types included — its only contract is the generated OpenAPI document (§1). An `@api` import appearing in the web app is the mistake that quietly couples the two halves and makes the backend unreplaceable.

Do not install npm packages from a real `@api/*` or `@web/*` scope (SDK generators publish under `@api/...`, and there is Modern Web tooling under `@web/...`); they would shadow the alias. If one is ever genuinely needed, rename that app's alias to `#api/*` or `#web/*` and change it everywhere in the same commit.

These aliases are a TypeScript arrangement only. Go uses its module path and Rust uses crate names, so neither needs or gets one.
- **`type` only, `T`-prefixed** (`TBanUserInput`). No `interface`, no `I` or `E` prefixes; enum-like values are `as const` objects. This matches the frontend rule, so the two halves read the same.
- No `any`, no `as` outside a validated guard. `ts-pattern` for exhaustive branching.
- Biome relaxations are path-scoped in `biome.json` — never inline, because inline suppressions are comments.

## 12. Testing

Vitest. Use-cases are unit-tested with hand-written fakes from `testkit/fakes/` that support error injection and call recording — not ad-hoc `vi.fn()` per test, because fakes are what make the worst-case matrix in `noptzy-backend-common` §11 cheap to write.

```ts
it("keeps sessions when saving the ban fails", async () => {
	const fixture = makeBanUserFixture()
	fixture.users.failNextWith(new Error("connection reset by peer"))
	await expect(fixture.banUserTwo()).rejects.toBeInstanceOf(AppError)
	expect(fixture.sessions.revokedUserIds()).toEqual([])
	expect(fixture.activity.recorded()).toEqual([])
})
```

Cover the whole worst-case matrix in `noptzy-backend-common` §11, on the API as much as on the web: every dependency failing in turn, cancellation, concurrency, retries and clock edges. Repositories and storage run against testcontainers, each test in a rolled-back transaction, in a separate Vitest project so the default run stays container-free. Routers are tested through the oRPC handler with fake use-cases, including the full authorization matrix. MSW covers outbound HTTP. Test the fake clock's edges rather than real time.

## 13. CI additions

On top of `noptzy-backend-common` §9: `biome check`; `pnpm gen:api` and `drizzle-kit generate` produce no diff; `vitest run` and the integration project; `pnpm audit --audit-level=high`; a committed-secret scan; migrations up → down → up; a non-root image with a `healthcheck` entrypoint; and the web bundle budget.

## 14. Adding a feature

Follow `noptzy-backend-common` §14. In TypeScript: Drizzle table in `schema.ts` → `db:generate` and commit the SQL → domain entity and repository interface → repository adapter with `mapPgError` → use-case factories plus `__tests__/` → wire into `use-cases.ts` and the composition root → Zod input schema in `orpc/schemas.ts` → router file with a stable `operationId` and `requirePermission` plus its matrix row → `pnpm gen:api` → frontend per `noptzy-web-core` §21 → self-check → `moon check --all` green.
