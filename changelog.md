# Changelog — `grok-build-ProMax`

> Keep a Changelog format, commit-dated. This fork's history is: upstream-sync snapshots → fork delta → portfolio grooming.

## [Unreleased] — Documentation restoration + verification (2026-12)

### Added
- Full **22-file documentation system** (README expanded, plan, roadmap, changelog, commits, 11 specs, security/privacy/terms, research-log, glossary, decisions, play-listing).
- **Verification records:** CI absence proof (Actions API: only dynamic Dependabot workflows; no `.github/workflows/`), Dependabot run table (mostly red), provenance facts (SOURCE_REV, LICENSE, 762 KB notices), delta inventory.

### Changed
- **README** — preserved the (accurate) fork framing and build instructions; added the honest status table (no user CI, unexecuted build, unverified delta claims) and the docs index. Core provenance claims survived verification; "built/tested" claims were re-labeled.

### Notes
- No source code modified; `IMPLEMENTATION_SUMMARY.md` left untouched (its `/workspace/` paths are flagged for roadmap #2 rather than silently edited).

---

## [2026-12-18] — Portfolio grooming

- `b2bf716`: chore — add dependabot configuration (cargo + npm).
- `2233ca5`: docs — README showcase (PR #2).

## [2026-08-17] — Fork delta (PR #1)

- `da428f4` (merge `04a3d65`): "Initial implementation of Grok Build SDK ecosystem with TypeScript and Python SDKs, VS Code extension, and browser automation tools" — the `-ProMax` layer (local-model support + SDKs + extension + automation).

## [2026-08-06 → 08-16] — Upstream syncs

- Series of "Synced from monorepo" commits (`393430e` → `9fabade`) importing upstream snapshot content into `crates/`, `third_party/`, `bin/`, etc.; snapshot pinned by `SOURCE_REV`.

## History summary

| Date | Theme |
| --- | --- |
| 2026-08-06–16 | Upstream sync commits (workspace snapshot) |
| 2026-08-17 | PR #1: fork delta (SDKs, extension, automation, local-model) |
| 2026-12-18 | Grooming: README + dependabot |
| 2026-12 | *(this)* 22-file documentation system |

Commit detail: [commits.md](commits.md). Forward plan: [roadmap.md](roadmap.md).