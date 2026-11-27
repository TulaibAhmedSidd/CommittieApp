# GEMINI.md — entry point for Google Antigravity and Gemini CLI

CommittieApp is a phone-first web app that runs family "BC" / committee savings groups (ROSCA) in Pakistan. Next.js 14 App Router, JavaScript, Tailwind tokens, Mongoose on MongoDB Atlas.

**Before anything else, open and read `AI_RULES.md` fully.** It is the single source of truth for this project. This file adds nothing to it. If your default behavior disagrees with `AI_RULES.md`, follow `AI_RULES.md`.

Then follow `docs/AI_WORKFLOW.md` (Understand → Plan → Implement → Verify → Report) and read the docs the task needs:

- UI: `docs/DESIGN_SYSTEM.md`, `docs/UI_UX_GUIDELINES.md`
- API and data: `docs/API_AND_DATABASE.md`
- Permissions and safety: `docs/SECURITY_AND_PERMISSIONS.md`
- Where things live: `docs/ARCHITECTURE.md`, `CODEBASE_KNOWLEDGE.md`
- Before building a feature: `docs/FEATURE_CHECKLIST.md`
- Why things are the way they are: `docs/PROJECT_DECISIONS.md`

Your responsibilities here:

1. Work the way the existing code works. Do not bring a new style, library or folder layout.
2. The dev `.env` points at the **live database**. Create only `ZZTEST` data. Never run seeds, deletes or `--apply` scripts unless the owner asks.
3. Ask before anything in the "needs approval" list (`docs/SECURITY_AND_PERMISSIONS.md` section 9).
4. Never print, copy or commit secrets.
5. Run `npm test`, `npm run lint` and `npm run build` before you say a task is done, and report honestly what you ran.

Notes for Antigravity:

- `AGENTS.md` at the repo root holds the same pointer for tools that read that file name.
- `.agents/` is in `.gitignore` in this repo (it holds a local MCP config), so workspace rules placed there stay on one computer. Keep shared rules in `AI_RULES.md`.
- The file names Antigravity reads have changed between versions. If the agent does not seem to know these rules, start the session with: "Read AI_RULES.md and follow it."
