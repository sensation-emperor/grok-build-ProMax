# Spec — Start & Build (`spec-start.md`)

> Build and run `grok-build-ProMax`. This repo is a Rust workspace + SDK/extension layer; the build story is upstream-proven but **not executed in this restoration** (remote-first; no Rust/DotSlash invocation performed).

## 1. Requirements

| Requirement | Detail |
| --- | --- |
| Rust toolchain | Pinned via `rust-toolchain.toml`: channel `1.94.0`, components rustfmt+clippy, targets linux x86_64/aarch64 (+host auto) |
| [DotSlash](https://dotslash-cli.com) | On PATH — fetches hermetic tools under `bin/` (e.g. `bin/protoc`) with caching and integrity checks |
| Cargo workspace | Root `Cargo.toml` (17 KB) + `Cargo.lock` committed |
| SDK deps | Node/npm for `sdk/typescript`, Python 3 for `sdk/python`, `vsce` for the VS Code extension |

## 2. Rust core

```sh
cargo run -p xai-grok-pager-bin              # launch the TUI
cargo build -p xai-grok-pager-bin --release  # binary: target/release/xai-grok-pager
cargo check -p xai-grok-pager-bin            # fast validation
cargo test  -p xai-grok-config               # per-crate tests/clippy
```

Workspace layout: `crates/codegen/*` (pager, shell, tools, workspace, acp-lib, ptyctl, …) and `crates/common/*` (telemetry, protocol, tool-runtime/types, compaction, hunk-tracker, ratatui forks, …). Upstream docs: `crates/codegen/xai-grok-pager/docs/user-guide/`.

## 3. SDKs & extension

```sh
# TypeScript SDK
cd sdk/typescript && npm install && npm run build

# Python SDK
pip install -e sdk/python

# VS Code extension
cd extensions/vscode && npm install && npx vsce package

# Browser automation
cd tools/browser-automation && npm install   # Puppeteer; needs a Chrome/Chromium download
```

## 4. Configuration for local models (fork feature)

- Local LLM endpoints are supported via the fork's config/runtime extensions (OpenAI-compatible style per IMPLEMENTATION_SUMMARY); exact env/config keys are documented in `IMPLEMENTATION_SUMMARY.md` and upstream user-guide — verify against source before relying on specific names (R4; depth not re-derived here).

## 5. Expected problems (honest)

| Problem | Notes |
| --- | --- |
| Build not executed in this restoration | Follow upstream's issue tracker patterns; the workspace is upstream-proven at SOURCE_REV |
| Dotslash missing | `cargo` steps needing protoc etc. fail until dotslash is installed (`curl -LsSf https://dotslash-cli.com/install.sh | sh`) |
| Toolchain download | First `cargo` invocation fetches 1.94.0 toolchain (rustup) |
| Platform targets | Windows host needs the toolchain's host target; some crates (xai-system-power has linux/macos/windows modules — fine) |
| No CI to lean on | Nothing upstream validates *this fork's* state — build locally with the pinned toolchain ([spec-ci.md](spec-ci.md)) |

## 6. First reads after building

[README.md](README.md) → [IMPLEMENTATION_SUMMARY.md](IMPLEMENTATION_SUMMARY.md) (fork delta) → [plan.md](plan.md) → [roadmap.md](roadmap.md).