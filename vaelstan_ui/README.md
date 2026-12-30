# vaelstan.ui

Native Blood desktop reference shell built on Blood's first-party `pkg/ui` (`ui` + `ui.app`), replacing Rune for Blood desktop apps.

- `UiPalette.from_theme(theme)` maps all 31 Astra color tokens directly to `ui.Color` with `ui.CornerShape.Sharp` and `1.0` / `2.0` pt border widths (`high-contrast-*`).
- Implements the Neotales desktop shell contract: collapsible left primary navigation rail, command palette (`Ctrl/Cmd+Shift+P` + visible header trigger, immediate theme commit, `Escape` close), and staged appearance picker (Apply/Cancel).
- Run: `blood build vaelstan.ui.main -o ./vaelstan-ui && ./vaelstan-ui`.
