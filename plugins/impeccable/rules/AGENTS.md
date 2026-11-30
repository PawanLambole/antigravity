# Impeccable Design Rules

> **Precedence:** User global rules in `~/.gemini/GEMINI.md` ALWAYS take precedence over these rules (including zero mock data, pre-execution change preview/approval, and the prohibition on opening/inspecting the project in a browser, DOM, or DevTools unless explicitly requested).

**Scope:** Apply these rules when designing, building, critiquing, auditing, or refining frontend/UI or native mobile interfaces. Do not apply to backend-only or non-UI tasks.

## 1. Core Principles
- **The brief wins:** Honor pinned aesthetics, eras, materials, fonts, and palettes even if they conflict with a generic warning.
- **Scale ambition to the surface's mode:**
  - **Persuade** (landing pages, marketing, pricing): Bold, distinct point of view; design is the product.
  - **Operate** (dashboards, app UI, forms, settings, admin): Scanability, consistency, native expectations, and real usage scene outrank expression.
  - **Read** (docs, articles, guides): Structure for comprehension and comfortable reading.
  - **Experience** (portfolios, galleries, showcases): Let the artifact lead from the first viewport.
- **Refinement preserves; redesign replaces:** Refinements keep incumbent identity, behavior, and copy. Redesigns replace the old visual world cleanly rather than polishing a discarded look.
- **Finish the job:** Deliver complete, production-grade UI with real states (hover, disabled, loading, error, empty, keyboard focus) — never fake/mock datasets.

## 2. Craft Floor & Verification
- **Contrast:** Body and placeholder text >= 4.5:1; large text >= 3:1. On colored surfaces, tint secondary text from that hue or foreground — never generic gray.
- **Typography:** Body measure 65-75ch, display max 6rem, tracking floor `-0.04em`, balanced headings, clear scale and weight hierarchy.
- **Spacing & Depth:** Tight groups, generous separation, more space above a heading than below it. Shadows carry an offset and soft blur (no zero-offset colored halos).
- **Browser Surfaces:** Theme text selection, caret, custom scrollbars, focus rings, underline offset, and tabular numerals from the palette rather than leaving browser defaults.
- **Copy:** Controls name their action; errors name both the problem and the recovery.

## 3. Anti-Slop Refusals & Bans
Avoid these generic AI UI tells unless explicitly earned by the user's brief:
- **BAN — Eyebrow / kicker labels above headings:** Let headings carry their own weight without a small uppercase label above them.
- **Same-size card grids** (icon + heading + text) and **nested cards** inside cards.
- **Hero-metric templates** (big number + small label + supporting stats + accent) as default filler.
- **Section numbers** (`01 / 02 / 03`) unless sequence itself carries meaning.
- **Gradient text** (use weight or size for emphasis) and **glass/blur** as mere decoration.
- **One-sided box bars** (a border/pseudo-element down one side of a rounded box) — use a full border, tint, or leading icon/label.
- **Hard offset shadows** (`box-shadow: 4px 4px 0`) outside an explicitly neobrutalist aesthetic.
- **Emoji or Unicode glyphs** standing in for a consistent icon system.
- **System display fonts** (Impact, Arial Black, default platform sans) as the display voice of a custom-world page.
