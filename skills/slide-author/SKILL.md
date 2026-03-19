---
name: slide-author
description: "Generate slides.yaml for a Socrates learning module — rich, step-synced slide decks from module content + web research."
---

# Slide Author — Generate slides.yaml

Generate a `slides.yaml` file for a Socrates learning module. The slides are a first-class module asset loaded by the bridge at session start, so the teaching agent navigates pre-built slides instead of generating them at runtime.

## When to Use

- After authoring a new module (post walkthrough.md)
- To add slides to an existing module that lacks them
- To regenerate slides after significant walkthrough changes
- Batch generation across all modules

## Inputs

Read these files from `packages/modules/<slug>/`:

| File | Required | What to extract |
|------|----------|----------------|
| `module.yaml` | Yes | `title`, `slug`, `description`, `difficulty`, `tags`, `visuals.slides` |
| `walkthrough.md` | Yes | Step structure (`## Introduction`, `## Step N: Title`), `<!-- hint:* -->` comments, `**Task:**` lines, `**Question:**` lines |
| `content.md` | Yes | Concept explanations, code examples, mermaid diagrams — source material for slide blocks |
| `resources.md` | Recommended | YouTube video URLs, interactive tools, articles — source for video blocks and embeds |
| `quiz.md` | Optional | Quiz questions that can be embedded as slide quiz blocks |

## Output

Write `packages/modules/<slug>/slides.yaml` with this schema:

```yaml
title: "Module Title — Subtitle"
deckId: "module-slug"
mood: professional       # Optional: professional (default) | energetic | calm | dramatic
theme: terminal          # Optional: deck-wide style preset (see Style Presets below)
slides:
  - title: "Slide Title"
    step: intro          # intro | before | 1 | 2 | 3 | ...
    layout: hero          # Optional: center (default) | split | top-bottom | hero
    accent: "#58a6ff"     # Optional: hex color for slide accents (title underline, callout borders, progress)
    background: gradient  # Optional: none (default) | gradient | dark | light
    heroImage: "https://..." # Optional: background image for hero layout
    blocks:
      - type: markdown
        content: |
          # Welcome
          What you'll learn in this module.
      - type: video
        url: "https://youtube.com/embed/VIDEO_ID"
        title: "Video Title"
```

### Slide-level styling properties

| Property | Values | Effect |
|----------|--------|--------|
| `layout` | `center` (default), `split`, `top-bottom`, `hero` | `hero` = large centered title with underline, centered content, optional background image |
| `accent` | Hex color (e.g. `#58a6ff`) | Colors the title underline, callout borders, list badges, quiz badges, progress bar |
| `background` | `none` (default), `gradient`, `dark`, `light` | `gradient` = subtle colored gradient from accent, `dark` = darker bg, `light` = brighter bg |
| `heroImage` | URL to an image | Background image with overlay (hero layout only) |

### Deck-level properties

| Property | Values | Effect |
|----------|--------|--------|
| `mood` | `professional` (default), `energetic`, `calm`, `dramatic` | Controls animation timing in the renderer (see Mood & Animation below) |
| `theme` | Preset name (see Style Presets below) | Overrides default accent, background, and title typography for the entire deck |

### Style Presets

Pick a preset that matches the module's subject matter. The renderer maps each preset to specific accent colors, backgrounds, and title fonts. Slide-level `accent` and `background` can still override per-slide.

| Preset | Vibe | Best for | Default accent |
|--------|------|----------|----------------|
| `dark-signal` | Bold, high-impact | Leadership, strategy, architecture | `#FF5722` (orange) |
| `electric` | Modern, techy, energetic | AI/ML, cloud, system design | `#4361ee` (electric blue) |
| `botanical` | Elegant, sophisticated | Clean code, design, soft skills | `#d4a574` (warm gold) |
| `terminal` | Developer, hacker aesthetic | Git, CLI, DevOps, scripting | `#39d353` (terminal green) |
| `editorial` | Thoughtful, literary | Documentation, writing, processes | `#c41e3a` (crimson) |

