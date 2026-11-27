# Feature checklist

Go through this before you build anything (Phase 2 of `docs/AI_WORKFLOW.md`), and again before you report it done. Rules: `AI_RULES.md`.

## Before you start

**Does it belong?**
- [ ] Does it help the core loop (create BC → add members → start → pay, check, payout, next month → finish)? If not, should it live under **More**, or not exist?
- [ ] Would an elder on a 360px Android phone understand it without help?

**Does it already exist?**
- [ ] Searched `CODEBASE_KNOWLEDGE.md` for a page or route that already does this.
- [ ] Searched `app/ui/` and `app/Components/` for a component that fits.
- [ ] Searched `app/utils/` for a helper (see the "one home per feature" table in `AI_RULES.md` section C).
- [ ] Checked `app/utils/words.js` for the labels and statuses.

**API**
- [ ] Can an existing route already give this data or do this action?
- [ ] If a new route is needed: which guard (`requireMember`, `requireAdmin`, `requireCommitteeOwner`, `requireSuperAdmin`)? Which file under `app/api/`?
- [ ] Does it change an existing request or response shape? → **ask first.**
- [ ] If it returns a BC, does it go through `ownerView` / `memberView` / `publicView` / `cardSummary`?

**Database**
- [ ] Does it need a new field, model or index? → **ask first**; a migration script is needed and `autoIndex` stays off.
- [ ] Will old documents (no such field, `rulesVersion: 1`, numeric phones) still work?

**Auth and permissions**
- [ ] Who may do this: member, organizer, owner of this BC, super admin?
- [ ] Is the acting user taken from `auth.user` (never from the body)?
- [ ] Does any returned person use a field list from `app/utils/fields.js`? Is KYC kept out?
- [ ] Does it touch anything in "Ask the owner first" (`docs/SECURITY_AND_PERMISSIONS.md` section 9)?

**Money and rules**
- [ ] Does it touch payments, payouts, start, next month, finish, or the turn order? Then the logic goes in `bcRules.js` with a test, the write is a conditional update, and the action is logged with `createLog`.
- [ ] Is it correct in the receiver's own month, on the last month, and for an old BC whose order wraps around?

**Dependencies**
- [ ] Can it be done with what is installed? A new package → **ask first.**

## While you build

**UI**
- [ ] Built only from `app/ui/*` components and token colors.
- [ ] One primary button; rare actions under **More**.
- [ ] Labels from `W`, statuses from `STATUS`; Urdu on key labels via `<Bi>`; none of the forbidden words.
- [ ] Money with `<Money>`; BC months as "Jan 2027".
- [ ] Loading (`Loading` / button `loading`), empty (`EmptyState`) and error (`ErrorBox` / field error / toast) states.
- [ ] Risky action asks through `useConfirm()`.
- [ ] Works at 360px: nothing cut off, nothing hidden behind the bottom nav, tap targets ≥ 44px.
- [ ] Images through `PhotoPicker` and `SecureImage`.
- [ ] If it is a new screen: added to `nav` or `more` in the right `layout.jsx`.

**Server**
- [ ] Guard is the first step of the handler.
- [ ] Every input type-checked, ids through `isObjectId`, strings capped, numbers ranged, enums whitelisted.
- [ ] Update built field by field.
- [ ] Expected failures use `fail(status, "plain message")`; the handler is wrapped in `try/catch` → `serverError`.
- [ ] Notification sent to the people affected (`notify` / `notifyMany`) with a `link`.
- [ ] `createLog` for organizer, admin and money actions.
- [ ] Double tap or two people at once: the second request is refused with 409.

**Edge cases**
- [ ] User has a phone but no email.
- [ ] Member is `invited` (no password yet); organizer is `pending`.
- [ ] BC is upcoming / running / finished / ended early.
- [ ] Empty lists; very long names (truncate); slow or no internet (the wrapper shows "No internet connection. Please try again.").

## Before you say "done"

- [ ] `npm test` passes (tests added for changed rules).
- [ ] `npm run lint` clean in touched files.
- [ ] `npm run build` succeeds.
- [ ] Checked in a browser at 360px and desktop with `ZZTEST` data.
- [ ] Existing flows near the change still work.
- [ ] No secrets, no `.env`, no debug logs, no leftover `ZZTEST` clutter you were not asked to keep.
- [ ] Daily log updated; `CODEBASE_KNOWLEDGE.md` and `docs/` updated if routes, pages, components, models or rules changed.
- [ ] Report written in the five-part format of `docs/AI_WORKFLOW.md` Phase 5, with honest check results.
