# Claude Code Walkthrough — Learn by Doing

## Step 1: Install and Launch

**Task:** Install Claude Code globally with npm and launch it inside any project directory. Observe the startup message — what information does Claude display?

**Question:** Why does Claude Code need to be launched from inside a project directory rather than from your home folder?

**Checkpoint:** The user has Claude Code running and understands that it uses the current directory as the workspace root — it reads files relative to where you launch it.

---

## Step 2: Ask Claude About Your Code

**Task:** Without making any changes, ask Claude a question about your codebase. For example: "What does this project do?" or "How is the code organized?" Watch which tools Claude uses in its response.

**Question:** Claude read several files to answer your question. How did it decide which files to look at? What would happen if you asked from an empty directory?

**Checkpoint:** The user sees Claude using Read and Search tools. They understand Claude explores the file system to build context, and an empty directory gives it nothing to work with.

---

## Step 3: Make Your First Edit

**Task:** Ask Claude to make a small, safe change — for example, "Add a comment at the top of README.md explaining the project." Watch the tool calls: which tool does Claude use to write the file?

**Question:** Claude used the Edit tool, not Write. What's the difference? When would Claude use Write instead of Edit?

**Checkpoint:** The user understands Edit does targeted replacements (safer for existing files), while Write overwrites the entire file (used for new files or full rewrites).

---

## Step 4: Try Plan Mode

**Task:** Type `/plan` to switch to plan mode. Now ask Claude: "How would you add a /health endpoint to this API?" Claude will propose a plan without touching any files.

**Question:** Why would you use plan mode before code mode? What risks does it help you avoid?

**Checkpoint:** The user understands plan mode is for reviewing an approach before committing to changes — it prevents wasted effort on the wrong architecture.

---

## Step 5: Use CLAUDE.md

**Task:** Create a `CLAUDE.md` file at the root of your project with at least two rules (e.g., "Use ES modules, not CommonJS" and "Write tests for every new function"). Then start a new Claude session and ask it to add a utility function. Does it follow your rules?

**Question:** How is CLAUDE.md different from typing instructions in every conversation? Where else can you put a CLAUDE.md?

**Checkpoint:** The user has a working CLAUDE.md and understands it persists across sessions. They know about `~/.claude/CLAUDE.md` for global rules.

---

## Step 6: Run Commands Through Claude

**Task:** Ask Claude to "run the test suite and fix any failures." Watch Claude use the Shell tool to execute commands, read the output, and react to errors.

**Question:** Claude ran shell commands on your machine. What guardrails exist? Can Claude run destructive commands like `rm -rf /`?

**Checkpoint:** The user understands Claude asks for permission before running commands (unless auto-approved), and they can review each command before it executes.

---

## Step 7: Multi-File Refactoring

**Task:** Ask Claude to perform a change that spans multiple files — for example, "Rename the `getData` function to `fetchData` everywhere it's used." Count how many files Claude touches.

**Question:** How does Claude find all the references? What could go wrong with a rename like this, and how would you verify it worked?

**Checkpoint:** The user has seen Claude use Search to find references, then Edit to update them. They understand running tests after refactoring is essential to catch missed references.

---

## Step 8: Put It All Together

**Task:** Give Claude a real task from your backlog. Start in plan mode, review the plan, switch to code mode, let Claude implement it, then ask Claude to run tests and commit the result.

**Question:** You just completed a full development cycle — plan, implement, test, commit — with Claude. Which parts would you trust Claude with next time, and which would you want to review more carefully?

**Checkpoint:** The user has completed a full plan-implement-test-commit cycle and can articulate where human review adds the most value (architecture decisions, edge cases, security).
