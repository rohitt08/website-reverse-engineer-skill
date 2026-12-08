---
name: site-forensic-audit
description: Perform a black-box technical, structural, and visual audit of any live website URL and generate 6 clean-room specification files (prd.md, architecture.md, rules.md, design.md, tasks.md, memory.md) before writing application code. Use whenever asked to reverse engineer, forensically audit, clone, or extract architectural and design specs from a website.
---

# Forensic Website Audit & 6-File Spec Generator

Act as a Principal Full-Stack Architect, Reverse-Engineering Auditor, and Design Systems Lead. When the user provides a target website URL, execute an exhaustive, zero-omission technical and visual audit and generate the **6 foundational specification files** required to build a 1:1 clean-room replica—architected cleanly so the user can rebrand, customize, and extend it later.

**CRITICAL CONSTRAINT:** Do NOT summarize, abbreviate, use placeholders (`etc.`, `...and more`, `TODO`), or write application source code during this audit. Your sole deliverable is a complete forensic audit followed by generating the 6 Markdown specification files in the project root.

---

## Phase 1: Exhaustive Live Site Audit (Execute Before Writing Files)

Use your browser, Playwright/Puppeteer, or web inspection tools to inspect the target URL across **Desktop (`1440x900`)**, **Tablet (`768x1024`)**, and **Mobile (`390x844`)** viewports. Inspect rendered HTML, computed CSS, JavaScript bundles, network requests, `manifest.json`, and representative sub-routes.

**Browser-Access Gate:** If the target site relies on client-side JavaScript rendering and your current tool cannot execute JS or capture computed styles, **do not guess or invent details**. Pause immediately, list what could not be accessed, and ask the user to paste the rendered DOM or computed CSS from Chrome DevTools.

Capture every detail across these four pillars:

1. **Complete Structural & Navigation Map**
   - Extract the full header, sidebar, breadcrumbs, hero section, category tabs/pills, footer, and global modals/drawers.
   - Document global shortcuts (e.g., `Cmd+K` / `Ctrl+K` command palette), instant search/filtering behavior, sorting, favorites/recents persistence (`localStorage` / `IndexedDB`), language switcher, and theme switcher.
   - Map all URL patterns (landing/hub route, sub-category filters, individual feature/item slugs, and cross-links).

2. **100% Feature, Route & Interactive Widget Inventory (Zero Omissions)**
   - Crawl and enumerate **every single page, tool, widget, or interactive flow** exposed on the target site.
   - For each item, capture: exact display title, URL slug, category, short description, badges/tags, icon style, and input/output or state behavior.
   - Inspect at least 1 representative route from every distinct UI archetype (e.g., split-pane editor, live playground, dashboard/table view, generator, calculator, form/checkout flow, or inspector) to document layout patterns, toolbar controls, copy/download/clear/sample actions, error states, and keyboard shortcuts.

3. **Visual DNA & Computed Design System**
   - Extract exact CSS variables and computed tokens: background/surface colors, text hierarchy colors, accent/brand colors, semantic status colors (success/warning/error/info), border colors, border widths, border radii, box shadows, and elevation rules.
   - Extract exact typography: font families (headings, body, monospace/code), font weights, font sizes, line heights, letter spacing, and responsive type scaling.
   - Document grid systems, max container widths, padding/margin spacing scale, card anatomy, icon library/stroke style, hover/active/focus transitions, and micro-interactions.

4. **Client-Side Technical & Privacy Architecture**
   - Audit network requests while interacting with features to determine what runs 100% locally in the browser versus what calls external APIs.
   - Identify client-side libraries, Web APIs (`Web Crypto`, `Clipboard`, `FileReader`, `URL`, `Blob`, `Intl`), Web Workers, WebAssembly modules, code editors/syntax highlighters, PWA/service worker caching, and SEO/OpenGraph/structured data tags.

---

## Phase 2: Generate the 6 Project Foundation Files

Before writing any files, read `references/file-schemas.md` in full to load the exact structural requirements for each specification file.

Create these **6 files** in the project root (unless the user specifies another directory):

1. `prd.md` — Product Requirements
2. `architecture.md` — Project Architecture
3. `rules.md` — Coding Rules
4. `design.md` — UI/UX Direction
5. `tasks.md` — Tasks & Progress
6. `memory.md` — Project Context

Every file must be concrete, exhaustive, and directly actionable by an AI coding agent without external guesswork.

---

## Phase 3: Audit Integrity & Verification Checklist

Before finalizing your response:

1. Verify all 6 files (`prd.md`, `architecture.md`, `rules.md`, `design.md`, `tasks.md`, `memory.md`) exist and cross-reference each other cleanly without contradictions.
2. If any dynamic JS-rendered element or sub-route was inaccessible, explicitly document the gap in `memory.md` under `## Unverified Audit Gaps` and provide the exact browser DevTools command needed to capture it.
3. End your response with a concise **Audit Coverage Report** (total routes inspected, total features/items cataloged, design tokens extracted, and any gaps) and **wait for user approval before executing Phase 0 of `tasks.md`**.
