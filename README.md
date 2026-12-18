# grok-build-ProMax

**Fork of [`xai-org/grok-build`](https://github.com/xai-org/grok-build) extending the Rust CLI/TUI AI coding agent with local model integration, TypeScript/Python SDKs, a VS Code extension, and browser automation.**

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

---

## Upstream Attribution

This repository is a fork of **[`xai-org/grok-build`](https://github.com/xai-org/grok-build)** (upstream monorepo snapshot recorded in [`SOURCE_REV`](SOURCE_REV): `7bd63df3c9bb1bf98e7a9b3486f4a0189ea94e55`). All upstream first-party code remains under the **Apache License, Version 2.0** (`LICENSE`), and third-party notices are preserved in [`THIRD-PARTY-NOTICES`](THIRD-PARTY-NOTICES).

## Fork Extensions (`grok-build-ProMax`)

In addition to the upstream Rust workspace (`crates/`), this fork includes extensions documented in [`IMPLEMENTATION_SUMMARY.md`](IMPLEMENTATION_SUMMARY.md) and PR #1 (`local-model-integration-support`):

- **Local Model Integration Support**: Extended configuration and runtime support for local LLM endpoints alongside cloud APIs.
- **TypeScript SDK (`sdk/typescript/`)**: `GrokClient`, session lifecycle management, custom tool creation with Zod validation, 30+ event hooks, and MCP server factory.
- **Python SDK (`sdk/python/`)**: Async Python client (`xai_grok`) mirroring session, tool, hook, and MCP server capabilities.
- **VS Code Extension (`extensions/vscode/`)**: Sidebar chat panel, session/agent views, context menu actions (Explain, Fix, Generate Tests, Refactor), and keybindings.
- **Browser Automation Tool (`tools/browser-automation/`)**: Puppeteer-based headless browser navigation and screenshot utility.

## Upstream Rust Core (`crates/`)

| Path | Contents |
|---|---|
| `crates/codegen/xai-grok-pager-bin` | Composition-root package; builds the `xai-grok-pager` binary |
| `crates/codegen/xai-grok-pager` | Terminal UI: scrollback, prompt, modals, rendering |
| `crates/codegen/xai-grok-shell` | Agent runtime and leader/stdio/headless entry points |
| `crates/codegen/xai-grok-tools` | Tool implementations (terminal, file edit, search, etc.) |
| `crates/codegen/xai-grok-workspace` | Host filesystem, VCS, execution, checkpoints |
| `crates/codegen/xai-acp-lib` | Agent Communication Protocol library |
| `crates/codegen/ptyctl` | PTY control utilities |

## Building from Source (Rust Core)

Requirements:
- **Rust** toolchain (pinned via `rust-toolchain.toml`)
- **[DotSlash](https://dotslash-cli.com)** on `PATH` for hermetic tools under [`bin/`](bin/) (such as `bin/protoc`)

```sh
cargo run -p xai-grok-pager-bin              # Build and launch the TUI
cargo build -p xai-grok-pager-bin --release  # Release binary: target/release/xai-grok-pager
cargo check -p xai-grok-pager-bin            # Fast validation
```

Per-crate checks and tests:

```sh
cargo check -p <crate>
cargo test -p xai-grok-config
cargo clippy -p <crate>
```

## Documentation & Notices

- Upstream user guide: [`crates/codegen/xai-grok-pager/docs/user-guide/`](crates/codegen/xai-grok-pager/docs/user-guide/)
- Fork extension summary: [`IMPLEMENTATION_SUMMARY.md`](IMPLEMENTATION_SUMMARY.md)
- Security policy: [`SECURITY.md`](SECURITY.md)
- License & third-party notices: [`LICENSE`](LICENSE), [`THIRD-PARTY-NOTICES`](THIRD-PARTY-NOTICES)