# Frontend documentation

Everything specific to the browser client and dashboard. Binding behaviour:
[`../../openspec/specs/frontend/`](../../openspec/specs/frontend/).
Cross-cutting narrative: [`../shared/`](../shared/).

## Status

There is **no frontend repository yet** (`browser-agent-fe` is a planned
repo; nothing exists on GitHub as of this store's creation). This folder
records the Phase I design intent so the repo can be stood up against it.
When the FE repo is created, it connects to this store the same way the
backend does (see the root README) and installs the `frontend` profile from
the [`browser-agent-skills`](https://github.com/BrowserShield/browser-agent-skills)
locked collection.

## Planned scope (Phase I design)

1. **JavaScript client module** — the only end-user-facing artifact:
   - Collects non-invasive device-level signals (browser, OS, screen,
     hardware, Canvas, WebGL, Audio, network) and packages them.
   - **Never computes** fingerprints, digests, or risk locally; server-side
     engine versions interpret the signals, so the module never needs
     redeploying when the engine changes.
   - Runs in any modern browser (Windows/macOS/Linux/Android/iOS); no
     browser extension, no native software, no install/permissions.
   - Submits over HTTPS to `POST /v1/fingerprints` (max 1 MiB) and can
     receive `session.blocked` pushes over `WS /v1/ws?session={id}`.
   - End users are fingerprinted transparently and have no direct
     interface with BrowserShield.
2. **Role-based analyst/admin dashboard** (framework not yet chosen in
   Phase I):
   - Security Analysts: view alerts/risk, investigate sessions, query the
     AI agent in natural language, override/expire decisions (audit-logged).
   - System Administrators: configure rules/thresholds, monitor
     health/queues/workers, re-run archived tasks.
   - Talks to `/v1/admin/…` + `WS /v1/admin/ws` (live stream).

## Constraints to design against

- Privacy is a feature: device-level signals only — no browsing history,
  no behavioural profiling (see report Ch. 2 for the alternatives that
  were surveyed and rejected).
- Privacy-tool users must never be blocked for privacy-tool use alone
  (maximum Challenge) — the UI copy and flows must not punish this.
- Available locked skills for this work: the `frontend` profile in the
  skills repo (frontend-design, vercel React/composition/guidelines,
  shadcn, AG-UI, plus the core workflow skills). Framework choices
  (e.g. Next.js vs plain module + dashboard stack) are **not decided in
  Phase I** — record the decision as an OpenSpec change here first.
