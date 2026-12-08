# 6-File Clean-Room Specification Schemas

Use these exact schemas when generating the 6 root files in Phase 2. Populate every section with concrete facts extracted from the target website—never leave placeholders or generic templates.

---

## 1. `prd.md` — Product Requirements

- **Product Vision & Parity Baseline:** Exact scope of the 1:1 clean-room replica of `<TARGET_URL>` plus its core value proposition (speed, offline/local capability, UX clarity).
- **Complete Feature Matrix:** Every global feature (search, command palette, filtering, favorites, recents, clipboard/file I/O, shareable URL state, keyboard navigation, responsive behavior).
- **Exhaustive Feature & Route Catalog:** A complete, categorized inventory of **every single page, tool, or interactive feature** discovered in Phase 1 (grouped by category with URL slug, exact inputs, processing/state behavior, options/toggles, outputs, and edge cases).
- **User Flows & Acceptance Criteria:** Step-by-step flows for discovering a feature, interacting with inputs, handling invalid/large payloads, and exporting or saving results.
- **Improvisation & Extension Roadmap (Post-Clone):** Dedicated section defining clean extension points where the user can customize branding, add new modules, chain workflows, or extend features after the 1:1 baseline passes QA.

---

## 2. `architecture.md` — Project Architecture

- **Tech Stack & Dependencies:** Exact framework, styling engine, icon pack, rich editor/syntax highlighter, and lightweight packages needed to replicate every feature cleanly.
- **Directory & File Tree:** Complete, modular folder structure engineered for scalability without code bloat.
- **Declarative Module / Route Registry Pattern:** Exact TypeScript schema (`ModuleMetadata`, `Category`, lazy-loaded component entry) so every route/feature self-registers into navigation, search index, sidebar, sitemap, and router automatically.
- **Execution & Performance Layer:** Code-splitting/lazy-loading strategy, Web Worker offloading for heavy client-side tasks, client-side persistence schema (`localStorage`/`IndexedDB`), offline PWA/caching setup, and bundle-size budgets.
- **Workspace Archetypes:** Reusable layout templates (e.g., `SplitPaneLayout`, `DashboardLayout`, `PlaygroundLayout`, `InspectorLayout`) to eliminate duplicated UI boilerplate.

---

## 3. `rules.md` — Coding Rules

- **Strict Engineering Standards:** TypeScript strictness, naming conventions, file/component modularity limits, and pure-function separation (all business/processing logic isolated in testable `/lib/*.ts` modules decoupled from UI components).
- **Privacy & Network Boundary Enforcement:** Hard rules documenting which features must execute 100% browser-locally with zero external uploads, and explicitly isolating any feature that requires network calls.
- **Design Token Enforcement:** Zero hardcoded hex values or arbitrary pixel spacing—every component must consume semantic tokens defined in `design.md`.
- **Anti-Shortcut & Quality Rules:** Never generate mock/placeholder implementations; every implemented module must handle real edge cases, malformed input errors, empty states, sample data loading, and accessibility (ARIA labels, focus rings, keyboard nav).
- **Agent Execution Discipline:** Mandatory loop for every future coding session—read `memory.md` and `tasks.md` first, implement one verified slice at a time, run typecheck/lint/build/tests, then update `tasks.md` and `memory.md`.

---

## 4. `design.md` — UI/UX Direction

- **Aesthetic Philosophy & Visual Audit Summary:** Exact breakdown of the visual style, density, contrast, and layout rhythm extracted from `<TARGET_URL>`.
- **Design Tokens Specification:** Copy-ready CSS custom properties / Tailwind config covering exact colors (light & dark themes if present), typography scale, spacing, border widths, border radii, shadows, and z-index layers.
- **Component & Anatomy Blueprints:** Detailed specs for Navbar, Sidebar, Search Bar, Command Palette, Filter Bar, Cards, Workspace Header, Input/Output Panes, Action Toolbars, Badges, Toasts, and Empty/Error States.
- **Responsive & Interaction Matrix:** Exact grid column counts per breakpoint (`1440px`, `768px`, `390px`), mobile drawer behavior, hover/focus/active transitions, and loading skeleton rules.
- **Rebranding Layer:** Clearly mark which CSS variables govern brand identity (primary accent, logo, display font, corner radius, shadow style) so the user can reskin the entire site in minutes later.

---

## 5. `tasks.md` — Tasks & Progress

- **Execution Status Legend:** `[ ]` Pending | `[/]` In Progress | `[x]` Completed & Verified.
- **Phased, Granular Build Plan:**
  - **Phase 0:** Project scaffolding, tooling, linter, test runner, and CI/build checks.
  - **Phase 1:** Design system tokens (`design.md`), reusable UI primitives, and responsive app shell (Header, Sidebar, Footer, Command Palette).
  - **Phase 2:** Module Registry architecture, main directory/landing page, instant search, category filtering, and favorites/recents.
  - **Phase 3:** Reusable Workspace archetypes + batched implementation of **100% of audited features/routes** (broken down explicitly by category and individual item—no grouping shortcuts).
  - **Phase 4:** Visual & functional 1:1 parity QA against `<TARGET_URL>` (desktop + mobile viewport checks, network audit, Lighthouse/offline checks).
  - **Phase 5:** Post-clone customization & improvisation slot (ready for user branding and feature extensions).
- Include a concrete **Verification Criteria** line under every milestone.

---

## 6. `memory.md` — Project Context

- **Audit Snapshot Metadata:** Audited URL (`<TARGET_URL>`), audit date, total routes/features discovered, and any assets that required fallback inspection.
- **Architecture Decision Records (ADRs):** Key technical choices made and why (e.g., why specific libraries or workspace templates were selected).
- **Discovered Site Quirks & Edge Cases:** Non-obvious UX details, keyboard behaviors, styling nuances, or browser limitations uncovered during the live audit.
- **Unverified Audit Gaps:** Explicit list of any dynamic or gated elements that could not be inspected live, paired with exact DevTools commands to retrieve them.
- **Living State & Session Handoff Protocol:** Current phase, active blockers, verified dependencies, and exact instructions for resuming seamlessly in a fresh AI session.
