# Glossary (`glossary.md`)

> Terms used across the `grok-build-ProMax` documentation, defined as used here.

## Provenance & licensing

- **Upstream** — xai-org/grok-build (SpaceXAI's agent, Apache-2.0, monorepo-synced) ([README.md](README.md)).
- **SOURCE_REV** — the pinned upstream commit hash (`7bd63df3…`) this fork snapshots ([README.md](README.md)).
- **Fork delta / `-ProMax`** — the additions: local-model integration, TS/Python SDKs, VS Code extension, browser automation ([README.md](README.md)).
- **THIRD-PARTY-NOTICES** — the 762 KB attribution file preserving upstream's third-party notices ([README.md](README.md)).
- **Synced-from-monorepo commits** — upstream snapshot imports visible in history ([commits.md](commits.md)).

## Architecture

- **ACP (Agent Communication Protocol)** — the wire protocol for editor/agent integration (`xai-acp-lib`) ([spec-engine.md](spec-engine.md) §1).
- **xai-grok-pager-bin / xai-grok-pager** — composition root → the TUI binary ([spec-engine.md](spec-engine.md) §1).
- **xai-grok-shell** — agent runtime (leader/stdio/headless entry points, sessions, memory, auth) ([spec-engine.md](spec-engine.md) §1).
- **xai-grok-tools** — the tool implementations (bash terminal, file edit/search, web fetch/search, tasks, LSP, etc.) ([spec-engine.md](spec-engine.md) §1).
- **xai-grok-workspace** — host FS, VCS, checkpoints, trust model ([spec-engine.md](spec-engine.md) §1).
- **MCP (Model Context Protocol)** — SDK server factory surface (`mcp-server.ts`) ([spec-backend.md](spec-backend.md) §1).
- **Telemetry stack** — OTLP/Sentry/mixpanel-adjacent crates with redaction layers; default state undocumented in the fork ([spec-backend.md](spec-backend.md) §1, [privacy-policy.md](privacy-policy.md) §1).
- **DotSlash** — the hermetic tool fetcher for `bin/` (protoc etc.) ([spec-start.md](spec-start.md) §1).

## Fork specifics

- **Local model integration** — pointing the agent at local LLM endpoints (Ollama/LM Studio/OpenAI-compatible); the fork's headline ([spec-engine.md](spec-engine.md) §2).
- **SDK** — TypeScript (`GrokClient`, Zod tools, 30+ hooks) / Python (async mirror) ([spec-engine.md](spec-engine.md) §2).
- **Dynamic Dependabot workflow** — GitHub's built-in validation runs; the only "CI" present ([spec-ci.md](spec-ci.md)).
- **HackerOne / x.ai** — the security-report destination in `SECURITY.md` (upstream's; fork caveat flagged) ([security.md](security.md) F2).

## Shared status vocabulary

- **Implemented / Defective / Absent / Proposed** — [plan.md](plan.md) §4.
- **Source-informed** — claims mapped from source, not executed ([research-log.md](research-log.md) A.3).

## Related
- Deep dives: [spec-engine.md](spec-engine.md), [spec-ci.md](spec-ci.md), [security.md](security.md)