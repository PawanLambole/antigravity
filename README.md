# Antigravity Rules & Workflows

A centralized repository containing global rules, guidelines, invariants, and operational workflows for **Google Antigravity (AGY)** agents.

---

## 📋 Overview

This repository standardizes agent behavior across projects and workspaces. It contains:
- **Global Rules (`GEMINI.md`)**: Enforced invariants ensuring production readiness, zero mock data contamination, living project analysis, environment template sanitization, and pre-execution previews.
- **Workflows (`*.md`)**: Reusable procedural runbooks for comprehensive architecture audits, functional verification, and project onboarding.

---

## 🛡️ Global Rules (`GEMINI.md`)

The `GEMINI.md` file defines the core global invariants governing every session:

1. **Zero Mock Data Invariant**:
   - Strict prohibition against introducing or relying on fake data or mock stubs.
   - All code must integrate with real production APIs and databases, using clean empty states with loading indicators.
2. **Initial Mock Data Detection & Inquiry Protocol**:
   - Proactive scanning of new repositories for existing mock data, immediately prompting the user before writing code.
3. **Strict Dummy Values in Environment Templates (`.env.example`)**:
   - Sanitized generic dummy values only; zero real secrets, live project URLs, or production keys.
4. **Living Project Analysis & Fast-Context Execution Protocol**:
   - Mandatory maintenance of `PROJECT_ANALYSIS.md` at the root of every project.
5. **Pre-Execution Change Preview Protocol**:
   - Mandatory concise summary (Target Files, What Will Change, Purpose) before modifying any disk files.

---

## 🚀 Workflows Catalog

| File | Purpose | Description |
| :--- | :--- | :--- |
| **`projectinformation.md`** | Project Onboarding | Step-by-step workflow to inspect a project and produce a consolidated `PROJECT_CONTEXT.md`. |
| **`projectinformationarchitecture.md`** | Architecture Blueprint | Deep dive into architecture, tech stack, folder structure, key modules, and user roles. |
| **`projectknowledgearchitectureanalysis.md`** | Architecture Discovery | Complete codebase scan prior to feature development or refactoring. |
| **`projectknowledgeandarchitectureanalysis.md`** | Architecture Analysis (v1) | Alternate analysis prompt for comprehensive system comprehension. |
| **`projectauditproductionreadiness.md`** | Production Audit | Verifies feature completeness, tests end-to-end workflows, validates CRUD/APIs, and checks production readiness. |
| **`projectauditandproductionreadiness.md`** | Production Audit (v1) | Feature and workflow audit guidelines for multi-role platforms. |
| **`projectfunctionalverification.md`** | Functional Verification | Exhaustive verification across Admin, Agent, and Customer workflows to identify broken or missing functionality. |
| **`impeccable.md`** | Impeccable Router | Context-aware router for all 24 `impeccable` UI/UX design commands (`/impeccable`). |
| **`impeccable-*.md`** | Impeccable Shortcuts | Direct slash workflows: `init`, `document`, `shape`, `critique`, `audit`, `polish`, `harden`, `bolder`, `quieter`, `detect`. |
| **`ui-ux-pro-max.md`** | UI UX Pro Max | Runs the `ui-ux-pro-max` design-system generator and UX search catalogs (`/ui-ux-pro-max`). |

---

## 🧠 Global Skills (`skills/`)

- **`skills/ui-ux-pro-max/`**: Bundles [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) (`SKILL.md`, `data/`, `references/`, `scripts/search.py`) for UI/UX design-system generation, color/font pairings, and accessibility checks across projects.

---

## 🎨 Impeccable Plugin (`plugins/impeccable/`)

This repo also bundles the [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) Antigravity integration as a global plugin:

