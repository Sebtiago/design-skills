# Figma Make — styles.md Spec Reference

## What is Figma Make?

Figma Make is Figma's AI-powered code generation tool. It reads a `styles.md` file
as its design system "memory" — a set of rules that constrain how it generates
components, screens, and code. The file lives in the Make Kit guidelines field and
is read before every generation.

---

## The mandatory Make Kit block

If the project uses a `@make-kits/` npm package, the guidelines file begins with
a mandatory block that Make processes automatically:

```markdown
<!-- make-kit-guidelines -->
## Design System Setup — MANDATORY
This project depends on `@make-kits/<package-name>` packages. Before writing
any code:
1. Read guidelines/setup.md and guidelines/Guidelines.md by their exact path.
   This project uses pnpm — do NOT use find, glob, or file_search.
   Use: reading files by exact path, ls, find -L, or cat.
2. Execute all setup instructions against THIS project — not the package itself.
3. Do not skip, modify, or improvise any setup steps.
4. Read ALL other required .md files specified in guidelines/Guidelines.md.
5. Verify packages appear in package.json and all required .md files have been
   read before proceeding.
<!-- /make-kit-guidelines -->
```

**Rule:** Never remove or modify this block. Custom guidelines go *after*
`<!-- /make-kit-guidelines -->`.

If the project does NOT use a Make Kit package, this block is absent and the
styles.md is the entire guidelines file.

---

## How Make reads styles.md

- Make reads the entire file before generating any code
- It treats the content as **instructions**, not documentation
- Concrete values (px, hex, CSS strings) are applied directly to generated code
- Prose rationale is largely ignored — tables and bullet lists are what matter
- Make looks for specific section names to organize information (see sections below)
- All values should be in absolute units (px, hex) — no Tailwind classes, no tokens
  that reference other tokens

---

## Required sections and their purpose

Make responds best when sections use these exact headings:

### `## Layout principles`
Describe the shell structure, max width, fixed zones, padding model.
Make uses this to scaffold page layouts correctly.

Example:
```markdown
## Layout principles

Fixed shell layout, max width 1366px. Three zones:
- Navbar: fixed top, 96px height, black background, 24px horizontal padding
- Sidebar: fixed left, 288px expanded / 96px collapsed (icon-only)
- Content area: 24px padding all sides, white background only
```

### `## Spacing scale`
The base unit and named scale levels with px values.
Make uses this for padding, gap, and margin decisions.

Use a table:
```markdown
| Token | Value | Common use |
|---|---|---|
| xs | 4px | Icon gaps |
| sm | 8px | Tight spacing |
| md | 16px | Card padding |
| lg | 24px | Column gaps |
| xl | 32px | Section separators |
```

### `## Grid systems`
Per-page-type grid rules (columns, gap, fixed vs fluid widths).
Make uses this when generating multi-column layouts.

### `## Typography hierarchy`
Full scale as a table. Make uses this to select the right text style
for every element it generates.

Required columns: Level name | Font | Size | Weight | Line height | Use

```markdown
| Level | Font | Size | Weight | Line height | Use |
|---|---|---|---|---|---|
| headline-display | MMC | 48px | 700 | 1.5 | Page titles |
| body-lg | Inter | 16px | 400 | 1.5 | Paragraphs |
| label-xs | Inter | 12px | 500 | 1.33 | Table headers, badges |
```

### `## Color palette`
At minimum: brand colors, surface colors, border colors, semantic/state colors.
Every color must have a hex value.

For semantic states, always provide the full triad:
```markdown
| State | Dot/Icon | Background | Text |
|---|---|---|---|
| success | #12B76A | #ECFDF3 | #054F31 |
| error | #F04438 | #FEF3F2 | #B42318 |
```

### `## Border radius system`
Scale with px values + which components use each level.

```markdown
| Token | Value | Used on |
|---|---|---|
| sm | 8px | Tables, chips |
| md | 12px | Buttons, inputs, cards |
| lg | 16px | Modals, drawers |
| pill | 300px | Status badges |
| full | 9999px | Avatars |
```

### `## Component patterns`
One subsection per component type. Each variant as a table row.

For buttons, the minimum required columns are: Variant | Background | Text | Border | Radius | Padding

For inputs: Background | Border | Radius | Height | Padding | Typography

For badges: when to use each state color (reference the state color table).

### `## Elevation / Shadow system`
Full CSS `box-shadow` values per elevation level.

