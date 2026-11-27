# UI/UX guidelines — how to build screens that look like CommittieApp

Rules: `AI_RULES.md` section E. **`docs/DESIGN_SYSTEM.md` is the design authority** (principles, the fixed words, the fixed status vocabulary, screen patterns). This file is its implementation companion: the exact tokens, classes and component behavior as they are in the code, so any agent can reproduce the same look. If the two ever disagree, `DESIGN_SYSTEM.md` wins and this file must be fixed.

## 1. What makes the UI recognizable

If a new screen has these ten things, it looks like this app:

1. A soft warm-grey page (`bg-surface`) with **white cards**, a 1px `border-line` border, 12px corners and one very soft shadow.
2. **One emerald green** (`primary-600`) for the main button, active nav item, progress bar and logo. No second brand color.
3. A big, plain page title (22–24px bold) with the Urdu line under it.
4. **English with small Urdu next to or under it** on important labels (`<Bi>`), Urdu in Noto Nastaliq.
5. Chunky, friendly controls: 44–52px tall buttons, 48px inputs, 60px list rows.
6. Small pill badges with fixed words: green "Paid", amber "Waiting for check", grey "Not paid", red "Sent back".
7. Money always as **"Rs 10,000"** in bold tabular digits.
8. A mobile **bottom nav** with a raised round green center button; on desktop the same items in a left sidebar.
9. Everything secondary slides up in a **bottom sheet** (a centered dialog on desktop). No dropdown menus, no hover menus, no tables.
10. Calm: flat colors, no gradients, no glass, no decorative images or animation.

## 2. Design tokens

Defined as RGB triplets in `app/globals.css`, mapped to Tailwind in `tailwind.config.ts`. Use the class names; never hex values or raw Tailwind palette colors (`slate-*`, `emerald-*`, `indigo-*`).

### Colors

| Token | Value | Use |
|---|---|---|
| `surface` / `surface-100` | `#F6F7F5` | Page background |
| `surface-50` / `bg-white` | `#FFFFFF` | Cards, sheets, bars |
| `surface-200` | `#EDEFEB` | Skeletons, tab track, icon circles, grey badges |
| `surface-300` | `#E0E3DD` | Stronger grey fill |
| `line` | `#E2E5E0` | Every border and divider |
| `ink-900` | `#141816` | Headings, main text |
| `ink-800` / `ink-700` | `#212624` / `#343B38` | Labels, nav text |
| `ink-600` | `#48504C` | Secondary text, section titles |
| `ink-500` | `#626A66` | Subtitles, hints |
| `ink-400` | `#808884` | Placeholders, chevrons |
| `primary-600` | `#047857` | Primary button, logo, center nav button |
| `primary-700` / `primary-800` | `#045F46` / `#064E3B` | Hover / pressed; link text; active nav text |
| `primary-500` | `#109669` | Focus ring, progress bar fill |
| `primary-50` / `primary-100` | `#ECFDF5` / `#D1FAE5` | Active nav background, ghost hover, tab count |
| `success-50/100/600/700` | emerald tints | "Paid" badge |
| `warning-50/100/500/600/700` | amber (`#F59E0B` = 500) | Needs action, waiting |
| `danger-50/100/500/600/700` | red (`#DC2626` = 600) | Problems, destructive actions, unread dot |
| `info-50/100/600/700` | blue (`#2563EB` = 600) | "Coming up" badge, neutral info |

The only non-token color is WhatsApp green `#1fa855` (hover `#178c46`), used only by `Button variant="whatsapp"`. The browser theme color is `#047857`.

### Typography

- **Font:** Geist Sans (local `app/fonts/GeistVF.woff`, CSS variable `--font-geist-sans`), fallback system sans. Urdu: `font-urdu` = Noto Nastaliq Urdu (Google Fonts), line-height 1.9.
- **Base:** 16px, line-height 1.5. Inputs are always 16px (stops iOS zoom). Never below 13px for text (11px is used only for bottom-nav labels and the unread count).

