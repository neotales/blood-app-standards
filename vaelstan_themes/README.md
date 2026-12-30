# vaelstan.themes

Blood library owning the 52 shared Neotales Astra themes (22 core + 30 pack), strict schema-v1 JSON parsing, WCAG contrast and zero-cyan HSL/OKLCH validation, deterministic CSS / picker v2 / prepaint JS generation, and snapshot parity checks.

- Source of truth: `builtins/*.json` and `builtins/pack/*.json`, embedded into `src/embedded_data.blood` via `vjs --allow-all eng/gen-embedded-themes.vts`.
- Capabilities: `caps: []` (pure library, zero host I/O).
- Gates: `blood test` validates all 52 themes, checks byte-for-byte parity with the checked-in snapshots, and enforces the ≤ 4,096 B gzipped (level 9) budget per CSS sheet.