If no `theme` is specified, the deck uses the default GitHub dark palette.

### Mood & Animation

The `mood` field tells the renderer how to animate slides:

| Mood | Slide transition | Block entrance | Feel |
|------|-----------------|----------------|------|
| `professional` | 0.3s ease-out | 0.35s staggered | Subtle, fast, business-like |
| `energetic` | 0.2s ease-out + slight bounce | 0.2s staggered | Quick, punchy, exciting |
| `calm` | 0.6s ease-in-out, fade only | 0.5s staggered | Slow, gentle, meditative |
| `dramatic` | 1.0s ease-out, cinematic | 0.6s staggered + larger movement | Slow reveal, high impact |

**Accent color guidelines:**
- Welcome/intro slides: warm orange (`#f0883e`) or module brand color
- Concept slides: blue (`#58a6ff`) or purple (`#a371f7`)
- Practice/hands-on slides: green (`#3fb950`)
- Warning/conflict slides: red (`#f85149`)
- Summary/takeaway slides: gold (`#d29922`) or module brand color

### Step mapping

| `step` value | Maps to walkthrough section |
|---|---|
| `intro` | `## Introduction` |
| `before` | `## Before We Begin` |
| `1`, `2`, `3`... | `## Step 1: ...`, `## Step 2: ...`, etc. |

Multiple slides can share the same step value.

### Block types

Use these block types inside each slide's `blocks` array:

| Type | Schema | Use when |
|------|--------|----------|
| `markdown` | `type: markdown`, `content: "..."` | Headings, text, bullet points |
| `video` | `type: video`, `url: "https://youtube.com/embed/ID"`, `title: "..."` | YouTube/Vimeo explainer |
| `mermaid` | `type: mermaid`, `content: "graph TD\n  A-->B"` | Flowcharts, sequences, architecture |
| `code` | `type: code`, `language: "js"`, `content: "..."` | Syntax-highlighted snippet |
| `callout` | `type: callout`, `style: "tip|warning|concept"`, `title: "..."`, `content: "..."` | Key ideas, tips, warnings |
| `list` | `type: list`, `style: "cards|numbered|checklist"`, `items: [{icon, title, description}]` | Feature lists, learning objectives. `icon` is optional emoji for cards/numbered badges |
| `image` | `type: image`, `src: "https://..."`, `alt: "..."`, `caption: "..."` | Diagrams, screenshots. `caption` appears below the image |
| `quiz` | `type: quiz`, `question: "..."`, `options: [{label, value}]`, `answer: "..."`, `explanation: "..."` | Quick knowledge check |
| `runcode` | `type: runcode`, `language: "js"`, `code: "..."` | Editable + runnable snippet |
| `terminal` | `type: terminal`, `task: "..."`, `validations: [{pattern, label}]`, `hints: ["..."]` | Interactive terminal practice — opens in bottom panel |
| `codepad` | `type: codepad`, `language: "js"`, `code: "..."`, `tests: [{input, expected}]`, `hints: ["..."]` | Editable code with test runner |
| `buttons` | `type: buttons`, `style: "single\|multi\|rating"`, `buttons: [{id, label}]`, `prompt: "..."` | Interactive choice buttons |
| `form` | `type: form`, `fields: [{id, type, label}]`, `submitLabel: "..."` | Multi-field input form |
| `embed` | `type: embed`, `url: "https://..."`, `title: "..."` | Interactive tools (tokenizers, playgrounds) |

### Code block decision guide

Choose the right block type for code/practice content:

| Block | Interactive? | Runs code? | Best for |
|-------|-------------|------------|----------|
| `code` | No | No | Static reference snippets, syntax examples |
| `runcode` | Yes (editable) | Yes (in-browser) | Try-it-yourself JS/Python snippets |
| `terminal` | Yes | Yes (real shell) | CLI practice — git, npm, docker, file ops |
| `codepad` | Yes (editable) | Yes (with tests) | Write-and-test exercises with expected output |

**Rule**: Practice slides MUST use interactive blocks (`terminal`, `codepad`, `runcode`), not static `code`. Static `code` is only for read-only reference.

