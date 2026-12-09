# Architecture Rules — Design Tokens System

## 0. How strict each rule is

The rules have three levels. An audit reports each level in its own way.

| Level | What it covers | Audit result |
|-------|----------------|--------------|
| Rule | The layers, the groups, semantic tokens in UI code, themes that override semantic tokens only, complete state sets | Violation |
| Recommendation | The names of the groups and of the tokens inside a group, as in `examples/tokens/` | Warning |
| Extension | A new group or a new token that follows the same pattern and is documented | Allowed |

The layers and the groups are the architecture. A site needs the same groups almost always: colour roles, text roles, borders, spacing, radius, shadows, z-index, and type. The names inside a group are a recommended default. A project may use other names when it documents them in one place and uses them in the same way everywhere.

Going beyond the recommended set is never a violation when the project needs it. Examples: more levels of shadow, elevation, or surface; more palette families; a brand or accent colour with its own semantic tokens; more spacing steps; a new group such as motion, focus, or control size. The audit asks for three things only: the token follows the pattern of its group, it has no duplicate meaning, and it is documented.

---

## 1. Three-layer model

The system has exactly three layers. Each layer has a strict role.

### 1.1 Palette Layer
- Contains raw color values only
- Token names: `--color-{name}` or `--color-{name}-{variant}`
- Never referenced in UI code directly
- Only referenced by the semantic layer
- Located in the token source, commonly `palette.css`

### 1.2 Semantic Layer (primary system)
- Defines UI meaning and behavior
- Token names: `--{category}-{role}[-{state}]`
- UI code must only use semantic tokens, never palette tokens
- Located in the token source, commonly `colors.css`

Semantic categories:
- `fill` → surfaces, backgrounds, interactive fills
- `text` → all typography colors
- `border` → stroke system
- `elevation` → shadow of floating elements, in ordered levels (see section 5.1)

### 1.3 Component Layer (optional, not in files)
- Aliases of semantic tokens only
- Contains no logic, no new values, no palette references
- Lives inside individual component files — not in the global token files
- Must only reference semantic tokens

---

## 2. Theme variants

Theme switching is optional and is not part of the design-system contract. A product can use `data-theme`, media queries, scoped CSS, build-time themes, or no theme switching at all.

If theme variants exist, they override semantic tokens. Layout primitives (spacing, typography, radius, z-index) are theme-agnostic.

### 2.1 File structure
The example in `examples/tokens/` uses this structure. A project may split the files in another way.

- `index.css` — the entrypoint that imports the other files
- `palette.css` — raw palette values
- `colors.css` — semantic color tokens and optional theme variants
- `typography.css`, `spacing.css`, `radius.css`, `shadows.css`, `z-index.css` — theme-agnostic tokens unless the project explicitly chooses otherwise

### 2.2 Theme completeness rule
Only applies when a project defines theme variants. Every semantic token overridden in one variant should be intentionally handled in the other variants.

Tokens normally exempt from theme overrides:
- `--font-*` (font families)
- `--font-size-*`
- `--line-height-*`
- `--space-*`
- `--border-radius-*`
- `--z-index-*`
- `--breakpoint-*`
- `--transition-*`
- `--header-height*`

### 2.3 Valid theme mechanisms
All of these are acceptable because the mechanism is product-owned:

```css
[data-theme='dark'] {
  --fill-background: var(--color-slate-900);
}

@media (prefers-color-scheme: dark) {
  :root {
    --fill-background: var(--color-slate-900);
  }
}
```

---

## 3. Interaction model

The system has two distinct interaction patterns. They must not be mixed without explicit justification.

### 3.1 Text-based interactions
Used for: links, inline actions, metadata actions, anchor text.
Token: `--text-interactive` and its states.

### 3.2 Fill-based interactions
Used for: buttons, toggles, controls, interactive surface backgrounds.
Token: `--fill-interactive` and its states.

---

## 4. State system

All interactive states must be explicit. Computed or implicit states are not allowed.

Required states for interactive tokens:
| State | Description |
|-------|-------------|
| `default` | base token (no suffix) |
| `hover` | cursor over element |
| `active` / `pressed` | element is being activated |
| `focus` | keyboard/programmatic focus |
| `disabled` | element is non-interactive |

State completeness rule: if any non-default state exists for a token, all states in the set must exist.

A state must be visible. If a state token has the same value as the default, another sign must show the state, such as a focus ring (`--border-interactive`). Write that in a comment on the token.

---

## 5. Surface model

These are the recommended surface levels. A project may add more levels when it needs them, for example a second elevated level, and documents each one.

| Token | Usage |
|-------|-------|
| `--fill-background` | App canvas, page background |
| `--fill-surface` | Cards, containers, panels |
| `--fill-elevated` | Modals, overlays, popovers |
| `--fill-overlay` | Backdrop overlays (semi-transparent) |

Surface order, from the lowest to the highest: `background`, `surface`, `elevated`. `overlay` covers the page behind a modal element.

### 5.1 Shadow and elevation

Two groups describe shadows. Use each for its own purpose.

| Group | Use | Example |
|-------|-----|---------|
| `--shadow-*` | Any shadow, with no order between the levels. A size scale. | A card, an input, a button |
| `--elevation-*` | A floating element, or any case where the order of the heights must be exact, as with z-index. | Menu, popover, drawer, dialog, toast |

- A higher `--elevation-{n}` means a higher element. Keep the order the same as the order of `--z-index-*`.
- An elevation token may refer to a shadow token. It adds the order, not a new value.
- Use `--shadow-*` for a decoration. Use `--elevation-*` when two floating elements must show which one is on top.

