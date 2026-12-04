<div align="center">

<img src="docs/images/banner.svg" width="100%" alt="Skinmaxxing — an AM/PM routine tracker that never rewrites your history" />

<br />

<a href="https://skinmaxxing.netlify.app"><img src="https://img.shields.io/badge/Open_the_app-skinmaxxing.netlify.app-F3C98C?style=for-the-badge&labelColor=17100C" alt="Open the app" /></a>

![React](https://img.shields.io/badge/React-18-17100C?style=flat-square&logo=react&logoColor=F3C98C&labelColor=0A0705)
![Vite](https://img.shields.io/badge/Vite-6-17100C?style=flat-square&logo=vite&logoColor=F3C98C&labelColor=0A0705)
![Supabase](https://img.shields.io/badge/Supabase-Postgres_·_Auth-17100C?style=flat-square&logo=supabase&logoColor=F3C98C&labelColor=0A0705)
![PWA](https://img.shields.io/badge/PWA-installable-17100C?style=flat-square&logo=pwa&logoColor=A8BEDC&labelColor=0A0705)
![Offline](https://img.shields.io/badge/offline-first-17100C?style=flat-square&labelColor=0A0705)
![Tests](https://img.shields.io/badge/tests-285%20passing-17100C?style=flat-square&logo=playwright&logoColor=A8BEDC&labelColor=0A0705)

### A skincare routine tracker that treats your history as a record, not a scoreboard.

Track an AM/PM routine, the products on your shelf, and progress photos over months,<br />
on your phone, offline, with or without an account.

</div>

<br />

<img src="docs/images/showcase.webp" width="100%" alt="A tour of the app: Routine, Shelf, Insights and Journey" />

<p align="center"><sub>The app running locally in guest mode, using the seeded 150-day dataset from <code>scripts/audit/seed.mjs</code>.</sub></p>

<br />

## Honest by design

Most habit trackers quietly rewrite the past. Retire a product, and last month's "perfect week"
silently becomes imperfect, because yesterday is now scored against today's setup.

<table>
<tr>
<td width="33%" valign="top">

#### 🕰️ History is immutable
Every product records the date ranges it was actually in the routine. So **a day is always judged against the shelf as it stood that day**. Retiring your only sunscreen today can't break a streak from March.

</td>
<td width="33%" valign="top">

#### 📴 Local-first
The phone is the source of truth and the cloud is a replica. **No interaction ever waits on the network.** It works offline, including with an expired token.

</td>
<td width="33%" valign="top">

#### 🔒 Private by default
Use it as a guest and **nothing leaves the device**. Signing in never silently absorbs guest data: bringing it across is an explicit copy, never a move.

</td>
</tr>
</table>

**Built for** anyone running a real multi-step routine who wants an honest record of what they
actually did, and photographic evidence of whether it worked.

<br />

## Inside the app

<table>
<tr>
<td align="center" valign="middle"><img src="docs/images/screens/routine.webp" width="260" alt="Routine: greeting, week strip, completion ring and streak" /></td>
<td valign="middle">

### ☀️ Routine
- **Separate AM and PM checklists**, scored per period, with a completion ring
- **One-off changes** for a single day: add or skip a step without touching the product's status
- **Copy yesterday forward** to a blank day
- **A mood and a note for each period**, plus a weekly reflection
- **A warning when two exfoliating actives** are checked in the same period
- **Tracked products** get a consecutive-day counter, which is useful for retinoid ramp-ups

</td>
</tr>
<tr>
<td align="center" valign="middle"><img src="docs/images/screens/shelf.webp" width="260" alt="Shelf: product catalogue grouped by category with filters" /></td>
<td valign="middle">

### 🧴 Shelf
- **Products grouped by category**, with search and AM / PM / Tracked / Actives filters
- **Three statuses**: active, trying and retired, with a reason recorded on retirement
- **For each product**: usage totals, last-used date and a month-by-month usage history

</td>
</tr>
<tr>
<td align="center" valign="middle"><img src="docs/images/screens/insights.webp" width="260" alt="Insights: monthly consistency ring and streaks" /></td>
<td valign="middle">

### 📊 Insights
- **Current and all-time-best streaks**
- **Monthly consistency percentage** and a six-month trend
- **Mood distribution, AM vs PM adherence** and category balance
- **Full export** of every product, day, mood and note as self-describing JSON

</td>
</tr>
<tr>
<td align="center" valign="middle"><img src="docs/images/screens/journey-calendar.webp" width="260" alt="Journey: month calendar with full, partial, missed and photo days" /></td>
<td valign="middle">

### 📸 Journey
- **Progress photos** tagged AM or PM, up to five per slot
- **Compare any two dates**, with 30 / 90-day presets
- **A month calendar** marking full, partial, missed and photographed days
- **A storage meter** and a bulk cleanup for photos older than 90 days

</td>
</tr>
<tr>
<td align="center" valign="middle"><img src="docs/images/screens/account.webp" width="260" alt="Account: profile, stats, sync and export" /></td>
<td valign="middle">

### 👤 Account
- **Google sign-in with cross-device sync**, or stay a guest, entirely on-device
- **Guest data is never silently absorbed.** Converting is offered, explained and always keeps the local copy
- **Installable as a PWA** with its own home-screen icon
- **Works offline**, including with an expired token

</td>
</tr>
</table>

<br />

## How it works

| | |
|:--:|:--|
| **1** | **Start immediately.** Continue as a guest: no account, no email, nothing leaves the phone. |
| **2** | **Add your products.** Set the category, whether it's morning, night or both, and optional tracked or exfoliating flags. |
| **3** | **Check off each day.** AM and PM are scored separately. Add or skip a step for just today when real life happens. |
| **4** | **Photograph the change.** Attach progress photos, then compare across 30 or 90 days. |
| **5** | **Read the record.** See streaks, consistency and category balance, or export the whole history as JSON. |
| **6** | **Sign in when you want it backed up.** Your guest data stays where it is; bringing it across is an explicit choice. |

<br />

## Design

<img src="docs/images/palette.svg" width="100%" alt="The palette: umber ink, gold for morning, moonlight for night, rose for warnings" />

The app runs a deliberate **dual temperature**: gold for the morning routine, moonlight for the night one, on a warm
umber base. That mirrors the AM/PM split the product is built around. Headings are set in Instrument Serif and
everything else in Plus Jakarta Sans. There's no component library and no CSS framework: the whole design system is
about 400 lines in `components/primitives.jsx`.

<br />

## Under the hood

| Layer | Choice | Why |
|---|---|---|
| **UI** | React 18, Framer Motion, Lucide | Motion is used for state changes, not decoration |
| **Build** | Vite 6, `vite-plugin-pwa` | Generates the service worker and manifest |
| **Local storage** | localStorage + IndexedDB | Small JSON goes to localStorage. Photo blobs go to IndexedDB, since browsers cap localStorage near 5 MB |
| **Backend** | Supabase: Postgres, Storage, Auth | Row-level security, plus triggers enforcing per-account quotas |
| **Auth** | Supabase Auth, Google OAuth (PKCE) | Google is the only door; the email-code path was deliberately removed |
| **Testing** | Playwright | 285 assertions driving the real app against an intercepted backend |
| **Hosting** | Netlify | Auto-deploys from `main` |

```mermaid
flowchart TD
    UI["features/ — the four tabs"] --> DOM["domain/ — streaks, completion, dates"]
    UI --> STORE["lib/store.js — namespaced localStorage"]
    STORE --> SYNC["lib/sync.js — push / pull"]
    SYNC --> MERGE["lib/merge.js — per-entry conflict resolution"]
    SYNC <--> SB[("Supabase — user_state row + photo buckets")]
    UI --> IDB["lib/idb.js — photo blobs in IndexedDB"]
    IDB <--> SB
```

Three ideas carry most of the weight:

- **Immutable history.** Products carry `stints`, the ranges they were in the routine, so past days are scored against that day's shelf. Changing today never rewrites yesterday.
- **Identity epochs.** Every read, write and sync is stamped with the identity it belongs to (`uid` or `"guest"`), and sync refuses to run unless the boot read finished for that same identity. Without this, signing out of one account and into another in the same tab could push the first account's routine into the second's row.
- **Per-entry reconciliation.** Conflicts resolve field by field using change stamps made where data is saved. So editing AM on a phone and PM on a tablet on the same day keeps both, and no UI code needs to know sync exists.

<details>
<summary><b>🗂️ Project structure</b>: four layers, each depending only on the ones below</summary>
<br />

```
src/
├── App.jsx            container — all state, the boot read, sync wiring
├── features/          one folder per tab; presentational, owns no persistence
│   ├── today/           the routine and per-day edits
│   ├── shelf/           product catalogue and editor
│   ├── insights/        streaks, consistency, analysis
│   ├── journey/         calendar, photos, comparison
│   └── account/         sign-in, account screen and its sheets
├── components/        design system + shared widgets — knows no domain concepts
├── domain/            pure logic. No React, no JSX, no I/O
│   ├── routine.js       what counts as done, and streaks — the core rules
│   ├── calendar.js      month grids
│   ├── dates.js         YYYY-MM-DD handling
│   ├── catalog.js       categories, statuses, moods, filters
│   └── exportData.js    the full history as JSON
├── lib/               infrastructure. No JSX
│   ├── auth.js          auth state machine, incl. offline-unverified
│   ├── sync.js          push/pull with optimistic concurrency
│   ├── merge.js         conflict resolution
│   ├── store.js         namespaced localStorage
│   └── idb.js           IndexedDB wrapper
└── styles/theme.js    design tokens and the global stylesheet
```

| To change… | Edit |
|---|---|
| what counts as a complete day, or a streak | `domain/routine.js` |
| how two devices reconcile an edit | `lib/merge.js` |
| spacing, colour or type everywhere | `styles/theme.js`, `components/primitives.jsx` |
| a single screen | the matching folder in `features/` |
| the product categories | `domain/catalog.js` |

The render gate is computed during render rather than in an effect, because effects run after paint.

</details>

<br />

## Privacy & security

| Data | Guest | Signed in |
|---|---|---|
| Products, daily logs, photo index | localStorage, this device only | localStorage + `user_state` row |
| Progress photos | IndexedDB, this device only | IndexedDB + private Storage bucket |
| Avatar | IndexedDB | Private `avatars` bucket |
| Display name | This device, **never uploaded** | Synced with the account |

- **Guest data never leaves the device.** Nothing is uploaded, and sync does nothing.
- **Accounts are isolated on one phone.** Local storage is namespaced per account (`glass:` for guest, `glass:u_<uid>:` when signed in), and a dedicated regression suite checks this.
- **Limits are enforced by Postgres, not the client:** 5 MB per account for routine data and 200 MB per bucket for photos. Row-level security restricts every row and storage object to its owner.
- **Google OAuth is the only way in.** The email one-time-code flow was removed from the app *and* disabled at the provider.

<details>
<summary><b>More on privacy and security</b></summary>
<br />

- **Signing in does not absorb your guest data.** For a new account you're *asked* whether to bring it across. For an account that already has a routine, nothing is merged and you're told so plainly. Either way the local copy survives: the conversion is a copy, never a move.
- **Delete everything** removes the remote copy first and stops if that fails. That way a failed wipe can't leave you believing the data is gone when it isn't. Only then does it clear local data and sign you out.
- **A second ownership check.** A redundant trigger re-checks ownership on every write, so loosening a policy alone isn't enough to cross accounts.
- **Uploads are re-encoded.** Every avatar and progress photo is re-encoded in the browser before upload, so the stored file is never the one that was picked.
- **Why the email flow had to be disabled too.** Removing a button only changes the UI; the endpoint stays live until it's turned off in the dashboard.
- **No secrets are committed.** `.env.local` is gitignored and has never been in the history, and `.env.example` contains placeholders only.

Found something? Open an issue, but please don't include credentials or personal data.

</details>

<br />

## Testing

Playwright drives the real application against an intercepted Supabase, checking behaviour rather than implementation:
**285 assertions across eight suites.**

| Suite | Guards |
|---|---|
| `verify:identity` | **The cross-account leak.** Seeds as A, signs out, signs in as B, and checks that zero bytes of A reach B's row or screen. Must never fail. |
| `verify:offline` | An expired token offline still opens your own data, rather than a sign-in wall |
| `verify:account` | Guest lifecycle, guest → account conversion, avatars, deletion |
| `verify:merge` | Conflict resolution, tombstones, field-level day merging |
| `verify:p1` / `verify:p2` | The four tabs, edge cases, retirement, immutability of history |
| `verify:auth` | The auth state machine and sign-in gate |
| `verify:storage2` | IndexedDB migration, the meter, namespace isolation |

```bash
npm run dev            # one terminal
npm run verify         # another
```

Also available: `verify:a11y` (reduced-motion and accessible names), `check:phone` (renders correctly over the LAN on a real device) and `shots` (screenshot capture).

<br />

## Getting started

> **Needs** Node 20 or newer.

```bash
git clone https://github.com/naveenlabs/Skinmaxxing-App.git
cd Skinmaxxing-App
npm install
npm run dev            # http://localhost:5173
```

That's the whole setup. **With no Supabase credentials the build tree-shakes Supabase out and the app runs fully
local**: no sign-in screen, everything on the device. That's deliberate, and it's what lets the test suite run without
a backend.

<details>
<summary><b>Enable sign-in and sync</b></summary>
<br />

```bash
cp .env.example .env.local
```

| Variable | Purpose |
|---|---|
| `VITE_SUPABASE_URL` | Your Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | The anon/publishable key |

Both are public by design, because they ship in the client bundle. **Row-level security is what actually protects the
data**, which is why the backend setup matters more than the keys. The same two variables must be set in Netlify for a
deployed build.

The database schema, quota triggers, storage buckets and dashboard settings are documented in
**[docs/SETUP.md](docs/SETUP.md)**, which is the authority on that setup. You need it for sign-in, sync and photo
backup, but not for local development.

</details>

<details>
<summary><b>Production build</b></summary>
<br />

```bash
npm run build          # emits dist/ with service worker + manifest
npm run preview        # serve the production build locally
```

</details>

<br />

## Roadmap

- [ ] Static type checking and linting, which is the biggest remaining gap
- [ ] Code-splitting the bundle per route
- [ ] Ingredient-conflict warnings beyond the current exfoliant check
- [ ] Optional reminders (not implemented in any form yet)

## License

**All rights reserved.** See [LICENSE](LICENSE).

The source is public to read and learn from. It is **not** licensed for reuse, modification or redistribution without
written permission.

<br />

<div align="center">
<sub>Skin<i>maxxing</i> · built by <a href="https://github.com/naveenlabs">@naveenlabs</a></sub>
</div>
