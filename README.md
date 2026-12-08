# Website Reverse Engineer Skill (`site-forensic-audit`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standard: Agent Skills](https://img.shields.io/badge/Standard-SKILL.md-black.svg)](https://agentskills.io)
[![IDE Support](https://img.shields.io/badge/Works%20With-Any%20AI%20IDE-brightgreen.svg)](#quick-installation-works-in-any-ai-ide)

An open-source **Agent Skill (`SKILL.md`)** that works in **any AI IDE** (Antigravity IDE, Cursor, Claude Code, Windsurf, GitHub Copilot, and CLI agents) to perform a black-box forensic audit of any live website URL and generate **6 clean-room architectural and design specification files** before writing a single line of code.

---

## Why Use Spec-Driven Website Reverse Engineering?

Prompting an AI coding assistant to _"clone this website"_ in one shot almost always leads to skipped features, hardcoded hex colors, broken mobile layouts, and `// TODO` placeholders.

**`site-forensic-audit`** forces your AI agent to act as a Principal Systems Architect first—inspecting desktop (`1440x900`), tablet (`768x1024`), and mobile (`390x844`) viewports, extracting computed CSS design tokens, mapping every interactive route, and locking the entire blueprint into 6 structured Markdown files.

---

## What This Skill Generates (The 6 Blueprint Files)

| File                  | Role                   | What It Captures                                                                                                   |
| :-------------------- | :--------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **`prd.md`**          | Product Requirements   | Every global feature, user flow, interactive widget, edge case, and acceptance criterion.                          |
| **`architecture.md`** | System Architecture    | Recommended tech stack, scalable folder tree, component archetypes, and client-side caching strategy.              |
| **`rules.md`**        | Engineering Guardrails | TypeScript strictness, design-token enforcement, privacy boundaries, and anti-placeholder rules.                   |
| **`design.md`**       | UI/UX & Design Tokens  | Exact CSS variables (colors, typography, spacing, radii, shadows), responsive breakpoints, and a rebranding layer. |
| **`tasks.md`**        | Phased Build Checklist | Granular milestones (`[ ]` to `[x]`) with concrete verification criteria for each slice of work.                   |
| **`memory.md`**       | Project Context & ADRs | Audit metadata, architecture decision records, site quirks, and session handoff notes.                             |

---

## Quick Installation (Works in Any AI IDE)

### Option 1: One-Command Universal Install (Recommended)

Run this command in your project terminal to install the skill automatically:

```bash
npx skills add rohitt08/website-reverse-engineer-skill
```

### Option 2: Manual Folder Setup (Any Editor)

Download or clone this repository and copy `skills/site-forensic-audit` into your editor's skills directory:

| AI Editor / Agent   | Project-Level Path                      | Global Path (All Projects)                        |
| :------------------ | :-------------------------------------- | :------------------------------------------------ |
| **Antigravity IDE** | `.agents/skills/site-forensic-audit/`   | `~/.gemini/config/skills/site-forensic-audit/`    |
| **Cursor**          | `.cursor/skills/site-forensic-audit/`   | `~/.cursor/skills/site-forensic-audit/`           |
| **Claude Code**     | `.claude/skills/site-forensic-audit/`   | `~/.claude/skills/site-forensic-audit/`           |
| **Windsurf**        | `.windsurf/skills/site-forensic-audit/` | `~/.codeium/windsurf/skills/site-forensic-audit/` |
| **GitHub Copilot**  | `.github/skills/site-forensic-audit/`   | `~/.copilot/skills/site-forensic-audit/`          |

---

## How to Reverse Engineer Any Website

1. Open an empty project folder in your AI IDE.
2. Open the AI agent chat and run:

```text
Use site-forensic-audit to reverse engineer [https://example.com](https://example.com) and generate the 6 spec files.
```

3. Review the generated `prd.md`, `architecture.md`, `rules.md`, `design.md`, `tasks.md`, and `memory.md` files in your root directory.
4. Customize brand colors or features in `design.md` and `prd.md`, then tell your agent to execute **Phase 0 of `tasks.md`**.

---

## Repository Structure

```text
website-reverse-engineer-skill/
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    └── site-forensic-audit/
        ├── SKILL.md
        └── references/
            └── file-schemas.md
```

---

## Clean-Room & Responsible Use

This skill performs **black-box behavioral and visual specification analysis** (inspecting public layout structure, CSS variables, and client-side workflows) to help developers build clean-room architectures and design systems. Do not use it to copy proprietary source code, trademarks, or copyrighted media assets.

---

## Frequently Asked Questions (FAQ)

### How does this skill work across different AI IDEs?

It follows the open **Agent Skills (`SKILL.md`)** specification with progressive disclosure (`references/file-schemas.md`). Every modern AI editor reads the YAML frontmatter inside `SKILL.md` to trigger the workflow automatically.

### What happens if a target website relies heavily on client-side JavaScript?

If your agent's built-in URL fetcher cannot execute JavaScript or access a headless browser (like Playwright), the skill's **Browser-Access Gate** instructs the agent to pause and ask you for the rendered DOM or computed CSS rather than guessing.

### Can I rebrand the website after generating the specs?

Yes. `design.md` isolates all brand-specific CSS tokens (accent colors, fonts, corner radii, shadows) in a dedicated **Rebranding Layer** so you can reskin the entire application before building Phase 1.

---

## Contributing & License

Issues, pull requests, and schema improvements are welcome. Released under the [MIT License](LICENSE).
