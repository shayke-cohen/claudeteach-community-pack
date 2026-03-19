# Writing Skills — Quiz

## Question 1

What is the most important field in a SKILL.md frontmatter?

A) name
B) description
C) version
D) author

<!-- ANSWER: B -->
<!-- EXPLANATION: The description field is the trigger mechanism — the agent reads it to decide if the skill matches the user's request. Without a good description, the skill will never activate. The name (A) is an identifier but doesn't affect activation. Version (C) and author (D) are optional metadata. -->

## Question 2

Where should you save a skill that only applies to one specific project?

A) `~/.cursor/skills/<name>/SKILL.md`
B) `.cursor/skills/<name>/SKILL.md` in the project root
C) `package.json` under a "skills" key
D) In the project's README.md

<!-- ANSWER: B -->
<!-- EXPLANATION: Project-scoped skills go in `.cursor/skills/` (or `.claude/skills/`) at the project root. Global skills at ~/. (A) apply everywhere. Skills aren't configured in package.json (C) or README (D). -->

## Question 3

Which approach produces more reliable skill instructions?

A) "Help the user with their database needs"
B) "1. Read schema.prisma 2. Generate migration 3. Run migrate dev 4. Verify SQL"
C) "Do what seems right for the database"
D) "Be a database expert"

<!-- ANSWER: B -->
<!-- EXPLANATION: Numbered steps with specific tool actions (Read, Shell) are prescriptive and leave no ambiguity. Vague instructions like "help" (A), "do what seems right" (C), or persona assignments (D) give the agent too much room for misinterpretation. -->

## Question 4

You wrote a skill but the agent never activates it. What is the most likely cause?

A) The SKILL.md file is too long
B) The description doesn't match the user's request phrasing
C) The skill directory name has a typo
D) The instructions have a bug

<!-- ANSWER: B -->
<!-- EXPLANATION: The description is how the agent decides whether to use a skill. If it doesn't match the user's intent, it won't activate — regardless of how good the instructions are. File length (A) doesn't prevent activation. Directory typos (C) would prevent discovery but are less common. Instruction bugs (D) affect quality, not activation. -->

## Question 5

What should you include in a skill to prevent the agent from making destructive changes?

A) A disclaimer at the bottom
B) Guard rails — explicit rules about what to never do
C) A warning comment in the frontmatter
D) Nothing — the agent is always safe

<!-- ANSWER: B -->
<!-- EXPLANATION: Guard rails (e.g., "NEVER delete migration files", "ALWAYS run tests after changes") are explicit boundaries the agent follows. Disclaimers (A) aren't actionable. Frontmatter comments (C) aren't read as instructions. The agent is not inherently safe (D) — it needs guidance on boundaries. -->

## Question 6

Why are examples valuable in a skill file?

A) They make the file longer and more impressive
B) They act as few-shot prompts, establishing the exact pattern the agent should follow
C) They are required by the SKILL.md spec
D) They replace the need for step-by-step instructions

<!-- ANSWER: B -->
<!-- EXPLANATION: Examples work as few-shot prompts — they show the agent a concrete input/output pattern to follow. This is more effective than instructions alone for establishing format and style. Length (A) doesn't help. Examples aren't required (C) but are strongly recommended. They complement instructions, not replace them (D). -->

## Question 7

<!-- VISUAL: matching -->

Match each skill concept to its description:

| Concept | Description |
|---------|-------------|
| description | The trigger—agent reads this to decide when to use the skill |
| guard rails | Explicit "never do this" rules the agent follows |
| numbered steps | Prescriptive structure with tool references |
| examples | Few-shot prompts establishing input/output patterns |

<!-- ANSWER: description→trigger; guard rails→never do; numbered steps→prescriptive; examples→few-shot -->

## Question 8

Complete the SKILL.md frontmatter. The _____ field tells the agent WHEN to use this skill.

Fill in the blank: __________

<!-- ANSWER: description -->
<!-- VISUAL: fill-blank -->
