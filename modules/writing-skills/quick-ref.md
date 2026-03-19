# Writing Skills — Quick Reference

## SKILL.md Template

```markdown
---
name: my-skill-name
description: "Specific trigger description — when and why the agent should use this skill."
---

# Skill Title

## Context
What this skill does and when to use it.

## Steps
1. Read ... (Read tool)
2. Search for ... (Search tool)
3. Create ... (Write tool)
4. Run ... (Shell tool)

## Rules
- NEVER ...
- ALWAYS ...

## Example
**User says:** "..."
**Agent does:** ...
```

## Decision Tree: Where Should My Skill Live?

| Use case | Location |
|----------|----------|
| All projects | Global: `~/.cursor/skills/` or `~/.claude/skills/` |
| One repo only | Project: `.cursor/skills/` or `.claude/skills/` in repo |
| Cursor | `.cursor/skills/` |
| Claude Code | `.claude/skills/` |

## Skill Directories

| Scope | Cursor | Claude Code |
|-------|--------|-------------|
| Global | `~/.cursor/skills/<name>/SKILL.md` | `~/.claude/skills/<name>/SKILL.md` |
| Project | `.cursor/skills/<name>/SKILL.md` | `.claude/skills/<name>/SKILL.md` |

## Description Patterns

| Pattern | Example |
|---------|---------|
| Task-focused | "Generate unit tests for React components using Vitest" |
| Trigger-focused | "Use when creating API endpoints or adding routes" |
| Combined | "Create Playwright E2E tests. Use when testing UI flows or writing integration tests." |

## Instruction Quality Checklist

| Check | Good | Bad |
|-------|------|-----|
| Steps | Numbered with tool names | Vague paragraphs |
| Actions | "Read src/config.ts" | "Look at the config" |
| Guard rails | "NEVER delete without asking" | (none) |
| Examples | Input → Output | (none) |
| Fallbacks | "If not found, create default" | (assumes happy path) |

## Common Tools to Reference

| Tool | When to Use |
|------|------------|
| Read | Discover project structure, read config files |
| Search | Find all files matching a pattern |
| Write | Create new files |
| Edit | Modify existing files (safer than Write) |
| Shell | Run tests, linters, build commands |

## Testing Checklist

1. Save SKILL.md to correct directory
2. Start a **new** session (skills load on startup)
3. Give a prompt matching the description
4. Verify the agent activated the skill
5. Check it followed all steps in order
6. Iterate on description and instructions
