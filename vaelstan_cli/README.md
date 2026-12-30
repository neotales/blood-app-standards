# vaelstan.cli

Runnable Blood CLI (`vaelstan`) built on `vaelstan.command`, `vaelstan.themes`, and `vaelstan.shell_env`.

```text
vaelstan themes list [--all]
vaelstan themes check [--all] [file]
vaelstan themes css [--pack | --all]
vaelstan themes picker [--all]
vaelstan themes prepaint [--all]
vaelstan completions <shell>
vaelstan shell-env emit --shell <shell> --root <abs-dir> [operations...]
vaelstan shell-env check [--shell <shell>] --root <abs-dir> [operations...]
```

Exit codes: `0` success/help, `1` validation/parity error, `2` usage or I/O error. Diagnostics go to stderr; command output goes to stdout only.
