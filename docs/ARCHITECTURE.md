# Architecture

Rules: `AI_RULES.md`. Page and route list: `CODEBASE_KNOWLEDGE.md`. This file explains how the parts fit together and where new work goes. Everything here was read from the code on 2026-11-27 (branch `revamp-2026-10`).

## 1. System overview

One Next.js 14 (App Router) application. The browser runs client pages; those pages call the app's own `/api/*` route handlers; the handlers talk to MongoDB Atlas through Mongoose.

```mermaid
flowchart LR
  subgraph Browser
    P[Client pages<br/>app/admin, app/userDash, public]
    LS[(localStorage<br/>tokens + account)]
    SW[Service worker<br/>next-pwa, prod only]
  end
  subgraph Next.js server
    R[Route handlers<br/>app/api/**/route.js]
    U[Helpers<br/>app/utils/*]
    M[Mongoose models<br/>app/api/models/*]
  end
  DB[(MongoDB Atlas)]
  G[Gmail SMTP]
  WA[WhatsApp wa.me links]

  P -- "fetch + Bearer token (app/utils/api.js)" --> R
  P <--> LS
  R --> U --> M --> DB
  U -- "nodemailer (optional)" --> G
  P -- "opens link" --> WA
```

There is **no** `middleware.js`, no server actions, no separate backend service, no Redux store, and no server-side rendering of private data. (`axios`, `@reduxjs/toolkit`, `react-redux` and Font Awesome are still in `package.json` but nothing imports them; see `docs/PROJECT_DECISIONS.md`.)

## 2. Folder structure

```
app/
  layout.tsx            Root layout: font, LanguageProvider, ConfirmProvider, InstallBar, ToastContainer
  globals.css           Design tokens (CSS variables) and base styles
  page.jsx              Landing page
  login/ register/ forgot-password/ reset-password/ invite/[token]/ join/[code]/
  bc/[id]/              Public page for an upcoming BC
  guide/member|organizer/  contact/ privacy/ terms/
  admin/                Organizer + super admin area (layout.jsx = AppShell scope "admin")
    bc/[id]/page.jsx + _components/   One BC: Upcoming / Running / Finished views and sheets
  userDash/             Member area (layout.jsx = AppShell scope "member")
  ui/                   UI kit (index.js exports everything)
  Components/           Shared feature components
  utils/                Helpers (server and client), __tests__/ for vitest
  api/
    models/             Mongoose schemas
    auth/ committee/ admin/ member/ public/ assets/ messages/ notification/ discovery/ review/ logs/
docs/                   Rules and reference
scripts/                migrate, seed-demo, cleanup-test-data, e2e-api, guide-video/
public/                 manifest.json, images/, guides/ (videos), video/, generated sw.js
YYYY-MM-DD/             Daily work logs
```

## 3. Frontend architecture

- **All pages are client components** (`"use client"`). Data is loaded in the browser after the page mounts.
- **Shell:** `app/admin/layout.jsx` and `app/userDash/layout.jsx` each render `<AppShell scope nav more notificationsHref>`. `AppShell` (in `app/ui/AppShell.jsx`) draws the desktop sidebar, the top bar, the mobile bottom nav and the "More" sheet. It also redirects to `/login?next=…` when there is no session for its scope, and polls `/api/notification` every 60 seconds for the unread count.
- **Public pages** use `<PublicLayout>` (header with logo, language toggle, "Log in"; footer links).
- **Page skeleton:** `<Page title urdu back action>` → `<Section>`s → `<Card>`s / `<ListRow>`s. Rare actions live in `<MoreMenu>`; forms and details open in `<Sheet>`.
- **Stage-driven screens:** `app/admin/bc/[id]/page.jsx` picks `UpcomingView`, `RunningView` or `FinishedView` from the BC's `stage`.
- **Global providers** (root layout): `LanguageProvider` (`useLang`, saved in `localStorage.app_lang`), `ConfirmProvider` (`useConfirm`), one `ToastContainer` (top-center, 3 s).

### State management

There is no global store. State is:

