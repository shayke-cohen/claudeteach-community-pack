# Claude Code — AI-Powered Coding from the Terminal

<!-- hint:slides topic="Claude Code: terminal-based AI coding assistant, conversation modes, CLAUDE.md, built-in tools, git integration" slides="5" -->

## What is Claude Code?

Claude Code is an agentic coding tool from Anthropic that lives in your terminal. You give it a task in plain English, and it reads your codebase, edits files, runs commands, and iterates — all while you stay in control. Think of it as a senior engineer pair that never gets tired.

Unlike chat-based AI assistants, Claude Code operates directly on your file system. It can read files, write changes, execute shell commands, search code, and manage git — without leaving the terminal.

## Installation

```bash
npm install -g @anthropic-ai/claude-code
```

You need an Anthropic API key. Set it in your environment:

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

Then launch from any project directory:

```bash
cd my-project
claude
```

## Core Concepts

### The Conversation Loop

Claude Code runs an interactive REPL. You type a message, Claude thinks, uses tools, and responds. The conversation persists so Claude remembers prior context.

```mermaid
flowchart LR
    You[You] -->|prompt| Claude[Claude Code]
    Claude -->|Read| FS[File System]
    Claude -->|Edit| FS
    Claude -->|Shell| Term[Terminal]
    Claude -->|Search| FS
    Claude -->|response| You
```

```
You: "Add input validation to the signup form"
Claude: [reads form code] → [writes validation logic] → [runs tests] → "Done. Added..."
```

### Built-in Tools

Claude Code has access to a set of tools it uses autonomously:

| Tool | What It Does |
|------|-------------|
| **Read** | Read file contents |
| **Write** | Create or overwrite files |
| **Edit** | Make targeted string replacements in files |
| **Shell** | Run terminal commands (build, test, git, etc.) |
| **Search** | Grep/glob across the codebase |
| **Subagent** | Spawn sub-tasks for parallel work |

You don't call these tools directly — Claude decides when to use them based on your request.

### Conversation Modes

Claude Code supports different modes for different tasks:

- **Code mode** (default) — full read/write access, can edit files and run commands
- **Plan mode** — read-only exploration, Claude proposes a plan without making changes
- **Ask mode** — read-only Q&A about the codebase

Switch modes in conversation by typing `/plan`, `/code`, or pressing Escape.

## Memory and CLAUDE.md

Claude Code reads a `CLAUDE.md` file at the root of your project for persistent instructions. This is your project's "memory" — coding conventions, architecture decisions, and rules that apply to every conversation.

```markdown
# CLAUDE.md
## Project Overview
This is a React app using TypeScript and Tailwind.

## Conventions
- Use functional components with hooks
- Tests go next to source files as *.test.ts
- Never use any — always type explicitly
```

Claude also reads `~/.claude/CLAUDE.md` for global preferences that apply across all projects.

## Working with Git

Claude Code integrates tightly with git. It can:

- Stage and commit changes with meaningful messages
- Create branches
- Read diffs and log history
- Create pull requests (via `gh` CLI)

A typical workflow:

```bash
claude
> "Create a feature branch, implement dark mode, write tests, and commit"
```

Claude will create the branch, make changes across files, run tests, and commit — all in one flow.

## Multi-File Edits

One of Claude Code's strengths is editing multiple files in a single task. It reads the relevant files, plans the changes, and applies them coherently:

```
You: "Rename the User model to Account everywhere"
Claude: [searches for all references] → [edits model, controllers, tests, migrations] → "Updated 14 files"
```

## Effective Usage Tips

1. **Be specific** — "Add email validation that rejects disposable domains" beats "fix the form"
2. **Give context** — "The auth module uses JWT tokens stored in httpOnly cookies" helps Claude make better decisions
3. **Use CLAUDE.md** — Put recurring instructions there instead of repeating them
4. **Start with plan mode** — For complex tasks, ask Claude to plan first, review it, then switch to code mode
5. **Review diffs** — Claude shows what it changed. Read the diffs before accepting
6. **Iterate** — If the first attempt isn't right, give feedback. Claude learns from the conversation

## Common Commands

```bash
claude                    # Start interactive session
claude -p "do X"          # One-shot: run a prompt and exit
claude --model sonnet     # Choose a specific model
claude --resume           # Resume the last conversation
claude /clear             # Clear conversation history
claude /cost              # Show token usage and cost
```

## Best Practices

1. **One task per conversation** — Keep conversations focused for better results
2. **Trust but verify** — Let Claude run tests to validate its own changes
3. **Use git** — Always work on a branch so you can revert if needed
4. **Read the output** — Claude explains what it did and why
5. **Combine with CI** — Claude Code works well in automated pipelines with `claude -p`
