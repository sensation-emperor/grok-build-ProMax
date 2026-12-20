# Spec — Engine (`spec-engine.md`)

> The engine(s) of `grok-build-ProMax`: the upstream Rust agent core and the fork's SDK/extension layers. For a 3,195-file workspace, this spec maps the system and documents the *verified* seams rather than pretending to read every file.

## 1. Upstream core (crates/, from upstream architecture + spot checks)

| Crate | Role |
| --- | --- |
| `xai-grok-pager-bin` | Composition root; produces the `xai-grok-pager` binary |
| `xai-grok-pager` | TUI (scrollback, prompt, modals, rendering); user-guide docs included |
| `xai-grok-shell` | Agent runtime: leader/stdio/headless entry points; ACP session setup/wire; auth providers (external-auth tests); memory/session store; git-consistent checkpoints; subagent resolution |
| `xai-grok-tools` | Tool implementations: `grok_build/bash` (208 KB terminal), `read_file` (108 KB incl. indentation-aware slices), `search_replace` (110 KB), `grep`, `list_dir`, `image_edit/gen`, `video_gen`, `web_fetch` (SSRF guards, overflow, caching), `web_search`, `task` (coordinator/queue/spawn), `task_output`, `monitor`, `scheduler`, `todo`, `ask_user_question`, `enter/exit_plan_mode`, `kill_task`, `lsp` (client, diagnostics, format), `memory`, `skills`, `use_tool`, `opencode/*`, `codex/*` compat implementations, `read_file/{image,pdf,pptx}` |
| `xai-grok-workspace` | Host FS, VCS session state (git gate, jj), checkpoints, trust model, restore/upload, worktrees |
| `xai-acp-lib` | Agent Communication Protocol (ACP) library — the editor-integration wire |
| `ptyctl` / `xai-tty-utils` | PTY/child-process control |
| `xai-grok-telemetry` | OTLP/Sentry telemetry, memory/log sampling, redaction layers |
| common crates | circuit-breaker, tool-protocol, tool-runtime/types, compaction, hunk-tracker, SQLite journal, token estimation, tracing, system-power, mixpanel, prompt-queue |

**Notable tests present upstream** (spot-checked paths): `test_built_binary_e2e.rs` (70 KB), `test_leader_stdio_integration.rs` (131 KB), `terminal.rs` (230 KB, with snapshot tests), `session/git.rs`, auth/harness tests (`acp_harness`), telemetry OTLP tests. The upstream suite is deep — but **none of it is executed by this fork's CI** ([spec-ci.md](spec-ci.md)).

## 2. Fork delta (verified seams)

- **Local model integration:** config/runtime extension points in the crate tree (per IMPLEMENTATION_SUMMARY); the SDKs default to local/cloud session connection (TS `GrokClient` connects to "local grok binary or cloud API").
- **TS SDK** (`sdk/typescript/src/`): `client.ts` (9 KB), `session.ts`, `tool.ts` (Zod schemas), `hook.ts` (30+ event hooks), `mcp-server.ts` (factory), `query.ts`, `config.ts` — mirrors shell session semantics (create/resume/fork/pause/stop; streaming generators; cost tracking).
- **Python SDK** (`sdk/python/src/xai_grok/`): async client, dataclass types (Pydantic-style), config; mirror of TS surface.
- **VS Code extension** (`extensions/vscode/src/extension.ts`, 11 KB): sidebar chat, session/agent views, context actions (Explain/Fix/Generate Tests/Refactor), keybindings.
- **Browser automation** (`tools/browser-automation/src/browser.ts`, 9.7 KB): Puppeteer navigation + screenshot utility.

## 3. Honest limits of this spec

- 3,195 files cannot be individually verified in a docs restoration; behaviors above are **mapped**, not executed. The authoritative deep documents are upstream's user guide (`crates/codegen/xai-grok-pager/docs/user-guide/`) and `IMPLEMENTATION_SUMMARY.md`.
- The "100% Claude Code feature parity" framing in IMPLEMENTATION_SUMMARY is a claim, not a verified property; roadmap #2 asks for an evidence table.

## 4. Engine test strategy (roadmap Phase 2)

1. `cargo test -p xai-grok-config` (+pager) in CI — upstream tests, finally run.
2. SDK unit tests (vitest/pytest) for session lifecycle + hooks with a mock leader.
3. Local-model integration test gated on a live Ollama/OpenAI-compatible endpoint.
4. Browser automation smoke (headless launch).

## Related
- Start/build: [spec-start.md](spec-start.md) · CI: [spec-ci.md](spec-ci.md) · Data: [spec-data.md](spec-data.md)