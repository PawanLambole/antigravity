---
description: Run Impeccable deterministic AI-slop and UI quality detector on source files or directories
---

# Impeccable Detect (`/impeccable-detect`)

Run the bundled deterministic detector on a target file or directory (no browser required for source scans):

```powershell
C:\Users\ADMIN10\.gemini\config\plugins\impeccable\skills\impeccable\scripts\impeccable.cmd detect <target-path>
```

Useful flags:
- `--json <target-path>` for machine-readable output
- `--list-rules` to list all 62 deterministic rules
- `--report-unused-ignores <target-path>` to catch stale disable comments
