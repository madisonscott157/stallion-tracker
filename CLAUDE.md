# StallionTracker

Thoroughbred stallion progeny tracker. Aggregates racing entries, results, workouts, sales stats, and sire rankings from Equibase Virtual Stable emails, TDN, and Equineline.

**Live site:** https://stallions.solislitt.com
**Tracked stallions:** Olympiad, Idol, Life Is Good, Mo Donegal, Twirling Candy, Lope de Vega, Constitution, Good Magic, Hello Youmzain

## Architecture

```
database/    PostgreSQL schema + migrations (Supabase with RLS)
parser/      Python email ingestion service (Fly.io, polls Gmail every 1 min)
web/         Next.js 14 App Router frontend (Vercel)
digest/      Python daily HTML digest email (Resend + Jinja2)
```

### Tech Stack
- **Frontend:** Next.js 14.1, React 18, TypeScript 5.3, Tailwind CSS 3.4
- **Database:** Supabase (PostgreSQL) with Row Level Security
- **Auth:** Supabase Auth + custom middleware; admin role check on /admin routes
- **Parser:** Python 3.11+, imaplib, BeautifulSoup4, pdfplumber, Pydantic v2, schedule
- **Scrapers:** Python + Selenium (TDN sales, Equineline), plain `requests` (TDN sire list); GitHub Actions — full scrape daily at 12:30 AM UTC. Current-year sire rankings run from the Fly.io parser every 30 min (`sire-rankings.yml` remains as a backstop)
- **Europe pipeline:** PMU France daily entries cron (02:00 UTC, T+0..T+3), PMU France results+scratch poller (*/15 min, 09:00–22:59 UTC), Racing API UK/IRE results poller (*/15 min, 09:00–22:59 UTC). See `europe-ingestion.md` for full architecture.
- **PDF export:** jsPDF + html2canvas (client-side)
- **Hosting:** Vercel (frontend), Fly.io (parser, app: `stallion-tracker-parser`, region: ord), GitHub Actions (scrapers)

## Key Database Tables
- `organizations` — multi-tenant orgs with silks
- `stallions` — sires: name, YOB, pedigree, stud_fee (TEXT), URLs
- `horses` — progeny records, auto-created by parser, FK to stallion
- `entries` / `results` / `workouts` — racing data from parsed emails
- `stallion_bookings` — JSONB booking reports per org (migration: `006_stallion_bookings.sql`)
- `chart_data` — parsed Equibase chart PDFs
- `sales_stats` / `sire_rankings` / `equineline_stats` — scraped stats
- `email_log` — deduplication for processed emails

RLS helper functions: `get_user_organization_id()`, `is_admin()`, `get_user_stallion_ids()`

