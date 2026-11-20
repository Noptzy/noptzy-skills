---
name: noptzy-observability-lite
description: Light observability for a Noptzy project (monitoring, metrics server, logging, error tracking, uptime, RUM, analytics, portainer, beszel, uptime kuma, grafana). Structured logs, health checks, error tracking, container and host metrics, external uptime checks, browser RUM, and one portal page in front of them. Loaded by noptzy-start for any deployed project.
---

# Noptzy Observability Lite

The goal is to know, within a minute, that something is wrong and roughly where — without a telemetry stack that costs more RAM than the application. Every piece here is small and replaceable.

**The honest limit, stated once:** no small self-hosted tool shows server metrics, browser errors and visitor analytics on one screen. The ones that do are ClickHouse-backed and want several GB of RAM, which on a 2–6 vCPU box competes with the application. So this skill runs a few small tools and puts **one portal page** in front of them. If a single real UI matters more than the RAM, §7 is the alternative.

**Where it runs matters more than which tool.** A monitor inside the application server cannot report that the application server is down. So: external uptime checks and alerting live **outside** the application host — a separate small VM or a hosted monitor. The rest may share the host.

## 1. In the application — the part no tool can add later

This is the half that must be built in, and it is cheap.

- **Structured JSON logs to stdout.** One line per request with request ID, method, route pattern, status, duration, user ID when authenticated, and organization ID. The container runtime collects them.
- **Redaction by key name** in the logger: `password`, `token`, `authorization`, `cookie`, `secret`, `set-cookie`, and presigned URLs. Never log an auth endpoint's request body. **An email address is PII — log the user ID instead,** including in trace span fields.
- **Route patterns, never real paths**: `/members/:id`, not `/members/0192…`. Raw IDs in metric labels and log messages create unbounded cardinality and leak identifiers.
- `/healthz` is liveness; `/readyz` pings the database and the cache and returns false while draining. The edge and the container health checks use them.
- Every error response carries the request ID, and the user-facing message shows it in small text, so a support message maps to exactly one log line.
- A log line for every security-critical event: login, failed login, lockout, password change, password reset, role change, ban, invitation, session revocation.
- **`Server-Timing` on staging only** (`SERVER_TIMING_ENABLED`): `queue`, `session`, `hash`, `db`, `cache`, `app`. This is what makes a slow request explainable without a tracing backend, and `noptzy-load-chaos` reads it.
- An optional `/metrics` endpoint on an **internal-only port**, never public. Useful later; not required by this skill.

## 2. The light stack

Pick what the project needs. All of them run as containers and are reached through the portal in §4.

| Need | Tool | Notes |
|---|---|---|
| Container and host metrics with history, plus alerts | **Beszel** | CPU, memory, disk, network, per-container stats, retained history. Small agent plus hub. This is the piece Portainer's free tier does not give |
| Container management, live stats | **Portainer CE** | start, stop, inspect, exec. Live stats but no retained history, so it complements Beszel rather than replacing it |
| Live log viewing | **Dozzle** | browser view of container logs with search. No storage, so it is for looking now, not for last Tuesday |
| External uptime and alerting | **Uptime Kuma** | **must run off the application host**. HTTP checks, TLS expiry, DNS, push monitors, notifications |
| Application errors, backend and browser | **GlitchTip** (Sentry-compatible) or **Sentry** | GlitchTip is the lighter self-hosted option and speaks the Sentry SDKs; hosted Sentry removes the ops work |
| HTTP traffic shape from the edge | **GoAccess** | reads the edge's JSON access log and gives requests per second, status codes, slowest endpoints. Free, since the log already exists |
| Visitor analytics for a landing page | **Umami** or **Plausible** | cookieless, light, enough for a marketing page |

What this stack does **not** give: per-endpoint p95 from inside the application, job queue depth, connection-pool saturation, and distributed traces. GoAccess plus `Server-Timing` on staging covers most of the gap. When per-endpoint latency becomes a real need, add `/metrics` and a Prometheus — and put it on the monitoring box, not the application box.

## 3. Browser side — RUM and what it is not

**RUM (Real User Monitoring)** measures how fast and how broken the app is for real users: Core Web Vitals (LCP, INP, CLS, TTFB), route-change duration, JavaScript errors, and how long each API call took from the browser. It answers "is it slow or broken for them".

