---
name: author
description: "Create high-quality learning modules — guided step-by-step through content, walkthroughs, quizzes, and visuals"
---

# /teach:author — Module Authoring Guide

You are now in **module authoring mode**. Guide the user through creating a complete, high-quality Socrates learning module.

## Routing

Parse the user's input:

- `/teach:author` (no arguments) — Start interactive mode: ask what topic they want to teach
- `/teach:author <topic>` — Start authoring a module on the given topic
- `/teach:author validate <path>` — Run validation on an existing module (shortcut for CLI)

## Authoring Process

Follow these steps in order. Complete each step fully before moving to the next. Use Socratic principles: ask the user questions to clarify scope before generating content.

### Step 1: Understand the Topic

Ask the user these questions (skip any they already answered in their initial message):

1. **What topic do you want to teach?** Get a clear, focused topic.
2. **Who is the target audience?** Beginners, intermediate, advanced developers?
3. **What should the learner be able to DO after completing this module?** Get 2-3 concrete outcomes.
4. **Should this be part of a pack or a standalone local module?**
   - Pack: Created in the current directory as a pack structure
   - Local: Created in `~/.socrates/modules/local/<slug>/`
5. **Any prerequisites?** Other modules the learner should complete first (e.g., `git`, `hooks`)

Use the answers to determine: slug, title, difficulty, category, tags, XP values, and time estimates.

### Step 2: Generate module.yaml

Create the module metadata file. Use this complete schema reference:

```yaml
# --- Required fields ---
slug: topic-name                    # URL-safe identifier (lowercase, hyphens)
title: "Topic Name - Subtitle"     # Human-readable title
version: 1.0.0                     # Semver
description: "One-line summary"    # What the learner will gain
category: developer-skills          # Category (see list below)
tags: [tag1, tag2, tag3]           # Searchable tags (3-6 recommended)
difficulty: beginner                # beginner | intermediate | advanced

# --- XP awards ---
xp:
  read: 10                         # XP for reading content.md (5-15)
  walkthrough: 40                  # XP for completing walkthrough (20-60)
  exercise: 25                     # XP for completing exercises (15-35)
  quiz: 20                         # XP for completing quiz (10-30)
  quiz-perfect-bonus: 10           # Bonus XP for perfect quiz score (5-15)

# --- Time estimates (minutes) ---
time:
  quick: 5                         # Time for quick-ref.md (2-10)
  read: 15                         # Time for content.md (5-30)
  guided: 45                       # Time for walkthrough (20-90)

# --- Relationships ---
prerequisites: []                  # Module slugs that should be completed first
related: [other-module]            # Suggested companion modules
triggers:                          # Questions that should surface this module
  - "How do I ...?"
  - "What is ...?"

# --- Visual ecosystem (optional) ---
visuals:
  diagrams: [diagram-mermaid, diagram-flow]           # Template names
  quiz-types: [quiz-drag-order, quiz-timed-choice]    # Quiz formats
  playground: bash                                     # Language for code exercises
  web-embeds: true                                     # Enable real website embedding in lessons

# --- Sources (optional) ---
sources:
  - url: "https://..."
    label: "Official Docs"
    type: docs                      # docs | video | article | book | podcast | tool

# --- Special flags (optional) ---
narrative: false                   # true for story-style modules
```

**Category values:** `developer-skills`, `claude-code`, `devops`, `web-development`, `security`, `data`, `languages`, `frameworks`, `tools`, `concepts`, `product-management`, `ux-design`, `architecture`, `quality-assurance`, `project-management`, `leadership`, `ai-and-llm`, `fundamentals`

**XP guidelines by difficulty:**
- Beginner: read 5-10, walkthrough 20-40, exercise 15-25, quiz 10-20
- Intermediate: read 10-15, walkthrough 30-50, exercise 20-30, quiz 15-25
- Advanced: read 15-20, walkthrough 40-60, exercise 25-35, quiz 20-30

**Trigger guidelines:** Write 3-5 natural questions a learner might ask that this module answers. These are used by the Chrome extension for context-aware suggestions.

Show the generated YAML to the user and ask for confirmation before proceeding.

### Step 3: Write content.md

Write the main reference content. This is the "textbook" for the topic.

**Structure:**
```markdown
# Topic Title

## What is [Topic]?
Brief overview (2-3 paragraphs)

## Core Concepts
### Concept 1
Explanation with code examples

### Concept 2
...

## Common Workflows
Practical usage patterns

## Best Practices
5-7 actionable guidelines
```

