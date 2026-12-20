# Spec — CI (`spec-ci.md`)

> CI reality for `grok-build-ProMax`: **there is no user-authored CI**, and the runs visible on the Actions tab are GitHub's built-in **Dependabot validation workflow** — not project CI. Verified via the Actions API (2026-12-20).

## 1. Facts (API-verified)

- `.github/` contains only `dependabot.yml`. **No `.github/workflows/` directory exists** (contents API returns empty).
- Actions API `GET /actions/workflows` returns exactly two workflows, both **dynamic** (GitHub-managed): `Dependabot Updates` and `Dependency Graph`. Neither validates the fork's code beyond dependency bumps.
- Recent runs (all `workflow_id=459194209` = Dependabot Updates):

| Run | Branch | Bump | Result |
| --- | --- | --- | --- |
| 50292120342 | main | aws-sdk-ssooidc | ❌ |
| 50292118247 | main | aws-sdk-sso | ❌ |
| 50292118216 | main | aws-sdk-s3 | ✅ |
| 50292035023 | main | aws-sdk-sts | ❌ |
| 50292034850 | main | rand | ❌ |
| 50292033962 | main | aws-smithy-json | ❌ |
| 50292033167 | main | rsa | ✅ |
| 50292031626 | main | rustls | ✅ |
| 50292030485 | main | zod (sdk/typescript) | ❌ |
| 50292029729 | main | lru (fuzz crate) | ❌ |

- 4 open **Dependabot branches** exist (aws-sdk-s3, git2, rsa, rustls).

## 2. What this means

- **Nothing builds the fork on push/PR.** SDK, extension, and local-model changes are unvalidated.
- The **mostly-red Dependabot runs** suggest real breakage risk in dependency bumps (or a flaky bootstrap — dotfiles missing in the dynamic runner). Either way, they're not a signal of repo health.
- Star-of-table: this is the **only restored repo with zero CI presence** where the owner *appears* to have intended some (dependabot was added; a ci.yml was never).

## 3. Proposed CI (roadmap #3)

```yaml
# sketch — implement when authorized
on: [push, pull_request]
jobs:
  rust:
    runs-on: ubuntu-latest
    steps: checkout → rust-toolchain (1.94.0, via rust-toolchain.toml)
      → install dotslash (bin/protoc) → cargo check --workspace
      → cargo test -p xai-grok-config → cargo clippy --workspace -- -D warnings
  sdk-ts:  npm ci in sdk/typescript + tsc/vitest
  sdk-py:  pip install -e sdk/python + pytest
```

Note: `cargo check --workspace` on 3,195 files is heavy (minutes); consider `-p` scoping for PRs and full workspace nightly. DotSlash in CI needs network to fetch bins (or vendor them).

## 4. Success criteria

A green user workflow on push (workspace check + tests), Dependabot bumps triaged (or merged/closed), and a badge in the README.

## Related
- Roadmap: [roadmap.md](roadmap.md) Phase 1 · Start/build: [spec-start.md](spec-start.md) · Errors: [spec-errors.md](spec-errors.md)