# 2026-11-27 — Done

Documentation only. No app code, schema, dependency or environment change.

- **`AI_RULES.md` (new):** the single source of truth for every AI tool. All rules that were in `AGENTS.md` moved here unchanged, plus project identity, coding standards with real examples, the "needs approval" list and the definition of done.
- **Tool entry files:** `AGENTS.md` (Codex, Cursor, others) and `CLAUDE.md` now only point to `AI_RULES.md`. `GEMINI.md` (new) does the same for Antigravity / Gemini CLI.
- **New docs in `docs/`:**
  - `ARCHITECTURE.md`: how pages, routes, helpers and models fit; diagrams; where new work goes.
  - `UI_UX_GUIDELINES.md`: exact tokens, classes and component behavior (companion to `DESIGN_SYSTEM.md`).
  - `SECURITY_AND_PERMISSIONS.md`: auth, roles, data access, uploads, and what an agent may do alone.
  - `API_AND_DATABASE.md`: route template, response shapes, validation, models, indexes, consistency.
  - `AI_WORKFLOW.md`: Understand → Plan → Implement → Verify → Report.
  - `FEATURE_CHECKLIST.md`.
  - `PROJECT_DECISIONS.md`: confirmed decisions, inferred conventions, technical debt, ideas.
- **Small updates:** `CODEBASE_KNOWLEDGE.md` and `docs/DESIGN_SYSTEM.md` headers now point to the new files.
- **Checks:** every file path mentioned in the new docs exists; no secret values in any doc. Tests, lint and build were not run (no code changed).