## Web App Structure
- `web/app/` — Next.js App Router pages (dashboard, login, admin/stallions, admin/bookings, dashboard/bookings)
- `web/components/` — React components (DashboardHeader, EntryCard, ResultCard, StallionBookingsCard, etc.)
- `web/lib/supabase.ts` — browser client + all TypeScript interfaces (BookingRow, StallionBookingReport, etc.)
- `web/lib/supabase-server.ts` — server-side Supabase client
- `web/lib/auth-context.tsx` — AuthProvider with user/session/isAdmin
- `web/app/api/` — API routes (dashboard/summary, entries, results, workouts, stats, bookings, admin/*)
- `web/middleware.ts` — auth guard + admin role check

## Email Poll Cadence

- `check_emails()` is **list-then-fetch**, and must stay that way: `gmail_client.list_message_ids()` does one IMAP SEARCH plus one batched `BODY.PEEK[HEADER.FIELDS (MESSAGE-ID)]` fetch, `db.filter_unprocessed()` drops known ids in one chunked query, and only genuinely new mail gets an `(RFC822)` body download.
- The old loop fetched every match in full and called `is_email_processed()` per message — ~200 body downloads + ~200 round-trips per cycle. Measured Sep 10, 2026: a single cycle took **21.5 min**, so the nominal 1-minute poll really ran every ~23–26 min and entries/results surfaced that late. After the change a full cycle (both passes, 400 messages examined) takes **~30s**.
- `BODY.PEEK` in the listing step is deliberate: a plain `BODY[]`/`RFC822` fetch sets the Seen flag, and listing must not change flags on mail it skips. This is also why `unseen_only=True` was rejected as the fix — it would depend on flags nothing else may touch.
- The per-message `is_email_processed()` check is kept as a defensive re-check inside the loop; the batch is a snapshot.
- `PYTHONUNBUFFERED=1` is set in `fly.toml` — without it Python block-buffers in the container and `fly logs` delivers an hour of output in one burst, which is what made this hard to diagnose.

## Parser Structure
- `parser/main.py` — entry point, polling loop
- `parser/gmail_client.py` — IMAP connection
- `parser/email_parser.py` — email type detection and routing
- `parser/comments_parser.py` — extracts sire/dam/YOB from VS comments
- `parser/parsers/` — entry, result, workout, scratch parsers + chart/sales/sire scrapers

## Development

```bash
# Frontend
cd web && npm install && npm run dev    # http://localhost:3000

# Parser (one-shot)
cd parser && pip install -r requirements.txt && python main.py --once

# Digest preview
cd digest && pip install -r requirements.txt && python generate_digest.py --preview
```

## Build & Deploy

```bash
# Frontend (Vercel) — auto-deploys on push to main
cd web && npx next build                # local build check

# Parser (Fly.io)
cd parser && ~/.fly/bin/fly deploy
~/.fly/bin/fly logs -a stallion-tracker-parser

# Scrapers — GitHub Actions daily cron, or manual trigger via Actions tab
```

## Auth & Session

### Logout
- `signOut()` in `auth-context.tsx` uses a `signOutRef` guard to prevent double-calls
- `supabase.auth.signOut()` is raced against a 3-second timeout via `Promise.race` — prevents hangs when a token refresh is in-flight
- Auth cookies (`sb-*`) are cleared twice with a 100ms gap to catch any cookies re-written by a racing token refresh
- `onAuthStateChange` skips all events while `signOutRef.current` is true — prevents state thrashing mid-logout

### Bookings visibility on login
- `loadUserData()` and `checkBookings()` are extracted as shared helpers inside the auth `useEffect`
- Both `initAuth()` and `onAuthStateChange` call `loadUserData()` — ensures `hasBookings` is set immediately on login, not just on page refresh
- `hasBookings` is reset to `false` on signout and when session clears

### CLM toggle visibility
- `ClmToggle` gates visibility on both `organization.allow_claiming_toggle !== false` (org-level) AND `profile.show_claiming_races` (per-user)
- Admin per-user CLM checkbox controls whether the toggle appears at all for that user
- Toggle is admin-controlled: if admin unchecks CLM, the user cannot see or re-enable it themselves

## UI Conventions (continued)

### Mobile stallion header (Header.tsx)
- Single compact row, three flex zones: `[← back]` | `[flex-1 stallion name centered]` | `[bookmark icon · PDF · logout]`
- Zone 1 `<Link>` and all icon `<Link>` elements in zone 3 must have `inline-flex items-center` — `<a>` tags are inline by default and their SVG children sit at the text baseline without it
- Zone 2 wrapper needs `flex items-center justify-center` (not just `justify-center`) to vertically center the selector
- `StallionSelector` outer div uses `flex items-center` (not `items-baseline`) so it respects the row's vertical centering
- Bookings link on mobile uses a bookmark SVG icon (no text) to avoid crowding the stallion name
- Desktop nav "Stallion Bookings" link must be `inline-flex` (not `hidden lg:inline-flex`) to appear on iPad (sm breakpoint)

### Mobile dashboard header (DashboardHeader.tsx)
- **NEVER use `items-baseline` on a flex row that mixes text elements with icon-only elements.** CSS aligns icon-only flex items (SVG buttons with no text) by their *bottom margin edge* to the shared baseline — this causes icons to extend above the row's top boundary and inflates the row height unpredictably.
- **Pattern:** separate the mobile layout into an explicit `sm:hidden` row with `items-center`, and a `hidden sm:flex` desktop row. Mirror `Header.tsx`'s two-div structure exactly.
- Mobile row: `flex sm:hidden items-center justify-between gap-2 pb-0.5` — `items-center` centers all children as boxes, no baseline tricks
- Icon `<Link>` elements inside the mobile row must have `inline-flex items-center` — same rule as Header.tsx
- Compact button padding: `p-0.5` (not `p-1`) on icon buttons — saves ~4px of row height
- Horizontal padding (`px-4 sm:px-6`) goes on the `<header>` element; inner `max-w-5xl mx-auto` div has no horizontal padding
- Desktop row: `hidden sm:flex items-baseline justify-between` — `items-baseline` is fine on desktop where all items are text links

### CLM toggle placement
- On individual stallion pages (`/app/page.tsx`), the CLM toggle lives in the page content — not the header
- Rendered in a `flex items-center justify-between mb-4` wrapper alongside the "Upcoming Entries" `<h2>`
- Uses `checkboxClassName="accent-slate-600"` (not `accent-white`) since it's on a light background
- `Header` component no longer accepts or uses `onPreferenceChange` prop

## Critical Conventions

### Supabase Gotchas
- **Never send explicit `null` in insert/update calls** — causes Supabase JS client to hang. Only include fields with actual values.
- **No periods in stallion/dam sire names** (use "AP Indy" not "A.P. Indy") — periods cause client hangs.
- Uses `@supabase/ssr` (not the older `auth-helpers-nextjs`).

### UI Conventions
- **`items-baseline`** for header/nav flex rows where all children are text elements (aligns text baselines). Use `items-center` instead when mixing text with icon-only elements — see DashboardHeader note above.
- Silks icons use `translate-y-[3px]` for vertical centering with `items-baseline`.
- Tailwind custom colors: `primary` (#0f172a navy), `accent` (#b45309 orange), `gold`/`silver`/`bronze` for finish positions.
- Card hover uses `color-mix(in srgb, var(--org-secondary) 8%, #f1f5f9)` — slate-100 base ensures visibility even for orgs with white secondary color.
- CSS variables `--org-primary` / `--org-secondary` set from user's org in auth-context.
- Inter font, mobile-first responsive, PWA-enabled.
- Default landing page is `/dashboard` (overview) for all users.

### Race Type Normalization
AOC, MSW, MCL, ALW, CLM, STK — check AOC before CLM to avoid misclassification.

### Surface Normalization
Dirt, Turf, AWT (Tapeta/Polytrack/synthetic all map to AWT).

### Adding a New Stallion
1. Add via Admin panel (`/admin/stallions`)
2. Update `TRACKED_STALLIONS` in three places: local `.env`, Fly.io secrets, Vercel env vars
3. Clear `email_log` and reprocess: `python3 main.py --once`

### Equibase Virtual Stable automation
Horses can be added to the Equibase Virtual Stable (the US/CAN email
source) programmatically — `parser/scripts/vs_stable.py` (Selenium +
local Chrome, needs `EQUIBASE_PASSWORD` in `.env`). Full guide with
site mechanics and gotchas: `equibase-virtual-stable.md`. A horse not
in VS gets no Equibase emails; its VS comment `(YY Sire - Dam)` must
name a tracked sire or the parser skips its notifications.

### Stallion Bookings
- Admin creates reports at `/admin/bookings` by pasting tab-separated Excel data
- Dashboard card (`StallionBookingsCard`) self-gates via API — only shows if user's org has reports (RLS enforced)
- Detail page at `/dashboard/bookings` with date dropdown, PDF export with org-specific colors/silks
- PDF uses html2canvas + jsPDF (landscape A4, scale-to-fit). Known issue: html2canvas doesn't properly vertically center text in table cells.
- Org theme matching for PDF: checks report label for org name words, then falls back to report's org_id, then user's org
- Service role key needed for cross-org theme fetch: checks both `SUPABASE_SERVICE_ROLE_KEY` and `SUPABASE_SERVICE_KEY`

### News Feed
- Tables: `news_items` (URL-deduped articles) + `news_item_tags` (stallion_id, nullable horse_id). Migration: `016_news_feed.sql`. RLS via org→stallion linkage.
- Ingestion: `parser/scripts/run_news_feed.py` pulls racing-outlet RSS (TDN, TDN Europe, ABR, Racing Biz) every 3h via `.github/workflows/news-feed.yml`. Always check changes with `--dry-run` first.
- Matching (`parser/news_matcher.py`): progeny names, plus stallion names where `stallions.news_name_match` is TRUE (7 of 10 — never for common-word names like Idol/Constitution/Olympiad). Multi-word names match case-insensitively unless all-common-words ("Made All" needs registered case); single-word names must not be common English words (system dict + STOPLIST), must match registered capitalization, and must not be adjacent to another capitalized word or follow an apostrophe.
- Sire mentions in parenthetical pedigree credits ("Dornoch (Good Magic)") are rejected when generation-removed: sibling references ("Half-Brother to X") or the credited horse's own stud news (title contains foal/first-crop language). See `acceptable_sire_mention`.
- Paulick Report and BloodHorse are bot-protected (Incapsula) — no usable RSS.
- UI: News tab on stallion pages (`NewsSection`), `/dashboard/news` overall feed + admin "Post a link" form (OG metadata fetched server-side in `/api/news` POST), `NewsTeaser` on dashboard (self-gates).
- Manual posts: admin-only, tagged to stallions directly (horse_id NULL), deletable via card trash icon.

### Sire Rankings (TDN sire lists)
- TDN renders the sire-list table **server-side** — a plain HTTP GET returns the full table. `tdn_sire_list_scraper.py` uses `requests` with a browser User-Agent (a default python-requests UA gets a different response). Do not reintroduce Selenium here; it used to spin up a fresh Chrome driver per (list_type, year) and dominated the job's ~26 min runtime. A full rankings pass is now ~55s.
- **Current-year rankings run from the Fly.io parser**, not GitHub Actions: `main.py`'s `run_rankings()` calls `scrape_all_stallions(do_sales=False, do_equineline=False, current_year_only=True)` every 30 min (`--rankings-interval`, 0 disables), plus once at startup so a redeploy refreshes immediately. It swallows every exception — `schedule.run_pending()` re-raises a failed job into the polling loop's outer handler, which sleeps 30s and would stall the 1-minute email poll.
- Two workflows remain: `daily-scraper.yml` (12:30 AM UTC — sales + Equineline + historical ranking backfill, still Selenium) and `sire-rankings.yml` (hourly — current-year rankings, pure HTTP). The latter is now a backstop; writes are idempotent upserts, so it and the parser can both run without conflict.
- Rankings are upserted on `(stallion_id, year, list_type)`, so repeat runs are idempotent and the frequent job is safe.
- **Why the parser owns this cadence:** TDN posts the prior day's results at an unpublished time (observed absent at 06:00 UTC and present by 20:47 UTC; on 2026-09-10 the freshman list changed between 09:43 and 13:35 UTC), so a single overnight scrape left the StatsBar a day behind the near-real-time results feed. Frequent polling removes the need to guess — but GitHub's cron cannot deliver it. Measured on this repo over 12 scheduled runs (Sep 8–10, 2026), an **hourly** cron fired every 3.9h on average (min 2.4h, max 4.9h); 0 of 11 gaps were under 1.5h, and the `*/15` pollers drift the same way. `daily-scraper.yml`'s `30 0 * * *` has been firing at ~05:00 UTC. That is why the rankings scrape moved to the always-on parser. **Scheduled workflows only run from the default branch**: a workflow file on a feature branch never fires.
- Historical years are closed and cannot change — `--current-year-only` skips them so the hourly job makes ~10 requests, not ~35.
- CLI: `python3 sales_scraper_main.py --rankings-only --current-year-only [--dry-run]`. Always check with `--dry-run` first.
- `SIRE_LIST_URL_OVERRIDES` holds verbatim URLs for (sire, list_type, year) combos where the default builder returns an empty table. Add an entry when the scrape logs a `WARNING: no row found`.

### Ad-hoc web lookups
Local Claude Code sessions have the Firecrawl MCP (`mcp__firecrawl__*`, since 2026-11-13) for checking a public page by hand. For example: does a TDN sire-list URL return a table, or what changed on a page the scraper misreads? The production scrapers stay Selenium/`requests` in GitHub Actions and Fly. Don't add Firecrawl to them. The key exists only on the owner's Mac.

### Environment Variables
See `.env.example` for full list. Key vars: `GMAIL_USER`, `GMAIL_APP_PASSWORD`, `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`, `SUPABASE_ANON_KEY`, `TRACKED_STALLIONS`.

## TypeScript Path Alias
`@/*` maps to `web/*` (configured in `web/tsconfig.json`).