| Text | Classes |
|---|---|
| Page title | `text-[22px] sm:text-2xl font-bold leading-tight text-ink-900` |
| Sheet title | `text-lg font-bold text-ink-900` |
| Card title | `text-[17px] font-bold text-ink-900` |
| Section title | `text-[15px] font-semibold text-ink-600` |
| Body | 16px `text-ink-900` |
| Buttons, list titles, menu items | `text-[15px] font-semibold` (menu items `font-medium`) |
| Field label | `text-sm font-semibold text-ink-800` |
| Secondary / hint | `text-sm text-ink-500` or `text-ink-600` |
| List subtitle, badge | `text-[13px]` |
| Urdu sub-label inside `<Bi>` | `0.8em`, normal weight, 75% opacity |

Weights in use: `font-medium`, `font-semibold`, `font-bold` (and `font-black` only in the logo square). No italics, no ALL CAPS (one exception: the small "More" group label in the desktop sidebar).

### Shape, shadow, spacing

- **Radius:** `rounded-xl` = 12px (cards, inputs, large buttons, tab track, skeletons); `rounded-lg` = 10px (buttons, menu rows, nav items); `rounded-2xl` only on sheets; `rounded-full` for badges, avatars, icon buttons.
- **Shadow:** `shadow-card` on cards; `shadow-sheet` on sheets; `shadow-sm` on primary / WhatsApp buttons and the active tab; `shadow-lg` only on the raised center nav button. Nothing else.
- **Borders:** always 1px `border-line`. Dashed (`border-dashed`) only for empty states and photo pick buttons.
- **Spacing:** page padding `px-4` (16px) on phones, `sm:px-6` (24px) wider; `space-y-6` (24px) between sections; `p-4` inside cards; `gap-3` (12px) between cards and inside rows; `space-y-1.5` between label, input and hint; `mb-5` under the title row.
- **Width:** content `max-w-page` = 960px, centered. Public pages `max-w-5xl`; login-style pages `max-w-md`. Sidebar `w-64`. Sheets `sm:max-w-sm` / `sm:max-w-lg` / `sm:max-w-2xl`.

### Breakpoints

Tailwind defaults. `sm` (640px): wider padding, title row puts the action on the right, sheets become centered dialogs, 2-column button pairs. `md` (768px): card grids go 2 columns (`grid gap-3 md:grid-cols-2`). `lg` (1024px): sidebar appears, bottom nav disappears. Design at **360px first**.

### Icons

`react-icons` only: Feather (`react-icons/fi`) for everything, plus `FaWhatsapp` from `react-icons/fa`. Size `h-5 w-5` (nav `h-[22px] w-[22px]`, inside small text `h-4 w-4`, empty state `h-6 w-6`). Decorative icons get `aria-hidden`; icon-only buttons get `aria-label`. No emoji as icons, no other icon set.

### Motion

Only: `transition-colors` on interactive elements, `transition-all` on the progress bar, `animate-spin` on the button spinner, `animate-pulse` on skeletons. Sheets appear without animation. `prefers-reduced-motion` is respected globally. Do not add entrance animations, parallax, or anything that moves by itself.

## 3. Components (all in `app/ui/`, imported from `app/ui/index.js`)

```jsx
import { Page, Section, Card, Button, Field, Bi, StatusBadge, Money, EmptyState, Loading, ErrorBox } from "../../ui";
```