| Kind | Where |
|---|---|
| Server data | `useApi(scope, url)` → `{ data, error, loading, reload, setData }` per page |
| Form and UI state | `useState` in the page or sheet |
| Login | `localStorage` through `app/utils/session.js` (`getSession`, `saveSession`, `clearSession`) |
| Language | React context (`app/ui/lang.jsx`) |
| Confirm dialog | React context (`app/ui/Confirm.jsx`) |

### Data fetching

- Read: `const { data, error, loading, reload } = useApi("admin", "/api/committee");`
- Write: `await adminApi.post(url, body)` inside `try/catch`, then `toast.success(...)` and `reload()`; on error `toast.error(e.message)`.
- No caching layer, no SWR/React Query. After a change, call `reload()`.
- Lists are filtered and tabbed in the browser (see `app/admin/bcs/page.jsx`); the server returns a capped list.

## 4. Backend architecture

Each `route.js` is a thin handler. Shared work lives in `app/utils/`.

```mermaid
sequenceDiagram
  participant Page as Client page
  participant Api as app/utils/api.js
  participant Route as route.js
  participant Auth as auth.js
  participant Rules as bcRules.js
  participant DB as MongoDB
  Page->>Api: adminApi.patch("/api/committee/ID/status", {action})
  Api->>Route: fetch + Authorization: Bearer token
  Route->>Auth: requireCommitteeOwner(req, id)
  Auth->>DB: verify JWT, load Admin, check tokenVersion + status, load Committee, check owner
  Auth-->>Route: { user, committee } or { error }
  Route->>Rules: canAdvance(c), isLastMonth(c)
  Route->>DB: conditional updateOne({ _id, currentMonth: n }, ...)
  Route->>DB: Notification.insertMany, createLog
  Route-->>Api: ok(data) or fail(status, message)
  Api-->>Page: data, or throws Error(message) with err.status
```

Layers, top to bottom:

1. **Guard** (`auth.js`): who is asking, are they allowed.
2. **Parse and validate** (`http.js` `readJson`, `isObjectId`, hand-written checks).
3. **Rules** (`bcRules.js`): pure functions that say what is allowed and compute pot, receiver, payers.
4. **Write** with a conditional `updateOne` (or `committeeOps.addMemberToCommittee`).
5. **Side effects:** `notify` / `notifyMany` (in-app + optional email), `createLog`.
6. **Shape the answer** (`committeeView.js`: `ownerView`, `memberView`, `publicView`, `cardSummary`) and return `ok(...)`.

`connectToDatabase()` (`app/utils/db.js`) caches the Mongoose connection on `global`, with `bufferCommands: false` and `autoIndex: false`. The `require*` helpers call it for you; public routes call it themselves.

## 5. Authentication flow

```mermaid
sequenceDiagram
  participant U as User
  participant L as /login page
  participant A as POST /api/auth/login
  participant DB as MongoDB
  U->>L: phone or email + password
  L->>A: { identifier, password, role? }
  A->>A: parseIdentifier, rate limit (IP + identifier)
  A->>DB: findAccounts in Admin and Member
  A->>A: bcrypt.compare, count fails, lock after 10
  alt both an organizer and a member match
    A-->>L: { choose: ["admin","member"] }
    L->>A: same again with role
  end
  A-->>L: { token (JWT 14d), account }
  L->>L: saveSession(scope, token, account), go to safeNext(next, scope)
```

- The JWT holds `userId`, `role`, `isAdmin`, `tv` (token version). Signed HS256 with `JWT_SECRET`, valid 14 days.
- Every request re-loads the user from the database and compares `tokenVersion`, so a password change logs out every device.
- Organizers must have `status: "approved"`; members with `status: "invited"` must first set a password through `/invite/[token]`.
- Invite and reset links: `tokens.js` makes a random token, stores only its sha256 hash on the account (`passwordLink`), valid 7 days (invite) or 1 hour (reset). `POST /api/auth/set-password` consumes it.

Authorization details are in `docs/SECURITY_AND_PERMISSIONS.md`.

## 6. Database architecture

MongoDB Atlas, 10 collections (models in `app/api/models/`). `Committee` is the center: it embeds `payments[]`, `payouts[]` and `result[]` (turn order), and references members and its organizer.

