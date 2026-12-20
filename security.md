# Security (`security.md`)

> Threat review of `grok-build-ProMax`. An agent that **executes shell commands and edits files on the user's machine** — the trust model is inherently high-risk; the fork inherits upstream's countermeasures (sandboxes, trust model, SSRF guards) and adds no new surfaces beyond the delta. `SECURITY.md` exists but points **to upstream's HackerOne program** — flagged below.

## 1. Findings (ranked)

### F1 — Agent-permission model is the core risk — High (by design, mitigated upstream)
- The agent runs `bash`, edits files, uses web fetch/search. Upstream mitigations: permission prompts (`ask_user_question`), trust model (`xai-grok-workspace/src/trust.rs`, 67 KB), sandbox/confinement tests (`test_leader_sandbox_confinement`, `sandbox_requirements_pin`), execution limits. **Preserved in the fork** (verified paths exist) but **not exercised by any CI here** ([spec-ci.md](spec-ci.md)).
- Fork action: run upstream's sandbox tests in CI (roadmap #3) — this restores the safety net the fork currently lacks.

### F2 — SECURITY.md misdirects fork reporters — Medium
- `SECURITY.md` routes reports to **x.ai's HackerOne program** — appropriate for upstream, **not for this fork** (the fork's delta is not x.ai's responsibility). Fork bugs must have a fork-owner channel (security fix: repoint or add a note; roadmap-phase hygiene).
- Verification: file content = HackerOne link only.

### F3 — Telemetry inherited, posture undocumented — Medium (privacy)
- `xai-grok-telemetry` ships OTLP/Sentry/event machinery with redaction layers; **what is enabled by default and how to opt out is undocumented in the fork** (roadmap #9).
- Also `xai-mixpanel` crate present. Fork users deserve a written telemetry statement.

### F4 — No CI → no regression safety net — Medium (process)
- Nothing validates the fork's changes or delta against upstream behavior ([spec-ci.md](spec-ci.md)).

### F5 — Supply chain — Medium
- Cargo.lock ✅; DotSlash bins are verified-by-hash fetches (dotslash design ✅); third-party vendored crates have notices ✅. Gap: unpinned GitHub version-pinned actions in any future workflow; SDK deps unpinned (package.json ranges).
- Dependabot is configured ✅ but its bump validation runs are mostly red — bumps are untriaged.

### F6 — SDK/extension trust boundaries — Low–Medium
- The TS SDK's MCP server + VS Code extension open local listeners/connections; browser automation runs Puppeteer (arbitrary web pages in a controlled Chromium — standard). No auth between these local components upstream-verified; local-machine trust assumed (document it).

## 2. Strengths

- Upstream's security architecture is serious: SSRF guards (`web_fetch/ssrf.rs`), redaction (`telemetry/redact.rs`), sandbox tests, trust model, checkpoints (recoverability).
- License + notices + pinned snapshot = auditable provenance.
- No secrets committed (spot-checked none in tree listing).

## 3. Posture summary

| Scenario | Posture |
| --- | --- |
| Local personal use | Acceptable with upstream permissions; **restore CI sandbox tests** for confidence |
| Running untrusted repos/code via agent | Requires sandbox + user approval discipline (upstream features; use them) |
| Fork distribution | Needs F2 (security channel), F3 (telemetry statement), F4 (CI) first |

## 4. Prioritized actions (roadmap) — CI (#3), telemetry audit (#9), SECURITY.md fix (#feeds #1 hygiene), Dependabot triage (#4)

## 5. Reporting

Current: upstream HackerOne (per SECURITY.md). **Fork issues should be raised with the fork owner** until SECURITY.md is corrected.

## Related
- CI: [spec-ci.md](spec-ci.md) · Privacy: [privacy-policy.md](privacy-policy.md) · Engine: [spec-engine.md](spec-engine.md)