# Security and permissions

Rules: `AI_RULES.md` section E. This file gives the detail: how the app protects data, and what an AI agent may do alone. No real secret values appear here, and none may ever be added.

## 1. Authentication

- **Login:** `POST /api/auth/login` with `{ identifier, password, role? }`. `identifier` is a phone or an email. Both `Admin` and `Member` are searched (`app/utils/accounts.js`).
- **Passwords:** bcrypt, cost 10, minimum 6 characters. The field has `select: false`.
- **Token:** JWT, HS256, 14 days, payload `{ userId, role, isAdmin, tv }` (`signToken` in `app/utils/auth.js`). Sent as `Authorization: Bearer …`. Stored in `localStorage`, one pair of keys per scope (`admin_token` + `admin_detail`, `token` + `member`), so an organizer and a member can be logged in on the same phone. There are no cookies, so no CSRF token is needed.
- **Every request re-checks the database:** the user must exist, `tokenVersion` must equal the token's `tv`, organizers must be `approved`, members must not be `invited`. Changing or resetting a password bumps `tokenVersion` and logs out every device.
- **Old-format tokens are refused** (must carry `role` and a numeric `tv`).
- **Brute force:** 10 wrong passwords lock the account for 15 minutes (`loginFails`, `lockUntil`, atomic `$inc`).
- **Rate limits** (`app/utils/rateLimit.js`, stored in the `ratelimits` collection, fail open if the DB call fails):

  | Route | Limit |
  |---|---|
  | login | 30 per IP and 15 per identifier, per 10 minutes |
  | register | 10 per IP per hour |
  | forgot password | 10 per IP and 3 per identifier, per hour |
  | set password | 20 per IP per 10 minutes |
  | image upload | 60 per user per day |

- **Invite and reset links:** random 32-byte token in the URL; only its sha256 hash is stored (`passwordLink.hash`, `select: false`); compared with `timingSafeEqual`; valid 7 days (invite) or 1 hour (reset) (`app/utils/tokens.js`).
- **After login** the user is sent to `safeNext(next, scope)`: same-site paths only, and never into the other role's area (`app/utils/safeNext.js`, unit-tested).
- **Production fails closed** when `JWT_SECRET` is shorter than 32 characters.

## 2. Roles and permissions

| Role | Stored as | Can |
|---|---|---|
| Member | `Member`, `status` `approved` (or `invited` until password set) | See and pay in their own BCs, ask to join upcoming BCs, see their own receipts and payouts, chat with their organizers and BC-mates, rate an organizer after a finished BC, manage their own profile and documents |
| Organizer | `Admin`, `status: "approved"` | Create and run **their own** BCs, add/approve/remove members before start, check payments, record payouts, manage members linked to them, verify those members' identity documents |
| Super admin | `Admin` with `isSuperAdmin: true` (set by hand in the database) | Everything an organizer can do on any BC, approve organizers, see the activity log, see all BCs (`?all=1`) |

Guards (`app/utils/auth.js`):

| Helper | Passes when |
|---|---|
| `requireUser(req)` | any valid login |
| `requireMember(req)` | a member (organizers are refused) |
| `requireAdmin(req)` | an approved organizer |
| `requireSuperAdmin(req)` | `auth.user.isSuperAdmin` |
| `requireCommitteeOwner(req, id)` | the organizer who created that BC, or the super admin; also returns `auth.committee` |
| `adminCanManageMember(admin, member)` | member is linked (`organizers`), created or referred by this organizer, or super admin |
| `adminCanResetMember(admin, member)` | member was **created** by this organizer, or super admin |

There is no way to become super admin through the app. Never add one.

## 3. Route protection

- **Server:** there is no middleware. **Each `route.js` calls a guard as its first step.** A new route without a guard is a security bug unless it is deliberately public (`/api/auth/*` except `me`, `/api/public/bc/[id]`, `GET /api/review`).
- **Client:** `AppShell` (and `useSession(scope)`) redirect to `/login?next=…` when there is no session. This is convenience only; the server check is what protects data.
- On a 401 the client wrapper clears that scope's session and redirects to login.

## 4. Data access restrictions

- **Per-viewer shapes** (`app/utils/committeeView.js`):
  - `ownerView`: members with phone, email and payout bank details; all receipts. People who only *asked* to join show name, city and verification status only.
  - `memberView`: everyone's paid/unpaid status, but receipts, reject reasons and payout proof **only for the viewer's own entries**. Other members show name and verification status only.
  - `publicView`: upcoming BCs only; organizer without phone; no member list.
- **Field lists** (`app/utils/fields.js`): `MEMBER_FOR_OWNER`, `MEMBER_FOR_PEER`, `MEMBER_PUBLIC`, `ADMIN_FOR_MEMBER`, `ADMIN_PUBLIC`, `MEMBER_SELF`, `ADMIN_SELF`, `MEMBER_KYC`. Use them in every `.select()` / `populate()` of a person.
- **KYC** (CNIC number and photos, bills, documents): only the owner, an organizer who may manage that member, or the super admin.
- **Members cannot browse other members.** `GET /api/discovery?type=member` returns nothing for a member.
- **Chat** (`canChat` in `app/utils/inbox.js`): member → any approved organizer; organizer → their linked members or people in their BCs; member ↔ member only if they share a BC; organizer → super admin.
- **Activity log:** super admin only; people are shown by name only.

## 5. Sensitive data handling

