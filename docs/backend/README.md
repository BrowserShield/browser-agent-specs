# Backend documentation

Everything specific to the Go service. Binding behaviour:
[`../../openspec/specs/backend/`](../../openspec/specs/backend/).
Cross-cutting narrative: [`../shared/`](../shared/).

## Repositories & sources of truth

| What | Where |
| --- | --- |
| Code | [`BrowserShield/browser-agent-backend`](https://github.com/BrowserShield/browser-agent-backend) |
| Architecture as-built | `browser-agent-backend/ARCHITECTURE.md` |
| Phase I design source | [`BrowserShield/documentation`](https://github.com/BrowserShield/documentation) — *Project Report Final.pdf*, Ch. 3 (SRS: FR1–FR8, NFR1–NFR8) and Ch. 4 (system & detailed design) |
| Agent skills (locked) | [`BrowserShield/browser-agent-skills`](https://github.com/BrowserShield/browser-agent-skills) — install the `backend` profile |

## Planned service shape (Phase I design)

- **Single Go binary** with http + worker roles; one process runs both by
  default, replicas scale independently over shared PostgreSQL + Redis.
- **Layered code** (as built): Echo router → middleware (rate limit, auth,
  request ID, tracing/logging) → Handler → Service → Repository →
  PostgreSQL (pgx), Redis (go-redis), asynq queues, Clerk auth, Resend
  email, OpenTelemetry. See the `browsershield-go-backend` skill in the
  skills repo for the working conventions.
- **Linux or Docker**, min. 4 GB RAM / 2-core 2 GHz per node (report §4).

## Planned interfaces (detail in the backend specs)

| Interface | Purpose |
| --- | --- |
| `POST /v1/fingerprints` | Submit signal package; receive digests/entropy/risk + last-known decision |
| `GET /v1/risk/session/{id}` | Protected app server reads the current session decision |
| `WS /v1/ws?session={id}` | Client receives `session.blocked` pushes |
| `/v1/admin/…`, `WS /v1/admin/ws` | Dashboard: sessions, decisions, rules, audit, live stream |
| `/healthz`, `/readyz` | Liveness / readiness |

Async tasks: persist collection (idempotent by package ID), match
similarity, evaluate rules, expire decisions (fast lane); AI investigation
and email notification (slow lane).

Exact field names, header names, and the auth scheme are **TBD in Phase I**
— decided via OpenSpec changes in this store, not invented in code.
