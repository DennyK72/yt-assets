# CLAUDE.md

This file guides AI assistants (Claude Code and others) working in this repository.

## What this repository is

This is **`yt-assets`** — the public companion-asset repository for the Korean
YouTube channel **시민개발자 구씨 ([@citizendev9c](https://youtube.com/@citizendev9c))**.

It is a **content / documentation repository, not a software project.** There is
no application to build, no test suite, and no runtime. Each video published on
the channel gets its own folder containing a written tutorial/guide
(`README.md`, in Korean) plus the screenshots and diagrams referenced by that
guide. Subscribers use this repo to find and reuse the materials shown in videos.

Treat the work here as **technical writing and asset organization**, not coding.
The dominant content language is **Korean** — preserve it (see
[Language & tone](#language--tone)).

## Repository structure

The repo is organized as a two-to-three level taxonomy: **category → (tool) →
per-video folder**.

```
yt-assets/
├── README.md                  # Top-level repo intro + directory guide (Korean)
├── CLAUDE.md                  # This file
├── .gitignore                 # Ignores .DS_Store
├── ai-productivity/           # AI productivity tools & workflows
│   ├── chatgpt-mcp-25-09-20/
│   │   ├── README.md          # The guide (Korean)
│   │   └── *.png              # Screenshots/diagrams referenced by the guide
│   ├── mcp-gdrive-25-04-12/
│   │   ├── README.md
│   │   └── index.ts           # (rare) a code asset shown in the video
│   └── ...
└── automation/                # Automation tools & workflows
    ├── claude-code/           # Grouped by tool (Claude Code videos)
    │   ├── claude-code-skills-26-03-14/
    │   └── ...
    ├── hermes-agent/          # Grouped by tool
    ├── n8n/                   # Grouped by tool (largest group)
    └── workspacestudio/       # Grouped by tool
```

### Categories (top level)

- **`ai-productivity/`** — Guides about AI tools for productivity (ChatGPT,
  Gemini, NotebookLM, Notion, Perplexity, Google Workspace AI, Replit, etc.).
  Per-video folders sit directly under the category.
- **`automation/`** — Automation guides, **grouped by tool** in a middle layer:
  - `claude-code/` — Claude Code tutorials (skills, scheduler, memory, etc.)
  - `n8n/` — n8n workflow tutorials (the largest collection)
  - `hermes-agent/` — Hermes agent tutorials
  - `workspacestudio/` — Google WorkspaceStudio tutorials

> The `README.md` at the repo root also mentions `vibecoding/`,
> `nocode-mastery/`, and `resources/` as planned categories. These directories
> do **not** exist yet — create them only when a video actually belongs there.

## Naming conventions

### Per-video folders

Format: **`<kebab-case-slug>-YY-MM-DD`**

- Lowercase, words joined by hyphens (kebab-case).
- A two-digit date suffix `YY-MM-DD` marking the video's publish date.
- Examples: `claude-code-skills-26-03-14`, `mcp-gdrive-25-04-12`,
  `n8n-evaluation-26-01-10`.

A few older folders omit the date suffix (e.g. `google-workspace-ai/`,
`n8n/nanobanana-free/`). When **creating** a new folder, **always include the
date suffix** to match the dominant convention.

### Files inside a folder

- The guide is always **`README.md`** (renders automatically on GitHub).
- Images are PNGs with descriptive kebab-case names, often numbered to indicate
  order: `01-roles-claude-codex.png`, `02-project-board.png`,
  `workflow-ex1.png`, `thumbnail.png`. Generic names like `image.png` exist but
  prefer descriptive names for new assets.
- Occasionally a code/data asset accompanies a guide
  (e.g. `ai-productivity/mcp-gdrive-25-04-12/index.ts`,
  `automation/n8n/human-in-the-loop-25-06-07/research-agent.md`). Keep these in
  the same folder.

## README (guide) conventions

Each per-video `README.md` follows a consistent structure. Mirror it when
creating or editing a guide:

1. **`# Title`** — A single H1 with a descriptive Korean title, often with an
   em-dash subtitle (e.g. `# Claude Code Skills 완벽 가이드 — 제작부터 배포까지`).
2. **A hero image or badge** right after the title — usually a local screenshot
   (`![alt](./image.png)`) or a shields.io badge.
3. **One- or two-sentence intro** describing what the guide covers.
4. **`## 목차`** (Table of Contents) — anchor links to the sections below. Longer
   guides include nested sub-bullets.
5. **Body sections** (`##` / `###`) walking through the tutorial step by step.
   Heavy use of:
   - Numbered step lists and screenshots interleaved with the steps.
   - Markdown tables for comparisons (e.g. 프롬프트 vs Skills).
   - Fenced code blocks for SQL, prompts, shell commands, YAML, etc.
   - Blockquote callouts (`>`) for tips and warnings (often with emoji like
     ⚠️ / 💡 / ✅ / ❌).
6. **`## FAQ`** or **`## 트러블슈팅`** near the end (common but not universal).
7. **`## 참고 자료`** (References) with external links when relevant.
8. Optional closing line, sometimes after a `---` rule, with a summary or the
   copyright `© 2025 시민개발자 구씨 (@citizendev9c)`.

### Image references

- Reference local images with **relative paths**: `![alt](./diagram.png)`.
- Place images in the **same folder** as the `README.md` that uses them.
- Verify every image link resolves to a file that exists in the folder; verify
  every PNG in the folder is referenced by the guide (orphan images are usually
  a mistake).

## Language & tone

- **Write content in Korean.** Titles, body, tables, callouts, and FAQs are all
  Korean. Technical terms (n8n node names, API names, CLI commands, English UI
  labels) stay in their original English form, often with a Korean gloss.
- Tone is friendly, practical, and instructional — aimed at "citizen developers"
  and non-developers. Analogies and step-by-step hand-holding are the norm.
- Do **not** translate existing Korean content to English unless explicitly
  asked. When editing, match the surrounding language and voice.

## Common tasks

### Adding assets for a new video

1. Pick the right category/tool folder (`ai-productivity/` or
   `automation/<tool>/`). Create a new tool sub-folder under `automation/` only
   if the tool doesn't already have one.
2. Create `<slug>-YY-MM-DD/` using the publish date.
3. Add `README.md` following the [README conventions](#readme-conventions)
   above, plus the referenced PNGs in the same folder.
4. Optionally add an entry to the root `README.md`'s topic guide and update its
   "업데이트 기록" (changelog) section.

### Editing an existing guide

- Edit the relevant `README.md` in place; keep Korean and the existing
  structure. Don't reformat or reorder sections wholesale unless asked.
- If you add/rename an image, update the corresponding `![...]` reference (and
  the `## 목차` anchors if you add/rename sections).

## Known quirks (do not "fix" silently)

- `automation/n8n/new-datatable-25-09-27/README..md` has a **double dot** in its
  filename (should be `README.md`). It therefore does not render as the folder's
  default page on GitHub. Flag/fix this only if the task calls for it.
- Several folders predate the date-suffix convention and have no date (listed in
  [Naming conventions](#naming-conventions)). Leave existing names as-is.
- `README..md`, `index.ts`, and a stray `research-agent.md` are intentional
  per-video assets, not repo-wide infrastructure.

## Git & workflow

- This is a normal git repo hosted at `dennyk72/yt-assets`. Default branch is
  `main`.
- Commits are content changes (new folders, guides, images). Use clear,
  descriptive commit messages; group a video's assets into a coherent commit.
- `.gitignore` only excludes `.DS_Store` (macOS). Don't commit OS cruft.
- There is **nothing to build, lint, or test** — do not invent build/test steps.
  "Validation" here means: links resolve, images exist and are referenced,
  Markdown renders, and Korean text reads correctly.
