# Commits (`commits.md`)

> History of `grok-build-ProMax`, grounded in commit data. Use with [changelog.md](changelog.md) and [roadmap.md](roadmap.md).

## Headline

Three phases: **(1)** upstream snapshot syncs ("Synced from monorepo", 2026-08-06→16), **(2)** the fork-delta PR #1 (2026-08-17), **(3)** portfolio grooming (2026-12-18). The history is honest about provenance: nearly all commits are upstream content mirrored into this repo.

## Commit-by-commit (visible history)

| Commit | Date | Theme |
| --- | --- | --- |
| `393430e` … `5163763`, `9fabade` (+ more) | 2026-08-06 → 08-16 | **"Synced from monorepo"** — upstream snapshots (crates/, third_party/, bin/, SDK-fuels) |
| `da428f4` / `04a3d65` | 2026-08-17 | **PR #1** — "Initial implementation of Grok Build SDK ecosystem with TypeScript and Python SDKs, VS Code extension, and browser automation tools" (the ProMax delta) |
| `2233ca5` | 2026-12-18 | **PR #2** — README showcase (fork badge, upstream attribution, extension table) |
| `b2bf716` | 2026-12-18 | chore — dependabot.yml (cargo + npm) |

Branches: `main` + 4 open Dependabot branches (aws-sdk-s3, git2, rsa, rustls).

## What the commits did NOT include (verified)

- **No CI workflow ever** — `.github/` holds only dependabot.yml; the "runs" are GitHub's dynamic Dependabot workflow ([spec-ci.md](spec-ci.md)).
- **No LICENSE changes** — Apache-2.0 + notices arrived with the syncs.
- **No upstream-sync policy doc** — the sync mechanism is visible only through commit messages (roadmap #1).
- **README absent until PR #2** — the fork had no README during its first four months.

## Observations for maintainers

1. **History = provenance.** The sync commits are the strongest evidence of the fork's lineage; preserve them (no history rewrites) and document refresh policy (roadmap #1).
2. **The delta is one commit** (`da428f4`) — bisecting future delta bugs starts there.
3. **Dependabot branches are untriaged** — open since ≤ 2026-12-18; their validation runs are mostly red ([spec-ci.md](spec-ci.md)).

## Related
- What changed: [changelog.md](changelog.md) · Why it looks this way: [decisions.md](decisions.md) · Evidence: [research-log.md](research-log.md)