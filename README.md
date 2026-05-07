# Design Skills for Claude Code

A collection of Claude Code skills focused on the product design process — from research and discovery to ideation, wireframing, and UX writing.

## What is a skill?

A **skill** is a reusable instruction file that extends Claude Code with specialized behavior. You activate a skill by typing `/skill-name` in Claude Code, and Claude immediately adopts the role and workflow defined in that skill — no copy-pasting prompts, no setup.

Skills live in `~/.claude/skills/skill-name/SKILL.md`. Claude Code loads them automatically at startup.

---

## Skills included

### `/ux-qualitative-analysis`
Analyzes UX qualitative research interviews and generates a complete strategic report. Processes plain-text transcripts, extracts key findings (critical moments, workarounds, friction points), and structures results for design decisions.

**Use when:** You have interview transcriptions and need to turn them into actionable design insights.

---

### `/figma-make-guidelines`
Generates a `styles.md` file formatted for Figma Make Kit, documenting a project's design system (colors, typography, components, spacing, shadows) so Figma AI can generate screens and components consistent with the brand.

**Use when:** You want Figma Make to generate UI that matches your design system.

---

### `/automotive-product-ideation`
Facilitates the ideation phase for automotive product design teams. Takes the user journey from the previous discovery phase, proposes a simplified user flow for the user story, and collects visual guidelines, components, and constraints before moving to wireframes.

**Use when:** You have a user journey ready and need to propose a user flow before wireframing.

> Works best after `/fase-entendimiento`.

---

### `/fase-entendimiento`
Conversational guide for the understanding phase of user stories, from the perspective of a Senior Product Designer. Receives a story from the PO, detects gaps in business/context/technical knowledge, formulates business/product/UX objectives, and prepares questions to map the current user journey — one step at a time.

**Use when:** You receive a user story from a PO and need to deepen understanding before designing solutions.

---

### `/ux-copywriter`
Senior UX copywriter specialized in product interfaces. Reviews, corrects, or creates UI copy for screens, flows, and wireframes. Delivers: current tone diagnosis, corrected copy by component (titles, CTAs, errors, empty states, loading), justification, and A/B versions when relevant.

**Use when:** You need to write or review copy for any product interface.

---

## Installation

### Option A — Manual (one skill)

1. Create the folder `~/.claude/skills/skill-name/`
2. Copy the `SKILL.md` file into it
3. Restart Claude Code

```bash
mkdir -p ~/.claude/skills/ux-qualitative-analysis
cp ux-qualitative-analysis/SKILL.md ~/.claude/skills/ux-qualitative-analysis/
```

### Option B — All skills at once

```bash
# From the root of this repo
for skill in */; do
  mkdir -p "$HOME/.claude/skills/$skill"
  cp -r "$skill" "$HOME/.claude/skills/"
done
```

Then restart Claude Code. Type `/` to see the skills listed.

---

## Skill structure

Each skill follows this format:

```
skill-name/
└── SKILL.md          ← required: frontmatter + instructions
└── references/       ← optional: supporting files the skill reads
    └── spec.md
```

`SKILL.md` frontmatter:

```yaml
---
name: skill-name
description: One-line description. Used by Claude to decide when to activate.
triggers:
  - "keyword"
  - "phrase that activates this skill"
---
```

---

## Contributing

To add a new skill:

1. Create a folder `your-skill-name/` with a `SKILL.md` inside
2. Add frontmatter with `name`, `description`, and `triggers`
3. Write the skill instructions in markdown
4. Open a PR

Skill naming: lowercase, hyphen-separated, verb-noun preferred (`ux-copywriter`, `fase-entendimiento`).

---

## License

MIT