## Content Density Limits

Each slide type has a hard maximum. When content exceeds these limits, split into multiple slides rather than cramming.

| Slide type | Maximum content |
|------------|-----------------|
| Title / hero | 1 heading + 1 subtitle + 1 visual element (video or image or card list) |
| Content | 1 heading + 4-6 bullet points OR 2 short paragraphs |
| Code | 1 heading + 5-10 lines of code + optional 1-line caption |
| Mermaid | 1 heading + 1 diagram + optional 1-line explanation callout |
| Quiz | 1 question + 3-4 options (no other content blocks on the slide) |
| Video | 1 heading + 1 video + optional short callout (no other blocks) |
| Image | 1 heading + 1 image with caption + optional 1-line callout |
| Terminal | 1 heading + 1 terminal block (task + validations + hints) — no other interactive blocks |
| Codepad | 1 heading + 1 codepad block (starter code + tests) — no other interactive blocks |

**Split when dense**: if a walkthrough step has more material than fits in 1 slide at these limits, create 2-3 sub-slides for that step. Each sub-slide focuses on one concept or block type.

## Anti-"AI Slop" Design Rules

These rules prevent generic, text-heavy, visually flat slides. Every rule is mandatory.

1. **No walls of text** — Max 3 sentences per markdown block. If you need more, split into a separate slide.
2. **No single-block slides** — Every slide must have at least 2 blocks (except quiz-only slides).
3. **No adjacent repetition** — Consecutive slides must NOT lead with the same primary block type. If slide 4 leads with `mermaid`, slide 5 must lead with something different.
4. **Specific callout titles** — Never use generic titles like "Note", "Info", "Important". Use descriptive titles: "Why Immutability Matters", "Common Pitfall: Detached HEAD".
5. **Visual variety in accents** — Every deck must use at least 3 distinct `accent` colors. Monotone decks feel lazy.
6. **Mix media types** — A 15-slide deck should include at least: 2 videos, 2 mermaid diagrams, 2 quizzes, 3 code/callout blocks. No single block type should dominate.
7. **Meaningful card icons** — List items (cards/numbered) must have contextual emoji icons, not generic ones like a plain circle.
8. **Code brevity** — Code blocks max 10 lines. Show the essential snippet, not the whole file.

## Procedure

### Step 1: Read module files

Read all available files from the module directory. Extract:
- Module title and slug from `module.yaml`
- All walkthrough sections and their hints from `walkthrough.md`
- Key concepts, code examples, and diagrams from `content.md`
- Video URLs and tools from `resources.md`

### Step 2: Web research

For each walkthrough step, search the web for:

1. **YouTube videos** — Find short (5-20 min), high-quality explainers for the step's topic. Prefer:
   - Well-known educators (Fireship, Traversy, 3Blue1Brown, freeCodeCamp, etc.)
   - Videos with high view counts and recent uploads
   - Videos that match the step's specific concept, not just the broad topic
2. **Mermaid diagram ideas** — Search for common visual representations of the concept to inspire accurate mermaid blocks
3. **Interactive tools** — Find web tools the learner could use (tokenizers, playgrounds, visualizers) for embed blocks

**Video verification**: Every YouTube URL must be a real, working video. Use the video ID from `resources.md` hints when available. For new videos found via search, verify the URL exists.

### Step 3: Build the slide deck

Generate slides following these rules:

**Slide 1 — Welcome** (step: intro, layout: hero, background: gradient):
- Set `accent` to a warm color matching the module's tone
- `markdown` block: Module title as H1, 1-2 sentence overview from `module.yaml.description`
- `video` block: The best overview/intro video for the topic (from `resources.md` or web research)
- `list` block (style: cards): "What You'll Learn" — 3-5 items with emoji icons from the walkthrough's Introduction section

**Slide 2 — Overview/Roadmap** (step: intro):
- Set `accent` to a blue or neutral color
- `markdown` block: Brief roadmap of the lesson steps
- `list` block (style: numbered) with step icons: lesson steps with brief descriptions
- `callout` block (style: tip): Prerequisites or what to have ready

