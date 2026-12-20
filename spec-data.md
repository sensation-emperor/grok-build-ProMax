# Spec — Data (`spec-data.md`)

> Data handled by `grok-build-ProMax`: the agent's session/workspace state, what SDKs exchange, and privacy classification. Combined with spec-backend for a fork whose data story is inherited + layered.

## 1. Runtime data stores (upstream inherited, fork unmodified)

| Store | Where (upstream conventions) | Contents |
| --- | --- | --- |
| Session store | user config/cache dirs | session records, fork/replay state, memory index (per `xai-grok-shell` tests: `session_*`, `fork_*`, `memory_integration`) |
| Workspace state | project-local + cache | file state, checkpoint stores (git-gated), trust records |
| Git/jj integration | working repositories | branch/divergence handling, restore logic |
| SQLite journal | cache | journaled writes (`xai-sqlite-journal`) |
| Telemetry buffers | cache | events before egress (redacted) |

## 2. What the SDKs exchange

| Item | Shape |
| --- | --- |
| Session handles | IDs + lifecycle tokens (create/resume/fork/pause/stop) |
| Tool schemas | Zod (TS) / dataclass (Py) validation metadata |
| Hook events | 30+ typed event payloads (agent lifecycle, tool turns) |
| MCP messages | JSON-RPC over stdio/local transport (`mcp-server.ts`) |
| Cost/usage telemetry | TS SDK cost tracking (client-side aggregates) |

## 3. Config data

- Upstream config crate (`xai-grok-config`) + environment overrides; the fork extends config for **local endpoints** (base URL, provider selection).
- No credentials committed (spot-verified none in tree); credentials live in user config/secret stores per upstream patterns.

## 4. Privacy classification (summary — full treatment in [privacy-policy.md](privacy-policy.md))

| Data | Local-model mode | Cloud mode |
| --- | --- | --- |
| Prompts/code context | On-device | Provider (x.ai or chosen) |
| Telemetry | Possibly enabled upstream crates — **undocumented default** | Same |
| Repo contents | Not uploaded except what tools read and you approve | Same + provider |

## 5. Data notes for maintainers

- No sample/real user data in the repo; test fixtures are synthetic (upstream test fixtures exist under crates).
- Cargo.lock/source is build data, intentionally committed.
- The fork should add a **config schema doc** for local-endpoint keys (roadmap #6) — currently the only authority is IMPLEMENTATION_SUMMARY.

## Related
- Backend: [spec-backend.md](spec-backend.md) · Privacy: [privacy-policy.md](privacy-policy.md) · Engine: [spec-engine.md](spec-engine.md)