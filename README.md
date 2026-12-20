# grok-build-ProMax

**A fork of [xai-org/grok-build](https://github.com/xai-org/grok-build)** — the SpaceXAI terminal-based AI coding agent (Rust CLI/TUI) — extended with **local model integration support**, TypeScript and Python SDKs, a VS Code extension, and browser automation.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

> **Status: synced fork + extension layer; **no user-authored CI**.** Verified (2026-12-20): the repo is a **3,319-file Rust workspace** snapshot of upstream at `SOURCE_REV` (`7bd63df3c9bb…`, pinned Aug 2026-era), Apache-2.0 with a 762 KB `THIRD-PARTY-NOTICES`; the fork delta (SDKs, VS Code extension, browser automation, local-model support) is committed from PR #1 and summarized in [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md). There is **no `.github/workflows` in the repo** — the only "CI runs" visible are GitHub's built-in **Dependabot validation runs**, which are mostly red. Building the Rust core is possible via `cargo` with a pinned toolchain and [DotSlash](https://dotslash-cli.com) (see [spec-start.md](spec-start.md)).

## Provenance & licensing (read first)

- **Upstream:** [xai-org/grok-build](https://github.com/xai-org/grok-build) (Apache-2.0; synced periodically from the SpaceXAI monorepo — hence the "Synced from monorepo" commits).
- **Snapshot discipline:** `SOURCE_REV` pins the exact upstream commit this fork is based on — good hygiene; **rebase/update policy is not documented** (roadmap #1).
- **License:** Apache-2.0 (`LICENSE`) applies to the whole repo; `THIRD-PARTY-NOTICES` preserves upstream's third-party attributions; `third_party/` vendors several crates (dagre_rust, graphlib_rust, mermaid-to-svg, ordered_hashmap) with their own LICENCE files.
- **Security policy:** `SECURITY.md` points to **xAI's HackerOne program** (upstream's policy). Fork-specific issues should additionally be reported to the fork owner — see [security.md](security.md).

## The fork delta ("-ProMax" additions)

| Layer | Location | What it is |
| --- | --- | --- |
| **Local model integration** | config/runtime changes in `crates/` | Extended configuration/runtime support for local LLM endpoints alongside cloud APIs |
| **TypeScript SDK** | `sdk/typescript/` | `GrokClient`, session lifecycle, Zod-validated custom tools, 30+ event hooks, MCP server factory |
| **Python SDK** | `sdk/python/` | Async `xai_grok` mirror of the TS SDK |
| **VS Code extension** | `extensions/vscode/` | Sidebar chat, session/agent views, context actions (Explain/Fix/Generate Tests/Refactor), keybindings |
| **Browser automation** | `tools/browser-automation/` | Puppeteer-based headless navigation + screenshots |

[IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) describes the intent ("Claude Code feature-parity" framing) — note the doc's `/workspace/` absolute paths, which are build-environment artifacts from generation (roadmap #2).

## Upstream Rust core (`crates/`, ~3,195 files)

| Path | Contents |
| --- | --- |
| `crates/codegen/xai-grok-pager-bin` | Composition root → `xai-grok-pager` binary |
| `crates/codegen/xai-grok-pager` | TUI: scrollback, prompt, modals, rendering + user guide docs |
| `crates/codegen/xai-grok-shell` | Agent runtime: leader/stdio/headless entry points, ACP session, memory, auth, telemetry (rich test suite) |
| `crates/codegen/xai-grok-tools` | Tool implementations (terminal `bash` 208 KB, file editing, search, web fetch/search, tasks, LSP, image/pdf/pptx read, memory, skills, monitoring, scheduler) |
| `crates/codegen/xai-grok-workspace` | Host FS, VCS (git/jj), execution, checkpoints, trust |
| `crates/codegen/xai-acp-lib` | Agent Communication Protocol library |
| `crates/codegen/ptyctl` | PTY utilities |
| `crates/common/*`, `crates/codegen/*` | telemetry, tracing, protocol, compaction, tool runtime/types, hunk tracker, ratatui forks, and more |

## Honest status table (verified)

| Claim | State |
| --- | --- |
| Upstream snapshot pinned (SOURCE_REV) | ✅ |
| Apache-2.0 + notices complete | ✅ |
| SDK/extension/automation code committed | ✅ (structure verified; runtime behavior not executed here) |
| Local-model integration implemented | ✅ (config/runtime extensions exist; depth per IMPLEMENTATION_SUMMARY) |
| User-authored CI workflow | ❌ **none** — no `.github/workflows/`; Dependabot validation runs are the only runs and are **mostly failing** ([spec-ci.md](spec-ci.md)) |
| Build verifiable here | ❌ not executed (Rust workspace + DotSlash tooling; remote-first) — instructions committed and upstream-proven |
| Update/rebase policy vs upstream | ❌ undocumented (roadmap #1) |
| IMPLEMENTATION_SUMMARY path hygiene | ⚠️ `/workspace/…` absolute paths (generation artifact) (roadmap #2) |

## Quickstart (Rust core)

```sh
# Requirements: Rust pinned via rust-toolchain.toml (1.94.0), DotSlash on PATH (bin/protoc etc.)
cargo run -p xai-grok-pager-bin              # TUI
cargo build -p xai-grok-pager-bin --release  # → target/release/xai-grok-pager
cargo check -p xai-grok-pager-bin            # fast validation
cargo test -p xai-grok-config                # per-crate tests
```

SDK/extension quickstarts live in their own READMEs: `sdk/README.md`, `sdk/typescript/`, `extensions/vscode/`.

## Documentation Index

README · [plan](plan.md) · [roadmap](roadmap.md) · [changelog](changelog.md) · [play-listing](play-listing.md) · [spec-start](spec-start.md) · [spec-data](spec-data.md) · [spec-ux](spec-ux.md) · [spec-delivery](spec-delivery.md) · [spec-visual](spec-visual.md) · [spec-errors](spec-errors.md) · [spec-i18n](spec-i18n.md) · [spec-backend](spec-backend.md) · [spec-ci](spec-ci.md) · [spec-engine](spec-engine.md) · [security](security.md) · [privacy-policy](privacy-policy.md) · [terms-of-service](terms-of-service.md) · [research-log](research-log.md) · [glossary](glossary.md) · [decisions](decisions.md) · [commits](commits.md)

## License

Apache-2.0 (see [LICENSE](LICENSE)); third-party notices in [THIRD-PARTY-NOTICES](THIRD-PARTY-NOTICES). Fork-specific code is under the same Apache-2.0 license. Note that model/API terms (x.ai, local providers) apply separately to use ([terms-of-service.md](terms-of-service.md)).