---
name: lesson-author
description: "Generate lesson.yaml for a Socrates learning module — the scene graph that drives the entire teaching experience."
---

# Lesson Author — Generate lesson.yaml

Generate a `lesson.yaml` file for a Socrates learning module. The lesson graph is a sequence of scenes that the bridge runtime uses to orchestrate the canvas and scope the AI agent's context. It replaces `walkthrough.md` as the orchestration layer while keeping all content files (slides.yaml, quiz.md, exercises.md, etc.) as the content library.

## When to Use

- After authoring a new module (replaces walkthrough.md generation)
- To add a lesson graph to an existing module that has a walkthrough.md
- To redesign a lesson's flow after significant content changes
- Batch generation across all modules

## Design Philosophy

You are an **AI learning architect**, not a mechanical converter. Your job is to design the optimal Socratic learning experience for each module. You have access to all module content as raw material, but you are NOT bound by the existing walkthrough order or structure. Think like a curriculum designer who has been handed a textbook, problem sets, and videos, and must design the best lesson plan.

**Core principles:**
1. **Socratic method first** — every concept scene poses a question that makes the learner think, not recall
2. **Practice immediately** — follow every concept with hands-on practice (terminal, exercise, or quiz)
3. **One concept per scene** — never combine multiple ideas in one concept scene
4. **Build incrementally** — each scene builds on previous understanding
5. **Checkpoint precision** — checkpoints must be specific and evaluable, not vague ("understands X")
6. **Optional enrichment** — exercises, workshops, and games are optional but explicitly offered

## Inputs

Read these files from the module directory:

| File | Required | What to extract |
|------|----------|----------------|
| `module.yaml` | Yes | `title`, `slug`, `description`, `difficulty`, `tags`, `prerequisites`, `xp` |
| `content.md` | Yes | Concept structure, explanations, code examples — the "textbook" |
| `slides.yaml` | Yes | Slide index (count, step mapping) — what visual content exists |
| `quiz.md` | Yes | Questions available and their topics |
| `exercises.md` | Yes | Practice problems available and their topics |
| `resources.md` | Recommended | Curated links for recap scene |
| `quick-ref.md` | Optional | Cheat sheet for terminal/exercise coaching |
| `walkthrough.md` | Optional | Read as *inspiration* — existing questions, tasks, checkpoints. Do NOT copy verbatim |
| `workshop.yaml` | Optional | Workshop scenarios available |
| `game.yaml` | Optional | Game definitions available |

## Output Schema

Write `lesson.yaml` to the module directory:

```yaml
slug: module-slug
title: "Module Title"

objectives:
  - "Concrete thing the learner can DO after completing this lesson"
  - "Another concrete outcome"

sections:
  - title: "Section Name"
    scenes: [scene-id-1, scene-id-2, scene-id-3]
  - title: "Another Section"
    scenes: [scene-id-4, scene-id-5]

scenes:
  - id: unique-scene-id
    type: intro | concept | terminal | exercise | quiz | workshop | game | recap
    slides: [1, 2, 3]            # Slide indices from slides.yaml (1-based)
    chat:                         # Chat configuration (varies by type)
      greeting: "..."             # intro type only
      question: "..."             # concept type only
      checkpoint: "..."           # concept type only
      sources: ["content.md#section-name"]  # concept type — what the agent can reference
      mode: coaching              # terminal/exercise/workshop type
      summary: true               # recap type
      resources: ["resources.md"] # recap type
      quickRef: "quick-ref.md"    # recap type
    terminal:                     # terminal type only
      task: "..."
      setup: ["command1", "command2"]
      validations:
        - pattern: "regex"
          label: "Human-readable label"
      hints: ["hint1", "hint2", "hint3"]
    ref: "exercises.md#exercise-1" # exercise/workshop type — content reference
    questions: [1, 2, 3]          # quiz type — question numbers from quiz.md
    transition: reply | checkpoint | validation | completion | end
    optional: true                # default false — learner can skip
```

### Scene Types

| Type | Canvas shows | Chat mode | Transition trigger |
|------|-------------|----------|-------------------|
| `intro` | Welcome slides | Greeting + engagement | Learner replies |
| `concept` | Concept slides (diagrams, code, videos) | Socratic Q&A | Agent determines checkpoint met |
| `terminal` | Terminal in bottom panel (split view with slides visible above) | Coaching + hints | All validations pass |
| `exercise` | Code editor in bottom panel (split view with slides) | Coaching | Exercise completed |
| `quiz` | Quiz overlay (brief, auto-closes) | Review after each answer | All questions answered |
| `workshop` | Workshop in bottom panel (split view with slides) | Coaching | Workshop validations pass |
| `game` | Game overlay (immersive) | Celebration after | Game finished |
| `recap` | Summary slide + resources | Wrap-up + next steps | End of module |

### Transition Types

| Transition | Meaning |
|-----------|---------|
| `reply` | Advances when the learner sends any message |
| `checkpoint` | Advances when the agent signals the checkpoint is met |
| `validation` | Advances when all terminal/exercise validations pass |
| `completion` | Advances when the quiz/game/workshop is completed |
| `end` | Terminal scene — lesson is over |

### Content References