- **`plugins/impeccable/plugin.json`**: Plugin manifest.
- **`plugins/impeccable/rules/AGENTS.md`**: Always-on UI/frontend design rules (modes, craft floor, contrast/typography/spacing, and anti-slop bans). Kept in a separate plugin file so `GEMINI.md` stays within Antigravity's 24 KB per-file rule cap. **User rules in `GEMINI.md` always take precedence** on any conflict (including zero mock data, pre-execution change preview, and the browser/DOM inspection restriction unless explicitly requested).
- **`plugins/impeccable/skills/impeccable/`**: Full `impeccable` skill (`SKILL.md`, `reference/` playbooks, `scripts/impeccable.cmd`, `scripts/impeccable`, and `data/`).

---

## ⚙️ Apply This Exact Setup on Another PC

### Quick Setup (Clone & Install Everything)

**Windows (PowerShell):**
```powershell
# 1. Clone this repository
git clone https://github.com/PawanLambole/antigravity.git "$env:TEMP\antigravity-setup"
Set-Location "$env:TEMP\antigravity-setup"

# 2. Install Global Rules (GEMINI.md)
New-Item -ItemType Directory -Force "$HOME\.gemini" | Out-Null
Copy-Item .\GEMINI.md "$HOME\.gemini\GEMINI.md" -Force

# 3. Install Impeccable Plugin (rules + skill + scripts)
New-Item -ItemType Directory -Force "$HOME\.gemini\config\plugins\impeccable" | Out-Null
Copy-Item .\plugins\impeccable\* "$HOME\.gemini\config\plugins\impeccable\" -Recurse -Force

# 4. Install Global Skills (ui-ux-pro-max)
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
Copy-Item .\skills\* "$HOME\.gemini\config\skills\" -Recurse -Force

# 5. Install Global Workflows (all workflow .md files, excluding repo docs)
New-Item -ItemType Directory -Force "$HOME\.gemini\config\global_workflows" | Out-Null
Get-ChildItem -Filter *.md | Where-Object {
  $_.Name -notin @("README.md", "GEMINI.md", "PROJECT_ANALYSIS.md")
} | Copy-Item -Destination "$HOME\.gemini\config\global_workflows\" -Force
```

**Linux / macOS:**
```bash
# 1. Clone this repository
git clone https://github.com/PawanLambole/antigravity.git /tmp/antigravity-setup
cd /tmp/antigravity-setup

# 2. Install Global Rules (GEMINI.md)
mkdir -p ~/.gemini
cp GEMINI.md ~/.gemini/GEMINI.md

# 3. Install Impeccable Plugin (rules + skill + scripts)
mkdir -p ~/.gemini/config/plugins/impeccable
cp -r plugins/impeccable/* ~/.gemini/config/plugins/impeccable/

# 4. Install Global Skills (ui-ux-pro-max)
mkdir -p ~/.gemini/config/skills
cp -r skills/* ~/.gemini/config/skills/

# 5. Install Global Workflows (all workflow .md files, excluding repo docs)
mkdir -p ~/.gemini/config/global_workflows
for f in *.md; do
  case "$f" in
    README.md|GEMINI.md|PROJECT_ANALYSIS.md) ;;
    *) cp "$f" ~/.gemini/config/global_workflows/ ;;
  esac
done
```

### Verify Installation

Reload Antigravity, then run the detector check to confirm the `impeccable` launcher works:

```powershell
# Windows (PowerShell)
& "$HOME\.gemini\config\plugins\impeccable\skills\impeccable\scripts\impeccable.cmd" detect --list-rules
```

```bash
# Linux / macOS
~/.gemini/config/plugins/impeccable/skills/impeccable/scripts/impeccable detect --list-rules
```

### Using the Rules & Workflows
- **Rules:** Active automatically (`GEMINI.md` for global invariants; `plugins/impeccable/rules/AGENTS.md` for UI/frontend craft).
- **Workflows:** Invoke `/impeccable` for a context-aware menu, `/impeccable <command> <target>` for any of the 24 commands, or direct shortcuts like `/impeccable-init`, `/impeccable-shape`, `/impeccable-critique`, `/impeccable-audit`, `/impeccable-polish`, `/impeccable-harden`, `/impeccable-bolder`, `/impeccable-quieter`, and `/impeccable-detect`.
