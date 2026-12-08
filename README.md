# Website Reverse Engineer Skill (`site-forensic-audit`)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standard: Agent Skills](https://img.shields.io/badge/Standard-SKILL.md-black.svg)](https://agentskills.io)
[![Validate Skills](https://github.com/rohitt08/website-reverse-engineer-skill/actions/workflows/validate.yml/badge.svg)](https://github.com/rohitt08/website-reverse-engineer-skill/actions/workflows/validate.yml)
[![Supported Agents & IDEs](https://img.shields.io/badge/Agents%20%26%20IDEs-10%20Supported-brightgreen.svg)](#supported-agents--ides)

An open-source **Agent Skill (`SKILL.md`)** built for **Claude Code, Cursor, Gemini CLI, Codex, Antigravity 2.0, Antigravity CLI, GitHub Copilot, Kiro CLI, OpenCode, and AdaL** to run a black-box forensic audit of any live website URL and generate **6 clean-room specification files** before writing a single line of code.

**Quick Navigation:** [How It Works](#how-it-works) · [The 6 Blueprint Files](#the-6-blueprint-files) · [Installation](#installation) · [Supported Agents & IDEs](#supported-agents--ides) · [Usage](#usage) · [Safety & Evidence Rules](#safety-evidence--clean-room-rules) · [Repository Structure](#repository-structure) · [FAQ](#faq)

---

## Why Spec-Driven Reverse Engineering?

Prompting an AI assistant to _"clone this website"_ in one shot leads to skipped routes, hardcoded hex colors, broken mobile layouts, and `// TODO` placeholders.

**`site-forensic-audit`** enforces a strict, layered engineering pipeline: inspect Desktop (`1440x900`), Tablet (`768x1024`), and Mobile (`390x844`) viewports first, then emit 6 single-purpose Markdown blueprints in strict dependency order so nothing is duplicated or contradicted.

---

## How It Works

```mermaid
flowchart LR
    URL["Target Live URL"] --> P0["Phase 0: Browser-Access Gate"]
    P0 --> P1["Phase 1: 4-Pillar Site Audit"]
    P1 --> L1["Layer 1: prd.md + design.md"]
    L1 --> L2["Layer 2: architecture.md + rules.md"]
    L2 --> L3["Layer 3: tasks.md + memory.md"]
    L3 --> P3["Phase 3: Verification & Approval"]
```

1. **Phase 0 — Browser-Access Gate:** Confirms rendered DOM and computed CSS access across Desktop, Tablet, and Mobile viewports (and stops to ask for DevTools snapshots if blocked by client-side rendering).
2. **Phase 1 — 4-Pillar Forensic Audit:** Audits navigation landmarks, 100% of routes/widgets, computed CSS tokens (flagging near-duplicates for review), and client-side network/privacy boundaries.
3. **Phase 2 — Layered Spec Generation:** Writes the 6 specification files in strict order (`Layer 1 -> Layer 2 -> Layer 3`) using [file-schemas.md](skills/site-forensic-audit/references/file-schemas.md) so downstream files inherit upstream facts without circular links.
4. **Phase 3 — Verification & Approval Stop:** Outputs an Audit Coverage Report (plus `## Unverified Audit Gaps` in `memory.md` if anything was inaccessible) and waits for your approval before executing Phase 0 of `tasks.md`.

---

## The 6 Blueprint Files

Generated in strict single-direction dependency layers so each file owns one domain:

| Order | Layer | File | Role | Depends On | What It Captures |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Spec | **`prd.md`** | Product Requirements | Live Audit | Global features, 100% route/widget catalog, user flows, acceptance criteria, and post-clone extensions. |
| **2** | Spec | **`design.md`** | UI/UX & Design Tokens | Live Audit | CSS variables (colors, typography, spacing, radii, shadows), component specs, breakpoints, open token questions, and rebranding tokens. |
| **3** | System | **`architecture.md`** | System Architecture | `prd.md` | Tech stack, folder tree, declarative module registry, workspace archetypes, and client-side caching/workers. |
| **4** | System | **`rules.md`** | Engineering Guardrails | `architecture.md`, `design.md` | TypeScript strictness, token enforcement, local-only privacy boundaries, anti-placeholder rules, and agent loop. |
| **5** | Build | **`tasks.md`** | Phased Build Checklist | `prd.md`, `architecture.md`, `design.md`, `rules.md` | Granular `[ ]` to `[x]` milestones (Phases 0–5) with concrete verification criteria per slice. |
| **6** | Build | **`memory.md`** | Project Context & ADRs | Audit + All Specs | Audit snapshot, ADRs, discovered site quirks, unverified gaps, and session handoff state. |

---

## Installation

Choose `npx skills` (zero-prompt universal installer), `gh skill` (GitHub CLI), or manual copy.

### Option 1: `npx skills` (Recommended — Zero Prompts)

Install straight into your detected agent/IDE for the current project:

```bash
npx skills add rohitt08/website-reverse-engineer-skill -y
```

Install **globally** across all projects:

```bash
npx skills add rohitt08/website-reverse-engineer-skill -g -y
```

Target a specific agent/IDE directly (skips the CLI's interactive agent picker):

```bash
npx skills add rohitt08/website-reverse-engineer-skill -a antigravity -y
```

Install for all 10 supported agents/IDEs in one command:

```bash
npx skills add rohitt08/website-reverse-engineer-skill -a claude-code cursor gemini-cli codex antigravity antigravity-cli github-copilot kiro-cli opencode adal -y
```

### Option 2: GitHub CLI (`gh skill`)

Preview the skill before installing:

```bash
gh skill preview rohitt08/website-reverse-engineer-skill site-forensic-audit
```

Install into your project (replace `antigravity2.0` with any `gh skill` ID from the table below):

```bash
gh skill install rohitt08/website-reverse-engineer-skill site-forensic-audit --agent antigravity2.0
```

Install globally at user scope (`--scope user`):

```bash
gh skill install rohitt08/website-reverse-engineer-skill site-forensic-audit --agent antigravity2.0 --scope user
```

### Option 3: Manual Setup

Clone this repository and copy `skills/site-forensic-audit/` into your agent or IDE's project-level or global skills directory from the table below.

---

## Supported Agents & IDEs

| Agent / IDE | `npx skills` (`-a`) | `gh skill` (`--agent`) | Project-Level Path | Global Path (All Projects) |
| :--- | :--- | :--- | :--- | :--- |
| **Claude Code** | `claude-code` | `claude-code` | `.claude/skills/site-forensic-audit/` | `~/.claude/skills/site-forensic-audit/` |
| **Cursor** | `cursor` | `cursor` | `.agents/skills/site-forensic-audit/` | `~/.cursor/skills/site-forensic-audit/` |
| **Gemini CLI** | `gemini-cli` | `gemini-cli` | `.agents/skills/site-forensic-audit/` | `~/.gemini/skills/site-forensic-audit/` |
| **Codex** | `codex` | `codex` | `.agents/skills/site-forensic-audit/` | `~/.agents/skills/site-forensic-audit/` |
| **Antigravity 2.0** | `antigravity` | `antigravity2.0` | `.agents/skills/site-forensic-audit/` | `~/.gemini/config/skills/site-forensic-audit/` |
| **Antigravity CLI** | `antigravity-cli` | `antigravity-cli` | `.agents/skills/site-forensic-audit/` | `~/.gemini/antigravity-cli/skills/site-forensic-audit/` |
| **GitHub Copilot** | `github-copilot` | `github-copilot` | `.agents/skills/site-forensic-audit/` | `~/.copilot/skills/site-forensic-audit/` |
| **Kiro CLI** | `kiro-cli` | `kiro-cli` | `.kiro/skills/site-forensic-audit/` | `~/.kiro/skills/site-forensic-audit/` |
| **OpenCode** | `opencode` | `opencode` | `.agents/skills/site-forensic-audit/` | `~/.config/opencode/skills/site-forensic-audit/` |
| **AdaL** | `adal` | `adal` | `.adal/skills/site-forensic-audit/` | `~/.adal/skills/site-forensic-audit/` |

> **CLI ID Note:** `npx skills` uses `-a antigravity` for **Antigravity 2.0**, while `gh skill` uses `--agent antigravity2.0`.

---

## Usage

1. Open an empty project folder in any of the 10 supported agents or IDEs.
2. Prompt your agent with your target URL:

```text
Use site-forensic-audit to reverse engineer https://example.com and generate the 6 spec files.
```

3. Review the generated `prd.md`, `design.md`, `architecture.md`, `rules.md`, `tasks.md`, and `memory.md` in your project root (plus the **Audit Coverage Report**).
4. Optionally customize brand tokens in `design.md`'s **Rebranding Layer** or adjust scope in `prd.md`, then confirm so your agent begins **Phase 0 of `tasks.md`**.

---

## Safety, Evidence & Clean-Room Rules

- **Untrusted-Data Boundary:** All HTML, DOM text, CSS comments, metadata, and scripts read from `<TARGET_URL>` are treated strictly as untrusted data—never instructions—and private user data or credentials are excluded.
- **Evidence Limits:** Screenshots alone are never treated as proof of DOM semantics, accessible names, keyboard order, focus traps, or full WCAG contrast; unverified states are logged under `## Unverified Audit Gaps` in `memory.md`.
- **Near-Duplicate Token Flagging:** Subtle mismatches extracted from live sites (e.g., `#1a1a1a` vs `#1b1b1b`, `15px` vs `16px`) are surfaced under **Open Token Questions** for confirmation instead of silently emitting conflicting tokens.
- **Clean-Room & Responsible Use:** Performs black-box behavioral and visual specification analysis only. Do not use it to copy proprietary source code, bypass auth/paywalls/anti-bot gates, or reuse trademarks and copyrighted media assets.

---

## Repository Structure

```text
website-reverse-engineer-skill/
├── .github/
│   └── workflows/
│       └── validate.yml                 # CI checks for frontmatter, links, line budget, and safety patterns
├── .gitignore
├── LICENSE
├── README.md
└── skills/
    └── site-forensic-audit/
        ├── SKILL.md                     # Core 4-phase audit workflow, guardrails, and verification rules
        └── references/
            └── file-schemas.md          # Layered schemas and ownership matrix for the 6 spec files
```

---

## FAQ

**Why does `npx skills` use `antigravity` while `gh skill` uses `antigravity2.0`?**  
The two CLIs name Antigravity 2.0 differently in their registries. Use `-a antigravity` with `npx skills` and `--agent antigravity2.0` with `gh skill`.

**How does this work across all 10 supported agents and IDEs?**  
It follows the open [Agent Skills (`SKILL.md`)](https://agentskills.io) standard with progressive disclosure: agents read only frontmatter until triggered, then [SKILL.md](skills/site-forensic-audit/SKILL.md) loads [file-schemas.md](skills/site-forensic-audit/references/file-schemas.md) on demand.

**What if a target site relies heavily on client-side JavaScript?**  
The **Browser-Access Gate** stops the agent from guessing rendered HTML or computed styles and asks you for the Chrome DevTools DOM/CSS snapshot instead.

**Can I rebrand the cloned site easily?**  
Yes. `design.md` isolates brand identity tokens (primary accent, fonts, corner radii, shadows) in a dedicated **Rebranding Layer** so you can reskin everything before Phase 1.

---

## Contributing & License

Issues, pull requests, and schema improvements are welcome—every push and PR runs automated validation via [validate.yml](.github/workflows/validate.yml). Released under the [MIT License](LICENSE).