- **Slides**: Use 1-based indices matching the slide's position in slides.yaml. Multiple scenes can reference the same slides.
- **Exercises**: Use `exercises.md#exercise-N` format (matching the `## Exercise N` heading)
- **Workshops**: Use `workshop.yaml#scenario-id` format (matching the scenario's `id` field)
- **Games**: Use `game.yaml#game-type` format (matching the game's `type` field, e.g., `command-sprint`)
- **Content sources**: Use `content.md#section-name` format (lowercase, hyphenated heading)
- **Quiz questions**: Use 1-based numbers matching `## Question N` headings in quiz.md

### Sections

Group scenes into logical sections. Sections are used for:
- Progress display ("Section 2 of 5")
- Navigation (learner can jump to a section)
- Organizing the lesson visually

Every scene must appear in exactly one section. Typical structure:
- 3-6 sections per lesson
- 2-6 scenes per section
- First section is usually intro/overview
- Last section is review/practice

## Design Procedure

### Step 1: Understand the module

Read ALL input files. Build a mental model of:
- What concepts does this module teach?
- What's the natural learning progression?
- What practice resources exist (exercises, workshops, games)?
- What visual content exists (slides, videos, diagrams)?
- What difficulty level and audience?

### Step 2: Design the learning flow

Think about the optimal scene sequence. Do NOT just replicate the walkthrough order. Consider:

- **Concept grouping** — which ideas naturally cluster together?
- **Practice placement** — every concept should be followed by practice
- **Question design** — what question would make a learner THINK about this concept?
- **Checkpoint precision** — what specific understanding should the learner demonstrate?
- **Optional activities** — where would exercises, workshops, or games add the most value?

**Question crafting guidelines:**
- Start with scenarios: "Imagine you're..." or "What would happen if..."
- Ask for predictions before showing answers: "Before we run this, what do you think..."
- Ask for reasoning: "Why do you think Git was designed this way?"
- Connect to prior knowledge: "Earlier we saw X. How does that relate to..."
- Avoid yes/no questions — always ask for explanation

**Checkpoint crafting guidelines:**
- Be specific: "Mentions .git directory and its purpose" not "Understands git init"
- Include what to look for: "Can articulate that branches are pointers to commits, not copies of files"
- Set the bar: beginner = rough understanding, intermediate = can explain with examples, advanced = edge cases and trade-offs
- Make it evaluable: another person reading the checkpoint should agree on whether it's met

### Step 3: Map content references

For each scene, determine:
- Which slides to show (by index from slides.yaml)
- Which content.md section the agent should reference
- Which exercises/workshops/games to offer as optional activities
- Which quiz questions to include

**Slide mapping**: Count slides in slides.yaml and note their `step` values. Map concept scenes to the relevant slides. A scene about "branching" should show the branching slides, not the staging slides.

**Interactive slide blocks**: Slides referenced by terminal/exercise scenes should contain `terminal` or `codepad` blocks (not static `code`). The slide-author skill generates these; ensure the lesson's slide references align with interactive content. When the canvas enters a terminal or exercise scene, slides remain visible in the upper portion with the practice panel below.

### Step 4: Design terminal scenes

For each hands-on scene:
- Write a clear task description
- Define setup commands (what should be pre-configured)
- Write validation patterns (regex that matches successful completion)
- Write 3 progressive hints (gentle nudge → more specific → nearly the answer)

**Validation pattern guidelines:**
- Use simple regex that matches command output or command input
- Don't require exact command syntax — accept common alternatives
- Label each validation clearly

**Panel integration**: The lesson runtime automatically opens the bottom practice panel for terminal, exercise, and workshop scenes, and closes it for concept/intro/recap scenes. No extra configuration is needed in the lesson graph — scene type drives the panel state.

### Step 5: Validate

Before writing the file, verify:
- [ ] Every objective from module.yaml is addressed by at least one scene
- [ ] Every concept scene has a specific, evaluable checkpoint
- [ ] No concept scene covers more than one idea
- [ ] Every concept is followed by practice within 1-2 scenes
- [ ] Sections are balanced (not 1 scene and 10 scenes)
- [ ] Optional scenes (exercises, workshops, games) have `optional: true`
- [ ] Quiz scenes reference valid question numbers from quiz.md
- [ ] Terminal scenes have at least 2 validations and 3 hints
- [ ] Slide references exist in slides.yaml (by count)
- [ ] Total scene count is reasonable: 10-25 scenes (8-12 for beginner, 12-20 for intermediate, 15-25 for advanced)
- [ ] Sections count is 3-6
- [ ] YAML is valid (proper indentation, no tabs, multiline strings use `|`)
- [ ] First scene is type `intro`, last scene is type `recap`
- [ ] Every scene ID is unique
- [ ] Every scene appears in exactly one section
- [ ] `sources` references use valid content.md section names

### Step 6: Write the file

Write the validated `lesson.yaml` to the module directory.

### Step 7: Gap report (if applicable)

If the optimal lesson flow would benefit from content that doesn't exist yet, report the gaps:
- Missing slides for a concept that has no visual coverage
- Missing exercises for a concept that would benefit from practice
- Missing quiz questions for a topic area
- Content.md sections that are too thin for the agent to reference

Output gaps as a list of actionable items that can be addressed by other authoring skills.

## Batch Mode

When generating lessons for multiple modules, process each independently. For batch runs:
1. Read all module files for each module
2. Design each lesson fresh (don't reuse patterns across different topics)
3. Generate lesson.yaml for each
4. Validate all generated files parse as valid YAML
5. Collect all gap reports into a single summary

Parallel processing is encouraged — each module is independent.

## Reference: Git Module Example

The `packages/modules/git/lesson.yaml` is the canonical example. Read it for:
- Section structure and naming
- Question and checkpoint quality
- Terminal scene setup/validation patterns
- How to map slides and content references
- Proper use of optional scenes for enrichment activities
