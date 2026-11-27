# API and database conventions

Rules: `AI_RULES.md`. Full route table with guards: `CODEBASE_KNOWLEDGE.md` ("API" section). This file explains how routes and models are written so new ones match. All examples are from this repository.

## 1. Endpoint organization

Routes live in `app/api/<area>/…/route.js`. One file per URL; it exports only `GET` / `POST` / `PATCH` / `DELETE` and `dynamic`.

| Area | Path | Who |
|---|---|---|
| Auth | `/api/auth/login`, `register`, `forgot`, `set-password`, `password-link/[token]`, `me` | public (`me`: user) |
| BCs | `/api/committee`, `/api/committee/[id]`, and under it `request`, `start`, `status`, `payment`, `payout`, `ping`, `members` | organizer / owner / member |
| Public BC | `/api/public/bc/[id]` | anyone, upcoming BCs only |
| Organizer | `/api/admin/members`, `members/[id]`, `members/[id]/link`, `profile`, `referral`, `verify`, `inbox`, `[id]/details` | organizer |
| Super admin | `/api/admin/organizers`, `organizers/[id]`, `organizers/[id]/link`, `/api/logs` | super admin |
| Member | `/api/member/bcs`, `profile`, `inbox`, `respond-request`, `pool` | member |
| Shared | `/api/messages`, `/api/notification`, `/api/assets`, `/api/assets/[id]`, `/api/discovery`, `/api/review` | logged-in user (`GET /api/review` is public) |

## 2. HTTP method conventions

- `GET` reads. `POST` creates or submits. `PATCH` changes. `DELETE` removes.
- **One URL, several actions:** when a resource has a few related changes, the body carries an `action` string that is checked against a fixed list. Examples:
  - `PATCH /api/committee/[id]/status` → `{ action: "advance_month" }` or `{ action: "end_early", confirm: true }`
  - `PATCH /api/committee/[id]/payment` → `{ action: "approve" | "reject" | "mark_cash", memberId, month?, reason? }`
  - `POST /api/committee/[id]/start` → `{ mode: "random" | "manual", order }`
- Unknown action → `fail(400, "Unknown action.")`.
- Dynamic params are read as `params.id` (Next 14: `params` is a plain object, not a promise).

## 3. Handler template

```js
import Committee from "@/app/api/models/Committee";
import { requireCommitteeOwner } from "@/app/utils/auth";
import { ok, fail, readJson, serverError } from "@/app/utils/http";
import { createLog } from "@/app/utils/logger";

export const dynamic = "force-dynamic";

// PATCH { action: "advance_month" } -> next month (or finish on the last month)
export async function PATCH(req, { params }) {
  try {
    const auth = await requireCommitteeOwner(req, params.id);   // 1. guard
    if (auth.error) return auth.error;
    const { action } = await readJson(req);                      // 2. parse (never throws)
    // 3. validate, 4. ask bcRules, 5. conditional update, 6. notify + createLog
    return ok({ currentMonth: next });                           // 7. answer
  } catch (err) {
    return serverError(err, "committee status");
  }
}
```

Every handler has: `export const dynamic = "force-dynamic"`, a one-line contract comment, a `try/catch` ending in `serverError(err, "<where>")`, and a guard as its first step (public routes call `connectToDatabase()` and a rate limit instead).

## 4. Requests

- **Auth header:** `Authorization: Bearer <jwt>`. The client wrapper (`app/utils/api.js`) adds it: `adminApi` sends `admin_token`, `memberApi` sends `token`, `publicApi` sends none.
- **Body:** JSON only. Read it with `readJson(req)`; an empty or broken body becomes `{}`.
- **Images:** sent inside JSON as a base64 data URL (`POST /api/assets` with `{ data, name }`, or directly in a field such as `screenshot`). No multipart uploads.
- **Query strings:** `new URL(req.url).searchParams`.

## 5. Responses

| Case | Shape | Helper |
|---|---|---|
| Success | the data object itself, e.g. `{ committees: [...] }`, `{ done: true }`, `{ token, account }` | `ok(data, status = 200)` |
| Expected failure | `{ "error": "Short message a user can act on." }` | `fail(status, message)` |
| Unexpected failure | `{ "error": "Something went wrong. Please try again." }`, real error only in the server console | `serverError(err, where)` |

There is no `{ success, data }` envelope. Do not add one.

**Status codes in use**

| Code | Meaning here | Example message |
|---|---|---|
| 400 | Bad input or rule not met | "Need 10 members. Now 8." |
| 401 | No or invalid login (client logs out and redirects) | "Please log in again." |
| 403 | Logged in but not allowed | "This is not your BC." |
| 404 | Not found | "BC not found." |
| 409 | Lost a race / already done | "This payment was just changed. Please refresh the page." |
| 429 | Rate limit or account lock | "Too many tries. Please wait a few minutes and try again." |
| 500 | Server error | generic message |

All `/api/*` answers carry `Cache-Control: no-store` (set in `next.config.mjs`).

## 6. Validation conventions

No schema library. Each route checks its own input:

