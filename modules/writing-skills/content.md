# Writing Skills for Claude and Cursor — Extend Your AI Agent

<!-- hint:slides topic="Writing SKILL.md files: frontmatter, trigger descriptions, structured instructions, Cursor vs Claude Code" slides="4" -->

## What Are Skills?

Skills are markdown files (`SKILL.md`) that teach an AI agent how to perform a specialized task. When a user's request matches a skill's description, the agent reads the skill file and follows its instructions. Skills turn a general-purpose AI into a domain expert.

Think of a skill as a recipe card for the AI: it says when to activate, what tools to use, and how to structure the work.

### How Skills Activate

```mermaid
flowchart LR
  A[User Query] --> B{Trigger Match?}
  B -->|Yes| C[Skill Loaded]
  B -->|No| D[Agent uses default behavior]
  C --> E[Agent Follows Instructions]
  E --> F[Output]
```

## Where Skills Live

### Cursor Skills

```
~/.cursor/skills/<skill-name>/SKILL.md     # Global — available in every project
.cursor/skills/<skill-name>/SKILL.md       # Project — available only in this repo
```

### Claude Code Skills

```
~/.claude/skills/<skill-name>/SKILL.md     # Global
.claude/skills/<skill-name>/SKILL.md       # Project
```

Both tools discover skills by scanning these directories. Global skills apply everywhere; project skills are scoped to the repo.

## Anatomy of a SKILL.md

Every skill has two parts: **frontmatter** (metadata) and **body** (instructions).

```markdown
---
name: my-skill
description: "One sentence that tells the agent WHEN to use this skill."
---

# My Skill — Title

Instructions for the agent go here.
```

### Frontmatter

| Field | Required | Purpose |
|-------|----------|---------|
| `name` | Yes | Unique identifier (kebab-case) |
| `description` | Yes | Trigger sentence — the agent reads this to decide if the skill matches |

The `description` is the most important field. It controls when the skill activates. Write it as a capability statement: "Do X when Y."

### Body

The body contains the actual instructions the agent follows. It's freeform markdown, but effective skills share a structure:

1. **Context** — What this skill is for and when to use it
2. **Steps** — Numbered procedure the agent follows
3. **Tool guidance** — Which tools to use and how
4. **Output format** — What the agent should produce
5. **Examples** — Sample inputs and expected outputs

## Writing Effective Trigger Descriptions

The description determines if the agent picks your skill. It should be:

- **Specific** — "Generate Playwright E2E tests for React components" (good)
- **Action-oriented** — "Use when the user asks to create tests" (good)
- **Not vague** — "Testing stuff" (bad — too broad, will match everything)

Multiple trigger patterns in one description:

```yaml
description: "Create and maintain API documentation. Use when generating OpenAPI specs, writing endpoint docs, or updating API references."
```

## Skill Instructions — Best Practices

### Be Prescriptive, Not Descriptive

```markdown
# Bad — describes what the skill does
This skill helps with database migrations.

# Good — tells the agent what to do
1. Read the current schema from prisma/schema.prisma
2. Compare with the user's requested changes
3. Generate a migration with `npx prisma migrate dev --name <change>`
4. Verify the migration SQL before applying
```

### Reference Specific Tools

```markdown
## Steps
1. Use the Read tool to read `src/components/` directory
2. Use Search to find all files importing the target component
3. Use Edit to update each import path
4. Use Shell to run `npm test` and verify nothing broke
```

### Include Guard Rails

```markdown
## Rules
- NEVER delete migration files — only create new ones
- ALWAYS run the linter after editing
- If tests fail, fix them before marking the task complete
```

### Provide Examples

```markdown
## Example

**User says:** "Add a /health endpoint"

**Agent should:**
1. Create `src/routes/health.ts` with a GET handler returning `{ status: "ok" }`
2. Register the route in `src/app.ts`
3. Add a test in `src/routes/health.test.ts`
4. Run tests to verify
```

## Cursor vs Claude Code Differences

| Aspect | Cursor | Claude Code |
|--------|--------|-------------|
| Skill path | `~/.cursor/skills/` or `.cursor/skills/` | `~/.claude/skills/` or `.claude/skills/` |
| Discovery | Auto-discovered from skills directories | Auto-discovered from skills directories |
| Activation | Agent reads description, matches to user intent | Agent reads description, matches to user intent |
| Tool names | Read, Write, Edit, Shell, etc. | Read, Write, Edit, Shell, Search, Subagent |
| Testing | Manual — try the skill in a conversation | Manual — try the skill in a conversation |

The skill format is identical. The main difference is the directory path and the available tools.

## Testing Your Skill

There's no automated test runner for skills. Test manually:

1. Write the skill and save it to the correct directory
2. Start a new conversation (skills are read on session start)
3. Give a prompt that should trigger the skill
4. Verify the agent picked up the skill and followed its instructions
5. Iterate on the description and instructions based on results

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Vague description | Be specific about when and why the skill activates |
| Instructions are suggestions | Use imperative verbs: "Read", "Create", "Run" |
| No examples | Add at least one input/output example |
| Too many responsibilities | Split into multiple focused skills |
| Hardcoded paths | Use relative paths or tell the agent to discover them |
