# Writing Skills — Exercises

## Exercise 1: Write a Component Generator Skill

**Task:** Create a skill that generates a new UI component with a specific structure. The skill should: create a component file, a test file, and an index barrel export. The description should trigger when someone says "create a component" or "new component."

**Validation:**
- [ ] Frontmatter has `name` and a specific `description`
- [ ] Instructions include numbered steps with tool references
- [ ] At least one example showing input (component name) and output (files created)
- [ ] Saved to the correct skills directory

**Hints:**
1. Start with the description: "Create a new UI component with test file and barrel export"
2. Steps: Read existing components for conventions → Write component → Write test → Update index
3. Add a guard rail: "Never overwrite an existing component without asking"

---

## Exercise 2: Improve a Vague Skill

**Task:** Here's a poorly written skill. Rewrite it to be effective:

```markdown
---
name: helper
description: "Helps with stuff"
---
# Helper
Do what the user asks. Make it good.
```

Rewrite the description to be specific, add structured steps, tool guidance, examples, and guard rails.

**Validation:**
- [ ] Description specifies a concrete task domain
- [ ] Body has 3+ numbered steps
- [ ] Each step references a specific tool
- [ ] At least one example with input/output
- [ ] At least one guard rail

**Hints:**
1. Pick a domain: "stuff" could be "database migrations" or "API documentation"
2. Replace "do what the user asks" with step-by-step instructions
3. "Make it good" → define what "good" means (passes lint, has tests, follows naming)

---

## Exercise 3: Cross-Platform Skill

**Task:** Write a skill that works in both Cursor and Claude Code. Save it to both locations. Test it in whichever tool you have available. Document any differences you discover in how the two tools handle the skill.

**Validation:**
- [ ] SKILL.md saved to both `~/.cursor/skills/<name>/` and `~/.claude/skills/<name>/`
- [ ] Content is identical in both locations
- [ ] Tested in at least one tool
- [ ] Notes on any behavioral differences

**Hints:**
1. The SKILL.md format is identical — just copy the file
2. Tool names differ slightly — Cursor has no Subagent tool
3. Test the same prompt in both and compare which steps the agent follows

---

## Exercise 4: Skill with Dynamic Discovery

**Task:** Write a skill that doesn't hardcode file paths. Instead, it instructs the agent to discover the project structure first (using Search or Read), then adapt its behavior. For example: "Find the test directory convention, then create tests in the same style."

**Validation:**
- [ ] Step 1 is a discovery step (Search/Read to find project conventions)
- [ ] Subsequent steps reference discovered paths, not hardcoded ones
- [ ] Includes a fallback for when discovery finds nothing
- [ ] Tested on at least one project

**Hints:**
1. Start with: "Search for existing test files to determine the project's test convention"
2. Add: "If no tests exist, use `__tests__/` as the default directory"
3. This makes the skill portable across different project structures
