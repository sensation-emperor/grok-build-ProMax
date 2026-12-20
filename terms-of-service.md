# Terms of Service (`terms-of-service.md`)

> Terms for using the `grok-build-ProMax` repository and software — a **fork of an upstream open-source agent** with distinct licensing/attribution layers. Read the Related docs and the upstream guides before use.

## 1. Acceptance

By accessing, cloning, building, or running this repository, you agree to these terms.

## 2. What the software is

A fork of xai-org/grok-build (SpaceXAI's terminal AI coding agent): an agentic coding CLI/TUI with a local-model integration layer, TypeScript/Python SDKs, a VS Code extension, and browser automation. It is **not** a hosted service, not a supported product, and not affiliated with x.ai beyond upstream provenance.

## 3. License & intellectual property

- **Apache-2.0** (repo `LICENSE`); upstream code retains upstream attribution; **third-party notices** in `THIRD-PARTY-NOTICES` and per-vendored-crate LICENCE files ([README.md](README.md) "Provenance").
- The fork delta (`-ProMax` additions) is Apache-2.0 as part of this repository.
- **Model/API usage is separate**: x.ai API terms for cloud use; each local provider's terms for local use (Ollama/LM Studio licenses are permissive; check your chosen endpoint).
- VS Code extension manifest and SDK package metadata carry their own declared terms; marketplaces apply their own policies.

## 4. Your data

- The agent sends prompts/code context to whichever model provider you configure ([privacy-policy.md](privacy-policy.md) §1). **Prefer local endpoints for sensitive code.**
- Telemetry support exists (upstream); the fork's enabled-by-default posture is undocumented — treat it as *possibly enabled* until audited (roadmap #9), and configure accordingly.
- The authors do not receive your data through the repo itself.

## 5. Acceptable use

You may build, run, modify, and redistribute per Apache-2.0 (with attribution). You must **not**:
- run the agent against repositories or code you lack authorization to process;
- disable or misrepresent permission/sandbox warnings when executing its shell/file tools;
- expect production-grade safety: the agent executes commands on your machine — review before trusting (sandboxing exists; it is not a guarantee);
- pass off the fork as upstream or as an x.ai product.

## 6. No warranty (DISCLAIMER)

THE SOFTWARE IS PROVIDED **"AS IS"**, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT. The fork has **no CI** ([spec-ci.md](spec-ci.md)); the delta is not independently validated; builds follow upstream instructions at a pinned snapshot ([spec-start.md](spec-start.md)). You accept all risk of use, including file edits and command execution by the agent.

## 7. Limitation of liability

To the maximum extent permitted by law, the authors shall **not** be liable for any claim or damages from use — including damage from agent-executed commands, telemetry egress, model-provider behavior, or licensing disputes.

## 8. Upstream relationship

Upstream (xai-org/grok-build) is Apache-2.0 and synced from SpaceXAI's monorepo; this fork tracks `SOURCE_REV` and does not represent upstream's current state. Upstream safety/behavior docs apply at the pinned revision.

## 9. Third-party components & providers

Covered in §3; the fork doesn't warrant them.

## 10. Changes

Terms may change; the published version on `main` is current.

## 11. Contact

Fork owner via the repository; upstream issues to x.ai (HackerOne link in [SECURITY.md](SECURITY.md); see [security.md](security.md) F2).

## Related
- Privacy: [privacy-policy.md](privacy-policy.md) · Security: [security.md](security.md) · Provenance: [README.md](README.md)