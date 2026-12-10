# gantCalendar — CLAUDE.md

LEGACY Hebrew (RTL) school-year calendar (תשפ״ז, Oct 2026 – Aug 2027) for מרכז המצוינות האזורי קריית שמונה.
It is being replaced by `yassa-platform`; keep changes small and do not start new features here.
GitHub: `GalMoussan/gant2026`, Vercel project `gant2026`.

## Stack
Vite 8 + React 18 + TypeScript 6, Tailwind 4 (`@tailwindcss/vite`), react-router 7, zustand, Radix UI,
framer-motion, `@hebcal/core`, date-fns. Storage: Supabase (`@supabase/supabase-js`) when configured,
otherwise IndexedDB via `idb-keyval` (browser-only). Tests: Vitest (node env) + Playwright. Lint: oxlint.

## Commands
```bash
npm ci                 # install
npm run dev            # Vite dev server (default port 5173)
npm run build          # tsc -b && vite build -> dist/ (gitignored)
npm run lint           # oxlint (.oxlintrc.json)
npm test               # vitest run: src/**/*.test.ts, scripts/**/*.test.ts
npm run test:e2e       # Playwright; starts its own dev servers on 5173 and 5174
npm run import         # data/schedule.xlsx -> src/data/seed.json (tsx scripts/import-excel.ts)
npm run import:sql     # src/data/seed.json -> supabase/seed/calendar-seed.sql
```
First e2e run needs `npx playwright install chromium`. The e2e config points Supabase at
`http://127.0.0.1:9` / an empty URL, so it never reaches a real project.

## Layout
- `src/pages/` — `CalendarPage`, `AddEventPage`, `SignInPage` (routes in `App.tsx`).
- `src/components/` — `calendar/`, `add-event/`, `auth/AuthGate.tsx`, `ui/`.
- `src/store/` — `EventStore` interface with `localEventStore` (IndexedDB + BroadcastChannel),
  `memoryEventStore`, `supabaseEventStore` (table `events` + Realtime); `instance.ts` picks one.
- `src/lib/` — dates, Hebrew dates, parsing, form validation, `submitEvent`.
- `src/data/seed.json` — generated course schedule (do not edit by hand; re-run `npm run import`).
- `src/config/calendar.ts` — school-year bounds, colors, storage keys. `src/i18n/he.ts` — all UI strings.
- `scripts/` — Excel importer and SQL seed generator (tsx). `data/schedule.xlsx` — source workbook.
- `supabase/migrations/` — standalone-project schema (see gotchas). `supabase/seed/` — generated seed for the shared DB.
- `tests/e2e/` — Playwright specs + reference screenshots.

## Conventions
- Relative imports with explicit `.ts`/`.tsx` extensions.
- UI text lives in `src/i18n/he.ts`; the root is RTL Hebrew.
- Excel-sourced rows have ids prefixed `xlsx:` and are read-only in the app; only `source = 'user'` rows are stored.
- Unit tests sit next to the code (`*.test.ts`), node environment, no real network.

## Env vars (names only; values live in `.env.local`, never committed)
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` — public anon key, bundled into the client.
Both empty → browser-only storage and no sign-in page. Never put a service_role key in any `VITE_*` var.

## Gotchas
- **DANGER — NEVER run `supabase/migrations/20261008120000_events_and_approval.sql` on the shared DB
  `tiyum-kitot`.** It was written for a standalone Supabase project: it does
  `create or replace function public.is_approved()` keyed on `public.approved_users`, which replaces the
  shared platform's `is_approved()` and locks every teacher out. Its `_down.sql` is just as dangerous there:
  it drops `public.is_approved()`, `public.events` and `public.approved_users`. Only use them on a fresh, dedicated project.
- `supabase/seed/calendar-seed.sql` targets the shared DB and requires
  `20261022090000_calendar_into_shared_db.sql`, which is NOT in this repo (it lives with the platform).
- Sign-in calls the `is_approved` RPC; a valid password that isn't approved is signed out again.
- Playwright uses ports 5173/5174 with `reuseExistingServer: true` on 5173 — an unrelated dev server
  on 5173 will be reused by the tests.
- Changing `data/schedule.xlsx` requires `npm run import` (+ `npm run import:sql` for the shared DB) and a redeploy.
