# vaelstan.command

Zero-capability Blood CLI parser and static names-only completion generator over a declarative `Command` tree.

- Strict grammar: `--opt val`, `--opt=val`, `-s val`, `-s=val`, `--` ends option parsing, `-h`/`--help` at the end of any valid command path prints that node's help, and `UsageError.render_diagnostic()` sanitizes control characters from untrusted tokens.
- Completions: `generate_completion(spec, shell)` emits static scripts for `Bash`, `Zsh`, `Fish`, `PowerShell`, and `Nushell`.
- Capabilities: `caps: []`.