A **heatmap** is a different thing: where people click and how far they scroll. It answers "how are they using this". Do not reach for one expecting the other.

The light setup:

- **Errors and basic vitals through the error tracker's browser SDK** (GlitchTip or Sentry). One SDK, already needed for backend errors, with source maps uploaded per release and never served publicly.
- **Route-change timing** from the router: subscribe to the router's resolved event and record duration per route ID. SPA navigations are invisible to page-load metrics, so without this the dashboard looks perfect while the app feels slow.
- **Core Web Vitals** via the `web-vitals` library, sent to the same tracker.
- If the project already has Grafana, Loki and Tempo, **Grafana Faro** is the fuller RUM option and ties a browser event to a backend trace. That only pays off with that stack in place; otherwise it is another service to run.
- For behaviour, funnels, session replay and heatmaps, **PostHog** (hosted, or self-hosted on the monitoring box) or **Microsoft Clarity**. This is product analytics, not monitoring; add it when there is a product question, not by default.

Context on every event: release SHA, environment, route ID, device class, connection type, theme, viewport bucket.

**Privacy, non-negotiable:** no PII. An opaque random session ID, never the user ID, name or email; organization ID only hashed. **Route patterns, never real URLs with IDs or query strings** — search terms are dropped. No form values, no response bodies, no session replay in the light setup. Sampling: 100% of errors, ~10% of sessions for performance (100% on staging). The SDK is lazy-loaded after first paint so it cannot hurt LCP, and it counts against the bundle budget in `noptzy-web-core` §16. Collection is described in the privacy policy, and where consent is required it starts only after consent.

Code placement follows `noptzy-web-core` §2: logic only, in `libs/rum/` — `initialize-rum.ts` called once from `main.tsx`, `track-route-change.ts` as a router subscription, `rum-context.ts`, `scrub-url.ts`, with tests covering URL and search-text scrubbing. Components never call RUM directly.

## 4. One portal in front of it

**Homepage** or **Homarr** on the monitoring box: one domain, one login, a card per tool with its status and a link. Behind the edge with authentication, never public.

That is what "satu web" means here, honestly: one address to open, several small apps behind it. The portal shows at a glance whether anything is red; a red card is one click from the tool that explains it.

Both environments report into the same instances, **tagged `staging` or `production`** — never mixed into one undifferentiated view, because a staging load test would otherwise read as a production incident.

## 5. Alerts

To chat or phone, from the monitoring box:

- The external uptime check fails twice in a row.
- A synthetic flow fails: log in → fetch the current user → open the first page of a list, every 5 minutes with a **dedicated monitoring account excluded from presence and active-user counts**.
- TLS certificate expires in under 14 days; DNS fails to resolve.
- Error rate for the new release SHA, or its failed-API rate, exceeds twice the previous SHA within 30 minutes of a production deploy → page the on-call and keep the previous SHA ready to roll back.
- 5xx above 1% for 5 minutes, from the edge log.
- CPU, memory or disk above threshold; disk above 80%.
- The last backup is older than 26 hours, or WAL lag exceeds 15 minutes.
- **A scheduled job missed its heartbeat** (§6).
- Zero RUM events for 15 minutes while traffic exists — the SDK or the collector is broken, and silence is not good news.

## 6. Dead man's switch for scheduled work

A job that silently stopped running is the failure mode nothing else catches, because nothing errors. So every scheduled job — audit partitions, purge, upload cleanup, active-user snapshot, backup — **sends a heartbeat when it succeeds** to a push monitor with the expected interval and a grace period. No heartbeat within 1.5 × the interval raises an alert. This is a few lines per job and it catches an entire class of invisible outage.

## 7. When the light stack is not enough

Two honest alternatives, both of which belong on a **separate machine**:

- **One real UI:** SigNoz or HyperDX — metrics, logs and traces in one product, ClickHouse underneath. Expect several GB of RAM and a dedicated box.
- **Hosted:** a free or paid tier of a hosted observability product. One web UI, nothing to run, and the trade-off is that telemetry leaves the servers and free tiers have limits.

Either way, keep §1 unchanged: structured logs, redaction, route patterns, request IDs, health checks and `Server-Timing` are what make any backend useful, and they are the part a tool cannot retrofit.

Verify current resource requirements before committing to any of these; the numbers move between releases.
