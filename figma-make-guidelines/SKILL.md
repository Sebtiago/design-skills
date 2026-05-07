---
name: figma-make-guidelines
description: >
  Generates a styles.md guidelines file formatted for Figma Make Kit, based on a project's
  design system. Use this skill whenever the user asks to generate Figma Make guidelines,
  create a styles.md for Figma Make, document a design system for Figma AI generation,
  or mentions phrases like "Figma Make", "Make Kit", "guidelines for Figma", "Add your own
  guidelines here", or "styles.md". Also trigger when the user pastes Figma Make's comment
  block (<!-- make-kit-guidelines -->) or asks to connect their design system to Figma's
  AI generation tools. Always use this skill before writing any styles.md file manually.
---

# Figma Make Guidelines Generator

Generates a `styles.md` file ready to paste into Figma Make Kit's guidelines section.
The output teaches Figma's AI ("Make") how to apply the project's design system when
generating components and screens.

Read `references/figma-make-spec.md` for the full structure and formatting rules
Figma Make expects before writing anything.

---

## Workflow

### Step 1 — Identify the design system source

Check what the user has provided. Accepted inputs (in order of preference):

1. **DESIGN.md** — structured token file (ideal — use directly)
2. **styles.md (previous version)** — update/improve it
3. **Figma file or exports** — extract tokens visually
4. **Tailwind config / tokens.json / CSS variables** — parse programmatically
5. **Screenshots or mockups** — extract from Tailwind classes and visual patterns
6. **Verbal description** — extract from conversation

If DESIGN.md is available (from the `design-md-creator` skill or uploaded), read it first —
the YAML frontmatter contains all tokens already structured.

---

### Step 2 — Extract the required information

From the design system source, gather:

**Layout**
- Max screen width, shell structure (navbar height, sidebar widths)
- Spacing base unit and scale (xs → section)
- Grid systems per page type (columns, gap, fixed vs. fluid)
- Content padding and gutter values

**Typography**
- Font families and their roles (title vs. body)
- Full scale: name, font, size (px), weight, line-height, use case
- At least 8–12 levels covering display, h1–h4, body, label, caption

**Colors**
- Brand/primary palette with hex values and usage rules
- Surface colors (backgrounds, card, input, table)
- Border colors
- Full state palette: success, warning, error, info + any custom states
- Each state's three tokens: dot color, light background, dark text

**Border radius**
- Scale (sm, md, lg, pill, full) with px values
- Which components use which radius

**Components**
- Buttons: all variants (primary, outline, ghost, link, disabled) with bg, text, border, radius, padding
- Input fields: bg, border, radius, height, padding, label/hint typography, placeholder color
- Cards: bg, border, radius, padding, shadow
- Badges/chips: sizes, shape, color usage pattern
- Navigation: navbar, sidebar (expanded + collapsed), tabs
- Data tables: header bg, row height, padding, divider color, action column style
- Modals and drawers: width, padding, radius, backdrop, shadow
- Any domain-specific components (stepper, breadcrumb, upload, checkbox, etc.)

**Elevation / Shadows**
- Levels with exact CSS box-shadow values and which components use them

**Iconography**
- Style (outline vs. filled), sizes, color rules per context

**Responsive behavior**
- Desktop vs. mobile behavior, sidebar collapse, grid stacking rules

**Language & copy rules** (if applicable)
- Language/locale, required field format, button verb style, footer pattern

---

### Step 3 — Write the styles.md

Structure the file following the Figma Make format (see `references/figma-make-spec.md`).

#### Output structure

```markdown
# [Project Name] · Style Guidelines

## Layout principles
## Spacing scale
## Grid systems
## Typography hierarchy
## Color palette
## Border radius system
## Component patterns
## Elevation / Shadow system
## Iconography
## Responsive behavior
## Language & copy rules   ← only if locale/copy rules exist
```

#### Key writing rules for Figma Make

1. **Be concrete, not abstract.** Figma Make reads this as instructions to generate code.
   Write values, not principles. "Cards use 12px border radius" not "cards feel soft".

2. **Use tables for systematic data.** Typography scales, color palettes, button variants,
   shadow levels — all go in markdown tables with explicit values.

3. **Name tokens and hex values together.** `primary (#CC0000)` so Make can match
   Figma variables to prose descriptions.

4. **Pixel values everywhere.** Never use relative units in guidelines.
   `gap: 24px` not `gap: gap-6`. Make generates CSS/code, not Tailwind.

5. **Specify ALL component variants explicitly.** Don't say "buttons have variants" —
   list each one with its exact visual properties in a table row.

6. **Rules over rationale.** Figma Make doesn't need to understand *why* — it needs
   to know *what*. Keep prose minimal; tables and bullet lists do the work.

7. **One truth per rule.** Don't repeat the same constraint in multiple sections.
   If border radius is defined in the "Border radius system" section, component
   sections just reference the scale name (e.g., "use `md` radius").

8. **State colors always as triads.** For every semantic state (success, error, etc.)
   provide: dot/icon color + background + text color. Make needs all three to render
   badges and alerts correctly.

---

### Step 4 — Validate before delivering

- [ ] Every color has a hex value
- [ ] Typography table has: font family, size (px), weight, line-height, use case
- [ ] All button variants are in a table (not prose)
- [ ] Border radius scale is explicit (token name + px value)
- [ ] Shadow values are full CSS `box-shadow` strings, not descriptions
- [ ] No Tailwind class names (convert all to px values)
- [ ] State colors have all three tokens (dot, bg, text)
- [ ] Component section covers at minimum: button, input, card, badge, navbar

---

### Step 5 — Deliver

Save as `styles.md` and present to the user.

Briefly note:
- Total component patterns documented
- Any values that were estimated (so the user can verify in Figma)
- How to install: "Paste the full content into Figma Make's guidelines field
  (the block that says 'Add your own guidelines here')"
- Tip: if the project uses a Make Kit package (`@make-kits/...`), the mandatory
  block at the top of the guidelines must be preserved — paste `styles.md`
  content *after* the `<!-- /make-kit-guidelines -->` closing tag.

---

## Extracting tokens from Tailwind classes (cheat sheet)

When input is HTML/JSX with Tailwind, convert classes to px:

| Tailwind class | px value |
|---|---|
| `text-xs` | 12px |
| `text-sm` | 14px |
| `text-base` | 16px |
| `text-xl` | 20px |
| `text-2xl` | 24px |
| `text-5xl` | 48px |
| `p-2` / `py-2` | 8px |
| `p-3` / `py-3` | 12px |
| `p-4` / `py-4` | 16px |
| `p-6` / `py-6` | 24px |
| `p-8` | 32px |
| `gap-1.5` | 6px |
| `gap-4` | 16px |
| `gap-6` | 24px |
| `h-11` | 44px |
| `h-16` | 64px |
| `h-24` | 96px |
| `w-72` | 288px |
| `w-96` | 384px |
| `rounded-lg` | 8px |
| `rounded-xl` | 12px |
| `rounded-2xl` | 16px |
| `rounded-[300px]` | 300px |
| `font-normal` | 400 |
| `font-medium` | 500 |
| `font-semibold` | 600 |
| `font-bold` | 700 |

---

## Reference files

- `references/figma-make-spec.md` — Full format spec for Figma Make styles.md:
  section structure, formatting conventions, what Make reads and how, the mandatory
  Make Kit block, and annotated examples. Read before writing any output.
