# Token Conventions

> The groups below are the architecture. The token names inside a group are the recommended default. A project may add groups and tokens that follow the same pattern. See "How strict each rule is" in `architecture-rules.md`.

## Naming pattern

```css
--{category}-{role}[-{state}]
```

Every token name must be readable without seeing its value. The name is the contract.

---

## Categories

| Category | Layer | Usage | Example |
|----------|-------|-------|---------|
| `color` | Palette | Raw color values only | `--color-blue`, `--color-gray-500` |
| `fill` | Semantic | Backgrounds, surfaces, interactive fills | `--fill-background`, `--fill-interactive` |
| `text` | Semantic | Typography colors | `--text-primary`, `--text-muted` |
| `border` | Semantic | Stroke colors | `--border-base`, `--border-interactive` |
| `shadow` | Semantic | Any shadow, as a size scale | `--shadow-sm`, `--shadow-lg` |
| `elevation` | Semantic | The shadow of a floating element, in ordered levels like z-index | `--elevation-1`, `--elevation-4` |
| `font` | Layout | Font family roles | `--font-primary`, `--font-mono` |
| `font-size` | Layout | Typography scale | `--font-size-body`, `--font-size-heading` |
| `line-height` | Layout | Line height scale | `--line-height-tight`, `--line-height-normal` |
| `space` | Layout | Spacing scale | `--space-4`, `--space-12` |
| `border-radius` | Layout | Radius scale | `--border-radius-sm`, `--border-radius-full` |
| `z-index` | Layout | Stacking order | `--z-index-modal`, `--z-index-dropdown` |
| `breakpoint` | Layout | Responsive breakpoints | `--breakpoint-md`, `--breakpoint-xl` |
| `transition` | Layout | Animation easing | `--transition-default` |

---

## State suffixes

Appended to interactive tokens. All states in the set must exist if any one of them exists.

| Suffix | When | Example |
|--------|------|---------|
| *(none)* | Default state | `--fill-interactive` |
| `-hover` | Cursor over element | `--fill-interactive-hover` |
| `-active` or `-pressed` | Being activated | `--fill-interactive-active` |
| `-focus` | Keyboard/programmatic focus | `--fill-interactive-focus` |
| `-disabled` | Non-interactive | `--fill-interactive-disabled` |

---

## Palette naming patterns

```css
--color-{name}              /* single value: --color-white, --color-black */
--color-{name}-{variant}    /* dark/light variant: --color-blue-dark */
--color-{name}-{step}       /* scale step: --color-gray-100, --color-gray-900 */
```

A translucent value, such as an overlay or a scrim, is a palette value too. Give it a palette token with an alpha (`--color-black-alpha-50`) and let the semantic token (`--fill-overlay`) refer to it. Do not write `rgb(0 0 0 / 0.5)` in a semantic token.

Scale steps follow conventional increments: 50, 100, 200, 300, 400, 500, 600, 700, 800, 900.

---

## Semantic naming patterns

### Surfaces (3 levels max)
```css
--fill-background   /* page canvas */
--fill-surface      /* cards, containers */
--fill-elevated     /* modals, overlays */
--fill-overlay      /* semi-transparent backdrop */
```

### Text roles
```css
--text-primary      /* main content */
--text-secondary    /* supporting content */
--text-muted        /* de-emphasized content */
--text-disabled     /* non-interactive */
--text-interactive  /* links, inline actions */
--text-{state}      /* system: success, warning, danger, info */
```

### Border roles
```css
--border-base         /* default strokes */
--border-strong       /* emphasized strokes */
--border-subtle       /* quiet dividers */
--border-interactive  /* focused/active borders and the focus ring */
--border-{state}      /* system: success, warning, danger */
```

### System colors pattern
```css
--{category}-success  /* confirmation, positive feedback */
--{category}-warning  /* caution, non-critical issue */
--{category}-danger   /* error, destructive, critical */
--{category}-info     /* informational, neutral notice */
```
Where `{category}` is `fill`, `text`, or `border`.

---

## Typography naming patterns

Font roles (semantic, not family names):
```css
--font-primary    /* body text, default content */
--font-secondary  /* headings, emphasis */
--font-mono       /* code, monospace */
```

Font size has two groups. The scale (`--font-size-sm`, `-md`, `-lg`) names base sizes. The roles name a UI meaning and use a base size or a subclass of the role (`--font-size-body-md`, `--font-size-heading-h1`). Both approaches are valid.

Font size roles (semantic, not values):
```css
--font-size-caption   /* smallest: hints, timestamps, metadata */
--font-size-body      /* default content text */
--font-size-body-lg   /* emphasized body */
--font-size-title     /* section headings */
--font-size-heading   /* page headings */
--font-size-display   /* hero, marketing */
```

New roles can be added when a UI need arises that isn't covered by existing roles. Never use numeric sizes (`--font-size-13`) — only semantic names.

Line height roles:
```css
--line-height-tight    /* headings, display */
--line-height-normal   /* body text */
--line-height-relaxed  /* captions, metadata */
```

---

## Layout naming patterns

### Spacing
```css
--space-{n}   /* where n is a numeric scale value */
/* e.g.: --space-1 (0.25rem), --space-4 (1rem), --space-8 (2rem) */
```

Common scale steps: 1, 2, 3, 4, 5, 6, 8, 10, 12, 16, 20, 24, 32, 40, 48, 64.

### Radius
```css
--border-radius-sm    /* small: inputs, tags */
--border-radius-md    /* medium: buttons, cards */
--border-radius-lg    /* large: modals, panels */
--border-radius-full  /* pill/circle */
```

### Z-index
```css
/* Numeric levels for compositing within a layer */
--z-index-0 through --z-index-5

/* Named levels for specific UI roles (the layers of the page) */
--z-index-dropdown   /* above every number token */
--z-index-sticky
--z-index-fixed
--z-index-backdrop
--z-index-modal
--z-index-tooltip
--z-index-max        /* 9999, last resort; add a comment that says why */
```

---

## Anti-patterns

| Anti-pattern | Why wrong | Correct |
|-------------|-----------|---------|
| `--blue-button-bg` | Role + element mixed, not semantic | `--fill-interactive` |
| `--font-size-13` | Numeric, not semantic | `--font-size-caption` |
| `--color-blue` in a component | Palette in UI | `--fill-interactive` or `--text-interactive` |
| `--button-primary-hover-bg` | Too specific, breaks abstraction | `--fill-interactive-hover` |
| `--space-7.5` | Fractional ad-hoc value | Use nearest scale step |
| Two tokens, same value, same meaning | Duplication | Merge to one token |
| `--text-gray` | Describes value, not meaning | `--text-muted` or `--text-secondary` |

---

## Common issues to check during audit

1. **Raw values in semantic layer** — `--text-primary: #1d1d1f` instead of `--text-primary: var(--color-gray-900)`. Flag as warning: works but breaks the palette→semantic mapping, making bulk color changes harder.

2. **Incomplete state sets** — `--fill-interactive-hover` exists but `--fill-interactive-focus` or `--fill-interactive-disabled` is missing. Flag as warning: breaks state consistency.

3. **Theme asymmetry** — token defined in light theme but absent from dark (or vice versa). Flag as violation: causes visual bugs in the missing theme.

4. **Orphaned documentation** — token documented but not in files, or in files but not documented. Flag as warning: causes confusion when extending the system.

5. **System colors used decoratively** — `--text-success` used for a green accent unrelated to a success state. Flag as violation: breaks semantic contract.

6. **Layer leakage** — `--color-blue` used directly in a component file. Flag as violation: bypasses the semantic layer entirely.