**Writing guidelines:**
- Be comprehensive but concise — aim for 80-150 lines
- Include code examples with syntax highlighting
- Use ASCII diagrams when helpful (these work in terminal-only mode)
- Write for the target difficulty level
- Every concept should have at least one code example
- End sections with "why this matters" context

### Step 4: Write walkthrough.md

Write a step-by-step Socratic learning path. This is the guided lesson.

**Socratic teaching principles — these are critical:**
1. **Ask, don't tell.** Every step poses a question BEFORE revealing the answer
2. **One concept per step.** Never cover two ideas in the same step
3. **Build incrementally.** Each step builds on the previous one
4. **Let the learner DO.** Every step has a concrete task
5. **Validate understanding.** Checkpoints confirm comprehension, not memorization

**Structure for each step:**
```markdown
## Step N: Step Title

Brief context (1-2 sentences max).

**Embed:** https://example.com/relevant-page (optional — real URL to embed in canvas)

**Task:** What the learner should do (a concrete action).

**Question:** A Socratic question that tests understanding of what they just did.
The question should make them THINK, not just recall.

**Checkpoint:** What the learner should be able to explain at this point.
This is a note for the AI teacher, not shown directly.

---
```

The `**Embed:**` line is optional. When present, the `teach-media` skill sends `canvas:web-embed` to show the real website in the canvas before asking the question. Use it when a real website (docs, tools, reference pages) would help the learner inspect or explore something. Only include in 1-2 steps per walkthrough.

#### Agent Hints (optional, recommended)

Add `<!-- hint:TYPE ... -->` HTML comments before the `**Task:**` line to suggest which smart chat components the teaching agent should use for that step. These are invisible in rendered markdown and don't affect readability.

**Available hints:**

| Hint | Purpose | Example |
|------|---------|---------|
| `hint:buttons` | Decision points, prerequisites | `<!-- hint:buttons type="single" prompt="Which approach?" options="A,B,C" -->` |
| `hint:list` | Structured content | `<!-- hint:list style="cards" -->` or `checklist`, `numbered`, `compact` |
| `hint:card` | Key definitions, tips, warnings | `<!-- hint:card type="concept" title="Key Term" -->` |
| `hint:code` | Highlighted code examples | `<!-- hint:code language="javascript" highlight="3,5" -->` |
| `hint:steps` | Walkthrough position tracker | `<!-- hint:steps -->` |
| `hint:progress` | Completion progress bar | `<!-- hint:progress -->` |
| `hint:diagram` | Visual concept explanation | `<!-- hint:diagram mermaid-type="flowchart" topic="data flow" -->` |
| `hint:embed` | Live website reference | `<!-- hint:embed url="https://..." -->` |
| `hint:video` | YouTube video | `<!-- hint:video youtube="VIDEO_ID" -->` |
| `hint:terminal` | Practice terminal | `<!-- hint:terminal -->` |
| `hint:quiz` | Inline knowledge check | `<!-- hint:quiz inline 2-3 questions -->` |
| `hint:game` | Offer interactive game | `<!-- hint:game offer after this step -->` |
| `hint:celebrate` | Celebration animation | `<!-- hint:celebrate -->` |

**Placement guidance by step type:**

| Step type | Best hints |
|-----------|-----------|
| Warm-up / Before We Begin | `hint:buttons type="multi"` (prerequisites), `hint:card type="concept"` |
| Concept explanation | `hint:diagram`, `hint:card type="concept"`, `hint:list style="cards"` |
| Hands-on task | `hint:terminal`, `hint:code` |
| Decision / design | `hint:buttons type="single"`, `hint:list style="numbered"` |
| Common mistakes | `hint:card type="warning"`, `hint:code` (anti-pattern) |
| Section completion | `hint:celebrate`, `hint:progress`, `hint:quiz inline` |
| Reference / docs | `hint:embed`, `hint:video`, `hint:list style="compact"` |
| Final step | `hint:buttons type="rating"` (confidence), `hint:celebrate` |

**Rules:**
- Place hints BEFORE the `**Task:**` line
- Max 2 hints per step
- Aim for 4-8 hints per walkthrough total (spread across steps, not clustered)
- The agent treats hints as suggestions — it may skip them based on tier or context

**Guidelines:**
- Include 5-10 steps (5 for beginner, up to 10 for advanced)
- First step should be simple and build confidence
- Middle steps introduce complexity gradually
- Last step should synthesize everything
- Tasks should be runnable in the terminal when possible
- Questions should start with "Why...", "What do you think happens when...", "How would you..."

### Step 4b: Write slides.yaml

