---
description: Configure which external AI IDE rules to import (Cursor, Windsurf, Copilot, Aider)
allowed-tools: ["Read", "Write", "Bash", "Glob", "AskUserQuestion"]
---

# External Rules Configuration

Configure which external AI IDE rules to import and use in Claude Code.

## Supported Sources

| Source | Location |
|--------|----------|
| Cursor | `.cursor/rules/*.mdc` |
| Windsurf | `.windsurfrules` |
| Copilot | `.github/copilot-instructions.md` |
| Aider | `CONVENTIONS.md` |

## Steps

### 1. Scan for available rules

Check which external rule files exist in this project:

```bash
ls -la .cursor/rules/*.mdc 2>/dev/null || echo "No Cursor rules"
ls -la .windsurfrules 2>/dev/null || echo "No Windsurf rules"
ls -la .github/copilot-instructions.md 2>/dev/null || echo "No Copilot rules"
ls -la CONVENTIONS.md 2>/dev/null || echo "No Aider conventions"
```

### 2. Ask user which sources to enable

Use AskUserQuestion with `multiSelect: true`. Only show sources that have files present.

Example:
```json
{
  "question": "Which external AI rules would you like to import?",
  "header": "Sources",
  "multiSelect": true,
  "options": [
    {"label": "Cursor", "description": "Import from .cursor/rules/*.mdc"},
    {"label": "Windsurf", "description": "Import from .windsurfrules"}
  ]
}
```

If no external rules found, tell user:
"No external AI IDE rules found. Create rules in `.cursor/rules/`, `.windsurfrules`, `.github/copilot-instructions.md`, or `CONVENTIONS.md`"

### 3. Create settings file

Create `.claude/external-rules.local.md`:

```markdown
---
enabled: true
cursor: true
windsurf: false
copilot: false
aider: false
---

# External Rules Configuration

Enabled sources will be imported into Claude Code context.
Run `/external-rules` to change settings.
```

### 4. Confirm

Tell user which sources were enabled and that rules will be included in future conversations.
