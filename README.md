# Socrates Community Pack

A curated collection of learning modules for the [Socrates](https://github.com/shayke-cohen/Socrates) teaching platform. Each module teaches a topic through Socratic dialogue, interactive exercises, quizzes, games, and visual slides.

## Modules

| Module | Description | Difficulty |
|--------|-------------|------------|
| **claude-code** | Master Claude Code: install, conversation modes, CLAUDE.md, built-in tools, and shipping code from the terminal | Beginner |
| **mcp-servers** | Understand MCP architecture, configure servers, and build your own MCP server for AI agents | Intermediate |
| **notebooklm** | Google NotebookLM: upload sources, ask grounded questions, generate study guides, and create Audio Overviews | Beginner |
| **preparing-pizza** | Pizza from scratch: dough science, fermentation, sauce, toppings, and oven techniques across classic styles | Beginner |
| **writing-skills** | Write SKILL.md files that give Claude Code and Cursor specialized capabilities | Intermediate |

## Installation

### From the Socrates Canvas (Settings)

1. Open the Socrates canvas (desktop app or `http://localhost:5173`)
2. Go to **Settings** > **Community Packs** > **Discover**
3. Find "community-essentials" and click **Install**

### From the CLI

```bash
# Clone directly
git clone https://github.com/shayke-cohen/socrates-community-pack ~/.socrates/modules/socrates-community-pack
```

### From the teaching agent

```
/teach:learn claude-code
```

The agent will find the module from installed packs automatically.

## Module File Structure

Each module contains 10 files:

```
modules/<slug>/
  module.yaml      # Metadata: title, slug, XP, tags, triggers, visuals
  content.md       # Reference content — the "textbook"
  walkthrough.md   # Socratic step-by-step lesson with questions and checkpoints
  lesson.yaml      # Scene graph — orchestrates the canvas and AI agent
  slides.yaml      # Pre-built visual slide deck for the canvas
  exercises.md     # 3-5 hands-on exercises with validation and hints
  quiz.md          # 4-8 multiple-choice questions with explanations
  quick-ref.md     # Cheat sheet / command reference
  resources.md     # Curated external resources (videos, articles, books, tools)
  game.yaml        # Interactive games (command-sprint, speed-round, scenario)
```

## Contributing

We welcome new modules! This pack includes authoring skills to guide you:

### Authoring Skills

The `skills/` directory contains three AI skill files that guide module creation:

| Skill | What it does |
|-------|-------------|
| `skills/author/SKILL.md` | Full module authoring guide — walks through creating every file |
| `skills/lesson-author/SKILL.md` | Generate `lesson.yaml` — the scene graph for the lesson runtime |
| `skills/slide-author/SKILL.md` | Generate `slides.yaml` — visual slide decks for the canvas |

### How to Create a Module

1. **Plan your topic** — Choose a focused topic with clear learning outcomes
2. **Use the author skill** — Feed `skills/author/SKILL.md` to Claude Code or Cursor as context, then follow its step-by-step process
3. **Generate lesson and slides** — Use the `lesson-author` and `slide-author` skills after content is written
4. **Validate** — Ensure all 10 files exist and follow the schema
5. **Submit a PR** — Add your module under `modules/<slug>/` and update `pack.yaml`

### Quality Checklist

- [ ] `module.yaml` has all required fields and reasonable XP values
- [ ] `content.md` is 80-150 lines with code examples and diagrams
- [ ] `walkthrough.md` has 5-10 Socratic steps with questions and checkpoints
- [ ] `walkthrough.md` has 4-8 agent hints (`<!-- hint:... -->`)
- [ ] `lesson.yaml` has 10-25 scenes with proper section grouping
- [ ] `slides.yaml` has 10-25 slides with mixed block types and 3+ accent colors
- [ ] `exercises.md` has 3-5 exercises with validation criteria and hints
- [ ] `quiz.md` has 4-8 questions with 2+ visual quiz types (drag-order, matching, fill-blank)
- [ ] `quick-ref.md` is scannable and fits on one screen
- [ ] `resources.md` has 8-15 curated resources with annotations
- [ ] `game.yaml` has 10 challenges and accurate answers

## Managing Modules

Installed pack modules can be individually enabled/disabled from **Settings** > **Community Packs** in the canvas. Disabled modules are excluded from module listings and teaching sessions without uninstalling the pack.

## License

MIT
