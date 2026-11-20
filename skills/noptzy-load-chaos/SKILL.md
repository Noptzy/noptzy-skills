---
name: noptzy-load-chaos
description: Load testing and chaos engineering for a Noptzy project (load test, k6, uji beban, chaos test, toxiproxy, cek performa). One k6 profile per load tier (standar 1.500 RPM or tinggi 500 RPS), the same profile as the traffic source for every chaos experiment, with explicit pass criteria. Loaded by noptzy-start for any backend project.
---

# Noptzy Load and Chaos

Unit and integration tests prove each piece fails correctly. These prove the **whole system under load** degrades the way `noptzy-backend-common` §8 promises.

Reads `Tingkat beban` from `.claude/keputusan-proyek.md`. One profile, one set of thresholds, and a chaos run is the same profile plus an injected fault.

**Runs against staging only**, with the production profile. If the project chose production only, say plainly that there is nowhere safe to run this, and offer either a temporary staging environment for the run or a reduced smoke profile against production during a low-traffic window, with the risk stated. Never run the full profile against production because staging was skipped.

## 1. Profiles

### Standar — ≥ 1.500 RPM (25 RPS). Total 5 minutes.

```ts
export const standardStages = [
	{ duration: "1m", target: 50 },
	{ duration: "1m", target: 150 },
	{ duration: "2m", target: 150 },
	{ duration: "1m", target: 0 },
]

export const peakWindowStartMs = 2 * 60 * 1000
export const peakWindowEndMs = 4 * 60 * 1000
```

150 VUs with 2–4 s think time ≈ 50 RPS, so the run proves roughly **double** the target, which is the point: the target is the floor, not the ceiling. Peak window 2:00 → 4:00 at ≥ 25 RPS = **3.000 requests minimum**.

### Tinggi — ≥ 500 RPS. Total 10 minutes.

```ts
export const highStages = [
	{ duration: "1m", target: 200 },
	{ duration: "1m30s", target: 800 },
	{ duration: "1m30s", target: 1500 },
	{ duration: "1m", target: 1990 },
	{ duration: "3m", target: 1990 },
	{ duration: "1m", target: 0 },
]

export const peakWindowStartMs = 6 * 60 * 1000
export const peakWindowEndMs = 9 * 60 * 1000
```

The API scenario ramps to 1.990 VUs and a browser scenario runs 10, so total concurrency is 2.000. Peak window 6:00 → 9:00 at ≥ 500 RPS = **90.000 requests minimum**.

Both use the `ramping-vus` executor with `gracefulRampDown: "5s"` and `gracefulStop: "5s"`, so a run cannot overshoot its stated duration.

## 2. Users and sign-in

- The seed command creates the test users — 3.000 for the standard tier, 25.000 for the high tier — and **refuses to run against production**. It writes a users file loaded with `SharedArray`.
- VU *n* uses user *n mod count*. Each VU **signs in on its first iteration** and reuses the cookie afterwards, which is what real users do. Because the ramp spreads sign-ins across the whole ramp, this measures hashing under realistic load and proves the hashing limiter holds.
- **A sign-in 429 during this profile counts as a failure.** That is the whole reason the limiter is sized the way it is.

## 3. Flows

One file each in `load-tests/flows/`, weighted per iteration:

| Flow | Share | Hits |
|---|---|---|
| `browse-dashboard.ts` | 30% | current user, dashboard summary |
| `list-users.ts` | 20% | list pages 1–3, `pageSize` 10 and 50, `view=compact` |
| `list-audit-last-week.ts` | 10% | audit list `range=7d`, sorted desc |
| `search-users.ts` | 10% | `q=` of 2–6 characters |
| `open-detail.ts` | 15% | one detail record |
| `update-profile.ts` | 8% | a small write with `Idempotency-Key` |
| `request-upload-url.ts` | 5% | presigned upload URL plus confirm |
| `request-export.ts` | 2% | export job, polled until ready |
| `send-activity-heartbeat.ts` | every 60 s per VU, outside the mix | presence touch only |
| `sign-in.ts` | first iteration of every VU | login with password hashing |

Think time 2–4 s, randomised. `discardResponseBodies: true` globally; flows that must read a body set `responseType` per request.

## 4. Where the time goes

The API returns `Server-Timing` on staging (`noptzy-observability-lite` §1):

```
Server-Timing: queue;dur=0.4, session;dur=0.9, hash;dur=24.8, db;dur=3.1, cache;dur=0.6, app;dur=31.2
```

`load-tests/metrics/record-server-timing.ts` parses it into one Trend per stage and computes **`network_overhead_ms` = k6 total − `app`**, which is the edge, TLS and network share. That single number answers "is it the application or everything around it" without a tracing backend.

```ts
export function recordServerTiming(response: RefinedResponse<ResponseType>, tags: Record<string, string>) {
	const headerValue = response.headers["Server-Timing"]
	if (!headerValue) {
		return
	}
	const stages = parseServerTiming(headerValue)
	for (const stage of stages) {
		stageTrends[stage.stageName]?.add(stage.durationMs, tags)
	}
	const appStage = stages.find((stage) => stage.stageName === "app")
	if (appStage) {
		networkOverhead.add(response.timings.duration - appStage.durationMs, tags)
	}
}
```

k6 also sends a W3C `traceparent` on every request, so a slow request can be opened as a full trace where tracing exists. The export flow records `export_end_to_end_ms` (request → job picked up → file ready → URL).

A browser scenario (`load-tests/browser/hot-pages-journey.ts`, k6 browser module, 10 VUs) logs in, opens the dashboard and a list, filters by 1 minggu, pages forward, and records Core Web Vitals **while the API is at peak**.

## 5. Thresholds