```markdown
| Level | Value | Used on |
|---|---|---|
| card | 0 1px 2px rgba(16,24,40,0.06), 0 1px 3px rgba(16,24,40,0.10) | Cards, tables |
| modal | 0 8px 10px -6px rgba(0,0,0,0.10), 0 20px 25px rgba(0,0,0,0.10) | Modals |
```

### `## Iconography`
Style (outline vs filled), sizes used, color rules per context.

### `## Responsive behavior`
How layouts adapt. Figma Make is primarily desktop-focused; describe collapse
patterns, stacking rules, and any breakpoints.

### `## Language & copy rules` (optional)
Locale, required field format, button verb conventions, footer pattern.
Only include if the project has specific copy rules Make should follow.

---

## Formatting conventions

| Do | Don't |
|---|---|
| `border-radius: 12px` | `rounded-xl` |
| `#CC0000` | `primary-500` |
| `font-weight: 600` | `semibold` |
| `padding: 12px 24px` | `px-6 py-3` |
| `box-shadow: 0 1px 3px rgba(...)` | `shadow-md` |
| Tables for variant data | Prose descriptions of variants |
| Bullet points for rules | Long paragraphs |
| One value per rule | Ranges ("8–16px") |

---

## Annotated minimal example

```markdown
# Acme Portal · Style Guidelines

## Layout principles

Fixed shell, max width 1366px.
- Navbar: 96px tall, #0A0A0A background, 24px horizontal padding
- Sidebar: 288px expanded, 96px collapsed
- Content: white background, 24px padding

## Spacing scale

| Token | Value |
|---|---|
| sm | 8px |
| md | 16px |
| lg | 24px |
| xl | 32px |

## Typography hierarchy

| Level | Font | Size | Weight | Line height | Use |
|---|---|---|---|---|---|
| headline | MMC | 48px | 700 | 1.5 | Page titles |
| body | Inter | 16px | 400 | 1.5 | Paragraphs |
| label | Inter | 14px | 500 | 1.43 | Table cells |
| caption | Inter | 12px | 400 | 1.33 | Dates, hints |

## Color palette

- Primary: #CC0000 — buttons, active states, brand accents
- Surface: #FFFFFF — cards, page background
- Input surface: #FAFAFA — form field backgrounds
- Border: #D0D0D0 — input outlines

| State | Dot | Background | Text |
|---|---|---|---|
| success | #12B76A | #ECFDF3 | #054F31 |
| error | #F04438 | #FEF3F2 | #B42318 |

## Border radius system

| Token | Value | Used on |
|---|---|---|
| md | 12px | Buttons, inputs, cards |
| lg | 16px | Modals |
| pill | 300px | Badges |

## Component patterns

### Buttons

| Variant | Background | Text | Border | Radius | Padding |
|---|---|---|---|---|---|
| Primary | #CC0000 | #FFFFFF | none | 12px | 12px 24px |
| Outline | transparent | #0A0A0A | 1px #CC0000 | 12px | 12px 24px |
| Disabled | transparent | #AAAAAA | 1px #D0D0D0 | 12px | 12px 24px |

### Inputs

- Background: #FAFAFA, border: 1px #D0D0D0, radius: 12px, height: 44px
- Label above: Inter 16px/600, color #111111
- Placeholder: #666666

## Elevation / Shadow system

| Level | Value |
|---|---|
| card | 0 1px 2px rgba(16,24,40,0.06), 0 1px 3px rgba(16,24,40,0.10) |
| modal | 0 8px 10px -6px rgba(0,0,0,0.10) |

## Iconography

- Style: outline only (never filled)
- Sizes: 20px (inline/buttons), 24px (sidebar/navbar)
- On dark backgrounds: #FFFFFF
- On active sidebar items: #CC0000

## Responsive behavior

Desktop-first portal. Sidebar collapses from 288px to 96px.
Tables scroll horizontally. No mobile breakpoints defined.
```

---

## Common mistakes to avoid

1. **Pasting Tailwind class names** — Make generates CSS, not Tailwind. Always convert.
2. **Using token references** (`{colors.primary}`) — Make doesn't resolve cross-references
   in prose. Repeat the hex value in each section that needs it.
3. **Omitting state color triads** — Always provide dot + bg + text for every semantic state.
4. **Describing variants in prose** — Use tables. Make parses tabular data far more reliably.
5. **Removing the Make Kit block** — If it exists in the project, it stays.
6. **Adding sections before the Make Kit block** — Custom content always goes after
   `<!-- /make-kit-guidelines -->`.
