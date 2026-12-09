<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/readme-header-dark.svg">
  <img src="brand/readme-header-light.svg" width="520" alt="Axiom: portable design tokens and rules for design systems and agents">
</picture>

Axiom is a portable foundation for design systems: design rules, an example set of CSS tokens, and agent skills. It works with any framework or none. It has no JavaScript runtime and no framework dependency.

The name is intentional: an axiom is a base truth that everything else is built from. For this system, the semantic contract, token rules, and architecture rules are the foundation.

## Use Axiom your way

Axiom is rules and layers. The CSS tokens in `examples/tokens/` are an example of those rules. They are not a dependency.

You can use Axiom in three ways:

1. Take the rules and design your own token system from them.
2. Copy `examples/tokens/` into your project, then change the names and values for your product.
3. Use the `design-tokens` skill to audit an existing site, update its tokens, or create a new design system from the rules.

The full rules are in `skills/design-tokens/references/`: `architecture-rules.md` for the layers and groups, and `token-conventions.md` for the names.

## The example tokens

`examples/tokens/` shows one complete token set that follows the recommended names. It has a palette, semantic colours with a dark theme, typography, spacing, radius, shadows, elevation, and z-index.

The package does not export these files. Do not import them from `@zoxon/axiom`. Copy them into your project, so that your project owns its tokens and can change them. The skill uses the example as a reference when you ask it to create a token system.

Theme switching is not part of Axiom. Use any mechanism your product needs: `data-theme`, media queries, scoped CSS, or no theme switching at all. If you add themes, override semantic tokens, not palette or layout tokens.

```css
[data-theme='dark'] {
  --fill-background: var(--color-slate-900);
  --text-primary: var(--color-slate-100);
}
```

## What is included

```text
examples/
  tokens/        # the example token set (copy it, do not import it)
  basic/
  component/
  override/
skills/
  design-tokens/
    SKILL.md
    references/
```

The package has only:

- rules for the layers and groups of tokens, and the recommended names
- an example token set in `examples/tokens/`
- the `design-tokens` skill for agents

It intentionally does not include components, JavaScript, build steps, or a theme manager.

## Token contract

The layers and the groups are the architecture. The names inside a group are the recommended default.

- `--color-*` tokens are palette values. Do not use them directly in UI code.
- `--fill-*`, `--text-*`, and `--border-*` tokens are semantic UI tokens. Components use semantic tokens only.
- `--shadow-*` tokens are shadows of any kind, as a size scale.
- `--elevation-*` tokens are the shadows of floating elements, in ordered levels. Keep their order the same as `--z-index-*`.
- Layout tokens (`--space-*`, `--border-radius-*`, typography, z-index) are theme agnostic.
- System tokens (`success`, `warning`, `danger`, `info`) are for feedback states only.

An audit reports a broken layer or group as a violation. It reports a name that differs from the recommended one as a warning. A new group or token that follows the same pattern and is documented is an extension, and it is allowed.

## Agent skills

Install with the package CLI:

```bash
pnpm dlx @zoxon/axiom install claude
pnpm dlx @zoxon/axiom install codex
pnpm dlx @zoxon/axiom install all
```

Install into a project-local directory:

```bash
pnpm dlx @zoxon/axiom install --dest ./.agents/skills
```

Manual Claude-compatible install:

```bash
cp -R skills/design-tokens ~/.claude/skills/design-tokens
```

Manual Codex-compatible install:

```bash
mkdir -p ~/.agents/skills
cp -R skills/design-tokens ~/.agents/skills/design-tokens
```

Codex installations that read `~/.codex/skills` can use the same directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/design-tokens ~/.codex/skills/design-tokens
```

The skill format is the same `SKILL.md` plus `references/` layout. No duplicate skill source is needed.

## Examples

- `examples/tokens` is the example token set.
- `examples/basic` shows plain HTML that uses the example tokens.
- `examples/component` shows a reusable CSS component using only semantic tokens.
- `examples/override` shows product-level semantic token overrides after importing Axiom.
