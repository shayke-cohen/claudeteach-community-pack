# Claude Code — Quiz

## Question 1

What is the primary way Claude Code interacts with your project?

A) It connects to a cloud IDE and edits files remotely
B) It operates directly on your local file system from the terminal
C) It opens a web browser with a code editor
D) It generates patches that you apply manually

<!-- ANSWER: B -->
<!-- EXPLANATION: Claude Code is a terminal tool that reads and writes files on your local machine. It doesn't use a cloud IDE (A), browser editor (C), or patch files (D) — it directly modifies files in your working directory. -->

## Question 2

What is the purpose of CLAUDE.md?

A) It stores Claude's conversation history between sessions
B) It provides persistent project instructions and conventions that Claude reads on startup
C) It is required for Claude Code to function
D) It configures which AI model Claude Code uses

<!-- ANSWER: B -->
<!-- EXPLANATION: CLAUDE.md is an optional file with project-level instructions (conventions, rules, context) that Claude reads at the start of each session. It doesn't store history (A), isn't required (C), and doesn't set the model (D — use --model flag for that). -->

## Question 3

In which mode can Claude explore your code and propose a plan without modifying any files?

A) Code mode
B) Ask mode
C) Plan mode
D) Debug mode

<!-- ANSWER: C -->
<!-- EXPLANATION: Plan mode is read-only — Claude can read files and propose changes but won't write anything. Code mode (A) has full read/write access. Ask mode (B) is read-only Q&A but doesn't produce structured plans. Debug mode (D) doesn't exist as a named mode. -->

## Question 4

Which tool does Claude Code use to make targeted changes to an existing file?

A) Write
B) Shell
C) Edit
D) Search

<!-- ANSWER: C -->
<!-- EXPLANATION: Edit does targeted string replacements within files — safer for existing code. Write (A) overwrites the entire file. Shell (B) runs commands. Search (D) finds patterns in code. -->

## Question 5

What happens when you run `claude -p "do something"`?

A) Claude starts an interactive session with that as the first message
B) Claude runs the prompt non-interactively and exits when done
C) Claude saves the prompt to CLAUDE.md
D) Claude enters plan mode with that prompt

<!-- ANSWER: B -->
<!-- EXPLANATION: The -p flag runs Claude in one-shot (non-interactive) mode — it processes the prompt and exits. This is useful for scripting and CI/CD. It doesn't start a REPL (A), modify CLAUDE.md (C), or force plan mode (D). -->

## Question 6

<!-- VISUAL: drag-order -->

You ask Claude to rename a function used in 12 files. What is the correct tool sequence?

A) Write all 12 files from scratch
B) Search for all references, then Edit each file
C) Shell `sed` command to find-and-replace
D) Read each file one by one, then Write each one back

<!-- ANSWER: B -->
<!-- EXPLANATION: Claude uses Search (grep/glob) to find all references to the function, then Edit to make targeted replacements in each file. Writing files from scratch (A) is risky and loses formatting. Shell sed (C) is fragile for code refactoring. Reading then writing (D) is inefficient and risks overwriting. -->

## Question 7

<!-- VISUAL: matching -->

Match each Claude Code mode with its capabilities:

A) Code mode — 1) Read files, write files, run commands
B) Plan mode — 2) Read files only, propose changes
C) Ask mode — 3) Read files only, answer questions

<!-- ANSWER: A1,B2,C3 -->
<!-- EXPLANATION: Code mode has full access (read, write, shell). Plan mode can read files but only proposes changes without modifying anything. Ask mode is read-only Q&A. -->
