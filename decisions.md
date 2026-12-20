# Decisions (`decisions.md`)

> Architecture/decision records for `grok-build-ProMax`. Status: ✅ Accepted · ⏳ Pending · 🔬 Proposed. This fork's decisions center on stewardship of the upstream relationship.

## ADR-001 — Pinned-snapshot fork (no continuous upstream tracking yet)
- **Status:** ✅ Accepted (with ⏳ refresh policy)
- **Context:** Committed content is a snapshot at `SOURCE_REV`; syncs happened 2026-08, no policy documented.
- **Decision:** Keep the snapshot model; the fork is stable-at-rev until a refresh policy (roadmap #1) defines cadence/conflict handling.
- **Consequences:** Deterministic fork state; risk of upstream drift and missed security fixes — hence the refresh policy's priority.

## ADR-002 — Apache-2.0 retains the whole repo
- **Status:** ✅ Accepted
- **Context:** Upstream is Apache-2.0; the delta adds code in the same repo.
- **Decision:** The fork's delta stays under Apache-2.0 with upstream notices preserved.
- **Consequences:** Clean reuse posture; THIRD-PARTY-NOTICES must be updated when vendored deps change.

## ADR-003 — Delta is separate layers, not a core rewrite
- **Status:** ✅ Accepted
- **Context:** PR #1 added SDKs/extension/automation/local-model config **alongside** the upstream core.
- **Decision:** Keep the delta layered on the upstream core (no forking of upstream behavior).
- **Consequences:** Upstream syncs stay mergeable in principle; delta testing requires upstream core present — motivating CI (#3).

## ADR-004 — Local-model support is a config/runtime extension, not a fork of the model layer
- **Status:** ✅ Accepted
- **Context:** Local endpoints plug into existing provider/API abstractions (OpenAI-compatible pattern).
- **Decision:** Keep integration at the config/runtime seam.
- **Consequences:** Matches ecosystem norms (open-agent-sdk precedent); needs an integration test gated on a live local endpoint (roadmap #6).

## ADR-005 — No user CI accepted for now; adding it is proposed-first
- **Status:** 🔬 Proposed (roadmap #3)
- **Context:** Only Dependabot's dynamic workflow runs exist, mostly red ([spec-ci.md](spec-ci.md)).
- **Decision (proposed):** add `cargo check/test/clippy` + SDK checks; Dependabot triage (#4).
- **Consequences:** The fork becomes self-validating; badge becomes meaningful.

## ADR-006 — SECURITY.md channel (pending fix)
- **Status:** ⏳ Pending
- **Context:** SECURITY.md routes reports to upstream's HackerOne — wrong for fork bugs ([security.md](security.md) F2).
- **Options:** repoint to a fork channel (GitHub private advisories in this repo) and keep an upstream note.
- **Decision needed:** with the security-doc hygiene pass.

## ADR-007 — Telemetry posture audit (pending)
- **Status:** ⏳ Pending (roadmap #9)
- **Context:** Telemetry crates inherited; default-enabled state undocumented.
- **Decision needed:** document + expose opt-out (config/env), or trim the stack for the fork.
- **Consequences:** If telemetry ships enabled, privacy terms obligate disclosure ([privacy-policy.md](privacy-policy.md)).

## Decision index

| ADR | Topic | Status |
| --- | --- | --- |
| 001 | Snapshot fork / refresh policy | ✅/⏳ |
| 002 | Apache-2.0 whole repo | ✅ |
| 003 | Layered delta | ✅ |
| 004 | Local-model seam | ✅ |
| 005 | User CI | 🔬 |
| 006 | SECURITY.md channel | ⏳ |
| 007 | Telemetry posture | ⏳ |

## Related
- [roadmap.md](roadmap.md) · [plan.md](plan.md) · [research-log.md](research-log.md)