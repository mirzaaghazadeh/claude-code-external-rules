---
description: Show status of external AI IDE rules
allowed-tools: ["Read", "Bash", "Glob"]
---

# External Rules Status

Show current configuration and loaded rules.

## Steps

### 1. Check settings

Read `.claude/external-rules.local.md`. If missing, tell user to run `/external-rules` first.

### 2. Display status

Show which sources are enabled:

```
External Rules Status
=====================

Overall: ENABLED

Sources:
  [x] Cursor   - .cursor/rules/*.mdc
  [ ] Windsurf - .windsurfrules
  [x] Copilot  - .github/copilot-instructions.md
  [ ] Aider    - CONVENTIONS.md
```

### 3. List loaded files

For enabled sources, list actual files found:

```
Loaded Rules:
  - .cursor/rules/coding-standards.mdc
  - .github/copilot-instructions.md

Total: 2 rule files
```
