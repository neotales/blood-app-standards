# blood-app-standards (vaelstan)

Runnable single-repo Blood reference app and standards workspace for the Neotales stack. It ports the relevant foundations from [`neotales/rs-app-standards`](https://github.com/neotales/rs-app-standards) into Blood, owns the shared Astra themes in Blood, ships the Blood CLI tooling (`vaelstan.command`, `vaelstan.shell_env`, `vaelstan.cli`), and replaces Rune with Blood's native `pkg/ui` (`vaelstan.ui`) for the desktop surface.

## Workspace packages

| Package | Path | Role | Status |
|---|---|---|---|
| `vaelstan.themes` | [`vaelstan_themes/`](vaelstan_themes/README.md) | 52 shared Astra themes (22 core + 30 pack), strict schema-v1 JSON parser, WCAG contrast + zero-cyan HSL/OKLCH validation, deterministic CSS / picker v2 / prepaint JS generation, parity & gzip budget checks | Runnable & tested |
| `vaelstan.command` | [`vaelstan_command/`](vaelstan_command/README.md) | Static command-tree CLI parser, nested help, sanitized usage diagnostics, and static completion generators (bash, zsh, fish, PowerShell, Nushell) | Runnable & tested |
| `vaelstan.shell_env` | [`vaelstan_shell_env/`](vaelstan_shell_env/README.md) | Typed, validated per-directory shell-environment plans, value-free summaries, and opt-in script renderers (bash, zsh, fish, PowerShell, Nushell) | Runnable & tested |
| `vaelstan.cli` | [`vaelstan_cli/`](vaelstan_cli/README.md) | Runnable `vaelstan` CLI binary (`themes list/check/css/picker/prepaint`, `completions <shell>`, `shell-env emit/check`) | Runnable & tested |
| `vaelstan.ui` | [`vaelstan_ui/`](vaelstan_ui/README.md) | Native desktop reference shell built on Blood's `pkg/ui` (`ui` / `ui.app`) — replacing Rune — consuming `vaelstan.themes` directly with collapsible primary navigation rail, command palette, and staged appearance picker | Runnable & tested (headless) |

## Multi-platform architecture roadmap

One theme system (`vaelstan.themes`, runnable here) consumed by every surface; rendering differs per surface, token ownership never forks.

| Layer | What | Status |
|---|---|---|
| Shared themes | 52 Astra themes (22 core + 30 pack), generated CSS/picker/prepaint, zero-cyan + straight-border rules | Shipped here (`vaelstan_themes/`) |
| CLI | Blood `vaelstan` CLI (`vaelstan.command`, `vaelstan.shell_env`, `vaelstan.cli`) | Shipped here (`vaelstan_cli/`) |
| Desktop | Blood `pkg/ui` (`ui` + `ui.app`, replacing Rune) consuming `vaelstan.themes` natively with rail + command palette + staged appearance picker | Shipped here (`vaelstan_ui/`) |
| Terminal UI | Blood `pkg/tui` over `pkg/terminal` | Planned |
| Web / Backend | Blood web/server surfaces over [`neotales/blood`](https://github.com/neotales/blood) packages (`neotales.config`, `neotales.db`, `neotales.auth`, `neotales.audit`, `neotales.web`) | Planned |

## Quick start

Requires Blood (`anomalyco/blood`, Clang 16+):

```sh
blood check
blood lint
blood test

# Build and run the CLI
blood build vaelstan.cli.main -o ./vaelstan
./vaelstan themes list
./vaelstan themes check --all
./vaelstan themes css
./vaelstan completions bash
./vaelstan shell-env check --shell bash --root /work/app --set APP_LOG_LEVEL=debug

# Build and run the Blood pkg/ui desktop shell
blood build vaelstan.ui.main -o ./vaelstan-ui
./vaelstan-ui
```

## Shared themes (zero cyan, straight 0px Astra geometry)

All 52 themes (22 core + 30 extension pack) are defined as strict schema-v1 JSON under [`vaelstan_themes/builtins/`](vaelstan_themes/builtins/) and embedded into `vaelstan_themes/src/embedded_data.blood` via [`eng/gen-embedded-themes.vts`](eng/gen-embedded-themes.vts).

- **Color rule for every surface:** zero cyan/teal/sky (`HSL 165°–205°` at saturation ≥ 15% and `OKLCH 172°–238°` at chroma ≥ 0.05 are banned).
- **Contrast matrix:** text on all four surfaces ≥ 4.5:1 (≥ 7.0:1 for `high-contrast-*`), status on tint ≥ 4.5:1 (≥ 7.0:1 high-contrast), text on accent & accent text ≥ 5.0:1, focus ring & strong borders ≥ 3.0:1.
- **Byte-for-byte parity:** `vaelstan.themes` generates the exact same CSS, picker metadata v2, and prepaint JS snapshots as `rs-app-standards/vaelstan-themes`, with each CSS sheet staying ≤ 4,096 bytes gzipped (level 9).

## Desktop UI standard (Blood `pkg/ui`, replacing Rune)

Every Neotales Blood desktop app uses Blood's first-party `pkg/ui` (`ui` + `ui.app`) — not Rune — and follows the same normative shell contract implemented in [`vaelstan_ui/`](vaelstan_ui/README.md):

- **Collapsible left primary navigation rail:** labelled destinations collapsible to an icon-only rail, with an explicit toggle button and active-route indicator (never colour alone).
- **Command palette:** visible trigger button plus `Ctrl+Shift+P` / `Cmd+Shift+P`, listing real destinations and shared themes; selecting a theme commits **immediately** without losing navigation or rail state; `Escape` closes only the palette overlay.
- **Staged appearance picker:** selecting a theme stages it until **Apply theme** commits or **Cancel** discards.
- **Single token source:** `UiPalette.from_theme` maps all 31 Astra tokens directly to `ui.Color` with `ui.CornerShape.Sharp` and `1.0` / `2.0` pt borders (`high-contrast-*`).

## Canonical standards

- [Frontend](https://github.com/neotales/docs/blob/dev/standards/frontend.md)
- [Vael themes](https://github.com/neotales/docs/blob/dev/standards/vael-themes.md)
- [CI/CD](https://github.com/neotales/docs/blob/dev/standards/ci-cd.md)
- [Git](https://github.com/neotales/docs/blob/dev/standards/git.md)
- [Scripting](https://github.com/neotales/docs/blob/dev/standards/scripting.md)
