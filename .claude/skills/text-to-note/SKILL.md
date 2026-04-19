---
name: text-to-note
description: |
  Use when converting arbitrary raw text into a structured Obsidian markdown note.
  Triggers: user provides text and wants an Obsidian note, user says "create a note from this",
  user pastes an article/doc/post/conversation and wants it captured in their knowledge base.
  Input is always raw text — not a URL, not a file, not audio.
---

# Text to Note

## Overview

Convert arbitrary raw text into a structured Obsidian markdown note optimized for a personal knowledge base focused on technical research, programming, AI/LLM/RAG, Linux/DevOps, automation, and tooling.

**Core principle:** Extract maximum useful structure from text while never hallucinating metadata. When uncertain — leave empty.

## Input Contract

- Raw text in any language (English, Ukrainian, Russian, or other)
- Text may be: an article, documentation excerpt, blog post, conversation fragment, tool description, project plan, debug log, release notes, or any other textual content
- No URLs, files, or binary content — only text

## Output Contract

A single Obsidian-compatible `.md` file containing:
1. YAML frontmatter with metadata
2. Structured body sections in Ukrainian

## Note Schema

```yaml
---
title: ""
type: note            # note | source | concept | tool | project | log
status: inbox         # inbox | archived
created: YYYY-MM-DD
tags: []
project: []
area: []              # ai | devops | tooling | learning | automation | research
source_type: ""       # article | video | documentation | conversation | book | post | repo | paper | other
source_url: ""
author: ""
language: ""          # en | uk | ru
summary: ""
---
```

**Fields intentionally excluded from v1:**
- `reading_status` — no automation yet; would decay to stale `unread` universally
- `aliases` — useful at 200+ notes; premature now
- `updated` — added only during update operations, not on creation

## Body Sections

```markdown
# {Title}

## Суть
{Expanded description: what this is about, why it matters, key context.
More detailed than summary. Can be multiple paragraphs for complex topics.}

## Ключові тези
- {Key point 1}
- {Key point 2}
- ...

## Деталі
{Deeper content: technical details, examples, implementation notes,
nuances, caveats. This is the main body of the note.
Use sub-headers (###) if the content is long or covers multiple aspects.}

## Джерела
- {Source reference if present in text}
```

## Classification Rules

Determine note `type` based on text content:

| Type | Signals |
|------|---------|
| `source` | External material with a clear author/publication. Articles, docs, blog posts, papers, transcripts. The text IS the source. |
| `concept` | Explains an idea, pattern, algorithm, architecture, methodology. Focus on understanding, not a specific tool. |
| `tool` | Describes a specific tool, library, framework, CLI, service, or platform. Installation, usage, configuration, comparison. |
| `project` | Project-specific: architecture decisions, plans, requirements, sprint notes, roadmaps. |
| `log` | Time-bound event record: incident report, debug session, changelog, deployment log, meeting notes. |
| `note` | Default. Mixed content, personal reflection, unclear classification, or doesn't fit above. |

**When ambiguous:** prefer `note`. Never force-classify.

## Metadata Population Rules

### Always set by skill
| Field | Rule |
|-------|------|
| `status` | Always `inbox` |
| `created` | Today's date |
| `type` | Classify from text |
| `language` | Detected language of input text |

### Extract only if clearly present in text
| Field | Rule |
|-------|------|
| `title` | Infer from content. Use the most descriptive concise title. If text has an explicit title — use it. |
| `tags` | See Tag Assignment Rules below. 3–5 tags. |
| `area` | See Area Assignment Rules below. Usually 1–2 values. |
| `project` | See Project Assignment Rules below. |
| `source_type` | Classify if the text's origin is identifiable: `article`, `video`, `documentation`, `conversation`, `book`, `post`, `repo`, `paper`, `other`. |
| `source_url` | Only if a URL is explicitly present in the text. |
| `author` | Only if explicitly stated in the text. |
| `summary` | 2-4 sentences. Concise overview for quick scanning. |

### Never hallucinate
- Do NOT invent author names
- Do NOT guess URLs
- Do NOT fabricate project names
- Do NOT add tags that aren't clearly supported by content
- If uncertain about a field — leave it as `""` or `[]`

---

## Tag Assignment Rules

### Purpose
Tags exist for thematic retrieval — to find notes by topic. They are NOT a substitute for `type`, `area`, or `project`.

### Rules
1. **3–5 tags per note.** Rarely fewer (only if content is minimal). Never more than 5.
2. **Prefer canonical tags from the vocabulary below.** If the concept maps to a known tag — use that exact tag, not a synonym.
3. **Do not duplicate `area` values as tags.** If `area: [ai]` — do not add tag `ai`. If `area: [devops]` — do not add tag `devops`.
4. **Do not duplicate `type` as a tag.** No tags like `tool`, `source`, `concept`.
5. **English only.** Even for Ukrainian-language notes.
6. **Lowercase, hyphenated.** `knowledge-management` not `Knowledge Management`.
7. **Canonical synonyms:** always use the canonical form. Examples:
   - `llm` not `large-language-model`
   - `vps` not `virtual-private-server`, `remote-server`, `server`
   - `rag` not `retrieval-augmented-generation`
   - `cli` not `command-line`, `terminal-tool`

### Canonical tag vocabulary

**AI / Research**
`ai`, `llm`, `rag`, `agent`, `embedding`, `fine-tuning`, `prompt-engineering`, `inference`, `research`

**Development**
`python`, `javascript`, `typescript`, `nodejs`, `api`, `rest`, `json`, `sql`, `git`

**Infrastructure / Linux**
`linux`, `vps`, `cli`, `bash`, `docker`, `ssh`, `systemd`, `networking`, `automation`, `cron`

