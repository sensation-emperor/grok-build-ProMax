# Plan — `grok-build-ProMax`

> Scope, objectives, boundaries, and per-requirement status for a fork. The plan deliberately treats **provenance** and **CI absence** as first-class requirements (unusual for this portfolio, necessary for a synced fork).

## 1. Original vision

Take the upstream Grok Build terminal AI coding agent (Rust) and extend it with: (1) local model integration (run agents against local LLM endpoints), (2) multi-language SDKs (TypeScript + Python), (3) a VS Code extension, (4) browser automation — then publish as a public fork with full attribution.

## 2. Objectives

1. Preserve and document the upstream relationship (snapshot, license, notices).
2. Deliver the four extension layers with fidelity to upstream interfaces (ACP, sessions, tools, hooks).
3. Keep the Rust workspace buildable per upstream instructions.
4. Make the fork's delta and its status transparent to evaluators.

## 3. Boundaries

**In scope:** fork stewardship, extensions, docs.

**Out of scope:** diverging from upstream's core behavior, maintaining a private model-hosting service, product support commitments, upstream feature development.

## 4. Requirements & status

Legend: ✅ works/verified · ⚠️ partial · ❌ absent · 🔬 proposed. "Verified" = source/API-verified remotely; runtime execution not performed (Rust build not run here).

| # | Requirement | Status | Evidence |
| --- | --- | --- | --- |
| R1 | Upstream snapshot pinned | ✅ | `SOURCE_REV` = `7bd63df3c9bb1bf98e7a9b3486f4a0189ea94e55` |
| R2 | License + notices | ✅ | `LICENSE` (Apache-2.0), `THIRD-PARTY-NOTICES` (762 KB), `third_party/` LICENCE files |
| R3 | Rust workspace intact | ✅ | ~3,195 crate files; rust-toolchain.toml (1.94.0); Cargo.lock |
| R4 | Local model integration | ✅ | config/runtime extensions per README + IMPLEMENTATION_SUMMARY |
| R5 | TypeScript SDK | ✅ | `sdk/typescript/` (client, session, tool, hook, mcp-server, query) |
| R6 | Python SDK | ✅ | `sdk/python/` (async `xai_grok`) |
| R7 | VS Code extension | ✅ | `extensions/vscode/` (chat panel, views, context actions) |
| R8 | Browser automation | ✅ | `tools/browser-automation/` (Puppeteer) |
| R9 | Fork-delta documentation | ✅ | `IMPLEMENTATION_SUMMARY.md` (+ this doc set) |
| R10 | User-authored CI | ❌ | **No `.github/workflows/`**; only Dependabot's internal validation runs (mostly failing) |
| R11 | Update/rebase policy vs upstream | ❌ | Undocumented (roadmap #1) |
| R12 | Doc hygiene | ⚠️ | IMPLEMENTATION_SUMMARY has `/workspace/…` generated paths (roadmap #2) |
| R13 | Build reproducible by others | ⚠️ | Instructions committed; requires DotSlash + pinned toolchain; not executed in this restoration |
| R14 | End-to-end SDK/extension tests | ⚠️ | SDK packages exist; no CI runs them; upstream crates have rich unit tests but they're untested here |

## 5. Functional summary

**Solid:** provenance discipline (SOURCE_REV, LICENSE, notices), a large upstream core, and a coherent extension layer with documentation.

**Gaps:** no user CI (nothing validates the fork delta), no documented upstream-sync policy, generated-doc path artifacts, and zero automated coverage of SDK/extension layers.

## 6. Success criteria for "complete documentation"

All 22 files on `main`; the fork provenance, delta, license posture, and CI absence are stated precisely; nothing is claimed as "built/tested" that wasn't executed.

## 7. Related

- [roadmap.md](roadmap.md) · [spec-ci.md](spec-ci.md) (Dependabot-only runs) · [spec-start.md](spec-start.md) (build) · [security.md](security.md)