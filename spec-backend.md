# Spec — Backend & Data (`spec-backend.md`)

> Server-side and data aspects. Short truth: **no server of its own** — the agent is a local CLI/TUI that talks to model APIs (cloud or local); the "backend-ish" boxes are the model endpoints, the SDKs' MCP servers, and the telemetry stack. Combined into one spec (backend + data) for a fork whose stems are upstream.

## 1. Network surfaces

| Surface | Direction | Notes |
| --- | --- | --- |
| Model APIs (x.ai cloud; local endpoints) | outbound from the agent | The core purpose; local-model support is the fork's headline feature ([spec-engine.md](spec-engine.md) §2) |
| SDK MCP server factory (`mcp-server.ts`, Python mirror) | local listener | Lets tools/editors attach to agent sessions — standard MCP |
| **Telemetry** (`xai-grok-telemetry`) | outbound | OTLP (HTTP/gRPC), Sentry, mixpanel-adjacent; upstream includes **redaction layers** (`redact.rs`, `redact_common.rs`) — the fork inherits these *without* an opt-out audit (roadmap #9) |
| VS Code extension | local | Talks to the local agent process |

## 2. Data model (what the agent touches)

- **Sessions & memory**: `xai-grok-shell` session store, fork/replay, memory index (tests: `session_*`, `memory_integration`), SQLite journal crate.
- **Workspace state**: `xai-grok-workspace` — file state, git gate/divergence handling, checkpoints, trust model, uploads/env.
- **Telemetry data**: events (permission analytics, prompt timing, sampling logs), with redaction before egress.
- **SDK data**: session IDs, tool schemas, hook event payloads; cost/usage tracking in TS SDK.
- **Local config**: environment + config files per upstream (`xai-grok-config`); fork extends for local endpoints.

## 3. Privacy classification

- The agent sends prompts/code context to whatever model provider is configured — **cloud (x.ai) or local (user-chosen)**. For a fork advertising local-model support, the local path keeps code **on-device**; cloud use implies x.ai (or chosen vendor) terms.
- Telemetry is upstream-inherited; **the fork must document what ships enabled** — roadmap #9.
- No user PII collection by the fork beyond session/telemetry inherited upstream.

## 4. Persistence

- Session/memory/workspace files live in user cache/config dirs (upstream conventions; exact paths differ per platform).
- The repo itself: no runtime data committed; Cargo.lock/notices are build artifacts committed intentionally.

## Related
- Engine: [spec-engine.md](spec-engine.md) · Privacy: [privacy-policy.md](privacy-policy.md) · Security: [security.md](security.md)