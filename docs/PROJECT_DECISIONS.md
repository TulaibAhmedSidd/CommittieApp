# Project decisions, conventions and technical debt

Rules: `AI_RULES.md`. This file records *why* things are the way they are, so no agent undoes a decision by accident. **Do not change anything in section 1 without the owner's approval.** Add a dated line here whenever a real decision is made.

Sources: the rules files, `docs/DESIGN_SYSTEM.md`, `CODEBASE_KNOWLEDGE.md`, the daily logs (`2026-10-06`, `2026-10-07`), code comments, and the code itself as of 2026-11-27.

## 1. Confirmed decisions (written down or stated in code comments)

### Product
| Decision | Why | Where |
|---|---|---|
| Built for one family's elders first; simple beats complete | Users read slowly and are not tech-savvy | `AI_RULES.md` A |
| The receiver does not pay in their own month; pot = amount × (members − 1) | The family's BC custom | `bcRules.js` header |
| New BCs: months = members (`rulesVersion: 2`); old BCs keep their duration and the order wraps | Simpler rule without breaking BCs already running | `bcRules.js`, `Committee.rulesVersion` |
| A BC starts only when exactly full; order is a random draw or set by hand | Fairness; organizer's choice | `canStart`, `start` route |
| Next month needs every payer verified **and** the payout recorded; cash is allowed for both | Money must be traceable | `canAdvance` |
| Organizer signup needs super-admin approval; member signup is instant | Trust in who can collect money | `Admin.status` default `pending` |
| Members added by an organizer join directly; self-requests wait for approval | Family organizers add people they know | `committeeOps.js` |
| Login by phone **or** email; email optional | Many users have no email | `phone.js`, `accounts.js` |
| No SMS. Invites and resets travel as WhatsApp links (email too if present) | No SMS cost; everyone uses WhatsApp | `whatsapp.js`, `invites.js` |
| Members cannot browse other members; only organizers can ("Find members") | Privacy | `discovery` route |
| "Following" an organizer gives the organizer no rights over the member | Consent | `Member.following` comment |
| The app records money; it does not move it. No payment gateway | Scope | — |

### Technical
| Decision | Why | Where |
|---|---|---|
| No middleware auth; every route calls a guard itself | Written rule. The reason is inferred: git history shows an earlier middleware with repeated 401 fixes and exception lists (`fix(middleware)…`); explicit guards are easy to audit | `auth.js`, `AI_RULES.md` E.1 |
| Identity only from token + database, with `tokenVersion` | Password change must log out all devices; body ids can be forged | `requireUser` |
| Tokens in `localStorage`, two scopes | An organizer and a member can share one phone | `session.js` header |
| All BC logic in pure functions shared by server and client | One source of truth, unit-testable | `bcRules.js` |
| Per-viewer response builders | Never leak receipts, phones or KYC to the wrong viewer | `committeeView.js` |
| Conditional updates instead of transactions | Double taps and races must be safe with single-document writes | payment, payout, status routes |
| Images as base64 in MongoDB, max 1.5 MB, compressed in the browser | Simple; fine for a family app. Move to object storage if usage grows | `assets.js`, `2026-10-06/remaining.md` |
| `autoIndex` off; indexes only through the migration script | Dev and production share one database | `db.js` comment |
| Dev `.env` points at the live database; test data is tagged `ZZTEST` | There is one database (free tier) | `AI_RULES.md` E.11 |
| Scripts are dry-run by default; `--apply` writes | Safety on the live database | `scripts/*.mjs` |
| Email never blocks or fails a request; `MAIL_MODE=log` in development | Email is a bonus | `mailer.js` header |
| Rate limiting stored in MongoDB with a TTL index; fails open | Serverless has no shared memory; the app must keep working | `rateLimit.js` |
| Production refuses a `JWT_SECRET` under 32 characters | The old secret was 6 characters | `auth.js` |
| Service worker never caches `/api/*`; videos not pre-cached | Private money data; install size | `next.config.mjs` |
| Lint is not run during build (`ignoreDuringBuilds`); run `npm run lint` separately | Keep builds fast | `next.config.mjs` |
| Old URLs redirect to the new ones | Links already shared on WhatsApp must keep working | `next.config.mjs` `redirects()` |

### UI
| Decision | Why | Where |
|---|---|---|
| One UI kit (`app/ui/`), nothing else for the same purpose | "Same thing, same look" | `DESIGN_SYSTEM.md` |
| Light theme only; dark mode and the theme switcher were removed | Simplicity | `2026-10-06/remaining.md` |
| No gradients, glass, patterns; one soft shadow | The 2026-10 revamp replaced an earlier glassmorphism design | `DESIGN_SYSTEM.md` §2, git history |
| English first with Urdu beside it; the toggle swaps order; layout never flips | Bilingual elders; avoid a full RTL layout | `Bi.jsx`, `lang.jsx` |
| Fixed words and fixed status colors | Elders learn one word per thing | `words.js`, `DESIGN_SYSTEM.md` §5–6 |
| Western number grouping ("Rs 1,500,000"), not lakh grouping | Matches what most phones show | `Money.jsx` comment |
| Bottom sheets instead of dropdowns, modals and tables | Thumb-friendly on small phones | `Sheet.jsx` |
| Urdu guide videos on the home and help pages | Users prefer watching to reading | `2026-10-07/done.md` |

