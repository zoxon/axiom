---
'@zoxon/axiom': minor
---

Describe the rules in three levels: rules (layers and groups), recommendations (names inside a group), and extensions (documented new groups and tokens). A name that differs from the recommended one is now a warning, not a violation.

Add `--elevation-1` to `--elevation-4` for floating elements and `--fill-elevated` and `--fill-overlay`, which the rules already required. State the difference between `--shadow-*` (any shadow) and `--elevation-*` (ordered like z-index). State that `--z-index-{n}` and `--z-index-max` are numbers for one layer and for a last resort, and `--z-index-{layer}` are the named layers of the page. Add the numbers to the tokens. State that going beyond the recommended set (more levels, colours, steps, groups) is an extension and not a violation. Describe font size as a base scale (`-sm`, `-md`, `-lg`) and roles that use it or make subclasses. Fix the surface rule: a fixed set, not exactly three levels.
