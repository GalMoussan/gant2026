# Sweep plan — gantCalendar (2026-12-11, tier B)

Legacy app being replaced by yassa-platform, so this sweep is light.

## In scope
1. Docs: `CLAUDE.md` (commands, env names, gotchas, especially the shared-DB migration footgun).
2. Security: secrets in tree and history, tracked `.env*`, `VITE_*` exposure, RLS/grants in migrations,
   XSS sinks, `npm audit` high/critical. Fix with patch/minor bumps only, one commit each.
3. Gate: `npm run build`, `npm run lint`, `npm test` green before and after.

## Out of scope
- New tests (except a regression test for a security fix), bug hunt, RTL pass (tier B).
- Playwright e2e (it uses ports 5173/5174, outside the sweep port range).
- Editing or deleting the Supabase migrations; anything touching a live Supabase project.
- Major dependency bumps (e.g. exceljs, dev-only importer dependency).

## Risks
- The standalone migration replaces `public.is_approved()` if run on the shared DB `tiyum-kitot`.
- `react-router` bump could change routing behaviour; covered by build + unit tests only.
