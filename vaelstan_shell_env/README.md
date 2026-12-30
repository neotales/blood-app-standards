# vaelstan.shell_env

Zero-capability Blood library for typed, validated per-directory shell-environment plans, value-free summaries, and opt-in shell integration scripts for bash, zsh, fish, PowerShell, and Nushell.

- Enforces explicit absolute roots, non-reserved variable names, no control characters, and at most one scalar op per variable and one PATH op per root.
- `ValidatedPlan.summary()` is structurally incapable of leaking variable values.
- Capabilities: `caps: []` (never reads the environment, never modifies dotfiles, never installs scripts).
