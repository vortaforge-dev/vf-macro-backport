# Agent guidance for VF Macro Backport

- Preserve the stated support range (Minecraft 1.16–1.20.1) and keep README,
  `COMPAT.md`, and `USAGE.md` consistent with the actual datapack functions.
- The documented fragment-joining and template-substitution limitations are
  intentional constraints of this backport. Do not present them as general
  `$(key)` interpolation or remove their error paths without a working,
  version-compatible implementation and regression tests.
- Do not claim a feature works solely because its example is hard-coded; test
  any claimed input combinations against the implementation.
- Before proposing changes, parse every JSON file, inspect the diff, and run the
  repository's available validation. The in-pack `vf_macro:test/run` is a
  manual Minecraft check; do not run a public server or involve real player
  accounts for validation.
- This repository is a backport copy of `core/packs/vf_macro`; compare changes
  against that source while preserving repository-specific documentation and
  origin watermarks.
