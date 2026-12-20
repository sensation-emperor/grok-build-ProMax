# Spec — Visual (`spec-visual.md`)

> Visual design facts for `grok-build-ProMax`. The "product" is a terminal UI — visual identity lives in the TUI rendering and the extension's webview; this spec keeps it brief and honest (no UI run performed).

## 1. TUI visuals

- Ratatui-based inline/textarea forks (`xai-ratatui-inline`, `xai-ratatui-textarea`) — block-based terminal rendering, theme-able via config; mouse support; modal system in the pager crate.
- No screenshots in-repo; upstream user-guide illustrates the intended look.

## 2. VS Code extension visuals

- Standard VS Code sidebar webview (chat panel, session/agent views); default VS Code theming; no custom icons verified.

## 3. SDKs

- No UI — developer libraries; API ergonomics only.

## 4. Repo identity

- README badge (Apache-2.0) + standard GitHub markdown; no logo/brand assets; `-ProMax` naming is the only branding.

## 5. Visual debt

| # | Debt | Roadmap |
| --- | --- | --- |
| V1 | No screenshots in README/listing | #10 (release polish) |
| V2 | Extension icon/branding default | #7 |
| V3 | TUI theme documentation absent in fork | optional |

## Related
- UX: [spec-ux.md](spec-ux.md) · Delivery: [spec-delivery.md](spec-delivery.md)