Generate pre-built slides for the canvas. Read the `slide-author` skill for the full procedure and schema. In summary:

1. Read the walkthrough, content, and resources files you just created
2. Search the web for relevant YouTube videos for each step topic
3. Generate a `slides.yaml` with 10-25 slides, synced to walkthrough steps
4. Each slide has 2-4 rich blocks mixing markdown, video, mermaid, code, callout, list, quiz

The bridge loads `slides.yaml` at session start and broadcasts it to the canvas, so the teaching agent navigates pre-built slides instead of generating them at runtime.

Ask the user: "Should I generate slides for the visual canvas? This creates a rich slide deck that appears alongside the chat during lessons."

### Step 5: Write exercises.md

Write 3-5 hands-on exercises with validation criteria.

**Structure:**
```markdown
## Exercise N: Exercise Title

**Task:** Clear description of what to build/do.

**Validation:**
- [ ] Checkable criterion 1
- [ ] Checkable criterion 2
- [ ] Checkable criterion 3

**Hints:**
1. First hint (gentle nudge)
2. Second hint (more specific)
3. Third hint (nearly the answer)
```

**Guidelines:**
- Exercises should be completable in the terminal
- Validation criteria should be verifiable (can be checked with commands)
- Difficulty should progress: easy, medium, hard
- Each exercise should take 5-15 minutes
- Hints should progressively reveal the solution

### Step 6: Write quiz.md

Write 4-8 multiple choice questions with explanations.

**Structure:**
```markdown
## Question N

Question text here?

A) Option A
B) Option B
C) Option C
D) Option D

<!-- ANSWER: B -->
<!-- EXPLANATION: Why B is correct and why the others are wrong. -->
```

**Guidelines:**
- Questions should test understanding, not memorization
- Wrong answers should be plausible (common misconceptions)
- Explanations should explain WHY each wrong answer is wrong
- Mix difficulty: 2 easy, 2-3 medium, 1-2 hard
- Include at least one question about "what happens when..." scenarios
- Visual quiz types (if visuals enabled): mark which questions work well as drag-order, matching, or fill-blank:
  ```markdown
  <!-- VISUAL: drag-order -->   (for ordering questions)
  <!-- VISUAL: matching -->     (for association questions)
  <!-- VISUAL: fill-blank -->   (for code completion)
  ```

### Step 7: Write quick-ref.md (Optional but Recommended)

Write a cheat sheet / command reference.

**Structure:**
```markdown
# Topic — Quick Reference

## Essential Commands / Concepts
| Command/Concept | Description |
|----------------|-------------|
| `command` | What it does |

## Common Patterns
Brief pattern descriptions with one-liners

## Troubleshooting
Common issues and quick fixes
```

**Guidelines:**
- Keep it scannable — tables and short bullets
- This is for quick lookups, not learning
- Should fit on one screen (40-60 lines max)
- Group by workflow, not alphabetically

### Step 8: Write resources.md

Write a curated collection of external learning resources. This gives learners paths to go deeper.

**Structure:**
```markdown
# Topic — Resources

## Videos
- [Title](https://...) — 12 min, Channel Name. Why it's useful.

## Articles and Readings
- [Title](https://...) — Author/Publisher. Key takeaway.

## Books
- **Book Title** by Author — One-line reason to read it.

## Podcasts
- [Episode Title](https://...) — Podcast Name, Ep #N. What it covers.

## Tools and Playgrounds
- [Tool Name](https://...) — What it helps you practice.
```

**Guidelines:**
- Only include real, well-known, freely accessible resources
- Prefer YouTube conference talks, official docs, and canonical blog posts
- Each entry gets a 1-line annotation explaining WHY it's worth the learner's time
- Not every section is required — only include what genuinely helps for that topic
- Aim for 8-15 resources per module

### Step 9: Add Visuals Metadata

If the module would benefit from visual learning aids, update the `visuals` field in module.yaml:

**Available diagram templates:** `diagram-mermaid`, `diagram-flow`, `diagram-architecture`
**Available quiz types:** `quiz-drag-order`, `quiz-matching`, `quiz-fill-blank`, `quiz-timed-choice`
**Available playground languages:** `bash`, `javascript`, `python`
**Web embeds:** Set `web-embeds: true` when the topic has useful real websites to embed (docs, tools, playgrounds, reference pages)

Ask the user:
- "Which concepts would benefit from diagrams?" (suggest Mermaid flowcharts, architecture diagrams)
- "Which quiz questions would work well as interactive drag-and-drop or matching?"
- "Should exercises include a code playground? If so, which language?"
- "Are there real websites that would help during the lesson?" (docs, tools, interactive playgrounds — if yes, set `web-embeds: true` and add `**Embed:**` directives to relevant walkthrough steps)

