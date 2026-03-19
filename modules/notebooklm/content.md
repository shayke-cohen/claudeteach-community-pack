# Google NotebookLM — AI-Powered Research and Learning

<!-- hint:slides topic="Google NotebookLM: source-grounded AI research, Audio Overviews, study materials" slides="4" -->

## What is NotebookLM?

NotebookLM is a free AI research tool from Google that lets you upload your own sources — PDFs, websites, YouTube videos, Google Docs, text files — and then ask questions, generate summaries, and create study materials grounded entirely in those sources. Unlike general chatbots, NotebookLM doesn't make things up from its training data; it answers strictly from the documents you provide.

The headline feature is **Audio Overview**: NotebookLM generates a natural-sounding podcast-style conversation between two AI hosts who discuss your sources. It turns dense documents into something you can listen to while walking or commuting.

## Getting Started

1. Go to [notebooklm.google](https://notebooklm.google/)
2. Sign in with a Google account
3. Click **New Notebook**
4. Upload your sources

Each notebook is a self-contained research environment. You can have multiple notebooks for different projects.

## Sources → NotebookLM → Outputs

```mermaid
flowchart TD
    Sources["Sources\n(PDF, URL, YouTube,\nGoogle Docs, Text)"]
    Sources --> NotebookLM["NotebookLM\n(Grounded AI)"]
    NotebookLM --> Grounded["Grounded Answers\nwith Citations"]
    NotebookLM --> Study["Study Guide"]
    NotebookLM --> Audio["Audio Overview\n(Podcast-style)"]
    NotebookLM --> Notes["Notes &\nBriefings"]
```

## Uploading Sources

NotebookLM supports several source types:

| Source Type | How to Add | Notes |
|-------------|-----------|-------|
| Google Docs | Link from Drive | Real-time sync |
| PDFs | Upload file | Up to 500,000 words per source |
| Websites | Paste URL | Captures text content |
| YouTube | Paste video URL | Uses transcript/captions |
| Plain text | Copy-paste | Quick notes and excerpts |
| Google Slides | Link from Drive | Extracts text from slides |

You can add up to 50 sources per notebook. More sources give the AI more context to work with.

## Asking Questions

Once sources are loaded, type questions in the chat. NotebookLM answers using only your uploaded content and cites which source each claim comes from.

Good question patterns:

- **Summarize:** "Summarize the key findings from [document name]"
- **Compare:** "Compare the approaches described in Source A vs. Source B"
- **Extract:** "What are the main recommendations in the report?"
- **Explain:** "Explain the methodology described in chapter 3 in simpler terms"
- **Synthesize:** "What themes appear across all my sources?"

NotebookLM adds inline citations (numbered footnotes) so you can verify every claim against the original source.

## Generating Study Materials

NotebookLM can generate several types of structured output:

### Study Guide

A comprehensive review document with key concepts, definitions, and questions. Useful for exam prep or getting up to speed on a new domain.

### Briefing Document

A concise executive summary hitting the main points across all sources. Good for sharing with colleagues who don't have time to read everything.

### FAQ

A list of frequently asked questions and answers derived from your sources. Helpful for onboarding docs or knowledge base articles.

### Timeline

A chronological ordering of events mentioned in your sources. Useful for historical research or project retrospectives.

### Table of Contents

An organized outline of topics covered across your sources.

## Audio Overview

Audio Overview is NotebookLM's signature feature. It generates a 5-15 minute podcast-style conversation where two AI hosts discuss your sources in a natural, engaging way.

### How It Works

```mermaid
flowchart LR
    Sources["Your Sources"] --> Process["AI Processing"]
    Process --> Script["Conversation Script"]
    Script --> Audio["Audio Overview"]
    Audio --> Listen["Listen / Download"]
```

1. Click the **Audio Overview** button
2. Optionally, provide focus instructions ("Focus on the technical architecture" or "Explain it for a non-technical audience")
3. Wait 2-5 minutes for generation
4. Listen in-browser or download the MP3

### Customizing Audio Overviews

You can guide the conversation with instructions:

- "Focus on practical applications, not theory"
- "Explain concepts as if the listener is a beginner"
- "Emphasize the differences between approach A and approach B"
- "Keep it under 5 minutes"

### Limitations

- Generated audio cannot be edited after creation
- Voices and speaking style are fixed (two hosts, conversational tone)
- Complex tables or code are summarized verbally, not read literally
- Generation takes 2-5 minutes depending on source volume

## Organizing Notebooks

### Notes

You can save AI responses as **notes** within the notebook. Notes persist and can be referenced later. Use them to build up an evolving research document.

### Multiple Notebooks

Separate projects into different notebooks:

- One notebook per research paper or project
- One notebook for a course or study topic
- One notebook for meeting notes from a specific team

### Sharing

Notebooks can be shared with collaborators (view or edit access), similar to Google Docs sharing.

## Effective Workflows

### Research Synthesis

1. Upload 5-10 papers on a topic
2. Ask: "What are the key themes across all sources?"
3. Follow up: "Where do the sources disagree?"
4. Generate a briefing document for your team
5. Create an Audio Overview for commute listening

### Study and Exam Prep

1. Upload lecture slides, textbook chapters, and notes
2. Generate a study guide
3. Ask specific questions about confusing concepts
4. Generate an FAQ for quick review
5. Listen to the Audio Overview as passive review

### Meeting and Document Prep

1. Upload agenda, previous meeting notes, and relevant docs
2. Ask: "What decisions were made in the last 3 meetings?"
3. Ask: "What open items still need resolution?"
4. Generate a briefing document to share before the meeting

## Limitations to Know

| Limitation | Detail |
|-----------|--------|
| Source-grounded only | Cannot answer from general knowledge — only from your uploads |
| 50 source limit | Per notebook |
| 500K words per source | Very large documents may need splitting |
| No real-time web | Cannot browse the internet; only processes uploaded content |
| English-focused | Best quality in English; other languages have varying results |
| No API | Web interface only — no programmatic access |

## Best Practices

1. **Curate your sources** — quality in, quality out. Remove irrelevant documents
2. **Use focus instructions** for Audio Overviews to get targeted conversations
3. **Verify citations** — click the footnotes to confirm claims against the original
4. **Iterate questions** — start broad ("summarize this"), then drill down ("explain section 3")
5. **Combine source types** — mix PDFs, videos, and websites for richer context
