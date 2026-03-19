# Writing Skills Walkthrough — Learn by Doing

## Introduction

<!-- hint:video youtube="tm94DULupNc" -->
<!-- hint:slides topic="What are AI agent skills and why write them" slides="3" -->

**Overview:** Skills extend AI agents (Claude Code and Cursor) with specialized capabilities. A skill is a SKILL.md file with a trigger description and structured instructions. Writing effective skills lets you codify repeatable workflows—from code generation patterns to debugging procedures—so the agent knows exactly when and how to help.

**What you'll learn:**
- Where skills live and how the description triggers them
- Frontmatter vs. body: the trigger mechanism
- Writing numbered steps with tool guidance and guard rails
- Adding examples for few-shot prompting
- Installing, testing, and debugging skills that don't trigger

**Resources for later:**
- Cursor Skills Documentation — https://docs.cursor.com/agent/skills
- Claude Code Documentation — https://docs.anthropic.com/en/docs/claude-code

---

## Before We Begin

**Question:** Have you ever given an AI agent the same instructions twice and gotten different results? What do you think makes instructions "sticky" or reusable? What would help the agent know *when* to apply them without you repeating yourself?

---

## Step 1: Explore Existing Skills

**Embed:** https://docs.cursor.com/agent/skills

<!-- hint:terminal -->

**Task:** Browse the skills directories on your machine. Check `~/.cursor/skills/` and `~/.claude/skills/` (if they exist). Pick one skill and read its SKILL.md file. Note the frontmatter and the instruction structure.

**Question:** What makes the description field different from the body? If the description said "Helps with code," would the agent know when to use it?

**Checkpoint:** The user has read at least one real skill file and can identify the frontmatter (name, description) vs. the body (instructions). They understand the description is the trigger mechanism.

---

## Step 2: Write Your First Skill — Frontmatter

<!-- hint:card type="concept" title="The description field is the trigger — it determines when your skill activates" -->

<!-- hint:terminal -->

**Task:** Choose a simple task you repeat often (e.g., "create a new React component with tests" or "set up a new Express route"). Write just the frontmatter for a skill that automates it. Focus entirely on the `description` field.

**Question:** If two skills have overlapping descriptions, what happens? How would you make your description specific enough to avoid false matches?

**Checkpoint:** The user has written a frontmatter with a focused, action-oriented description. They understand specificity prevents false triggers.

---

## Step 3: Write the Instructions Body

<!-- hint:diagram mermaid-type="flowchart" topic="Skill file structure: trigger, instructions, output" -->

**Task:** Now write the body of your skill. Structure it as numbered steps. For each step, specify which tool the agent should use (Read, Write, Edit, Shell, Search). Include at least one guard rail (a "never do this" rule).

**Question:** You wrote numbered steps. Why is this better than a paragraph of prose? What happens if you skip the tool guidance — will the agent still know what to do?

**Checkpoint:** The user has a structured skill body with numbered steps, tool references, and at least one guard rail. They understand explicit structure reduces ambiguity.

---

## Step 4: Add an Example

<!-- hint:terminal -->

**Task:** Add an "Example" section to your skill showing a sample user request and the expected agent behavior (which files it creates/edits, which commands it runs).

**Question:** Why do examples help the agent more than just instructions alone? Think about how few-shot prompting works.

**Checkpoint:** The user has added a concrete example. They connect this to few-shot prompting — examples establish patterns that the agent follows.

---

## Step 5: Install and Test

<!-- hint:terminal -->

**Task:** Save your SKILL.md to the correct directory (`~/.cursor/skills/<name>/SKILL.md` or the Claude equivalent). Start a new session and give a prompt that should trigger your skill. Did the agent use it?

**Question:** The agent didn't pick up your skill (or did). What could cause a miss? How would you debug it?

**Checkpoint:** The user has installed and tested the skill. If it didn't trigger, they can reason about causes: description mismatch, wrong directory, session not restarted.

---

## Step 6: Iterate and Refine

<!-- hint:terminal -->

**Task:** Based on your test, improve the skill. Common fixes: sharpen the description, add a missing step, include error handling ("if tests fail, fix them before proceeding"). Test again.

**Question:** How do you know when a skill is "done"? What's the minimum viable skill, and when would you invest in making it more detailed?

**Checkpoint:** The user has iterated at least once and improved the skill based on real feedback. They understand skills are living documents that improve with use.

---

## Step 7: Create a Project-Scoped Skill

<!-- hint:buttons type="single" prompt="Where will this skill live?" options="Project .cursor/skills/,Global ~/.cursor/skills/,Claude Code .claude/skills/" -->

<!-- hint:terminal -->

**Task:** Create a second skill, but this time save it to `.cursor/skills/<name>/SKILL.md` (or `.claude/skills/`) inside a specific project. This skill should be relevant only to that project (e.g., "run this project's specific deploy script").

**Question:** When would you use a global skill vs. a project skill? What happens if both exist with overlapping descriptions?

**Checkpoint:** The user understands global vs. project scope. Global for universal workflows, project for repo-specific conventions. Project skills take precedence in that repo.

<!-- hint:celebrate -->