**Per-step slides** (step: 1, 2, 3...):

For each walkthrough step, create 1-3 slides based on the step's content and hints:

| Walkthrough hint | Slide block to generate |
|---|---|
| `<!-- hint:video youtube="ID" -->` | `video` block with that YouTube ID. Look up the title from `resources.md` |
| `<!-- hint:diagram mermaid-type="TYPE" topic="TOPIC" -->` | `mermaid` block — generate actual mermaid code for the topic using the specified type |
| `<!-- hint:terminal -->` | `terminal` block with `task`, `validations`, and `hints` from the walkthrough's `**Task:**` line and lesson.yaml scene data |
| `<!-- hint:card type="TYPE" title="TITLE" -->` | `callout` block with matching style and title |
| `<!-- hint:code language="LANG" -->` | `code` block with a relevant snippet from `content.md` |
| `<!-- hint:slides topic="TOPIC" slides="N" -->` | Generate N slides on that topic using mixed blocks |
| `<!-- hint:buttons ... -->` | `quiz` block adapted from the button options |
| `<!-- hint:celebrate -->` | `callout` (style: tip) summarizing the achievement |
| No hint | Generate concept slides from `content.md` — use markdown + callout + code/mermaid as appropriate |

**Quality rules per slide** (also enforced by Content Density Limits and Anti-"AI Slop" Rules above):
- 2-4 blocks per slide (never a single markdown block alone — except quiz-only slides)
- Respect content density limits — split when content exceeds the maximum for that slide type
- Mix block types — adjacent slides must NOT lead with the same primary block type
- Code blocks: max 10 lines, essential snippet only
- Mermaid content MUST start with a valid keyword (graph, flowchart, sequenceDiagram, classDiagram, etc.)
- Markdown: max 3 sentences per block — slides are visual, not text documents
- Callouts MUST have specific, descriptive titles — never "Note", "Info", or "Important"
- Every slide MUST have an `accent` color (see accent color guidelines above)
- Use at least 3 distinct accent colors across the deck for visual variety
- At least 2-3 slides should have `background: gradient`
- Each module should have at least 2 `quiz` blocks at key learning checkpoints
- Each module should have at least 2-3 `video` blocks (intro + step-specific)
- Each module should have at least 2-3 `mermaid` diagram blocks
- List items with `style: cards` must include contextual emoji `icon` fields

**Final slide** (step: last step number, layout: hero, background: gradient):
- `list` block (style: checklist) with `checked: true` — summarize what was learned
- Include a `callout` (style: tip) with "Next Steps" suggesting follow-up modules

### Step 4: Validate

Before writing the file, verify:
- [ ] Every walkthrough step has at least 1 slide
- [ ] Total slide count is 10-25 (not too few, not overwhelming)
- [ ] Every `hint:video` from the walkthrough has a corresponding `video` block
- [ ] Every `hint:diagram` has a corresponding `mermaid` block with real mermaid code
- [ ] All YouTube URLs use the `/embed/VIDEO_ID` format
- [ ] No slide has only a single block (except quiz-only slides)
- [ ] No slide exceeds its content density limit (see Content Density Limits)
- [ ] No markdown block exceeds 3 sentences
- [ ] Adjacent slides do NOT lead with the same primary block type
- [ ] All callout titles are specific and descriptive (no "Note", "Info", "Important")
- [ ] Mermaid content starts with a valid diagram keyword
- [ ] Code blocks are max 10 lines
- [ ] YAML is valid (proper indentation, no tabs, multiline strings use `|`)
- [ ] Every slide has an `accent` color
- [ ] At least 3 distinct accent colors used across the deck
- [ ] Welcome and final slides use `layout: hero` with `background: gradient`
- [ ] At least 2-3 slides use `background: gradient` for visual variety
- [ ] At least 2 `quiz` blocks exist across the deck
- [ ] At least 2 `video` blocks exist (intro + step-specific)
- [ ] At least 2 `mermaid` diagram blocks exist across the deck
- [ ] List items with `style: cards` include contextual emoji `icon` fields
- [ ] Deck has `mood` and `theme` fields set (if appropriate)
- [ ] Practice steps use `terminal` or `codepad` blocks (not static `code`)
- [ ] Terminal blocks have `task`, at least 1 `validation`, and at least 1 `hint`
- [ ] Codepad blocks have starter `code` and at least 1 `test`

