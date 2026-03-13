# Claude Code — Exercises

## Exercise 1: Set Up a Project with CLAUDE.md

**Task:** Create a new directory, initialize a git repo and a Node.js project (`npm init -y`), then create a `CLAUDE.md` with rules for: module system (ES modules), test framework (Vitest), and a coding convention of your choice. Launch Claude Code and ask it to create a `utils.js` with a helper function. Verify it follows your CLAUDE.md rules.

**Validation:**
- [ ] CLAUDE.md exists at project root with at least 3 rules
- [ ] Claude generated code that follows ES module syntax (`export`/`import`)
- [ ] The function has a corresponding test file
- [ ] The test file uses the framework specified in CLAUDE.md

**Hints:**
1. Start with `mkdir demo && cd demo && git init && npm init -y`
2. In CLAUDE.md, be explicit: "Use ES modules (`import`/`export`), never `require`"
3. After generating, check the imports — did Claude respect your rules?

---

## Exercise 2: Plan-First Workflow

**Task:** Pick a feature you'd like to add to any project. Start Claude Code in plan mode (`/plan`), describe the feature, and get a plan. Save the plan to a file. Then switch to code mode, tell Claude to implement the plan, and compare the result to the original plan.

**Validation:**
- [ ] Plan was generated in plan mode (no files were modified)
- [ ] Plan was saved or copied before switching modes
- [ ] Implementation matches the plan's structure
- [ ] Tests were written for the new feature

**Hints:**
1. Use `/plan` right after launching, or type it mid-conversation
2. Ask Claude: "Write that plan to a file called PLAN.md"
3. Switch with `/code`, then say: "Implement the plan in PLAN.md"

---

## Exercise 3: Debug a Failing Test

**Task:** Introduce a deliberate bug into any function in a project with tests (e.g., change a `>` to `<`). Then ask Claude: "The tests are failing — diagnose and fix the issue." Do NOT tell Claude what you changed. Observe how it investigates.

**Validation:**
- [ ] Claude ran the test suite to see the failure
- [ ] Claude read the relevant source code
- [ ] Claude identified the correct bug
- [ ] Claude fixed it and re-ran tests to confirm

**Hints:**
1. Make a subtle change — off-by-one errors or flipped comparisons work well
2. Give Claude zero hints — just say "tests are failing"
3. Watch the tool sequence: Shell (run tests) → Read (source) → Edit (fix) → Shell (re-test)

---

## Exercise 4: One-Shot Scripting

**Task:** Use Claude Code's one-shot mode (`claude -p "..."`) to generate a standalone script without entering the interactive REPL. Example: `claude -p "Write a bash script that finds all TODO comments in .js files and prints them with file and line number"`. Verify the script works.

**Validation:**
- [ ] Used `claude -p` (non-interactive mode)
- [ ] Script was generated and saved to a file
- [ ] Script runs successfully
- [ ] Output is correct for your codebase

**Hints:**
1. Pipe output: `claude -p "..." > find-todos.sh`
2. Make it executable: `chmod +x find-todos.sh`
3. If the script has issues, use interactive mode to iterate
