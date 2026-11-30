---
description: Impeccable design workflow router — run any of the 24 design/UX/audit/polish commands or show a context-aware menu
---

# Impeccable (`/impeccable`)

Use the installed `impeccable` skill at `C:\Users\ADMIN10\.gemini\config\plugins\impeccable\skills\impeccable\SKILL.md`.

## Steps
1. Read `C:\Users\ADMIN10\.gemini\config\plugins\impeccable\skills\impeccable\SKILL.md`.
2. Run context loading from the project root:
   `C:\Users\ADMIN10\.gemini\config\plugins\impeccable\skills\impeccable\scripts\impeccable.cmd context`
   (If the launcher is unavailable, read `PRODUCT.md` and `DESIGN.md` directly if present.)
3. Route based on the user's request:
   - **No argument:** Read `C:\Users\ADMIN10\.gemini\config\plugins\impeccable\skills\impeccable\reference\routing.md` and present its context-aware menu (do not auto-run a command).
   - **Named command** (e.g. `critique`, `audit`, `polish`, `bolder`, `quieter`, `shape`, `init`, `document`, `harden`, `typeset`, `layout`, `colorize`, `animate`, `delight`, `distill`, `clarify`, `adapt`, `optimize`, `onboard`, `extract`, `overdrive`): Read the matching `reference/<command>.md` playbook and follow it.
   - **General UI design request:** Follow `reference/new-work.md` (or incumbent refinement per `impeccable context`).
4. Before any UI edit, read `C:\Users\ADMIN10\.gemini\config\plugins\impeccable\skills\impeccable\reference\craft-floor.md` and follow all user global rules in `~/.gemini/GEMINI.md` (including pre-execution change preview and no browser/DOM inspection unless explicitly requested).
