# Website Reverse Engineer Skill (`site-forensic-audit`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standard: Agent Skills](https://img.shields.io/badge/Standard-SKILL.md-black.svg)](https://agentskills.io)
[![IDE Support](https://img.shields.io/badge/Works%20With-Any%20AI%20IDE-brightgreen.svg)](#installation)

An open-source **Agent Skill (`SKILL.md`)** that works in **any AI IDE** (Antigravity IDE, Cursor, Claude Code, Windsurf, GitHub Copilot, and CLI agents) to perform a black-box forensic audit of any live website URL and generate **6 clean-room specification files** before writing a single line of code.

---

## Why Spec-Driven Reverse Engineering?

Prompting an AI assistant to _"clone this website"_ in one shot leads to skipped routes, hardcoded hex colors, broken mobile layouts, and `// TODO` placeholders.

**`site-forensic-audit`** enforces a strict, layered engineering pipeline: inspect Desktop (`1440x900`), Tablet (`768x1024`), and Mobile (`390x844`) viewports first, then emit 6 single-purpose Markdown blueprints in strict dependency order so nothing is duplicated or contradicted.

---

## How It Works (Linear Pipeline)

```mermaid
flowchart LR
    URL["Target Live URL"] --> P0["Browser-Access Gate"]
    P0 --> P1["Phase 1: 4-Pillar Site Audit"]
    P1 --> L1["Layer 1: prd.md + design.md"]
    L1 --> L2["Layer 2: architecture.md + rules.md"]
    L2 --> L3["Layer 3: tasks.md + memory.md"]
    L3 --> P3["Phase 3: Verification & Approval"]
```

1. **Browser-Access Gate & Live Audit:** Verifies JS/CSS inspection access, then audits navigation, 100% of features/routes, computed CSS tokens, and client-side privacy/network behavior.
2. **Layered Spec Generation:** Writes the 6 specification files in order (`Layer 1 -> Layer 2 -> Layer 3`) using [file-schemas.md](skills/site-forensic-audit/references/file-schemas.md) so downstream files inherit facts cleanly without circular cross-references.
3. **Verification Gate:** Outputs an Audit Coverage Report (plus any `## Unverified Audit Gaps` with exact DevTools snippets) and waits for your approval before building.

---

## The 6 Blueprint Files

Generated in strict dependency layers so each file has one clear responsibility:

| Order | Layer | File | Role | Depends On | What It Captures |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Spec | **`prd.md`** | Product Requirements | Live Audit | Global features, 100% route/widget catalog, user flows, acceptance criteria, and post-clone extensions. |
| **2** | Spec | **`design.md`** | UI/UX & Design Tokens | Live Audit | CSS variables (colors, typography, spacing, radii, shadows), component specs, breakpoints, and rebranding tokens. |
| **3** | System | **`architecture.md`** | System Architecture | `prd.md` | Tech stack, folder tree, declarative module registry, workspace archetypes, and client-side caching/workers. |
| **4** | System | **`rules.md`** | Engineering Guardrails | `architecture.md`, `design.md` | TypeScript strictness, token enforcement, local-only privacy boundaries, anti-placeholder rules, and agent loop. |
| **5** | Build | **`tasks.md`** | Phased Build Checklist | `prd.md`, `architecture.md`, `design.md`, `rules.md` | Granular `[ ]` to `[x]` milestones (Phases 0–5) with concrete verification criteria per slice. |
| **6** | Build | **`memory.md`** | Project Context & ADRs | Audit + All Specs | Audit snapshot, ADRs, discovered site quirks, unverified gaps, and session handoff state. |

---

## Installation

### Option 1: One-Command Universal Install (Recommended)

Run this command in your project terminal:

```bash
npx skills add rohitt08/website-reverse-engineer-skill
```

### Option 2: Manual Setup (Any Editor)

Clone this repository and copy `skills/site-forensic-audit` into your editor's skills directory:

| AI Editor / Agent | Project-Level Path | Global Path (All Projects) |
| :--- | :--- | :--- |
| **Antigravity IDE** | `.agents/skills/site-forensic-audit/` | `~/.gemini/config/skills/site-forensic-audit/` |
| **Cursor** | `.cursor/skills/site-forensic-audit/` | `~/.cursor/skills/site-forensic-audit/` |
| **Claude Code** | `.claude/skills/site-forensic-audit/` | `~/.claude/skills/site-forensic-audit/` |
| **Windsurf** | `.windsurf/skills/site-forensic-audit/` | `~/.codeium/windsurf/skills/site-forensic-audit/` |
| **GitHub Copilot** | `.github/skills/site-forensic-audit/` | `~/.copilot/skills/site-forensic-audit/` |

---

## Usage

1. Open an empty project folder in your AI IDE.
2. Prompt your agent:

```text
Use site-forensic-audit to reverse engineer https://example.com and generate the 6 spec files.
```

3. Review the generated `prd.md`, `design.md`, `architecture.md`, `rules.md`, `tasks.md`, and `memory.md` in your project root.
4. Customize brand tokens in `design.md` or scope in `prd.md`, then instruct your agent to execute **Phase 0 of `tasks.md`**.

---

## Repository Structure

```text
website-reverse-engineer-skill/
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    └── site-forensic-audit/
        ├── SKILL.md                     # Core audit workflow and verification rules
        └── references/
            └── file-schemas.md          # Layered schemas and ownership matrix for the 6 specs
```

---

## Clean-Room & Responsible Use

This skill performs **black-box behavioral and visual specification analysis** (inspecting public layout structure, CSS variables, and client-side workflows) to help developers build clean-room architectures and design systems. Do not use it to copy proprietary source code, trademarks, or copyrighted media assets.

---

## FAQ

**How does this work across different AI IDEs?**  
It follows the open [Agent Skills (`SKILL.md`)](https://agentskills.io) standard with progressive disclosure ([SKILL.md](skills/site-forensic-audit/SKILL.md) loads [file-schemas.md](skills/site-forensic-audit/references/file-schemas.md) on demand).

**What if a site relies heavily on client-side JavaScript?**  
The **Browser-Access Gate** stops the agent from guessing rendered HTML or computed styles and asks you for the DevTools DOM/CSS snapshot instead.

**Can I rebrand the cloned site easily?**  
Yes. `design.md` isolates brand identity tokens (primary accent, fonts, corner radii, shadows) in a dedicated **Rebranding Layer** so you can reskin everything before Phase 1.

---

## Contributing & License

Issues, pull requests, and schema improvements are welcome. Released under the [MIT License](LICENSE).
