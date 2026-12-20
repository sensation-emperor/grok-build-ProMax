# Spec — Delivery (`spec-delivery.md`)

> How `grok-build-ProMax` is delivered: source-first fork, binaries built locally by the user, SDKs unpublished, extension un-packaged. Delivery is **not yet formalized** — the priority is fork stewardship, not distribution.

## 1. Delivery model today

| Aspect | State |
| --- | --- |
| Distribution | GitHub source (`sensation-emperor/grok-build-ProMax`, public, `main`) |
| Rust binary | Built by the user (`cargo build -p xai-grok-pager-bin --release`) — no releases/tags |
| SDKs | Source in-repo; **not published** to npm/PyPI (package.json/pyproject exist) |
| VS Code extension | Source in-repo; **not packaged** to VSIX/marketplace |
| Browser automation | Source in-repo |
| CI artifacts | None (no CI; no releases) |

## 2. What "delivery" should become (roadmap Phase 2–3)

| Item | Goal |
| --- | --- |
| Tagged releases with linux/macOS binaries | Consumers without Rust get the agent |
| npm publish (`sdk/typescript`) + PyPI (`sdk/python`) | SDK consumers |
| VSIX artifact + marketplace listing | Extension consumers |
| Changelog diffed vs SOURCE_REV | Fork-specific release notes |

Each requires CI (#3) first — no artifact can be trusted without a build gate.

## 3. Packaging notes

- Binary release: `cargo build --release` per target; consider `rust-toolchain.toml` targets (linux x86_64/aarch64; host auto) — Windows/macOS releases need those targets added.
- DotSlash is a *build-time* dependency (protoc etc.); releases are self-contained after build.
- SDKs need version alignment with the pinned SOURCE_REV (declare `grok-build-ProMax` compat version).

## 4. Reproducibility

- Cargo.lock committed ✅; rust-toolchain pinned ✅.
- SDK lockfiles: `sdk/typescript/package-lock.json` not seen at root listing — verify (roadmap #5 adds `npm ci`/`pip freeze`).
- No CI → nothing proves the above (the recurring theme, [spec-ci.md](spec-ci.md)).

## 5. Delivery checklist (future)

- [ ] CI builds (rust check/test; sdk builds)
- [ ] Triage dependabot
- [ ] Tag v0.1.0 + release binaries
- [ ] Publish SDKs (npm/pypi)
- [ ] VSIX + marketplace listing
- [ ] Fork changelog vs SOURCE_REV

## Related
- Start: [spec-start.md](spec-start.md) · CI: [spec-ci.md](spec-ci.md) · Roadmap: [roadmap.md](roadmap.md)