- Never returned by the API: `password`, `resetToken`, `passwordLink.hash`, `loginFails`, `lockUntil`, `phoneLegacy` (all `select: false`).
- The session stored in the browser keeps only `_id, name, phone, email, role, isSuperAdmin, verificationStatus, city` (`SAFE_FIELDS` in `session.js`).
- Logging out clears the service-worker caches (shared family phones).
- Errors shown to users are generic for unexpected failures; the real error goes only to the server console (`serverError`).
- Login failure messages do not say whether the account exists ("Wrong email/phone or password.").
- Emails escape all user text with `esc()` (`emailTemplates.js`).

## 6. Input validation

See `docs/API_AND_DATABASE.md` section 6. In short: check the type of every input, `isObjectId` every id, cap string lengths, round and range-check numbers, whitelist enums, build updates field by field. Never spread or pass `req` body into a query or update.

## 7. File upload security

- Images only: `image/jpeg`, `image/png`, `image/webp`, checked by a strict data-URL regex; max 1.5 MB (`app/utils/assets.js`).
- The browser shrinks photos first (`PhotoPicker`: longest side 1280px, JPEG quality 0.7).
- Stored as base64 in the `Asset` collection with `uploadedBy` + `onModel`.
- A route that accepts an existing `/api/assets/<id>` must confirm the uploader owns it (`resolveImage`).
- Served by `GET /api/assets/[id]` only after `canView` passes (owner, super admin, the BC's organizer for receipts, the receiving member for payout proof, a managing organizer for documents). Response headers: `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, `Cache-Control: no-store`; unknown types are forced to download.
- In pages always use `<SecureImage src scope>`; a plain `<img>` cannot send the token.

## 8. Platform and configuration security

- **Headers** (`next.config.mjs`): `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, HSTS, `Permissions-Policy` (camera and geolocation self only, no microphone), and a Content-Security-Policy (`connect-src 'self'`, `frame-ancestors 'none'`, fonts only from Google Fonts / cdnjs, frames only from YouTube).
- **PWA:** API answers are `NetworkOnly`, never cached.
- **Environment variables** (names only; values live in `.env`, `.env.local` and Vercel):

  | Name | Purpose |
  |---|---|
  | `MONGO_URI` | Atlas connection string |
  | `JWT_SECRET` | Token signing key, at least 32 characters |
  | `SMTP_EMAIL`, `SMTP_PASSWORD` | Gmail address and app password for optional emails |
  | `APP_URL`, `NEXT_PUBLIC_APP_URL` | Public URL used in email and WhatsApp links |
  | `MAIL_MODE` | `log` in development: print emails instead of sending. Not set in production |

- **Secret management:** `.env` and `.env*.local` are gitignored. Old secrets were once committed and are still in git history; rotating them is an open owner task (see the newest `remaining.md`). An agent must never read out, echo, log, copy into a doc, or commit a secret value. To check that a variable is set, print only its name.
- **Database:** `autoIndex` off; indexes only through the migration script. Scripts are dry-run by default and need `--apply` to write. `seed-demo.mjs` refuses to run if `ZZTEST` data exists; `cleanup-test-data.mjs` touches only `ZZTEST` records.
- **Payments:** there is no payment gateway. The app only *records* receipts and payouts. Treat `payment`, `payout`, `status` and `start` routes as money logic all the same.

## 9. What an AI agent may do

### Allowed without asking

- Read and analyze any project file **except printing the values in `.env` / `.env.local`**.
- Add a feature or screen that follows the existing patterns and stays inside existing API contracts and schemas.
- Add a component to `app/ui/` or `app/Components/` when nothing existing fits (and document it).
- Fix a clearly identified bug without changing a business rule.
- Add words to `app/utils/words.js`; add tests; improve docs; update the daily log and `CODEBASE_KNOWLEDGE.md`.
- Add a new optional field to an API *answer* through `committeeView.js`, if the viewer is allowed to see it.
- Run `npm run dev`, `npm test`, `npm run lint`, `npm run build`, and `npm run migrate` **without** `--apply` (dry run).
- Create `ZZTEST…` test accounts and BCs through the running app while testing.
- Commit locally when the owner asked for a commit.

### Ask the owner first

- Any change to a Mongoose schema, an index, or a migration script; anything that rewrites existing documents.
- Any change in `app/utils/auth.js`, `tokens.js`, `session.js`, `safeNext.js`, `rateLimit.js`, login/register/set-password routes, roles, or who can see what in `committeeView.js` / `fields.js` / `canView` / `canChat`.
- Any change to the rules in `app/utils/bcRules.js` or to how payments, payouts, start, next month and finish work.
- Changing or removing an existing API request or response shape, or an existing URL (add a redirect if a page moves).
- Removing a feature, page, component or doc.
- Adding, removing or upgrading a dependency (including removing the unused ones).
- `next.config.mjs` (headers, CSP, redirects, PWA caching), `tailwind.config.ts` tokens, `app/globals.css` tokens.
- Changing fixed UI vocabulary or status colors; redesigning an existing screen.
- Running any script with `--apply` (`migrate`, `seed-demo`, `cleanup-test-data`), or `scripts/e2e-api.mjs` (it writes `ZZTEST` data to the live database).
- Sending real email (turning `MAIL_MODE=log` off).
- `git push`, opening a PR, merging, deploying, changing anything in Vercel or Atlas.

### Never

- Print, copy, commit or move a secret. Put real credentials in any file other than `.env` / `.env.local`.
- Run a bulk delete, drop, or un-filtered update against the database.
- Touch data that does not start with `ZZTEST`.
- Add a route without an auth guard, or take the acting user's id from the request body.
- Give anyone super-admin rights through code.
- Force-push, rewrite git history, or skip hooks.
- Turn `autoIndex` on, or disable a security header, the CSP, rate limits or the account lock.
- Say that tests, lint or the build passed without having run them.
