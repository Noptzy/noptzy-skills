---
name: noptzy-env-deploy
description: Environments, Docker, Nginx edge, CI/CD and backups for a Noptzy project (deploy, staging dan production, docker compose, nginx, CI, secret, backup, bikin env). Separates staging from production automatically when the project asked for both. Loaded by noptzy-start for any deployed project.
---

# Noptzy Env and Deploy

Reads `Environment` from `.claude/keputusan-proyek.md`.

- **Staging + production** → `compose.yml` + `compose.staging.yml` + `compose.production.yml` + `compose.dev.yml`, two separate projects, two servers.
- **Production saja** → `compose.yml` + `compose.production.yml` + `compose.dev.yml`. No staging files are created, and `noptzy-load-chaos` says plainly that load and chaos tests then have nowhere safe to run.

`local`, `staging` and `production` are the only environment names.

## 1. Layout

```
apps/api/Dockerfile          apps/api/.dockerignore
apps/web/Dockerfile          apps/web/Dockerfile.dockerignore
apps/web/nginx/web.conf
deploy/
  edge/
    Dockerfile  nginx.conf
    conf.d/ upstream-api.conf upstream-web.conf app-server.conf files-server.conf
            compression.conf security-headers.conf rate-limits.conf
  compose.yml
  compose.dev.yml
  compose.staging.yml
  compose.production.yml
  env/ staging.env.example production.env.example
  deploy.sh
.github/workflows/ pull-request.yml release.yml
```

**Every app owns its Dockerfile; the compose files only reference images, never build them.**

## 2. Images

| Image | Dockerfile | Context | Contains |
|---|---|---|---|
| `app/api` | `apps/api/Dockerfile` | `apps/api` (Rust: repo root) | api, worker, migrate, seed, bootstrap binaries or bundles |
| `app/web` | `apps/web/Dockerfile` | repo root (needs the lockfile) | built SPA + `nginx/web.conf` |
| `app/edge` | `deploy/edge/Dockerfile` | `deploy/edge` | Nginx with brotli, `nginx.conf`, `conf.d/` |

- Multi-stage, non-root user, base images pinned **by digest**, the git SHA as `org.opencontainers.image.revision`.
- Go and Rust: distroless or scratch, static binary, `-trimpath` / LTO. These have no shell or curl, so the binary provides a `healthcheck` subcommand that calls its own `/readyz`.
- TypeScript: a slim Node base, production dependencies only, `node --enable-source-maps`, health check via a tiny script, not curl.
- Web and edge: `wget -qO- http://127.0.0.1:8080/healthz`.
- `.dockerignore` per app excludes `node_modules`, `target`, `dist`, `.git`, test output and local env files.

## 3. Compose files

| File | Holds |
|---|---|
| `compose.yml` | all services, internal network, healthchecks, volumes, `restart: unless-stopped`. Images use `${GIT_SHA}`. No environment-specific values |
| `compose.staging.yml` | staging domains, **the same resource limits as production** so load tests mean something, `SERVER_TIMING_ENABLED=true`, Toxiproxy in front of Postgres, Valkey and storage for chaos runs, the load generator's IP exempt from edge rate limits, seeding allowed |
| `compose.production.yml` | production domains and limits from the tier profile, `SERVER_TIMING_ENABLED=false`, no Toxiproxy, no seeding, log rotation, backups enabled |
| `compose.dev.yml` | local only: Postgres, Valkey and storage with ports published to localhost; API and web run on the host with hot reload |

```bash
docker compose \
  --project-name app-staging \
  --env-file /srv/app-staging/.env \
  -f deploy/compose.yml -f deploy/compose.staging.yml \
  up -d
```

**What "separated automatically" means in practice:** separate compose projects (`app-staging`, `app-production`), separate volumes, networks, databases, storage buckets, secrets and domains. They never share data, and staging runs on **its own server** — never beside production, or a load test takes real users down. The same image SHA moves from staging to production; only the override and the `.env` differ.

`deploy/env/*.env.example` lists every variable with a placeholder and is committed. The real `.env` exists only on the server, `chmod 600`, written by CI from environment secrets.

## 4. Edge — Nginx

The only public entry point. API, database, cache and storage containers **publish no ports to the host**; they are reachable only on the internal Docker network. Compression, TLS, security headers, coarse rate limits and static files happen here, so the application spends its CPU on application work. The application adds no gzip middleware of its own.

### Upstreams

```nginx
upstream api {
    zone api 64k;
    least_conn;
    resolver 127.0.0.11 valid=10s ipv6=off;
    server api-1:3001 resolve max_fails=3 fail_timeout=10s;
    server api-2:3001 resolve max_fails=3 fail_timeout=10s;
    keepalive 64;
    keepalive_requests 10000;
    keepalive_timeout 60s;
}
```

