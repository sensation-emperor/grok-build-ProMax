# Spec — Errors (`spec-errors.md`)

> Error behavior of `grok-build-ProMax` across layers. Upstream Rust handles errors via typed results and its own error codes (tool-protocol error codes exist); the fork adds no new error surfaces beyond the delta layers. Claims are source-informed, not runtime-verified.

## 1. Upstream error machinery (spot-verified)

- `xai-tool-protocol/src/error_codes.rs` — a protocol-level error-code taxonomy (framework ✅).
- Tool failures return structured results; terminal task errors carry exit codes (bash/task crates).
- Web fetch has dedicated `error.rs` (SSRF/overflow/timeout classes).
- Workspace git gate + trust model produce guard errors (e.g., divergence handling tests).

## 2. Fork-delta error surfaces

| Layer | Behavior (source-informed) |
| --- | --- |
| TS SDK | Typed errors on session ops; Zod validation errors on tool schemas; hook errors isolated per event |
| Python SDK | Async exceptions mirroring session/tool failures |
| VS Code ext | `extension.ts` try/finally patterns; error notifications in the chat view (unverified at runtime) |
| Local-model integration | Provider-connectivity failures surface as agent/tool errors; no dedicated `--doctor` today (proposed) |

## 3. Gaps

| Gap | Fix (roadmap) |
| --- | --- |
| No CI → error paths untested in the fork | #3 (cargo tests in CI) |
| Local endpoint failures lack a friendly diagnostic | #6 (connectivity smoke) |
| SDK error docs minimal | #5 |

## 4. Desirable error contract (fork delta)

1. Consistent SDK error classes (connect/auth/timeout/tool-invalid) across TS and Python (same names).
2. A `grok-build-ProMax doctor` subcommand: toolchain, dotslash bins, local endpoint reachability, config validity.
3. Upstream error codes surfaced verbatim in SDK errors (map 1:1).

## Related
- Engine: [spec-engine.md](spec-engine.md) · CI: [spec-ci.md](spec-ci.md) · Start: [spec-start.md](spec-start.md)