The run fails if any is missed. Latency targets are the same for both tiers — a smaller tier is not permission to be slow.

```ts
export const thresholds = {
	http_req_failed: ["rate<0.001", { threshold: "rate<0.05", abortOnFail: true, delayAbortEval: "30s" }],
	checks: ["rate>0.999"],
	peak_window_requests: ["count>=3000"],
	"http_req_duration{flow:sign_in}": ["p(95)<400", "p(99)<800"],
	"http_req_duration{flow:dashboard}": ["p(95)<150"],
	"http_req_duration{flow:list_users}": ["p(95)<200"],
	"http_req_duration{flow:list_audit}": ["p(95)<250"],
	"http_req_duration{flow:search_users}": ["p(95)<250"],
	"http_req_duration{flow:detail}": ["p(95)<150"],
	"http_req_duration{flow:write}": ["p(95)<300"],
	"http_req_duration{flow:heartbeat}": ["p(95)<30"],
	server_hash_ms: ["p(95)<60"],
	server_session_ms: ["p(95)<5"],
	server_db_ms: ["p(95)<20"],
	server_cache_ms: ["p(95)<5"],
	server_queue_ms: ["p(95)<10"],
	server_app_ms: ["p(95)<80"],
	network_overhead_ms: ["p(95)<50"],
	export_end_to_end_ms: ["p(95)<15000"],
	browser_web_vital_lcp: ["p(75)<2500"],
	browser_web_vital_inp: ["p(75)<200"],
	browser_web_vital_cls: ["p(75)<0.1"],
}
```

`peak_window_requests` is **90000** for the high tier. The sustained-rate target is checked **on the peak window only**: every request inside the window increments that counter, using the scenario's elapsed time. A plain `http_reqs` rate would average in the ramp and mean nothing. The abort threshold stops a run once more than 5% of requests fail — the system has collapsed and continuing only adds noise.

## 6. Where it runs

- On a **separate load-generator machine** in the same region as staging — never on the application box, or the generator steals the CPU it is measuring. Roughly 2 vCPU / 4 GB for the standard tier, 8 vCPU / 16 GB for the high tier, with `ulimit -n` raised.
- **The generator's IP is exempt from the edge's per-IP limits** (`noptzy-env-deploy` §4), or thousands of VUs from one IP hit `limit_conn` immediately and the run measures the rate limiter.
- Against staging, with the production profile.

## 7. Chaos experiments

Each has a written hypothesis and an explicit pass criterion, decided **before** the run. Tools: **Toxiproxy** between the API and Postgres, Valkey and object storage (declared in the staging compose file); `docker kill`, `pause` and `restart` for crashes and freezes; `stress-ng` for CPU and memory pressure; k6 running the normal mix the whole time so every experiment is measured against a baseline.

| Experiment | Pass criterion |
|---|---|
| Kill one API replica during load | Error rate < 0.5% during failover, back to baseline in < 30 s |
| Postgres +200 ms latency | Load shedding returns fast 503s; no goroutine, task or memory pile-up; p99 of shed requests < 50 ms |
| Postgres restart | Readiness false within 5 s, recovers by itself in < 30 s, no application restart |
| Cache down 5 min | Errors < 1%; sessions served from the database; **login returns 503 rather than hashing storms**; presence hidden, heartbeats still succeed |
| Object storage down | Only file endpoints 503; every other endpoint keeps baseline p95 |
| Network reset on cache connections | Client reconnects; no request stuck beyond the 500 ms timeout |
| Login storm 10× normal | 429s on login; other endpoints' p95 stays < 200 ms |
| CPU stress 80% on the host | p95 degrades but stays < 500 ms; no OOM kills |
| Memory pressure | The runtime's memory limit is respected; no container OOM-killed |
| Storage disk full | Upload confirm fails cleanly; **no `ready` file row without an object** |
| Clock skew on the application host | Session expiry and token validation behave; no mass logout |

Process: start the k6 baseline, inject the fault inside the peak window for 60 s, remove it, and measure recovery until the run ends. **A failed experiment is a bug**: fix the code or the configuration, add a regression test at the lowest level that can catch it (unit → integration → chaos), and rerun. Re-run the full table before each major release and after any change to timeouts, pools or topology; run a small subset (replica kill, database latency) on a schedule.

## 8. Folder

Part of the repo, under the same code rules — one responsibility per file, no comments, kebab-case, under 200 lines.

```
load-tests/
  peak-load.ts
  options/ stages.ts thresholds.ts scenarios.ts
  flows/ sign-in.ts browse-dashboard.ts list-users.ts list-audit-last-week.ts
         search-users.ts open-detail.ts update-profile.ts request-upload-url.ts
         request-export.ts send-activity-heartbeat.ts pick-weighted-flow.ts
  metrics/ record-server-timing.ts count-peak-window-request.ts
  browser/ hot-pages-journey.ts
  data/ test-users.ts
chaos/
  experiments/ kill-api-replica.ts postgres-latency.ts postgres-restart.ts
               cache-down.ts storage-down.ts login-storm.ts
  run-experiment.ts
```

`options/stages.ts` exports both profiles and picks one from an environment variable, so the tier is a flag and not a second copy of the suite.

## 9. Running it

```bash
k6 run load-tests/peak-load.ts --env TIER=standard
k6 run chaos/run-experiment.ts --env TIER=standard --env EXPERIMENT=postgres-latency
```

Both are tasks in the build tool. The chaos entry point imports the same scenarios and thresholds and injects its fault through the Toxiproxy or Docker API, adding the experiment's own pass criteria from §7.

Results (the k6 summary JSON) are attached to the release and compared with the previous run. **A regression of more than 10% in any p95 fails the release.** A smoke subset runs on every deploy to staging; the full profile plus the chaos table runs weekly and before a major release.