### 5.2 Z-index

Two groups describe stacking. Use each for its own purpose.

| Group | Use | Example |
|-------|-----|---------|
| `--z-index-{n}` and `--z-index-max` | Numbers. The order of elements inside one layer, and a last resort. | A badge above an image, an item over its neighbour |
| `--z-index-{layer}` | Names. The layers of the page. | `dropdown`, `sticky`, `fixed`, `backdrop`, `modal`, `tooltip` |

- Every named layer is above every number. Only `max` is above the named layers.
- Keep the order of the named layers the same as the order of `--elevation-*`.
- Do not write a z-index number in UI code. Use a number token or a named layer.
- Use `max` only with a comment that gives the reason.

---

## 6. System colors

System colors are strictly semantic — functional feedback only.

| Color | Allowed usage |
|-------|---------------|
| `success` | Success states, confirmation feedback |
| `warning` | Warnings, caution states |
| `danger` | Errors, destructive actions, failure states |
| `info` | Informational states |

Forbidden: decorative use of the system colors.

A brand, accent, or decorative colour is not a system colour. A project that needs one adds its own semantic tokens, for example `--fill-accent` and `--text-accent`. This is an extension, not a violation.

---

## 7. Typography system

Typography is role-based, not value-based. Direct px/rem values in UI code are forbidden.

### 7.1 Font roles
- `--font-primary` → body text, default content
- `--font-secondary` → headings, emphasis (must not be used for body content)
- `--font-mono` → code, monospace content

### 7.2 Font size: scale and roles

Two groups describe sizes, like `--shadow-*` and `--elevation-*`. Both approaches are valid. A project may use one or both.

| Group | Names | Use |
|-------|-------|-----|
| Scale | `--font-size-xs`, `-sm`, `-md`, `-lg`, `-xl`, `-2xl` | Base sizes with no UI meaning |
| Roles | `--font-size-{role}` | A UI meaning: caption, body, label, title, heading, display |

A role does one of two things:
- It uses a base size: `--font-size-body: var(--font-size-md)`.
- It makes a subclass: a role with its own size name, such as `--font-size-body-md`, `--font-size-heading-h1`, or `--font-size-display-2xl`. The subclass may also use a base size.

`examples/tokens/typography.css` uses subclasses. The table below shows roles without subclasses. The same two groups apply to line height and weight.

#### Example: roles without subclasses
| Token | Approx size | Usage |
|-------|-------------|-------|
| `--font-size-caption` | 12px | Metadata, hints, timestamps |
| `--font-size-body` | 14px | Default content |
| `--font-size-body-lg` | 16px | Emphasized body |
| `--font-size-label` | 18px | Logo label, aside headings, small titles |
| `--font-size-title` | 20px | Section-level headings |
| `--font-size-subheading` | 22px | Card titles, lead body |
| `--font-size-heading` | 24px | Page-level headings |
| `--font-size-content-heading` | 28px | Article h1 |
| `--font-size-display` | 32px | Hero/marketing text |
| `--font-size-hero` | 48px | Hero h1 on desktop |

New size roles are allowed when they have clear semantic meaning and a distinct UI role not covered by existing tokens. Never add numeric sizes (`--font-size-13`, `--font-size-22px`) — only semantic roles with names that describe their purpose.

### 7.3 Line height roles
- `--line-height-tight` (1.2) → headings, display text
- `--line-height-normal` (1.5) → body content
- `--line-height-relaxed` (1.7) → captions, metadata

### 7.4 Typography pairing matrix

| Role | Font | Size | Line height |
|------|------|------|-------------|
| Caption | primary | caption | relaxed |
| Body | primary | body | normal |
| Body Large | primary | body-lg | normal |
| Label | secondary | label | tight |
| Title | secondary | title | tight |
| Subheading | secondary | subheading | tight |
| Heading | secondary | heading | tight |
| Content Heading | secondary | content-heading | tight |
| Display | secondary | display | tight |
| Hero | secondary | hero | tight |

Typography is theme-agnostic. Theme variants may affect color and contrast, but should not change font size, line height, or font family.

---

## 8. Spacing system

Compact scale with fractional values for fine control. The scale is defined in the token source.

Valid spacing values are the tokens defined in `--space-*`. A project may add a step when it needs one. The new step follows the scale pattern and is documented. Do not use ad-hoc numeric values in UI code.

Naming: `--space-{n}` where n is a numeric suffix matching the scale (e.g., `--space-4` = 1rem).

---

## 9. Design decision rules

### When adding tokens
- Reuse existing semantic tokens wherever possible
- Prefer extension over creation
- Preserve naming consistency with existing tokens
- Check for value/intent duplication before creating

### When removing tokens
- Always grep for usages first
- Provide a migration path (replacement token or explicit removal with reason)
- Update documentation

### Never do
- Use `--color-*` palette tokens directly in UI files
- Create two tokens with overlapping semantic meaning
- Break role-based structure (e.g., `--text-size-13`, `--blue-button-bg`)
- Add raw hex values to semantic layer without palette equivalent
- If theme variants exist, leave semantic overrides inconsistent across variants

---

## 10. Compatibility requirements

Every new token must satisfy all four checks:

1. **Semantic clarity** — the name alone communicates what it means in the UI
2. **Layer correctness** — palette in palette, semantic in semantic
3. **No duplication** — no existing token serves the same purpose
4. **Theme-agnostic behavior** — layout tokens do not vary by theme
