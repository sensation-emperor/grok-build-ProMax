# Spec — UX (`spec-ux.md`)

> User experience across the four surfaces: the Rust TUI (upstream), the VS Code extension, the SDKs, and the local-model story. UX claims below are **source-informed**; no interactive session was run in this restoration.

## 1. TUI (`xai-grok-pager`)

- Full-screen terminal UI: scrollback, prompt input, modals, mouse support (upstream description); ratatui-forks vendored for inline rendering (`xai-ratatui-inline`, `xai-ratatui-textarea`).
- Interaction: keyboard-first, mouse-interactive; headless/stdio modes for scripting (leader stdio tests exist).
- UX strengths (upstream-proven): fast terminal loop, plan-mode enter/exit, task list, monitor, scheduler — tooling-rich agent UX.
- Not re-verified here (no TUI run).

## 2. VS Code extension (fork delta)

- Sidebar chat panel, session/agent views, context-menu actions (Explain / Fix / Generate Tests / Refactor), keybindings (`extension.ts`, 11 KB).
- UX gaps (source-informed): single-file extension with no tests; no marketplace packaging verified (roadmap #7); icon/branding default.

## 3. SDKs (fork delta)

- TS: generator-based streaming, typed hooks (30+), Zod tool schemas — good DX on paper.
- Python: async-first mirror.
- Both lack published packages/docs beyond README (roadmap #5: test + publish story).

## 4. Local-model UX (fork headline)

- The point of the fork: point the agent at a local endpoint instead of cloud. UX depends on config clarity (env/config keys) and provider compatibility — **exact documented keys are in IMPLEMENTATION_SUMMARY/upstream guide; verify before use** (R4).
- Gap: no onboarding wizard or `--doctor`-style connectivity check in the delta (proposed).

## 5. Accessibility & polish

- TUI: terminal accessibility follows the terminal emulator (screen readers limited).
- Extension follows VS Code accessibility conventions by default.
- No documentation site; README + IMPLEMENTATION_SUMMARY are the docs (roadmap #10 proposes a proper user guide for the delta).

## 6. Target UX (roadmap Phase 2–3)

1. Extension: packaged + icon + tests (roadmap #7).
2. Local-model quickstart doc with a connectivity smoke command.
3. SDK READMEs with runnable examples.
4. Telemetry opt-out visible in docs/config (roadmap #9).

## Related
- Engine: [spec-engine.md](spec-engine.md) · Visual: [spec-visual.md](spec-visual.md) · Start: [spec-start.md](spec-start.md)