| Pattern | Component | Behavior to keep |
|---|---|---|
| **Buttons** | `Button` | `variant`: `primary` (green fill), `secondary` (white + border), `ghost` (green text), `danger` (white, red text), `dangerSolid` (red fill, confirm dialogs only), `whatsapp`. `size`: `sm` 36px, `md` 44px (default), `lg` 52px. `full`, `loading` (spinner replaces icon, disables), `icon`, `href` (internal → `Link`, `http…` → new tab). Disabled = 50% opacity. |
| **Inputs** | `Field` | 48px, 12px radius, label above (`label` + `urdu`), `hint` under, `error` replaces hint in red with `role="alert"` and a red border, optional `prefix` icon. Focus: primary border + soft ring. |
| **Select** | `Select` | Native `<select>` with the same look. There is no custom dropdown. |
| **Text area** | `TextArea` | 3 rows, same look. |
| **Checkbox** | native | `<input type="checkbox" className="h-5 w-5 accent-primary-600">` inside a `min-h-[48px]` label. |
| **Modal / dialog / dropdown** | `Sheet` | Bottom sheet on phones (`rounded-t-2xl`, max 92vh), centered dialog from `sm`. Dark overlay `bg-ink-900/40`, closes on overlay tap, X and Escape, locks page scroll. `title` + `urdu`, scrolling body, optional sticky `footer` for the action buttons. |
| **Confirmation** | `useConfirm()` | `if (await confirm({ title, urdu, text, confirmText, danger: true })) …`. Two full-width buttons: Cancel (secondary) and confirm (primary, or `dangerSolid` when `danger`). Use for reject, remove, end, delete. Never `window.confirm`. |
| **Menu of rare actions** | `MoreMenu` | "More" button opening a sheet of 52px rows with icon, label, chevron; `danger` items in red; `hidden` to drop one. |
| **Cards** | `Card` | White, bordered, `shadow-card`, `p-4`. `href` or `onClick` makes the whole card tappable (border turns `primary-200` on hover). Never put a card inside a card. |
| **Lists ("tables")** | `Card padding="p-0"` + `divide-y divide-line` + `ListRow` | Row = avatar or icon circle, title, subtitle, right side (badge or one button). 60px min height. **There are no data tables**; use rows on every screen size. |
| **Navigation** | `AppShell` | Desktop sidebar + mobile bottom nav built from `nav` (max 5, one may be `primary`) and `more`. Edit the arrays in `app/admin/layout.jsx` / `app/userDash/layout.jsx`; never build another nav. |
| **Header** | `AppShell` top bar / `PublicLayout` | 56px, white, sticky: logo (mobile), language toggle, bell with unread count. |
| **Page header** | `Page` | `title`, `urdu`, `subtitle`, `back` (round back arrow), `action` (one main button: right on desktop, full row under the title on phones). Adds bottom padding so content clears the bottom nav. |
| **Section** | `Section` | Small grey title, optional `count`, `href` → "See all" link, or `action`. |
| **Tabs** | `Tabs` | 2–4 segments in a grey track; active = white pill; optional `count`. |
| **Status** | `StatusBadge` | `status` key from `STATUS` in `words.js` gives the word, Urdu and color. `label` + `tone` only for counts like "3 to check". |
| **Money** | `Money`, `moneyText()` | "Rs 10,000", bold, tabular digits. `size`: `sm`/`md`/`lg`/`xl`. |
| **Progress** | `Progress` | "Month 3 of 10" + percent, 8px green bar. |
| **Bilingual text** | `Bi` | `<Bi {...W.createBc} />` or `<Bi en ur stack />`. |
| **Avatar** | `Avatar` | Initials circle, color picked from the name. No profile photos. |
| **Share** | `ShareBox` | Link box + "Send on WhatsApp" + "Copy link". |
| **Photo** | `PhotoPicker`, `SecureImage` | "Take photo" / "From gallery" dashed tiles; preview with a remove X. |
| **Toasts** | `react-toastify` | One container in the root layout: top-center, 3 s, no progress bar. `toast.success("Saved.")` / `toast.error(e.message)`. Short, plain sentences. |
| **Loading** | `Loading`, `Skeleton`, `Button loading` | Page load: `if (loading && !data) return <Loading />` (grey pulsing blocks, no spinner, no text). Saving: the button's own spinner. |
| **Empty** | `EmptyState` | Dashed box, grey icon circle, title + Urdu, optional one-line text and one action button. |
| **Error** | `ErrorBox`, `Field error`, toast | Page data failed → `<ErrorBox message={error} onRetry={reload} />`. Form problem → under the field. Action failed → toast. |
| **Logo** | `Logo` | Green "BC" square + "Committie**App**". |

There is no carousel, accordion, tooltip, popover, breadcrumb, pagination bar or date-picker component. If a design seems to need one, first try the existing pattern (sheet, "See all" page, native `<input type="month">`). If something truly new is needed, add it to `app/ui/`, export it from `index.js`, and add a row to `docs/DESIGN_SYSTEM.md` section 4.

## 4. A complete page in the house style

From `app/admin/bcs/page.jsx` (shortened):

