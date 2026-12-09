# @zoxon/axiom

## 2.0.0

### Major Changes

- bf0eb27: Axiom is now rules, an example token set, and the `design-tokens` skill. The tokens move from `src/tokens/` and `tokens.css` to `examples/tokens/`, and the package no longer exports them. Copy the example into your project and own it. Remove `@import '@zoxon/axiom/tokens.css'` from your CSS.

  Describe the rules in three levels: rules (layers and groups), recommendations (names inside a group), and extensions (documented new groups and tokens). A name that differs from the recommended one is a warning, not a violation. Going beyond the recommended set is never a violation when the project needs it.

  State the difference between `--shadow-*` (any shadow) and `--elevation-*` (ordered like z-index). State that `--z-index-{n}` and `--z-index-max` are numbers for one layer and for a last resort, and `--z-index-{layer}` are the named layers of the page. Describe font size as a base scale (`-sm`, `-md`, `-lg`) and roles that use it or make subclasses.

  Example tokens: add `--elevation-1` to `--elevation-4`, `--fill-elevated`, `--fill-overlay`, `--border-interactive`, `--z-index-0` to `--z-index-5`, `--z-index-max`, and `--color-slate-500`. Make `--fill-interactive-active` differ from the base fill. Remove the component names from the elevation comments.

  Skill: find the source of truth of a token file (a copy, a generated file, a decision document) and name the files that change with it. State the order of the z-index layer and the shadow level of a floating element. Keep translucent values in the palette. Report a state token that looks the same as the default one.

## 1.0.0

### Minor Changes

- Initial standalone release.
