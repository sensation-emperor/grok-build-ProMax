# Spec — i18n (`spec-i18n.md`)

> Localization posture of `grok-build-ProMax`. Terminal tool + SDKs; **English-only**; localization is far down the priority list but a couple of facts are worth recording.

## 1. Strings

- TUI/CLI output: English (upstream).
- SDKs: English API/docs.
- VS Code extension: English UI strings.
- IMPLEMENTATION_SUMMARY/README/docs: English.

## 2. Locale-sensitive behavior

- Terminal UX: no locale logic; prompt/rendering are vim-ish conventions.
- No date/number formatting concerns in the delta; telemetry timestamps follow upstream conventions.
- RTL: terminal/sidebar layouts are LTR-default; no directionality support.
- Unicode: TUI rendering handles UTF-8 (ratatui); emoji in any fork output would need the usual Windows-console care (ptyctl abstracts PTYs).

## 3. Recommendation

Keep English-only; revisit only if the fork gains a user community (then: gettext-style catalogs in the TUI, VS Code i18n manifests — both standard). No action now.

## Related
- UX: [spec-ux.md](spec-ux.md) · Start: [spec-start.md](spec-start.md)