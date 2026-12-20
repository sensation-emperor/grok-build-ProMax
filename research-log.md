# Research Log (`research-log.md`)

> Evidence trail for `grok-build-ProMax`. Part A = primary-source audit. Part B = web research. Part C = conclusions; Part D = limits.

## Part A — Primary-source audit (remote, via GitHub API)

### A.1 Repository shape
- Public (`sensation-emperor/grok-build-ProMax`), `main`, created 2026-08-17; pushed 2026-12-18.
- **3,319 blobs**, tree not truncated; ~3,195 under `crates/`; plus `sdk/`, `extensions/vscode/`, `tools/browser-automation/`, `third_party/`, `bin/`, `prod/mc/`.
- Root files: `Cargo.toml` (17 KB), `Cargo.lock` (350 KB), `rust-toolchain.toml` (1.94.0), `clippy.toml`, `rustfmt.toml`, `LICENSE` (Apache-2.0), `THIRD-PARTY-NOTICES` (762 KB), `SOURCE_REV`, `README.md`, `IMPLEMENTATION_SUMMARY.md`, `CONTRIBUTING.md`, `SECURITY.md`, `.gitignore`, `.github/dependabot.yml`.
- Commits: upstream sync series (2026-08-06→16), PR #1 delta (2026-08-17), grooming (2026-12-18).
- Branches: main + 4 Dependabot cargo branches.

### A.2 Verified facts
- `SOURCE_REV` = `7bd63df3c9bb1bf98e7a9b3486f4a0189ea94e55` — pinned upstream snapshot.
- `SECURITY.md` → HackerOne program of x.ai (upstream policy; fork caveat flagged).
- **No `.github/workflows/`** — contents API returns empty; Actions API lists only dynamic `Dependabot Updates` (459194209) and `Dependency Graph` (459193254) workflows.
- Dependabot runs: 10 sampled — 6 ❌, 4 ✅ (aws-sdk bumps, rand, zod, lru failing; rsa/rustls/aws-sdk-s3 passing).
- `IMPLEMENTATION_SUMMARY.md` contains `/workspace/…` absolute paths (generation artifact) and a "100% Claude Code feature parity" claim.
- Fork delta paths verified: `sdk/typescript/src/*` (client 9 KB, session, tool, hook, mcp-server, query), `sdk/python/src/xai_grok/*`, `extensions/vscode/src/extension.ts` (11 KB), `tools/browser-automation/src/browser.ts` (9.7 KB).
- Upstream structure spot-verified: xai-grok-tools implementations (bash 208 KB, read_file 108 KB, search_replace 110 KB, web_fetch incl. `ssrf.rs`), workspace (trust.rs 67 KB, session/git.rs 134 KB), shell tests (test_leader_stdio_integration 131 KB), telemetry (redact layers, otlp/sentry).

### A.3 What was NOT verifiable
- Rust build/execution (no toolchain/DotSlash invocation; remote-first) — build claims are upstream-proven *instructions*, not fork-verified runs.
- Local-model integration depth beyond config/README claims.
- SDK/extension runtime behavior (no Node/Python execution of the delta).

## Part B — Web research (1 round)

- **xai-org/grok-build** — https://github.com/xai-org/grok-build — "SpaceXAI's coding agent harness and TUI… full-screen, mouse-interactive"; Apache-2.0; synced periodically from the monorepo; headless/stdio modes and ACP embedding. *Applied:* provenance, upstream feature framing in README/spec-engine.
- **DotSlash** — https://dotslash-cli.com/docs/ (and /introduction) — fetches, verifies, and caches executables; keeps heavy binaries out of repos. *Applied:* spec-start requirements (bin/protoc) and CI-sketch notes.
- **Rust agent SDK precedent (open-agent-sdk-rust)** — https://github.com/slb350/open-agent-sdk-rust — OpenAI-compatible + Anthropic wire protocols for local/cloud endpoints. *Applied:* local-model integration pattern for roadmap #6.
- **x.ai API** — https://x.ai/api — cloud API context for upstream usage terms.

## Part C — Conclusions applied

1. Provenance is the repo's identity: SOURCE_REV + LICENSE + notices make it auditable; the docs preserve and emphasize that.
2. "There is a CI problem but it's not the usual kind": **no project CI at all**, only Dependabot's dynamic runs — materially different from other restored repos ([spec-ci.md](spec-ci.md)).
3. The delta is real but unvalidated; every claim about SDK/extension behavior is labeled source-informed, not executed.
4. Security/privacy docs must address the agent's trust model, telemetry inheritance, and the misdirected SECURITY.md.

## Part D — Limits

- No Rust/Node/Python execution; no TUI/extension runtime observation; no upstream diff computed (would require cloning ~351 MB Cargo.lock workspace or a large tree download — out of scope for docs-only remote work).

## Related
- Findings land in: [spec-ci.md](spec-ci.md), [spec-engine.md](spec-engine.md), [security.md](security.md), [privacy-policy.md](privacy-policy.md)