### Step 5: Write the file

Write the validated `slides.yaml` to `packages/modules/<slug>/slides.yaml`.

## Example — Complete slides.yaml

```yaml
title: "Git — Version Control Fundamentals"
deckId: "git"
mood: professional
theme: terminal
slides:
  - title: "Welcome to Git"
    step: intro
    layout: hero
    accent: "#f0883e"
    background: gradient
    blocks:
      - type: markdown
        content: |
          # Git — Version Control Fundamentals
          Master Git from scratch — commits, branches, merges, and collaboration.
      - type: video
        url: "https://youtube.com/embed/hwP7WQkmECE"
        title: "Git Explained in 100 Seconds"
      - type: list
        style: cards
        items:
          - icon: "\ud83d\udcc1"
            title: "Repositories"
            description: "Create and initialize Git repos"
          - icon: "\ud83d\udce6"
            title: "Three Areas"
            description: "Working directory, staging, and repository"
          - icon: "\ud83c\udf3f"
            title: "Branching"
            description: "Work on features in parallel"

  - title: "The Three Areas"
    step: 2
    accent: "#a371f7"
    blocks:
      - type: mermaid
        content: |
          graph LR
            A[Working Dir] -->|git add| B[Staging Area]
            B -->|git commit| C[Repository]
      - type: callout
        style: concept
        title: "Key Mental Model"
        content: "Every file lives in one of three areas. `git add` promotes to staging, `git commit` saves to the repository."
      - type: quiz
        question: "What does `git add` do?"
        options:
          - label: "Creates a new branch"
            value: "branch"
          - label: "Moves changes to the staging area"
            value: "stage"
          - label: "Saves changes permanently"
            value: "commit"
        answer: "stage"
        explanation: "`git add` promotes changes from the working directory to the staging area. `git commit` then saves them permanently."

  - title: "Practice: Initialize a Repository"
    step: 3
    accent: "#3fb950"
    blocks:
      - type: markdown
        content: |
          ## Try It Yourself
          Create a project directory and initialize a Git repository.
      - type: terminal
        task: "Create a directory called my-project, cd into it, and run git init."
        validations:
          - pattern: "git init"
            label: "Repository initialized"
          - pattern: "ls.*-[alA]|find.*\\.git"
            label: "Explored the .git directory"
        hints:
          - "Start with: mkdir my-project && cd my-project"
          - "Run git init to create the repository"
          - "Use ls -la to see hidden files — what's that .git directory?"

  - title: "Code Challenge: Parse a Commit"
    step: 4
    accent: "#a371f7"
    blocks:
      - type: markdown
        content: |
          ## Write a Function
          Parse a git log line into its components.
      - type: codepad
        language: javascript
        code: |
          function parseCommit(line) {
            // Parse "abc1234 Fix the bug" into { hash, message }
          }
        tests:
          - input: "abc1234 Fix the bug"
            expected: '{"hash":"abc1234","message":"Fix the bug"}'
        hints:
          - "Use split(' ') to separate the hash from the message"

  - title: "Congratulations!"
    step: 7
    layout: hero
    accent: "#f0883e"
    background: gradient
    blocks:
      - type: list
        style: checklist
        items:
          - title: "Repositories"
            checked: true
            description: "git init, the .git directory"
          - title: "Three Areas"
            checked: true
            description: "Working dir → staging → repository"
      - type: callout
        style: tip
        title: "Next Steps"
        content: "Explore the `github` module to learn collaboration workflows."
```

## Batch Mode

When generating slides for multiple modules, process each independently. Use parallel subagents when possible — each subagent reads one module's files, does web research, and generates its slides.yaml.

For batch validation, check that all generated files parse as valid YAML and follow the schema.
