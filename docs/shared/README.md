# Shared documentation — BrowserShield system overview

Narrative documentation shared by frontend and backend. Binding,
testable behaviour lives in [`../../openspec/specs/`](../../openspec/specs/);
this folder explains *why* the system is shaped the way it is. For the full
source material see the
[`documentation` repo](https://github.com/BrowserShield/documentation)
(*Project Report Final.pdf* — CSD415 Project Phase I, October 2026).

## The problem

Account takeover, credential stuffing, automated/headless bots, browser
spoofing, and fraudulent transactions from compromised or spoofed devices.
Passwords and OTPs prove only that a secret was presented — not that the
device is genuine, the browser untampered, or the operator human rather
than a script.

## The system in one page

- **Client (JavaScript module):** collects non-invasive device-level
  signals — browser, OS, screen, hardware, Canvas, WebGL, Audio, network —
  and packages them. It never computes a fingerprint; no extension needed.
- **Synchronous path (Go http role):** authenticated, rate-limited,
  size/integrity-checked ingestion (HTTPS, max 1 MiB). A deterministic
  in-process compute engine validates/normalises signals and returns
  canonical + core digests, per-feature and aggregate entropy, and an
  explainable risk score (0.0–1.0) — immediately, never waiting for the
  database, rules, or AI.
- **Asynchronous path (Redis/asynq workers):** persist collections, match
  drift-tolerant similarity against stored fingerprints, evaluate
  **versioned, immutable fraud rules** with recorded evidence, expire
  decisions, and run AI investigations — on separate fast (critical) and
  slow (low-priority) lanes so LLM calls never starve rule evaluation.
- **Session monitor:** baseline per session (IP, User-Agent, location)
  correlated with fingerprint continuity — a network switch with a
  continuous fingerprint is not a hijack.
- **Decisions — Allow / Challenge / Block** from risk band + fired rules,
  delivered four ways: next collection reply (headers), Decision API
  (`GET /v1/risk/session/{id}`), WebSocket push (`session.blocked`), and
  the analyst dashboard (with audit-logged override/expire).
- **AI investigation agent (external LLM):** explains alerts, summarises
  anomalies, suggests mitigations, answers analyst queries. It explains;
  it **never decides**. If it is down, ingestion and rules continue.

## The two boundaries that define the product

1. **Platform decides, application enforces.** BrowserShield records and
   delivers decisions; the protected application revokes sessions and
   denies requests. Enforcement inside BrowserShield is out of scope.
2. **Bounded AI authority.** The LLM has no path to create or alter a
   decision.

## Design principles

Separation of collection and computation · determinism (same input + engine
version ⇒ same output, on any replica) · explainability by construction
(every alert traces to rule version + signal + threshold) · idempotent
async processing (retries safe, archived tasks re-runnable) · privacy
(device-level signals only; privacy-tool use alone never blocks — maximum
Challenge).

## Storage

PostgreSQL is the system of record (collections keyed by package ID,
fingerprints by digest, sessions, rules, decisions, alerts,
investigations, audit log). Redis holds the asynq queues, active-session
state, expiring decisions/cache, and pub/sub — all rebuildable from
PostgreSQL.

## Status (honest)

The Phase I report is **design**: requirements, architecture, and detailed
design baseline. Implementation and experimental evaluation are the next
phase. Numeric latency/throughput targets, exact risk weights, the auth
scheme, header names, and wire field names are deliberately not fixed in
Phase I — they become decided only through OpenSpec changes in this store.
