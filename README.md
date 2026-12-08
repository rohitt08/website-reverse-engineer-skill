# Website Reverse Engineer Skill (`site-forensic-audit`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standard: Agent Skills](https://img.shields.io/badge/Standard-SKILL.md-black.svg)](https://agentskills.io)
[![IDE Support](https://img.shields.io/badge/Supported%20Agents%2FIDEs-10-brightgreen.svg)](#installation)

An open-source **Agent Skill (`SKILL.md`)** built for **Claude Code, Cursor, Gemini CLI, Codex, Antigravity 2.0, Antigravity CLI, GitHub Copilot, Kiro CLI, OpenCode, and AdaL** to perform a black-box forensic audit of any live website URL and generate **6 clean-room specification files** before writing a single line of code.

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

### Option 1: One-Command Install (Recommended, Zero Prompts)

Install straight into your detected agent/IDE with no confirmation prompts:

```bash
npx skills add rohitt08/website-reverse-engineer-skill -y
```

Or install **globally** across all projects:

```bash
npx skills add rohitt08/website-reverse-engineer-skill -g -y
```

To target specific agent(s)/IDE(s) directly and skip the interactive agent picker:

```bash
npx skills add rohitt08/website-reverse-engineer-skill -a claude-code -y
```

Or install for all 10 supported agents/IDEs in one shot:

```bash
npx skills add rohitt08/website-reverse-engineer-skill -a claude-code cursor gemini-cli codex antigravity antigravity-cli github-copilot kiro-cli opencode adal -y
```

> **Note for Antigravity 2.0:** In `npx skills`, the `--agent` ID for **Antigravity 2.0** is `antigravity`. If you install via GitHub CLI (`gh skill`), use `antigravity2.0`:
>
> ```bash
> gh skill preview rohitt08/website-reverse-engineer-skill skills/site-forensic-audit/SKILL.md
> gh skill install rohitt08/website-reverse-engineer-skill skills/site-forensic-audit/SKILL.md --agent antigravity2.0
> ```

### Option 2: Manual Setup (Supported Agents & IDEs)

Clone this repository and copy `skills/site-forensic-audit` into the path for your agent/IDE:

| Agent / IDE | `--agent` ID | Project-Level Path | Global Path (All Projects) |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `claude-code` | `.claude/skills/site-forensic-audit/` | `~/.claude/skills/site-forensic-audit/` |
| **Cursor** | `cursor` | `.agents/skills/site-forensic-audit/` | `~/.cursor/skills/site-forensic-audit/` |
| **Gemini CLI** | `gemini-cli` | `.agents/skills/site-forensic-audit/` | `~/.gemini/skills/site-forensic-audit/` |
| **Codex** | `codex` | `.agents/skills/site-forensic-audit/` | `~/.agents/skills/site-forensic-audit/` |
| **Antigravity 2.0** | `antigravity` | `.agents/skills/site-forensic-audit/` | `~/.gemini/config/skills/site-forensic-audit/` |
| **Antigravity CLI** | `antigravity-cli` | `.agents/skills/site-forensic-audit/` | `~/.gemini/antigravity-cli/skills/site-forensic-audit/` |
| **GitHub Copilot** | `github-copilot` | `.agents/skills/site-forensic-audit/` | `~/.copilot/skills/site-forensic-audit/` |
| **Kiro CLI** | `kiro-cli` | `.kiro/skills/site-forensic-audit/` | `~/.kiro/skills/site-forensic-audit/` |
| **OpenCode** | `opencode` | `.agents/skills/site-forensic-audit/` | `~/.config/opencode/skills/site-forensic-audit/` |
| **AdaL** | `adal` | `.adal/skills/site-forensic-audit/` | `~/.adal/skills/site-forensic-audit/` |

---

## Usage

1. Open an empty project folder in a supported agent or IDE.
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

**How does this work across all 10 supported agents and IDEs?**  
It follows the open [Agent Skills (`SKILL.md`)](https://agentskills.io) standard with progressive disclosure ([SKILL.md](skills/site-forensic-audit/SKILL.md) loads [file-schemas.md](skills/site-forensic-audit/references/file-schemas.md) on demand).

**What if a site relies heavily on client-side JavaScript?**  
The **Browser-Access Gate** stops the agent from guessing rendered HTML or computed styles and asks you for the DevTools DOM/CSS snapshot instead.

**Can I rebrand the cloned site easily?**  
Yes. `design.md` isolates brand identity tokens (primary accent, fonts, corner radii, shadows) in a dedicated **Rebranding Layer** so you can reskin everything before Phase 1.

---

## Contributing & License

Issues, pull requests, and schema improvements are welcome. Released under the [MIT License](LICENSE).