```jsx
"use client";

export default function BcsPage() {
  const [tab, setTab] = useState("running");
  const { data, error, loading, reload } = useApi("admin", "/api/committee");
  const list = (data?.committees || []).filter((c) => c.stage === tab);

  return (
    <Page
      title={W.myBcs.en}
      urdu={W.myBcs.ur}
      action={<Button href="/admin/create" icon={FiPlus}><Bi {...W.createBc} /></Button>}
    >
      <Tabs value={tab} onChange={setTab} tabs={[
        { value: "running", en: "Running", ur: "جاری" },
        { value: "upcoming", en: "Coming up", ur: "آنے والی" },
        { value: "finished", en: "Finished", ur: "مکمل" },
      ]} />
      {error && <ErrorBox message={error} onRetry={reload} />}
      {loading && !data ? (
        <Loading rows={2} />
      ) : list.length ? (
        <div className="grid gap-3 md:grid-cols-2">
          {list.map((c) => <BcCard key={c._id} c={c} href={`/admin/bc/${c._id}`} />)}
        </div>
      ) : (
        <EmptyState icon={FiLayers} title="Nothing here yet" urdu="یہاں ابھی کچھ نہیں" />
      )}
    </Page>
  );
}
```

A form (from `app/admin/create/page.jsx`): one column, `Field`s with `label` + `urdu` from `W`, `errors` object filled by a local `validate()`, one full-width primary submit button with `loading={saving}`, extra fields behind a "More options" toggle, `toast.error(e.message)` on failure, `router.push` on success.

## 5. Interaction rules

- One primary button per screen. Others are `secondary` or `ghost`, or go under **More**.
- Buttons say what happens, with a verb: "Pay now", "Approve", "Give payout", "Send on WhatsApp".
- Risky actions ask once through `useConfirm()` in plain words, with the red confirm button.
- Buttons show `loading` while saving so a second tap does nothing; the server is double-tap safe as well.
- After a change: toast, then `reload()` the data. Do not hand-patch local state unless the screen already does.
- Nothing depends on hover. Hover styles are a bonus for desktop only.
- Links to other screens are whole tappable cards or rows, not small text links.
- Home lists show at most 3 items, then "See all".
- The language toggle only swaps which language comes first. Layout never flips to RTL.

## 6. Nudges for AI agents designing a new screen

1. **Start from an existing screen** that does a similar job and copy its structure. Organizer home: `app/admin/page.jsx`. List with tabs: `app/admin/bcs/page.jsx`. Form: `app/admin/create/page.jsx`. Detail with stage views and sheets: `app/admin/bc/[id]/`. Member home: `app/userDash/page.jsx`.
2. **Consistency beats novelty.** If your screen introduces a look that exists nowhere else in the app, it is wrong.
3. **Reuse `app/ui/` first.** Writing `<button className="…">` in a page is almost always a mistake; use `<Button>`.
4. **Use tokens only.** No hex colors, no raw palette classes, no gradients, no new shadows, no blur/glass, no background patterns, no new fonts.
5. **Use the fixed words.** Take labels from `W` and statuses from `STATUS` in `app/utils/words.js`. Add a new word there (English + Urdu) instead of typing it inline. Check the "Never say" column in `docs/DESIGN_SYSTEM.md` section 6.
6. **Ask "what is the one thing to do here?"** That is the primary button. Hide the rest.
7. **Fewer things on screen.** At most 4–5 form fields visible. Short labels instead of paragraphs. No dashboards of numbers, no charts.
8. **Always build the three states:** loading (`Loading`), empty (`EmptyState`), error (`ErrorBox`).
9. **Check at 360px.** Full-width buttons, nothing cut off, nothing under the bottom nav, tap targets ≥ 44px.
10. **Keep it accessible:** visible labels, `aria-label` on icon-only buttons, errors as text, focus ring left alone, contrast ≥ 4.5:1.
11. **Write for an elder:** "Ali has not paid yet", not "Payment pending for member".
12. **Never redesign an existing screen** as a side effect of another task. If a screen looks off-pattern, report it; don't restyle it.

## 7. Quick self-review before you finish UI work

- [ ] Only `app/ui/*` components for buttons, cards, fields, sheets, badges, lists.
- [ ] Only token colors. Search your diff for `#`, `slate-`, `gray-`, `emerald-`, `indigo-`, `gradient`, `backdrop-blur` (allowed only where it already exists in the top bars).
- [ ] One primary button.
- [ ] Words come from `words.js`; Urdu present on key labels; no forbidden words; no ALL CAPS.
- [ ] Money through `<Money>`; BC months as "Jan 2027".
- [ ] Loading, empty and error states exist.
- [ ] Looked at it at 360px and at desktop width.
- [ ] No new dependency, no new icon set, no new animation.
