# AI_RULES.md — the rules for every AI agent and developer

This file is the **single source of truth** for CommittieApp. It applies to Claude Code, Google Antigravity, OpenAI Codex, Cursor, Copilot, any other agent, and humans.

- Read it fully before changing anything.
- If a rule here conflicts with another doc in the repo, **this file wins**.
- Project rules beat an agent's own general coding preferences.
- Tool entry files (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`) only point here. Do not copy rules into them.

## Where to read next

| You are about to… | Read |
|---|---|
| Do any task | `docs/AI_WORKFLOW.md` (the 5 phases) and `docs/FEATURE_CHECKLIST.md` |
| Touch a screen or component | `docs/DESIGN_SYSTEM.md` (principles, words, status vocabulary) and `docs/UI_UX_GUIDELINES.md` (exact tokens, classes, component behavior) |
| Add or change an API route or model | `docs/API_AND_DATABASE.md` |
| Touch login, roles, images, secrets, the database | `docs/SECURITY_AND_PERMISSIONS.md` |
| Find where something lives | `docs/ARCHITECTURE.md` and `CODEBASE_KNOWLEDGE.md` (page and route map) |
| Understand why something is the way it is | `docs/PROJECT_DECISIONS.md` |
| See what was done last | newest `YYYY-MM-DD/` folder (`done.md`, `next.md`, `remaining.md`) |

Old root files (`AUDIT_REPORT.md`, `APP_FLOW.md`, `newflow.md`, `about.md`, `Summery.md`, `CLAUDE_PROGRESS.md`, `IMPLEMENTATION_PROGRESS.md`, `today/`, `2026-08-*`) describe the app **before** the 2026-10 revamp. They are history, not rules. Do not follow them.

---

## A. Project identity

**What it is.** CommittieApp runs "BC" / committee savings groups (ROSCA) in Pakistan. Each month every member pays a fixed amount and one member receives the pot.

**Who it is for.** The first users are **one family's elders**: uncles and aunts who organize BCs. Many are not tech-savvy, read slowly, use Android phones and WhatsApp, and may not have email. Every decision follows from this:

1. **Simple beats complete.** If a feature makes the main screen harder, hide it under "More" or remove it.
2. **The core loop must be obvious.** Create BC → add members (WhatsApp invite) → approve → start → monthly: pay, check, give payout, next month → finish.
3. **Phone first.** Design for a 360px-wide Android screen first. Desktop is a wider version of the same screens.
4. **Money must be correct and traceable.** Every money action is checked on the server and logged.

**Stack (from `package.json`).** Next.js 14.2.18 App Router, React 18, JavaScript (`.jsx` / `.js`; TypeScript only in `app/layout.tsx`, `app/utils/format.ts`, `tailwind.config.ts`), Tailwind CSS 3.4 with CSS-variable tokens, Mongoose 8 on MongoDB Atlas, `jsonwebtoken`, `bcryptjs`, `nodemailer` (Gmail), `next-pwa`, `react-icons`, `react-toastify`, Vitest 2, ESLint (`next/core-web-vitals`).

**Shape.** One Next.js app. Pages are client components that call the app's own `/api/*` route handlers. There is no separate backend, no middleware, no server actions.

| Folder | Responsibility |
|---|---|
| `app/ui/` | The UI kit. The only place for buttons, cards, fields, sheets, badges. |
| `app/Components/` | Feature components shared by pages (`BcCard`, `ChatBox`, `InboxList`, `NotificationList`, `GuideVideo`, `PWAinstall`, `Auth/SetPasswordForm`). |
| `app/admin/` | Organizer (and super admin) pages. |
| `app/userDash/` | Member pages. |
| `app/(root pages)` | Public pages: `/`, `/login`, `/register`, `/forgot-password`, `/reset-password`, `/invite/[token]`, `/join/[code]`, `/bc/[id]`, `/guide/*`, `/contact`, `/privacy`, `/terms`. |
| `app/api/` | Route handlers (`route.js`) and Mongoose models (`app/api/models/`). |
| `app/utils/` | Shared helpers for server and client. One home per feature (see C). |
| `scripts/` | Migration, demo seed, cleanup, API end-to-end test, guide-video tools. |
| `docs/` | Rules and reference docs. |

**Roles.** Member (`Member` model, home `/userDash`), Organizer (`Admin` model, home `/admin`), Super admin (`Admin` with `isSuperAdmin: true`, set by hand in the database).

---

## B. Product rules (business logic)

The logic lives in `app/utils/bcRules.js` (pure functions with unit tests). **Use these functions; never re-implement the rules in a page or route.**

- **Stages:** `upcoming` ("Coming up", status `open`/`full`, no order yet) → `running` ("Running now", status `ongoing`) → `finished`. Always get the stage from `stage(c)`.
- **New BCs (`rulesVersion: 2`):** months = members. Old BCs (`rulesVersion: 1`) may have more months; the payout order wraps around.
- **Receiver:** each month one member gets the pot (from `committee.result`). **The receiver does not pay in their own month.**
- **Pot** = `monthlyAmount × (members − 1)`.
- **Start BC:** needs exactly `maxMembers` members. The organizer chooses a **random draw or a manual order**.
- **Next month** needs every payer `verified` **and** this month's payout recorded. "Paid in cash" is allowed for both.
- **Last month:** "Next month" becomes "Finish BC".
- **Members added by an organizer** go straight into the BC and get a notification. Members who ask to join wait for approval.
- **Organizer signup** needs super-admin approval. **Member signup** is instant.
- **Login** is by **email or phone** + password. Email is optional. Phones are stored as E.164 (`+923001234567`). Use `app/utils/phone.js`.
- **No SMS.** Invites and password links go by **WhatsApp link** (`app/utils/whatsapp.js`), and by email only when the person has one.

---

## C. Core development principles

1. **Follow the existing architecture.** Client page → `app/utils/api.js` → `route.js` → helpers in `app/utils/` → Mongoose model. Do not add a new layer, state library, data-fetching library or ORM.
2. **Reuse before you write.** Look in `app/ui/`, `app/Components/` and `app/utils/` first.
3. **One home per feature.** Put new logic in the file that already owns it:

   | Topic | File |
   |---|---|
   | BC rules | `app/utils/bcRules.js` |
   | BC response shapes (owner / member / public / card) | `app/utils/committeeView.js` |
   | Putting a member into a BC | `app/utils/committeeOps.js` |
   | Auth guards and tokens | `app/utils/auth.js` |
   | API answers, body parsing, id checks | `app/utils/http.js` |
   | Safe field lists for `.select()` / `populate()` | `app/utils/fields.js` |
   | Account lookup by phone/email | `app/utils/accounts.js` |
   | Phone and email normalizing | `app/utils/phone.js` |
   | Invite and reset links | `app/utils/tokens.js`, `app/utils/invites.js` |
   | Images | `app/utils/assets.js` |
   | Email | `app/utils/mailer.js` + `app/utils/emailTemplates.js` |
   | In-app notifications | `app/utils/notify.js` |
   | Audit log | `app/utils/logger.js` |
   | Rate limits | `app/utils/rateLimit.js` |
   | Chat permissions and inbox | `app/utils/inbox.js` |
   | UI words and status vocabulary | `app/utils/words.js` |
   | Client API calls | `app/utils/api.js`, `app/utils/useApi.js` |
   | Client login state | `app/utils/session.js`, `app/utils/useSession.js` |

4. **No new dependencies without the owner's OK.** The app deliberately uses few libraries.
5. **No refactors that were not asked for.** Make the smallest change that does the job.
6. **Keep old data working.** Old BCs (`rulesVersion: 1`), old numeric phones and old asset records must still load. Old URLs redirect in `next.config.mjs`.
7. **Do not change business rules silently.** If a task seems to need a rule change in section B, stop and ask.

---

## D. Coding standards (as the code is written today)

**Files and folders**
- Pages: `app/<area>/<name>/page.jsx`, default export a function named `<Something>Page`. Layouts: `layout.jsx`.
- Components used by one page live in a local `_components/` folder next to it (example: `app/admin/bc/[id]/_components/PayoutSheet.jsx`).
- UI kit components: PascalCase `.jsx` in `app/ui/`, exported from `app/ui/index.js`.
- Helpers: camelCase `.js` in `app/utils/`. Hooks start with `use` (`useApi.js`, `useSession.js`).
- Models: PascalCase `.js` in `app/api/models/`, `mongoose.models.X || mongoose.model("X", Schema)`.
- New code is JavaScript. Do not convert files to TypeScript.
- Keep files small. A page over ~300 lines should be split into `_components/`.
- Delete dead code; don't leave `pageOld.jsx` or `copy` files.

**Imports**
- Route handlers use the `@/` alias: `import { ok, fail } from "@/app/utils/http";`
- Pages and components use relative paths and import UI from the kit index: `import { Page, Card, Button } from "../../ui";`

**Client pages** start with `"use client"`, guard with the layout's `AppShell` (it redirects to `/login` when there is no session), load data with `useApi(scope, url)`, and send changes with `adminApi` / `memberApi` / `publicApi`. Pages that read `useSearchParams` wrap their inner component in `<Suspense fallback={<Loading />}>` (see `app/admin/bcs/page.jsx`).

**API route handlers** (`route.js`) export only HTTP handlers and `dynamic`. The shape is always:

```js
export const dynamic = "force-dynamic";

// PATCH { action: "advance_month" } -> next month (or finish on the last month)
export async function PATCH(req, { params }) {
  try {
    const auth = await requireCommitteeOwner(req, params.id);
    if (auth.error) return auth.error;
    const { action } = await readJson(req);
    // validate -> conditional update -> notify -> createLog
    return ok({ currentMonth: next });
  } catch (err) {
    return serverError(err, "committee status");
  }
}
```

- A one-line comment above each handler says the method, the body and the result.
- Success returns the data object with `ok()`. Failure returns `{ error: "Simple message" }` with `fail(status, message)`. Unknown errors go through `serverError(err, where)`.
- Error messages are short, plain English that a user can act on ("This BC has not started yet.").

**Client calls** always go through `app/utils/api.js`. **Never call `fetch` directly from a page.** The wrapper adds the token, turns errors into `Error(message)` with `err.status`, and on 401 clears the login and goes to `/login?next=…`. The only direct `fetch` is inside `app/ui/SecureImage.jsx`.

**Validation** is hand-written in the route: `typeof` checks, `isObjectId(id)`, trimmed and length-capped strings (`str(v, 120)`), rounded and range-capped numbers, whitelisted enums. There is no schema library; do not add one.

**Errors on the client:** form errors go under the field (`<Field error>`), action results go to a toast (`toast.success` / `toast.error(e.message)`), page-load failures use `<ErrorBox message onRetry={reload} />`.

**Comments:** short and plain, explaining *why* or the contract (see the headers of `bcRules.js`, `auth.js`, `api.js`). No decorative banners.

**Logging:** `console.error("[area] …")` on the server for real errors; `createLog()` for every organizer or admin change and money action. Never log secrets, tokens or passwords.

**Domain spelling:** use "BC" in UI text. In code, models and routes keep `committee`. Don't introduce new spellings.

---

## E. Non-negotiable rules

**Security**
1. **Every API route checks auth itself** with the helpers in `app/utils/auth.js`: `requireUser`, `requireAdmin`, `requireSuperAdmin`, `requireMember`, `requireCommitteeOwner(req, id)`. There is no middleware auth.
2. **Identity comes from the token + database (`auth.user`)**, never from body or query ids (`adminId`, `memberId`, `userId`).
3. **Super admin** = `auth.user.isSuperAdmin` loaded from the DB. Never check names or emails.
4. **Never return secrets.** `password`, `resetToken`, `passwordLink.hash`, `loginFails` and `lockUntil` have `select: false`. When you populate people, use the field lists in `app/utils/fields.js`. KYC fields (CNIC images, NIC number) go only to the owner, their linked organizer, or the super admin.
5. **No mass assignment.** Copy allowed fields one by one (see `pick()` in `app/utils/http.js`). Never `findByIdAndUpdate(id, req.body)`.
6. **Validate types.** Never put user input into a query object without checking it (NoSQL injection).
7. **Images:** only jpeg/png/webp up to 1.5 MB, through `app/utils/assets.js`. Show them with `<SecureImage>` (it sends the token). Never use a raw `<img src="/api/assets/...">`.
8. **Money actions use conditional updates** (for example `updateOne({ _id, currentMonth: n }, ...)`), so a double tap can't apply twice. If nothing was modified, answer 409.
9. **Log** every organizer or admin change with `createLog()`.
10. **Secrets live only in `.env`** (gitignored). Never commit `.env`, never print its values, never paste them into docs. Add new variable *names* to `.env.example`.

**The database is live**
11. The dev `.env` points at the **live** Atlas database.
    - Test data must use names starting with `ZZTEST`; remove it with `scripts/cleanup-test-data.mjs`.
    - Never run bulk deletes, seeds or migrations with `--apply` unless the owner asks in that conversation.
    - Keep `MAIL_MODE=log` in `.env.local` while developing.
    - Indexes are created only by `scripts/migrate-2026-10.mjs` (`autoIndex` is off).

**UI**
12. **Use only `app/ui/*` components** for buttons, cards, fields, badges, sheets and lists. Don't make a new button style inside a page.
13. **One main action per screen**, shown as the big primary button. Everything else goes in secondary buttons or under **More**.
14. **Home screens show at most 3 items per list**, with "See all".
15. **Words:** short, everyday English, with Urdu under the important labels via `<Bi en ur />` and `app/utils/words.js`. **Forbidden:** jargon ("sync", "pool", "circuit", "ledger", "establish", "protocol", "node"), ALL CAPS, italics for decoration, exclamation-heavy marketing copy.
16. **Status words and colors are fixed:** green = done/paid, amber = needs action/waiting, red = problem, gray = not yet.
17. **Tap targets are at least 44px tall.** Base font 16px. No action may depend on hover.
18. **Every list has an empty state, a loading state and an error state.**
19. **Don't flip the whole layout for Urdu.** Urdu text gets `dir="rtl"` and `font-urdu` on its own span (`<Bi>` does this).
20. **Money:** always `<Money>`, e.g. "Rs 10,000". **Dates:** "Jan 2027" for BC months; "12 Jan" for events.
21. **Light theme only.** Use tokens (`bg-surface`, `text-ink-900`, `bg-primary-600`, ...), never raw Tailwind palette colors like `slate-500` or `indigo-600`.
22. **Never redesign an existing screen unless asked.**

**Needs the owner's approval first** (full list in `docs/SECURITY_AND_PERMISSIONS.md` section 9): schema or index changes, anything in auth/tokens/roles, rules in `bcRules.js`, changing an API's request or response shape, removing a feature or page, adding or removing a dependency, `next.config.mjs` security headers / CSP / PWA caching, running any script with `--apply`, anything on Vercel or Atlas, `git push`, force operations, history rewrites.

---

## F. Definition of done

A task is not complete until:

1. The change is fully implemented and nothing that worked before is broken.
2. Edge cases are handled: empty list, loading, error, double tap, last month, receiver's own month, phone-only user, old (`rulesVersion: 1`) BC.
3. `npm test` passes. Add tests to `app/utils/__tests__/` when you change `bcRules`, `phone`, `tokens` or `safeNext`.
4. `npm run lint` shows no errors in the files you touched.
5. `npm run build` succeeds (the build does not run lint; run both).
6. You checked the screen in a browser at **360px** and at desktop width, using `ZZTEST` data.
7. The day's log (`YYYY-MM-DD/done.md`, `next.md`, `remaining.md`) is updated.
8. `CODEBASE_KNOWLEDGE.md` is updated if routes or pages changed; the relevant file in `docs/` is updated if a rule, token, component or model changed.
9. You reported what you did, what you ran, and what is still open. **Never say a test or build passed unless you ran it and saw it pass.**
