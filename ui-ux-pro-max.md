---
description: Generate UI/UX design systems, component recommendations, and accessibility checks using the global ui-ux-pro-max skill
---

# UI UX Pro Max (`/ui-ux-pro-max`)

1. Read `~/.gemini/config/skills/ui-ux-pro-max/SKILL.md`.
2. Detect the project's stack from `package.json` or project files (never guess a stack).
3. Run the bundled Python search script from `~/.gemini/config/skills/ui-ux-pro-max/scripts/search.py`:
   - For a new page/system: `python "~/.gemini/config/skills/ui-ux-pro-max/scripts/search.py" "<product> <industry> <keywords>" --design-system`
   - For a targeted concern: `python "~/.gemini/config/skills/ui-ux-pro-max/scripts/search.py" "<query>" --domain <ux|style|color|typography|chart|icons|product|react|web>`
   - For stack-specific tips: `python "~/.gemini/config/skills/ui-ux-pro-max/scripts/search.py" "<query>" --stack <stack>`
4. Follow all user global rules in `~/.gemini/GEMINI.md` (including pre-execution change preview and no browser/DOM inspection unless explicitly requested).