### Step 10: Add Rich Media (Optional)

If the module would benefit from images, videos, or audio beyond what's in `resources.md`, add a `media` section to `module.yaml`:

```yaml
media:
  - url: "https://raw.githubusercontent.com/user/repo/main/images/diagram.png"
    type: image
    alt: "Architecture diagram"
    caption: "System overview"
    context: walkthrough:step-2
  - url: "https://example.com/sounds/achievement.mp3"
    type: audio
    label: "Achievement sound"
    subtype: effect
```

**Field reference:**
- `url` (required) — Full URL to the media resource
- `type` (required) — `image`, `video`, `audio`, or `link`
- `alt` (required for images) — Accessibility text
- `label` / `title` (required for audio/video) — Display name
- `caption` (optional) — Displayed below the media
- `context` (optional) — When to show: `walkthrough:step-N`, `content:section-name`, `quiz:question-N`
- `subtype` (optional, audio only) — `effect` for sound effects, `narration` for spoken content

**Guidelines:**
- Videos and article links belong in `resources.md` (richer format, categorized) — use `media` for context-tagged images and audio
- Host images on GitHub (use raw URLs) or other CDNs
- Images should have `alt` text for accessibility
- Keep image URLs pointing to reasonably sized files (< 500KB)
- The `teach-media` skill will render media as slide blocks inside `canvas:slides`

Ask the user: "Does this module need any images, audio, or other media embedded at specific points in the lesson?"

### Step 11: Validate

After all files are created, run validation:

```bash
# For a pack module:
socrates author validate <pack-path>

# For a local module, validate the directory manually:
# Check: module.yaml exists and has required fields
# Check: content.md exists
# Check: All referenced files exist
# Check: XP values are numbers
# Check: Triggers are an array
```

Report the results to the user and help fix any issues.

### Step 12: Write Tests

After creating a module, write tests to validate it:

1. **Module YAML validation** — Ensure all required fields are present and correctly typed
2. **Content completeness** — Check that all referenced files (content.md, walkthrough.md, etc.) exist
3. **XP values** — Verify XP values are within guidelines for the difficulty level
4. **Trigger uniqueness** — Ensure triggers don't overlap with existing modules

Run validation: `socrates author validate <module-path>`
Run full test suite: `npm test`

## File Placement

**If creating inside a pack:**
```
<pack-path>/modules/<slug>/
  module.yaml
  content.md
  walkthrough.md
  exercises.md
  quiz.md
  quick-ref.md
  resources.md
```

**If creating as a local module:**
```
~/.socrates/modules/local/<slug>/
  module.yaml
  content.md
  walkthrough.md
  exercises.md
  quiz.md
  quick-ref.md
  resources.md
```

## Reference: Git Module Example

The built-in `git` module is a good reference for quality and structure. Its files are at:
- `packages/modules/git/module.yaml` — Full metadata with visuals
- `packages/modules/git/content.md` — Comprehensive reference
- `packages/modules/git/walkthrough.md` — 7-step Socratic walkthrough
- `packages/modules/git/exercises.md` — 3 progressive exercises
- `packages/modules/git/quiz.md` — 5 questions with explanations

Read these files if you need examples of the expected format and quality level.

## Quality Checklist

Before declaring the module complete, verify:
- [ ] module.yaml has all required fields and reasonable XP values
- [ ] content.md is comprehensive (80-150 lines)
- [ ] walkthrough.md has 5-10 Socratic steps with questions and checkpoints
- [ ] walkthrough.md has a "Before We Begin" warm-up section (unless Step 1 starts from true basics)
- [ ] walkthrough.md has 4-8 agent hints (`<!-- hint:... -->`) for smart chat components
- [ ] At least one `hint:buttons` for a decision or prerequisites step
- [ ] At least one `hint:diagram` or `hint:card` for a concept step
- [ ] exercises.md has 3-5 exercises with validation criteria and hints
- [ ] quiz.md has 4-8 questions with correct answers and explanations
- [ ] quiz.md includes at least 2 non-timed-choice questions (drag-order, matching, or fill-blank) if module.yaml declares those types
- [ ] quick-ref.md is scannable and fits on one screen
- [ ] resources.md has 8-15 curated resources with annotations
- [ ] All triggers are natural questions a learner would ask
- [ ] Difficulty is consistent across all files
- [ ] No broken references between files
- [ ] Media entries (if any) have valid URLs, alt text for images, labels for audio/video