`least_conn` beats round-robin when request costs differ (a login with hashing against a cached read). `resolve` plus Docker's resolver picks up a recreated container's new IP within 10 s and needs Nginx ≥ 1.27.3; on older versions give the API services static IPs. Without `keepalive`, every request opens a new TCP connection to the API. Open-source Nginx has only passive health checks, so `max_fails` plus the application's `/readyz` going false during shutdown plus `proxy_next_upstream` is what drains a replica.

### Proxy

```nginx
location /api/ {
    include conf.d/security-headers.conf;
    limit_req zone=api_per_ip burst=100 nodelay;
    limit_conn conn_per_ip 50;
    proxy_pass http://api;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Request-ID $request_id;
    proxy_connect_timeout 2s;
    proxy_send_timeout 35s;
    proxy_read_timeout 35s;
    proxy_next_upstream error timeout http_502 http_503;
    proxy_next_upstream_tries 2;
    proxy_next_upstream_timeout 5s;
    client_max_body_size 1m;
}
```

- `proxy_read_timeout` sits just above the application's write timeout, so the application times out first and returns a proper error.
- The application trusts `X-Real-IP` and `X-Request-ID` **only because nothing but the edge can reach it**. It logs and returns the same request ID, so one ID links the edge log, the application log, the trace and what the user was shown.
- In production: `location ~ ^/api/(docs|openapi) { return 404; }`. Metrics are scraped on an internal-only port.

### Compression

```nginx
gzip on;
gzip_comp_level 5;
gzip_min_length 1024;
gzip_proxied any;
gzip_vary on;
gzip_types application/json application/problem+json text/css application/javascript image/svg+xml text/plain;

brotli on;
brotli_comp_level 4;
brotli_min_length 1024;
brotli_types application/json application/problem+json text/css application/javascript image/svg+xml text/plain;
```

- API JSON is compressed on the fly at levels that give most of the win for little CPU. Responses under 1 KB are not compressed — the overhead outweighs the saving.
- Static assets are **precompressed at build time** and served with `gzip_static on; brotli_static on;` — zero runtime CPU.
- **Never compressed:** already-compressed content (images, video, archives, PDFs, anything from object storage), SSE streams, and `/api/auth/` responses (`gzip off; brotli off;` in that location) to avoid BREACH-style leaks where a response mixes a secret with user input.
- Brotli needs a module the official Nginx image does not ship; build the edge image on a base that has it, or drop the `brotli*` lines and keep gzip plus the precompressed files.
- Small response views (`noptzy-backend-common` §7) are the first and larger saving; compression is the second.

### Static files

Hashed assets get `Cache-Control: public, max-age=31536000, immutable`; `index.html` gets `no-cache`, so a deploy is visible immediately. The web container serves on 8080 and the edge proxies everything that is not `/api/` to it.

**Nginx gotcha:** any `add_header` inside a `location` drops every `add_header` inherited from `server`. That is why **each location includes `security-headers.conf` again**. Forgetting this silently removes CSP and HSTS, and nothing fails loudly.

### Security headers

```nginx
add_header Strict-Transport-Security "max-age=63072000; includeSubDomains" always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https://files.example.com; connect-src 'self' https://files.example.com https://rum.example.com; frame-ancestors 'none'; base-uri 'self'; form-action 'self'" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header X-Frame-Options "DENY" always;
add_header Cross-Origin-Opener-Policy "same-origin" always;
add_header Cross-Origin-Resource-Policy "same-origin" always;
```

Plus `server_tokens off`. `script-src 'self'` with no `unsafe-inline` is why the theme bootstrap is an external `theme-init.js` file (`noptzy-web-core` §18). Tighten `style-src` once no library needs inline styles; add error-tracking and analytics hosts to `connect-src` explicitly.

### Rate limits

```nginx
geo $is_rate_limit_exempt {
    default 0;
    10.20.0.15 1;
}

map $is_rate_limit_exempt $rate_limit_key {
    0 $binary_remote_addr;
    1 "";
}

limit_req_zone $rate_limit_key zone=auth_per_ip:10m rate=10r/m;
limit_req_zone $rate_limit_key zone=api_per_ip:20m rate=50r/s;
limit_conn_zone $rate_limit_key zone=conn_per_ip:10m;
limit_req_status 429;
limit_conn_status 429;
```

`/api/auth/` uses `limit_req zone=auth_per_ip burst=10 nodelay`. Edge limits are coarse flood protection; per-user and per-account limits stay in the application. Offices behind one NAT share an IP, so raise the per-IP numbers if real users hit them. The `geo` exemption is for the load generator and belongs in staging only.

