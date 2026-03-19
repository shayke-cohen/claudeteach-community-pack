# Claude Code — Quick Reference

## Launch Commands

| Command | Description |
|---------|-------------|
| `claude` | Start interactive session in current directory |
| `claude -p "prompt"` | One-shot mode: run prompt, then exit |
| `claude --resume` | Resume the last conversation |
| `claude --model sonnet` | Use a specific model |

## In-Session Commands

| Command | Description |
|---------|-------------|
| `/plan` | Switch to plan mode (read-only) |
| `/code` | Switch to code mode (full access) |
| `/clear` | Clear conversation history |
| `/cost` | Show token usage and cost |
| Escape | Toggle between modes |

## Built-in Tools

| Tool | Purpose |
|------|---------|
| Read | Read file contents |
| Write | Create or overwrite a file |
| Edit | Targeted string replacement in a file |
| Shell | Run terminal commands |
| Search | Grep/glob across the codebase |
| Subagent | Spawn parallel sub-tasks |

## CLAUDE.md Locations

| Path | Scope |
|------|-------|
| `./CLAUDE.md` | Project-level (read from working directory) |
| `~/.claude/CLAUDE.md` | Global (applies to all projects) |

## Conversation Modes

| Mode | Can Read | Can Write | Can Run Commands |
|------|----------|-----------|-----------------|
| Code | Yes | Yes | Yes |
| Plan | Yes | No | No |
| Ask | Yes | No | No |

## Effective Prompting

| Do | Don't |
|----|-------|
| "Add email validation that rejects disposable domains" | "Fix the form" |
| "Rename getUserData to fetchUserProfile in all files" | "Rename that function" |
| "Run tests after making changes" | (assume it will test) |
| Start complex tasks in plan mode | Jump straight into large refactors |

## Workflow Pattern

```
1. Launch: cd project && claude
2. Plan:   /plan → describe task → review approach
3. Code:   /code → "implement the plan"
4. Test:   "run tests and fix failures"
5. Commit: "commit with a descriptive message"
```

## Decision Tree: Which Mode Should I Use?

```
Need to make changes?
├── Yes → Is it a big task?
│   ├── Yes → /plan first, review, then /code
│   └── No → /code directly
└── No → Do you want a structured analysis?
    ├── Yes → /plan
    └── No → Just ask (default mode)
```