```js
const str = (v, n = 120) => (typeof v === "string" ? v.trim().slice(0, n) : "");   // payment/route.js
if (!isObjectId(memberId)) return fail(400, "Invalid member.");
const month = Math.round(Number(body.month) || c.currentMonth || 1);
if (!["approve", "reject", "mark_cash"].includes(action)) return fail(400, "Unknown action.");
const fee = Math.min(Math.max(0, Math.round(Number(body.organizerFee) || 0)), 1000000); // committee/route.js
```

- Ids: `isObjectId()` before any query.
- Strings: must be `typeof "string"`, trimmed, length-capped.
- Numbers: `Number()` → `Math.round` → range check.
- Enums and option lists: filter against a constant (`DOC_OPTIONS`).
- Phones and emails: `normalizePkPhone`, `normalizeEmail`, `parseIdentifier` from `app/utils/phone.js`.
- Uniqueness of phone/email: `isTaken(Model, { phone, email }, excludeId)` from `app/utils/accounts.js`.
- Updates: build the update object field by field (`cleanOptional(body)` in `committee/route.js`) or with `pick(obj, keys)`. Never pass the body to Mongoose.
- Password: at least 6 characters, hashed with `bcrypt.hash(password, 10)`.

## 7. "Service layer"

There are no service classes. Shared logic is plain functions in `app/utils/`:

- `bcRules.js`: `stage`, `beneficiaryFor`, `whoMustPay`, `potAmount`, `plannedPot`, `paymentFor`, `paymentStatus`, `payoutFor`, `isLastMonth`, `canStart`, `canAdvance`, `myTurnMonths`, `monthDate`, `monthLabel`, `todoCounts`, `shuffle`. Pure; used on server and client.
- `committeeView.js`: `loadCommitteeFull(id)` then `ownerView(c)`, `memberView(c, memberId)`, `publicView(c, viewerId)`, `cardSummary(c, memberId?)`. **Every BC answer goes through one of these**, so each viewer gets only what they may see.
- `committeeOps.js`: `addMemberToCommittee(committee, member, adminId)`: race-safe add used by approve and by "Add member".
- `notify.js`: `notify({ recipient, model, message, link, type, sender, senderModel, email })` and `notifyMany(items)`. Never throw.
- `logger.js`: `createLog({ action, performedBy, onModel, targetId, details })`.

## 8. Database models (`app/api/models/`)

| Model | Purpose | Key fields |
|---|---|---|
| `Admin` | Organizer; super admin when `isSuperAdmin` | `name`, `email?`, `phone`, `password`*, `status` (`pending`/`approved`/`rejected`), `isSuperAdmin`, `referralCode`, `referralScore`, `verificationStatus`, `nicNumber`, `nicImage`, `location` (GeoJSON Point), `passwordLink`, `tokenVersion`, `loginFails`*, `lockUntil`* |
| `Member` | Member | `name`, `email?`, `phone`, `password`*, `status` (`pending`/`approved`/`invited`), `committees[{ committee, status }]`, `organizers[]`, `pendingOrganizers[]`, `following[]`, `createdBy`, `referredBy`, `payoutDetails{ accountTitle, bankName, iban }`, KYC (`nicNumber`, `nicFront`, `nicBack`, `electricityBill`, `documents[]`), `location`, `passwordLink`, `tokenVersion`, `loginFails`*, `lockUntil`* |
| `Committee` | A BC | `name`, `description`, `maxMembers`, `monthlyAmount`, `monthDuration`, `startDate`, `endDate`, `bankDetails`, `organizerFee`, `isFeeMandatory`, `currentMonth`, `status` (`open`/`full`/`ongoing`/`finished`), `members[]`, `pendingMembers[]`, `result[{ member, position }]`, `payments[]`, `payouts[]`, `requireDocuments`, `mandatoryDocuments[]`, `createdBy`, `rulesVersion`, `payoutOrderMode`, `startedAt`, `finishedAt`, `endedEarly` |
| `Asset` | An image | `data` (base64 data URL), `contentType`, `size`, `uploadedBy` + `onModel` |
| `Message` | Chat message | `sender`/`senderModel`, `receiver`/`receiverModel`, `committeeId?`, `content`, `isRead`, `timestamp` |
| `Notification` | In-app alert | `recipient`/`recipientModel`, `sender?`, `type`, `message`, `link`, `details`, `isRead`, `createdAt` |
| `Log` | Audit log | `action`, `performedBy` + `onModel`, `targetId`, `details`, `timestamp` |
| `Review` | Member rates an organizer | `organizer`, `member`, `rating` 1–5, `comment` |
| `RateLimit` | Counters | `key`, `count`, `expiresAt` (TTL) |
| `Settings` | Leftover from the old theme switcher; nothing reads it | — |

\* `select: false`: only loaded when a query asks with `.select("+password")`.

**Embedded in `Committee`:**
- `payments[]`: `{ month, member, status: unpaid|pending|verified|rejected, method: online|cash, submission{ screenshot, description, transactionId, submittedAt }, reviewedBy, reviewedAt, rejectReason, updatedAt }`
- `payouts[]`: `{ month, member, amount, method: online|cash, transactionId, screenshot, paidAt, recordedBy }`
- `result[]`: `{ member, position }`: position 1 receives in month 1, and so on.

