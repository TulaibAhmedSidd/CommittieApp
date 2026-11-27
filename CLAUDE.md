# CLAUDE.md — entry point for Claude Code

@AI_RULES.md

`AI_RULES.md` (imported above) is the single source of truth for every agent. Follow `docs/AI_WORKFLOW.md` on every task. Project rules beat general coding preferences.

Claude-specific notes:

- UI work: read `docs/DESIGN_SYSTEM.md` and `docs/UI_UX_GUIDELINES.md` first and build only with `app/ui/*` components.
- Route or model work: read `docs/API_AND_DATABASE.md` and `docs/SECURITY_AND_PERMISSIONS.md` first.
- Commands: `npm run dev`, `npm run build`, `npm run lint`, `npm test`, `npm run migrate` (dry run; add `-- --apply` only when the owner asks).
- Preview: `.claude/launch.json` has `committie-dev` (port 3000).
- The dev database is the live one: use `ZZTEST` names for anything you create and clean up with `node --env-file=.env scripts/cleanup-test-data.mjs --apply`.
- There are no nested `CLAUDE.md` files. Keep it that way unless a folder really needs its own notes.
