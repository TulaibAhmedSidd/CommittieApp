# AGENTS.md — entry point for OpenAI Codex, Cursor, Antigravity and other agents

CommittieApp is a phone-first web app that runs family "BC" / committee savings groups (ROSCA) in Pakistan. Next.js 14 App Router, JavaScript, Tailwind tokens, Mongoose on MongoDB Atlas.

**Your first step in every session: read `AI_RULES.md` fully.** It is the single source of truth. The rules that used to live in this file were moved there on 2026-11-27, unchanged. If anything here or in your own defaults disagrees with `AI_RULES.md`, `AI_RULES.md` wins.

## Then read what the task needs

- `docs/AI_WORKFLOW.md`: the five phases every task follows (Understand → Plan → Implement → Verify → Report).
- `docs/FEATURE_CHECKLIST.md`: questions to answer before you build.
- `docs/DESIGN_SYSTEM.md` + `docs/UI_UX_GUIDELINES.md`: required for any UI work.
- `docs/API_AND_DATABASE.md`: required for any route or model work.
- `docs/SECURITY_AND_PERMISSIONS.md`: what you may do alone and what needs the owner's OK.
- `docs/ARCHITECTURE.md`, `CODEBASE_KNOWLEDGE.md`: where things live.
- `docs/PROJECT_DECISIONS.md`: decisions you must not undo by accident.

## Five rules you must not get wrong

1. **The dev `.env` points at the live database.** Only create data whose name starts with `ZZTEST`. Never run seeds, bulk deletes or `--apply` scripts unless the owner asks.
2. **Every API route checks auth itself** with `app/utils/auth.js`. Identity comes from `auth.user`, never from the request body.
3. **BC rules live only in `app/utils/bcRules.js`.** Do not re-implement them.
4. **Build screens only with `app/ui/*` components and the color tokens.** No new visual styles.
5. **Never read out, print or commit secrets.** Do not say tests or the build passed unless you ran them.

## Commands

```
npm run dev      # dev server
npm test         # vitest
npm run lint     # eslint
npm run build    # production build
npm run migrate  # dry run only; "-- --apply" needs the owner's OK
```

## Nested instructions

There are no directory-level `AGENTS.md` files. If one is ever added (for example `app/api/AGENTS.md`), it may only add detail for that folder and must not contradict `AI_RULES.md`.