**Relationships:** an organizer (`Admin`) creates BCs (`Committee.createdBy`). A member is in a BC through `Committee.members` **and** `Member.committees[]` (both are updated by `addMemberToCommittee`). `Member.organizers` = organizers the member is linked to (gives them management rights); `Member.following` gives the organizer no rights.

**Legacy fields kept so old documents load** (do not use in new code, do not delete): `Member.committee`, `Member.resetToken`, `phoneLegacy`, `Committee.totalAmount`, `announcementDate`, `statusMigratedFrom`, `Admin.isAdmin`.

## 9. Naming conventions

- Model names: PascalCase singular (`Committee`). Collections: Mongoose default plural (`committees`).
- Fields: camelCase. Booleans start with `is` / `require` (`isSuperAdmin`, `requireDocuments`) or are past participles (`endedEarly`).
- Dates: `…At` (`startedAt`, `finishedAt`, `reviewedAt`).
- Polymorphic references: an id field + a model-name field, with `refPath` (`uploadedBy` + `onModel`, `sender` + `senderModel`).
- Phone: E.164 string (`+923001234567`). Email: lowercase, optional.
- Log actions: `UPPER_SNAKE` verbs (`CREATE_COMMITTEE`, `START_COMMITTEE`, `SUBMIT_PAYMENT`, `VERIFY_PAYMENT`, `REJECT_PAYMENT`, `RECORD_PAYOUT`, `ADVANCE_MONTH`, `CLOSE_COMMITTEE`, `END_COMMITTEE_EARLY`, `ADD_MEMBER`, …).
- Notification types: `lower_snake` (`join_request`, `join_approved`, `payment_submitted`, `payment_reviewed`, `payout`, `month_started`, `your_turn`, `bc_started`, `added_to_bc`, `reminder`, `info`, …).

## 10. Indexes

`autoIndex` is **off** (`app/utils/db.js`). Index definitions in the schemas (`location: "2dsphere"`, `referralCode` unique sparse, `RateLimit.key`) are not created by the app. All indexes are created by `scripts/migrate-2026-10.mjs`:

| Collection | Index |
|---|---|
| `members` | `email`, `organizers`, `passwordLink.hash` (sparse), `phone` unique (partial: strings only) |
| `admins` | `email` unique (partial: strings only), `passwordLink.hash` (sparse), `phone` unique (partial) |
| `committees` | `{ createdBy, status }`, `members`, `pendingMembers` |
| `notifications` | `{ recipient, createdAt: -1 }` |
| `ratelimits` | `expiresAt` (TTL, `expireAfterSeconds: 0`), `key` |

A new index means a new or extended migration script, run by the owner. Never turn `autoIndex` on.

## 11. Pagination, filtering, sorting

- **Most lists are not paged.** They return a hard-capped, sorted list and the page filters in the browser:
  - BCs: `.sort({ startDate: -1, _id: -1 }).limit(300)`
  - Organizer's members: `.sort({ name: 1 }).limit(1000)`
  - Organizers: `.sort({ createdAt: -1 }).limit(500)`
  - Notifications: newest 50. Messages in a chat: oldest-first, 500. Reviews: newest 50.
- **Paged routes** use `?page=` (1-based) and answer with `page` and `pages`:
  - `GET /api/discovery?type=committee|organizer|member&q=&city=&lat=&lng=&radius=&page=`: 12 per page.
  - `GET /api/logs?page=`: 50 per page.
- Heavy fields are left out of lists: `.select("-payments.submission.screenshot -payouts.screenshot")`.
- Use `.lean()` for reads that only shape an answer.

## 12. Transactions and data consistency

There are **no MongoDB transactions**. Consistency comes from single-document conditional updates:

```js
// Next month: only if the month has not moved yet
const res = await Committee.updateOne(
  { _id: c._id, currentMonth: month, status: { $in: ["ongoing", "full"] } },
  { $inc: { currentMonth: 1 }, status: "ongoing" }
);
if (!res.modifiedCount) return fail(409, "Month already moved. Refresh the page.");

// Approve a receipt: only if it is still pending
await Committee.updateOne(
  { _id: c._id, payments: { $elemMatch: { _id: existing._id, status: "pending" } } },
  { $set: { "payments.$.status": "verified", ... } }
);

// Add a member: never over maxMembers, never after start (committeeOps.js)
{ status: { $in: ["open", "full"] }, "result.0": { $exists: false },
  $or: [{ members: member._id }, { [`members.${max - 1}`]: { $exists: false } }] }
```

Rules to keep:

1. Put the expected current state in the filter; treat `modifiedCount === 0` as "someone else got there first" → 409.
2. One payment entry per member per month (`$not: { $elemMatch: { month, member } }` before `$push`).
3. One payout per month.
4. Money and stage changes are followed by a notification and a `createLog`.
5. Notifications, emails and logs must never fail the request (they catch their own errors).
6. Counters that matter under races use `$inc` (`loginFails`, rate limits).