### Object storage host

A separate server block for `files.example.com` proxying to the storage container, with `proxy_request_buffering off; proxy_buffering off;` so uploads stream straight through, compression off, and `client_max_body_size` set to the largest file the product allows. **`Host $http_host` must be forwarded unchanged**, because presigned URLs are signed for that host and the signature is verified against the header.

### SSE

For long-lived connections: `proxy_buffering off; proxy_cache off; proxy_read_timeout 1h;` compression off.

### Sizing and TLS

`worker_processes` equals the edge's CPU limit rounded up; `worker_connections 32768` counts client **and** upstream connections; the host `nofile` limit must be at least `worker_rlimit_nofile`. `sendfile on`, `tcp_nopush on`, `keepalive_timeout 65s`. TLS 1.2 and 1.3 with a shared session cache; HTTP/2 on. Access logs in JSON to stdout with the request ID, status, request time, upstream time and upstream address. Certificates from Let's Encrypt with a renewal timer running `nginx -t && nginx -s reload`, and an alert when one expires in under 14 days. Port 80 only redirects to HTTPS and serves the ACME challenge.

## 5. Host hardening

The containers are hardened; the machine they sit on usually is not. All of this before the first public DNS record:

- **A host firewall allowing only 22, 80 and 443** from the internet. Note that **Docker's published ports bypass UFW's default rules** by writing their own iptables chains, which is precisely why only the edge publishes ports in these compose files — verify with `ss -tlnp` from outside that nothing else is listening publicly.
- SSH: key authentication only, `PasswordAuthentication no`, `PermitRootLogin no`, a non-root deploy user, and fail2ban or equivalent on the SSH jail.
- Unattended security updates for the OS, and a reboot window.
- Separate volumes for Postgres data, object storage and logs; disk usage alerted at 80%.
- The Docker daemon socket is never exposed over TCP and never mounted into a container that does not need it.
- Staging is not publicly reachable without at least basic auth at the edge, so it is not indexed and not probed.

## 6. CI/CD

`pull-request.yml` — all must pass:

1. Format and lint for both halves, **through the same monorepo tasks developers run** (`moon run :check`), not by calling package scripts directly — otherwise the tasks are never exercised in CI and rot unnoticed. Never `--if-present` on the test step: it exits 0 for a package with no tests.
2. Generated artefacts produce no diff: database types, the OpenAPI document, the permission catalog.
3. Tests: unit with the race detector where the language has one, integration with containers, and the web's Vitest run.
4. Migrations up → down → up on an empty database.
5. Vulnerability and advisory scan for the language, plus **a committed-secret scan**, plus a container image scan.
6. Build all three images and validate every compose combination with `docker compose config`; check the web bundle budget.

`release.yml`:

1. On merge to the main branch, build the three images **once**, tagged with the git SHA, and push them.
2. Deploy that SHA to staging automatically, when staging exists.
3. Run the smoke subset of `noptzy-load-chaos` against staging; a failure stops the pipeline.
4. Production waits for a manual approval in a protected environment, then deploys **the same images** — nothing is rebuilt between staging and production.
5. For 30 minutes after a production deploy, the release gate in `noptzy-observability-lite` compares the new SHA against the previous one.
6. The full load and chaos run is scheduled weekly against staging.

`deploy.sh <staging|production> <sha>` is the only deploy entry point:

1. Refuse without both arguments; load the environment file.
2. Pull the three images at that SHA.
3. Run migrations as a one-off container using the migrate role.
4. Recreate `api-1`, wait until healthy, then `api-2`, wait until healthy. The edge keeps serving through the other one.
5. Recreate the worker and the web, then the edge only if its image changed.
6. On any failed health check, redeploy the previous SHA and stop.
7. Record the deployed SHA for rollback.

**Production-only projects** still get steps 1, 3–7; what they lose is the rehearsal in step 2, so the rollback path in step 6 is the whole safety net and is tested deliberately at least once.

## 7. Secrets

Never in the repo, the image, or logs. One credential per service per environment: the API, worker, migrate and backup jobs each get their own database role and storage key with minimal rights. CI holds production values as protected environment secrets, writes them to a root-only file at deploy time, and never echoes them. A documented rotation procedure for the session secret, database passwords, storage keys and third-party keys. Rotating a secret must not require a code change.

## 8. Backups

Per `noptzy-backend-common` §12, with the operational parts here: continuous WAL archiving plus full and differential backups to an **off-site, encrypted** bucket, never the object store on the same machine. Object storage syncs nightly to the same off-site target. A **monthly timed restore drill into staging** with a checklist — a backup never restored is not a backup. Alert when the last success is older than 26 h or WAL lag exceeds 15 min. The backup credential can write and cannot delete.
