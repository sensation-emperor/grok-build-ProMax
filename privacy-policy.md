# Privacy Policy (`privacy-policy.md`)

> Data practices of `grok-build-ProMax`. Facts: the agent sends **your codebase context and prompts to whichever model provider you configure** (cloud by default upstream; **local endpoints are the fork's headline feature**); an upstream-inherited telemetry stack exists whose default posture the fork does not document. Read before using with sensitive code.

## 1. Data flows

| Data | Destination | Notes |
| --- | --- | --- |
| Prompts, code context, tool inputs | **Configured model provider**: x.ai cloud (upstream default) **or a local endpoint you point it at** (fork feature, e.g. Ollama/LM Studio/OpenAI-compatible) | Local = data stays on-device; cloud = provider's terms apply |
| Workspace/session state | Local files (config/cache dirs per upstream conventions) | Checkpoints, memory, session store |
| **Telemetry** (inherited upstream) | OTLP endpoints / Sentry / mixpanel-adjacent — **enabled-by-default state undocumented in the fork** | Redaction layers exist upstream ([security.md](security.md) F3); opt-out audit is roadmap #9 |
| SDK/extension | Local IPC with the agent; no third-party egress of its own | MCP server = local listener |
| Browser automation | Visits URLs you ask it to (Puppeteer) | Standard tool behavior |
| Repo/website analytics | None | — |

## 2. Third parties

- Model providers you configure (each has its own terms). Local endpoints = none.
- Upstream telemetry endpoints if enabled (x.ai-owned emitters; verify against config).
- npm/pypi registries only at install time.

## 3. Retention & deletion

- Sessions/workspace state persist locally until you delete them (checkpoint/session files; upstream commands for cleanup — see user guide).
- Telemetry retention is the provider's; opt-out should exist via config (verify — roadmap #9).
- No accounts in the fork; no cloud storage by the fork itself.

## 4. Legal framing

- You are the controller of your own prompts/code; provider terms govern what they receive.
- For a **local-model configuration, no third party ever sees your code** — the fork's strongest privacy property; publicize it (roadmap #6 doc).
- If telemetry is enabled and sends workspace-derived data off-device, DPDPA/GDPR analysis applies to you as the operator — hence the opt-out audit's priority.

## 5. Children

Developer tool; not directed at children; no UGC platform.

## 6. Changes

Any change to telemetry defaults, providers, or data flows requires updating this policy in the same change ([changelog.md](changelog.md), [decisions.md](decisions.md)).

## 7. Contact

Fork owner via the repository; upstream matters to x.ai ([SECURITY.md](SECURITY.md) — see [security.md](security.md) F2 for the fork-channel caveat).

## Related
- Security: [security.md](security.md) · Backend/data: [spec-backend.md](spec-backend.md) · Roadmap: [roadmap.md](roadmap.md)