# Roadmap — `grok-build-ProMax`

> Sequenced improvement plan for the fork. Priority: make the fork's delta verifiable and its upstream relationship maintainable — features exist; validation and stewardship don't.

## Phase 1 — Fork stewardship (do first)

| # | Item | Notes |
| --- | --- | --- |
| 1 | **Document the sync/rebase policy** — how upstream is pulled (frequency, method, conflict handling) and record it in CONTRIBUTING/README; consider a `scripts/sync-upstream.sh` | R11 |
| 2 | **Fix IMPLEMENTATION_SUMMARY paths** — replace `/workspace/…` with repo-relative paths; mark which bullets are implemented vs aspirational ("100% Claude Code parity" is a claim needing an evidence table) | R12 |
| 3 | **Add a user-authored CI workflow** — `cargo check --workspace` + `cargo test -p xai-grok-config` on the pinned toolchain (ubuntu + windows runners), plus `npm`/`py` smoke for SDKs; note DotSlash handling (`actions/setup` alternative or `bin/` bootstrap) | R10, R13 |
| 4 | **Triage Dependabot** — 4 open cargo bump branches (aws-sdk-s3, git2, rsa, rustls) with mostly-failing validation runs; fix the breaking bumps or close stale ones | [spec-ci.md](spec-ci.md) |

## Phase 2 — Fork-delta validation

| # | Item | Notes |
| --- | --- | --- |
| 5 | **SDK test suites** — TS: vitest/jest for client/session/hook; Python: pytest async tests; wire them into CI | R14 |
| 6 | **Local-model integration docs + test** — document supported endpoints (Ollama/LM Studio/OpenAI-compatible), env vars, and add an integration test gated on a live local endpoint | R4 |
| 7 | **VS Code extension packaging check** — `vsce package` run + marketplace metadata review | R7 |
| 8 | **Browser automation smoke** — Puppeteer launch test on CI (headless chrome) | R8 |

## Phase 3 — Hardening (optional)

| # | Item |
| --- | --- |
| 9 | Telemetry/opt-out audit — the upstream core includes telemetry crates; document what the fork ships vs upstream and any opt-out |
| 10 | Release process — tag + release artifacts (binary for linux/macOS), changelog discipline |
| 11 | Fork changelog — diff-based changelog vs SOURCE_REV |

## Deferred (needs decision)

- Diverging upstream behavior, hosting a model service, support contracts, official marketplace listing.

## Dependency view

```
Phase 1 (stewardship + CI) ──► Phase 2 (delta validation) ──► Phase 3 (hardening)
```

## Related
- [plan.md](plan.md) R-table · [spec-ci.md](spec-ci.md) · [decisions.md](decisions.md)