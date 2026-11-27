# AI workflow — how every agent works on this project

Rules: `AI_RULES.md`. Every task, in every tool, follows these five phases. Small tasks go through them quickly; they do not skip them.

About this document: the workflow below is built from what the repository shows (the rules files, the daily logs in `YYYY-MM-DD/`, the commit history, the test and script setup). Items marked **(confirmed)** are written rules or visible in the repo. Items marked **(inferred)** are conventions read from how the code and logs look. Past chat conversations are not available and nothing here is taken from them.

## Phase 1 — Understand

1. Read `AI_RULES.md`. **(confirmed)**
2. Read the newest `YYYY-MM-DD/` folder (`done.md`, `next.md`, `remaining.md`) to see where the work stands. **(confirmed: logs exist for each working day)**
3. Read the docs the task touches (table at the top of `AI_RULES.md`).
4. Open the files involved and read them before proposing anything. For a screen, also open a sibling screen that does a similar job. For a route, open a sibling route.
5. Find what already exists: search `app/ui/`, `app/Components/`, `app/utils/` and `app/utils/words.js`.
6. Trace side effects: who else calls this helper, which views in `committeeView.js` expose this field, which pages read this API.

Do not assume. If the code and a doc disagree, the code shows what happens today; say so and ask which is intended.

## Phase 2 — Plan

1. Break the task into small steps and list the files each step touches.
2. Go through `docs/FEATURE_CHECKLIST.md`.
3. Name the risks: money logic, auth, data shape, old BCs (`rulesVersion: 1`), phone-only users.
4. Check the task against "Ask the owner first" in `docs/SECURITY_AND_PERMISSIONS.md` section 9. If any item applies, **stop and ask before writing code**.
5. If something is unclear and a wrong guess would be costly, ask one clear question. For small unclear points, choose the option that matches existing screens and say what you chose.
6. **Large tasks** (more than one screen, a new route plus a screen, anything touching money or auth): show the plan and wait for a yes. **(inferred from the phased revamp: Phase 0 setup → 1 security → 2 organizer → 3 member, each reviewed)**

Order of work for a feature **(inferred from the revamp phases and file layout)**: rules in `bcRules.js` (+ test) → route → view shape in `committeeView.js` → words in `words.js` → UI kit addition if truly needed → page.

## Phase 3 — Implement

- Follow the existing architecture and patterns (`docs/ARCHITECTURE.md` section 9 says where things go).
- Make focused changes. Do not touch unrelated files, reformat, rename or "tidy up".
- Reuse helpers and components. A second implementation of something that exists is a bug.
- **Frontend / backend split (confirmed):** the server decides everything about permission, money and state. The page may use `bcRules` functions to *show* things (who pays, pot, can start), but the route must check again.
- **API integration (confirmed):** pages call only `adminApi` / `memberApi` / `publicApi` / `useApi`. Error text comes from the server's `{ error }` and is shown as-is, so write server messages for the end user.
- **Errors and edge cases (confirmed):** validate input by hand in the route; use a conditional update and answer 409 when the state moved; never let a notification, email or log failure break the request.
- **New component or not? (confirmed)** Use `app/ui/` if it fits. Put a page-only piece in that page's `_components/`. Put something used by several pages in `app/Components/`. Add to `app/ui/` only for a generic building block, and then document it in `docs/DESIGN_SYSTEM.md` section 4.
- Split a page that grows past ~300 lines.
- Test data: names start with `ZZTEST`. Keep `MAIL_MODE=log`.

### Debugging

1. Reproduce it first, with `ZZTEST` data, and note the exact steps.
2. Read the real error: browser console and network tab for the page; the dev server output for the route (`serverError` prints `[api] <where>` with the stack).
3. Find the cause before changing code. Check whether the same cause exists in sibling routes or screens.
4. Fix the cause, not the symptom. If the fix touches `bcRules`, `phone`, `tokens` or `safeNext`, add a test that fails without the fix.
5. Do not weaken a check, a guard or a test to make an error go away.

## Phase 4 — Verify

Run what applies and read the output:

```
npm test         # vitest: app/utils/__tests__/*.test.js
npm run lint     # next lint
npm run build    # production build (does not run lint)
```

Then:

- Open the changed screens in a browser at **360px** and at desktop width. Walk the real flow with `ZZTEST` data. Check loading, empty and error states.
- For a route: call it as the right role, as the wrong role, and without a token. Expect 200, 403, 401.
- For money or stage changes: try the action twice quickly; the second must be refused.
- Check nearby features that share the code you changed.
- Fix what you broke, then re-run.

`scripts/e2e-api.mjs` runs a full lifecycle and security test against a running dev server, but it **writes ZZTEST data to the live database**; run it only when the owner agrees, and clean up afterwards (also with the owner's OK).

There is no CI. These local checks are the only gate, so do not skip them. If you could not run something (no browser, no database access), say so plainly.

## Phase 5 — Report

End every task with:

1. **What was implemented** (plain words).
2. **Files created or modified.**
3. **Important technical decisions** and why.
4. **Checks run and their real results** (tests, lint, build, browser widths). Never claim a pass you did not see.
5. **Unresolved issues or limits.**
6. **Anything that needs the owner's approval** (secrets, deploy, `--apply`, schema, push).

Then update the records **(confirmed)**:

- `YYYY-MM-DD/done.md`, `next.md`, `remaining.md` for today (create the folder if it is missing; copy still-open items forward from the previous `remaining.md`).
- `CODEBASE_KNOWLEDGE.md` if a page or route was added, moved or removed.
- The matching file in `docs/` if a rule, token, component, model, index or decision changed.

## Git

- **(confirmed from history)** Commit messages use a prefix: `feat:`, `fix:`, `docs:`, `chore:`, with a short summary; a scope is optional (`fix(ui): …`).
- **(confirmed)** Work happens on a branch (`revamp-2026-10` at the time of writing). `main` is the default branch on GitHub. **(inferred)** Vercel serves `main`; ask the owner before assuming.
- Commit only when the owner asks. Never push, merge, force-push or rewrite history without being asked.
- Never commit `.env`, `scripts/backups/`, `guide-videos/` or anything in `.gitignore`.

## What never changes without permission

Business rules in `bcRules.js`; auth, tokens and roles; schemas and indexes; existing API shapes; security headers and CSP; dependencies; fixed UI words and status colors; existing screen designs; anything in the live database that is not `ZZTEST`. Full list: `docs/SECURITY_AND_PERMISSIONS.md` section 9.
