# Play Listing (`play-listing.md`)

> Showcase listing for `grok-build-ProMax` — a **serious-looking fork** with a serious caveat set. Honest framing: provenance excellent, delta real but unvalidated, CI absent.

---

## Catalog entry

| Field | Value |
| --- | --- |
| **Title** | grok-build-ProMax |
| **Repo** | `sensation-emperor/grok-build-ProMax` (public) |
| **Tagline** | A fork of xAI's Grok Build agent with local-model support, TS/Python SDKs, a VS Code extension, and browser automation. |
| **Type** | Terminal AI coding agent (Rust) + developer SDKs/extension |
| **Stack** | Rust (workspace, 3.3k files) · TypeScript · Python · VS Code API · Puppeteer |
| **License** | ✅ Apache-2.0 + full third-party notices |
| **Status** | Synced fork + delta; **no user CI**; delta runtime-unverified |
| **Runs** | `cargo run -p xai-grok-pager-bin` (requires Rust 1.94 via rustup + DotSlash) |

### Short description (catalog blurb)

> The SpaceXAI Grok Build terminal coding agent, forked and extended: run it against **local LLM endpoints** (your code never leaves your machine), drive it from **TypeScript/Python SDKs** (sessions, Zod-validated custom tools, 30+ event hooks, MCP servers), chat from a **VS Code sidebar** (Explain/Fix/Generate Tests/Refactor), and automate the browser with Puppeteer. Upstream snapshot is pinned in `SOURCE_REV`; Apache-2.0 with preserved notices.

### What it demonstrates

- **Disciplined forking** — pinned source revision, Apache-2.0 + 762 KB third-party notices, upstream attribution front-and-center.
- **A real agent core** — the full upstream workspace: TUI, agent runtime, 20+ tool families (terminal, LSP, web fetch/search, image/video gen, tasks, scheduler), ACP, telemetry with redaction.
- **A coherent extension layer** — SDKs mirroring session semantics, a practical VS Code extension, browser automation.
- **Local-first privacy story** — the fork's reason for existing.

### Honest caveats

- **No user-authored CI** — the Actions tab only shows Dependabot's internal validation runs (mostly red) ([spec-ci.md](spec-ci.md)).
- **Delta unvalidated** — SDKs/extension/local-model paths are source-informed; nothing built or executed in this restoration ([research-log.md](research-log.md) A.3).
- **`IMPLEMENTATION_SUMMARY.md`** has generated `/workspace/…` paths and a "100% parity" claim without evidence tables (roadmap #2).
- **SECURITY.md points to upstream's HackerOne** — fork bugs lack a fork-specific channel (roadmap/security F2).
- **Telemetry posture undocumented** — inherited crates; opt-out not audited (roadmap #9).
- **No update policy** vs upstream (roadmap #1); 4 untriaged Dependabot branches.

### What it is NOT

- Not a hosted service; not an x.ai product; not a support-backed tool; not a release-packaged binary (build from source).

---

## Guided demo (requires Rust toolchain + DotSlash + a model endpoint)

```sh
git clone https://github.com/sensation-emperor/grok-build-ProMax.git && cd grok-build-ProMax
# install rustup toolchain per rust-toolchain.toml; install dotslash (bin/protoc needed)
cargo check -p xai-grok-pager-bin        # fetch + validate the workspace (heavy first time)
cargo run -p xai-grok-pager-bin          # launch the TUI
```

Configure a provider (cloud or local endpoint per fork config), then in the TUI: ask it to explain the workspace; watch tools (grep/read/edit/bash) with permission prompts. SDK demo: `cd sdk/typescript && npm i && node -e "…GrokClient connect…"` per `sdk/README.md`.

## Talking points

1. **"What is it?"** — A fork of the xAI Grok Build agent adding local-model support + SDK/extension layers.
2. **"What's interesting?"** — Serious provenance discipline (SOURCE_REV, notices), a deep agent-tool core, and a privacy-first local-model story.
3. **"What's the catch?"** — No CI, unvalidated delta, upstream-policy SECURITY.md, undocumented telemetry — all documented with evidence and sequenced fixes ([roadmap.md](roadmap.md)).
4. **"What's next?"** — Sync policy + user CI + Dependabot triage; then delta validation (SDK tests, local-model smoke); then release packaging.

## Media & assets

- None bundled. TUI screenshots should be captured by the owner after a local run (roadmap #10).

## Related
- Overview: [README.md](README.md) · Provenance: [research-log.md](research-log.md) A.1 · CI: [spec-ci.md](spec-ci.md)
- Build: [spec-start.md](spec-start.md) · Fix order: [roadmap.md](roadmap.md)