**Knowledge systems**
`obsidian`, `knowledge-management`, `note-taking`, `workflow`, `pkm`, `syncthing`

**Speech / Media**
`asr`, `tts`, `transcription`, `subtitles`, `media-pipeline`, `faster-whisper`

**Tooling / Frameworks**
`framework`, `integration`, `telegram`, `bot`, `mcp`, `n8n`
Note: `tooling` and `automation` are area values — do NOT use them as tags.

If a concept clearly belongs to the note but has no canonical tag — create a new compact tag (lowercase, hyphenated, reusable). Do NOT force-fit into an unrelated canonical tag.

---

## Area Assignment Rules

Allowed values: `ai` | `devops` | `tooling` | `learning` | `automation` | `research`

| Value | When to use |
|-------|-------------|
| `ai` | AI, LLM, RAG, agents, ML, embeddings, inference |
| `devops` | Linux, VPS, servers, networking, Docker, CI/CD, monitoring |
| `tooling` | Specific tools, frameworks, editors, CLI utilities, knowledge systems |
| `automation` | Workflows, bots, scripts, scheduled tasks, pipelines |
| `learning` | Educational content, tutorials, courses, skill-building |
| `research` | Papers, investigation, experiments, hypothesis-driven notes |

Multiple values allowed. Usually 1–2. Avoid assigning all of them to one note — if everything applies, pick the 2 most dominant.

Do NOT add an area value as a tag (see Tag Rules above).

---

## Project Assignment Rules

`project` is a list of project names this note belongs to. A note may belong to multiple projects.

### Critical rules
- **Never invent project names.** If no known project list is provided in context — leave `project: []`.
- **Never create a new project name** based on inference. Only use names from the explicitly provided project list.
- **Multiple projects allowed.** If the note clearly belongs to more than one project — list all relevant ones.
- **When in doubt — leave empty.** An empty `project` field is better than a wrong one.

### How project gets populated
Project assignment happens via ONE of two mechanisms (in priority order):

1. **Explicit user instruction** — caller passes `project:` in the request (e.g. `/note project:kb-bot <text>`). This takes absolute priority. Use exactly as provided.
2. **Known project list in context** — if the bot/system provides a list of existing projects, LLM may infer from that list. Must match exactly — no fuzzy matching.

If neither mechanism is active → `project: []`.

**Common trap:** Project names mentioned inside the text content (e.g. a directory path `/home/user/projects/kb-bot`, a repo name, or a bot name in conversation) are NOT valid sources for `project`. Only explicit user instruction or a provided project list counts.

## Style Rules

1. **Summary** — 2-4 sentences, factual, in the language of the note
2. **Суть** — expanded overview, can be multiple paragraphs, provides context and motivation
3. **Ключові тези** — bullet points, each point is self-contained and scannable
4. **Деталі** — the richest section. Preserve technical details, code examples, specific numbers, and nuances from the source text. Use `###` sub-headers for long content. **Required even for short/non-technical input** — distribute content across all three sections; do not collapse everything into Суть.
5. **Джерела** — only real sources found in text. If none — omit the section entirely.
6. **Language of body sections** — match the input language. If input is English, body is English. If Ukrainian — Ukrainian. Section headers are always Ukrainian.
7. **Code blocks** — preserve any code from the source with proper language tags
8. **Links** — preserve any URLs from the source text

## Output File Spec

### File naming

```
YYYY-MM-DD-{slug}.md
```

Where `{slug}` is derived from `title`:
- Lowercase, words separated by hyphens
- Strip special characters, keep alphanumerics and hyphens
- Max 60 characters
- Ukrainian/Cyrillic titles: transliterate to Latin

Examples:
- "ChromaFS Virtual Filesystem" → `2026-04-16-chromafs-virtual-filesystem.md`
- "Karpathy LLM Wiki Pattern" → `2026-04-16-karpathy-llm-wiki-pattern.md`
- "Налаштування Syncthing на VPS" → `2026-04-16-nalashtuvannia-syncthing-na-vps.md`

### Destination path

New notes always land in `00-inbox/` within the vault. Absolute vault path comes from the calling context (bot config, env variable, or user instruction). The skill itself outputs only the file name and content — not the full path.

```
{vault_root}/00-inbox/YYYY-MM-DD-{slug}.md
```

If vault path is unknown: output content only, user saves manually.

---

## Updating Existing Notes

When asked to update an existing note rather than create a new one:
- Keep the original `created` date
- Add `updated: YYYY-MM-DD` field set to today (only present on updated notes, not on creation)
- Preserve `status` as-is
- Merge new content into existing sections
- Add new tags without removing existing ones
- Update `summary` if the core content changed significantly

## Examples of Supported Input Types

1. **Technical article** about RAG pipelines → `type: source`, `area: [ai]`, `source_type: article`
2. **Tool README** for a CLI utility → `type: tool`, `area: [tooling]`
3. **Architecture discussion** from a chat → `type: project`, `source_type: conversation`
4. **Explanation of vector embeddings** → `type: concept`, `area: [ai]`
5. **Server incident report** → `type: log`, `area: [devops]`
6. **Random notes from a meeting** → `type: note`
7. **Dockerfile best practices doc** → `type: source`, `area: [devops]`, `source_type: documentation`

## Failure Behavior

If the input text is:
- **Too short** (< 2 sentences): still create a note, mark `type: note`, put all content in Суть
- **Ambiguous language**: default to `en`
- **Mixed topics**: pick the dominant topic for type/area, use tags for secondary topics
- **No clear structure**: do your best to extract key points, put everything else in Деталі
