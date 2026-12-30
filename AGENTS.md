# AGENTS.md

Single-repo Blood reference app and standards workspace (`workspace.blood`). Owns the Blood port of the shared Neotales Astra themes (`vaelstan.themes`), CLI parsing/completions (`vaelstan.command`), opt-in shell-env plans (`vaelstan.shell_env`), the `vaelstan` CLI binary (`vaelstan.cli`), and the Blood `pkg/ui` desktop reference shell (`vaelstan.ui`, replacing Rune).

## Default branch

This repo uses `dev` as the default branch, not `main`. Push new commits to `dev`.

## Blood skill & workflow

- **Use the `blood` skill** from `anomalyco/blood` (`skills/blood/SKILL.md`, plus `blood guide [topic|list]`) before writing, editing, testing, or debugging Blood code in this repo.
- Blood (`anomalyco/blood`) is pre-alpha with no backward compatibility before 1.0. Blood's crypto and TLS packages are unaudited and must not be used in production.
- **Inner loop:** edit `.blood` files, then run `blood test` (incremental; skips unaffected tests).
- **Finish gate:** run `blood check`, `blood lint`, `blood test`, and `blood build vaelstan.cli.main` (and `vaelstan.ui.main` when desktop UI changes).
- `.blood/` store directories and built binaries are git-ignored; never commit them.

## Planned vs shipped

Nothing here is shipped until it compiles and passes its tests in this repo.

- **Shipped here:**
  - `vaelstan.themes` (`vaelstan_themes/`): 52 Astra themes (22 core + 30 pack), strict schema-v1 JSON parser, WCAG contrast + zero-cyan HSL/OKLCH validation, deterministic CSS / picker v2 / prepaint JS generators, parity checks, and gzip-level-9 ≤ 4,096 B budget checks.
  - `vaelstan.command` (`vaelstan_command/`): static command-tree parser, nested help, sanitized usage diagnostics, and static completion generators for bash, zsh, fish, PowerShell, and Nushell.
  - `vaelstan.shell_env` (`vaelstan_shell_env/`): typed, validated directory-scoped shell-environment plans, value-free summaries, and script renderers for bash, zsh, fish, PowerShell, and Nushell. (Note: bash syntax is verified live; fish, PowerShell, and Nushell scripts remain runtime-untested on hosts without those shells.)
  - `vaelstan.cli` (`vaelstan_cli/`): runnable `vaelstan` CLI binary (`themes`, `completions`, `shell-env`) with exit codes `0` (ok/help), `1` (validation/drift error), `2` (usage/I/O error).
  - `vaelstan.ui` (`vaelstan_ui/`): Blood `pkg/ui` (`ui` + `ui.app`) desktop reference shell replacing Rune — `UiPalette.from_theme` over all 52 shared themes, collapsible left primary navigation rail, command palette (`Ctrl/Cmd+Shift+P`, immediate theme commit, `Escape` close), and staged appearance picker (Apply/Cancel).
- **Planned:** Blood `pkg/tui` terminal UI surface, Blood web/backend sample surfaces over `neotales/blood`, and the remaining validation samples (terminal, SSH, Docker, agent chat).

## Shared themes & desktop UI rules

- `vaelstan_themes/builtins/*.json` and `vaelstan_themes/builtins/pack/*.json` are the single source of truth. After changing any builtin JSON or snapshot, regenerate `vaelstan_themes/src/embedded_data.blood` via `vjs --allow-all eng/gen-embedded-themes.vts` and verify `blood test` passes parity and gzip checks.
- Zero cyan/teal/sky everywhere: `HSL 165°–205°` (sat ≥ 15%) and `OKLCH 172°–238°` (chroma ≥ 0.05) are banned.
- Desktop apps in Blood use Blood's first-party `pkg/ui` (`ui` + `ui.app`), never Rune. Keep `UiPalette` derived directly from `vaelstan.themes.Theme` with `ui.CornerShape.Sharp` and `1.0`/`2.0` pt border widths.

## Canonical standards

- https://github.com/neotales/docs/blob/dev/standards/frontend.md
- https://github.com/neotales/docs/blob/dev/standards/vael-themes.md
- https://github.com/neotales/docs/blob/dev/standards/ci-cd.md
- https://github.com/neotales/docs/blob/dev/standards/git.md
- https://github.com/neotales/docs/blob/dev/standards/scripting.md