## 2. Inferred conventions (seen consistently in code, not written as rules before)

Treat these as the house style. If you need to break one, say so.

- Pages are client components; no server components fetch private data; no server actions.
- JavaScript for new files; TypeScript exists only in `layout.tsx`, `format.ts`, `tailwind.config.ts` (`strict` is off, `allowJs` on).
- Routes import with `@/app/...`; pages and components import with relative paths.
- Each handler has a one-line `// METHOD { body } -> result` comment.
- Multi-action endpoints use an `action` string rather than many URLs.
- Lists return a capped array and are filtered in the browser; only discovery and logs are paged.
- Reads use `.lean()`; list queries drop screenshot fields.
- Notification `link` always points to the screen where the person can act.
- Dates are formatted with `toLocaleDateString("en-GB", { month: "short", year: "numeric" })`.
- Icons: Feather (`react-icons/fi`) plus `FaWhatsapp`.
- Commit prefixes: `feat:`, `fix:`, `docs:`, `chore:`.
- Each working day has a `YYYY-MM-DD/` folder with `done.md`, `next.md`, `remaining.md`.

## 3. Known technical debt and limits

Do not "fix" these as a side effect; each needs its own task and the owner's OK.

| Item | Detail |
|---|---|
| **Secrets in git history** | An old `.env` was committed in the past. Rotating all secrets is an open owner task (`2026-10-06/remaining.md`). |
| **Deploy state unknown to this doc** | `revamp-2026-10` was listed as "not yet deployed" in the last log (2026-10-07). Check the newest `remaining.md` and ask the owner. |
| **Unused dependencies** | `axios`, `@reduxjs/toolkit`, `react-redux`, `@fortawesome/*` are in `package.json` with no imports. `moment` is used in one file (`app/admin/invite/page.jsx`); `mongodb` driver is used only by scripts. |
| **Unused model** | `app/api/models/Settings.js` (old theme switcher) is not referenced. |
| **Legacy fields** | `Member.committee`, `Member.resetToken`, `phoneLegacy`, `Committee.totalAmount`, `announcementDate`, `statusMigratedFrom`, `Admin.isAdmin`. Kept so old documents load. |
| **Two places hold membership** | `Committee.members` and `Member.committees[]`. Always change them through `addMemberToCommittee` / the existing remove code, never one side only. |
| **No transactions** | Multi-document steps (BC + member + notification) are not atomic. Order the writes so a failure half-way is harmless. |
| **Base64 images in MongoDB** | Grows the database; a BC document is safe only because receipts are stored as asset URLs, not inline. |
| **PWA manifest is stale** | `public/manifest.json` still says "Premium Committie Management Application" with theme color `#0f172a`, while the app uses `#047857`. |
| **Month format mismatch** | Member "My payments" shows "Sept 2026" while other places show "Sep" (`2026-10-07/remaining.md`). |
| **Mixed folder naming** | `app/Components/` (capital C) next to `app/ui/`, `app/userDash/`. Do not rename; URLs and imports depend on it. |
| **Mixed file style** | Some older files use 4-space indent and single quotes (`logger.js`, `Admin.js`); newer ones use 2 spaces and double quotes. Match the file you are editing. |
| **Old docs at the repo root** | `AUDIT_REPORT.md`, `APP_FLOW.md`, `newflow.md`, `about.md`, `Summery.md`, `CLAUDE_PROGRESS.md`, `IMPLEMENTATION_PROGRESS.md`, `today/`, `2026-08-*` describe the pre-revamp app. `README.md` is the default create-next-app text. |
| **Thin automated tests** | Unit tests cover only `bcRules`, `phone`, `tokens`, `safeNext`. No component or route tests; `@playwright/test` is installed but there are no specs. `scripts/e2e-api.mjs` is manual and writes to the live database. |
| **No CI** | Nothing runs tests, lint or build on push. |
| **Login without SMS** | A phone-only member who forgets the password needs their organizer to send a WhatsApp link; a phone-only organizer needs the super admin. |
| **Notification polling** | The unread count is polled every 60 s; there is no push or realtime. Chat is not realtime either. |
| **Rate limit fails open** | By design; a database outage disables limits. |
| **Password minimum is 6 characters** | Chosen for elders; weak by general standards. |

## 4. Possible future improvements (ideas only, not approved work)

- Move images to object storage.
- A separate development database, so agents stop working against live data.
- CI that runs `npm test`, `npm run lint`, `npm run build`.
- Route-level tests and a Playwright smoke test against a test database.
- Remove unused dependencies, the `Settings` model and pre-revamp docs.
- Update `public/manifest.json` and write a real `README.md`.
- One month-label helper used everywhere.
- Push notifications or WhatsApp Business messages for reminders.
- Dark mode, only if users ask.

## 5. Open questions for the owner (from `2026-10-06/remaining.md`)

- Is the WhatsApp invite text in `app/utils/invites.js` OK?
- Should a member who joined through an organizer's invite link be added straight into a BC, or only to the organizer's members list (current behaviour)?