```mermaid
erDiagram
  ADMIN ||--o{ COMMITTEE : createdBy
  COMMITTEE }o--o{ MEMBER : "members / pendingMembers"
  MEMBER }o--o{ ADMIN : "organizers / pendingOrganizers / following"
  ADMIN ||--o{ MEMBER : "createdBy / referredBy"
  COMMITTEE ||--o{ PAYMENT : embeds
  COMMITTEE ||--o{ PAYOUT : embeds
  COMMITTEE ||--o{ RESULT : "embeds turn order"
  MEMBER ||--o{ ASSET : uploadedBy
  ADMIN ||--o{ ASSET : uploadedBy
  ADMIN ||--o{ REVIEW : organizer
  MEMBER ||--o{ REVIEW : member
```

Also: `Message` (chat, sender/receiver by `refPath`), `Notification`, `Log` (audit), `RateLimit` (TTL counters), `Settings` (unused leftover). Fields, indexes and conventions: `docs/API_AND_DATABASE.md`.

## 7. Third-party services and integrations

| Service | Use | Code |
|---|---|---|
| MongoDB Atlas | All data, including images as base64 | `app/utils/db.js` |
| Gmail SMTP | Optional emails (join approved, BC started, payout, invite, reset, organizer approved). Never blocks a request; 5 s timeout | `app/utils/mailer.js`, `emailTemplates.js` |
| WhatsApp | `https://wa.me/...` links only; the user's own WhatsApp sends the message. No API, no SMS | `app/utils/whatsapp.js`, `invites.js`, `app/ui/ShareBox.jsx` |
| Google Fonts | Noto Nastaliq Urdu (linked in `app/layout.tsx`, allowed in the CSP) | `app/layout.tsx` |
| YouTube embeds | Allowed as `frame-src` in the CSP | `next.config.mjs` |
| Browser geolocation | "Near me" and "Find members" | pages under `near-me`, `all-members`; `GET /api/discovery` |

No payment gateway. The app records receipts and payouts; money moves outside the app (bank transfer or cash).

## 8. Deployment

- Hosted on **Vercel**, with the code on GitHub (`origin`). Production URL is in `.env.example` (`APP_URL`). There is no `vercel.json`, no CI workflow and no Dockerfile in the repo.
- Environment variables are set in Vercel: `MONGO_URI`, `JWT_SECRET`, `SMTP_EMAIL`, `SMTP_PASSWORD`, `APP_URL`, `NEXT_PUBLIC_APP_URL`. `MAIL_MODE` is for development only.
- Production refuses to sign or verify tokens when `JWT_SECRET` is shorter than 32 characters (`app/utils/auth.js`).
- **PWA:** `next-pwa` builds a service worker in production only. API answers are never cached (`NetworkOnly` + `Cache-Control: no-store`); `public/guides` and `public/video` are not pre-downloaded.
- Security headers and the CSP are set in `next.config.mjs` `headers()`. Old URLs are kept alive in `redirects()`.
- Open deploy steps (secret rotation, deploying `revamp-2026-10`) are tracked in the newest daily log's `remaining.md`.

## 9. Where new work goes

| You need | Put it in |
|---|---|
| A new organizer screen | `app/admin/<name>/page.jsx`; add it to `nav` or `more` in `app/admin/layout.jsx` |
| A new member screen | `app/userDash/<name>/page.jsx`; add it in `app/userDash/layout.jsx` |
| A piece of one screen | `_components/` next to that page |
| A component used by several pages | `app/Components/` (feature) or `app/ui/` (generic; export it from `index.js` and document it in `docs/DESIGN_SYSTEM.md` section 4) |
| A new endpoint | `app/api/<area>/.../route.js`, with a guard from `auth.js` |
| A new BC rule or calculation | `app/utils/bcRules.js` + a test in `app/utils/__tests__/bcRules.test.js` |
| A new field in a BC answer | `app/utils/committeeView.js` (decide per viewer who may see it) |
| A new label or status | `app/utils/words.js` |
| A new email | `app/utils/emailTemplates.js` (escape user text with `esc()`), sent through `notify({ email })` |
| A new index | `scripts/migrate-2026-10.mjs` style migration script (owner runs it) |
| A new environment variable | name in `.env.example`, value in `.env` / Vercel (owner) |
