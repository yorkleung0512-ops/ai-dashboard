# AI Dashboard refresh changelog

## 2026-12-31 (Hong Kong time) — Add AI Task Academy card

Added the new project card `ai-task-academy` (`🎓 AI Task Academy / AI 任務學堂`, working title) to `DEFAULT_DATA.projects` in `index.html`. Marked as Local Development Preview (not yet live) with `status: 'active'`, `currentPhase: 2`, empty `prodUrl` / `testUrl` / `githubRepo` (no localhost URLs; noted as Local Dev / Coming Soon), and tech stack `Next.js (App Router)`, `TypeScript`, and `Supabase (Local)`. Existing browsers with `york_ai_dashboard_master_v3` localStorage automatically pick up the new card via `sanitizeState()` without modifying or overwriting any other project cards.

## 2026-12-06 (Hong Kong time) — Yorlio, hk-paper-bot, and GrowPath cards

Updated only the Yorlio, hk-paper-bot, and GrowPath `DEFAULT_DATA` cards in `index.html`. Yorlio production URL stays `https://yorlio.com`; GitHub typo `yorkleung0512-ops/yolio` is corrected to `yorkleung0512-ops/yorlio.com`. Replaced the stale landing-page task with current App Store / IAP / iOS-build facts (StoreKit PR #30 live; 1.0 still `PREPARE_FOR_SUBMISSION`; IAP `MISSING_METADATA`). hk-paper-bot is marked paused since 2026-11-03 with OpenD/trading follow-ups not to restart. GrowPath is marked archived / Supabase INACTIVE. Extended the one-time `seedRevision` merge (`2026-12-06-yorlio-paper-growpath`) so these three cards refresh in `york_ai_dashboard_master_v3` localStorage without wiping other local edits; Halo Kakak card content was not rewritten. Added `paused` and `archived` badges so those statuses are not shown as Active. No other project cards were edited.

## 2026-12-06 (Hong Kong time) — Halo Kakak card only

Updated the live `DEFAULT_DATA` Halo Kakak project card in `index.html` to current facts: production URL `https://halo-kakak.com` (replacing `halo-kakak.pages.dev`), Play published in Hong Kong (`com.halokakak.app`), App Store 1.0 `REJECTED / UNRESOLVED_ISSUES` under Guideline 2.1 (not yet resubmitted), Google OAuth brand verification still rejected with retries paused on 2026-12-05, AI NCII statement only on the terms page, and GSC crawl / index-request status as of 2026-12-06. Replaced the stale Cantonese-to-Indonesian in-progress task with current open items (brand verification waiting; App Store rejection not yet resubmitted). Added a Halo-only `haloSeedRevision` merge so browsers with `york_ai_dashboard_master_v3` localStorage pick up this Halo card without wiping other local project edits. `default-data.json` is not loaded by the live page and was left unchanged. No other project cards were edited.


- Export time: **2026-11-04T06:09:13.570514+00:00** (box local: 2026-11-04 ~14:09 UTC+8)
- Compared to prior export: **2026-10-19T17:22:07.200961+00:00**
- Source: agent_sync @ yorlio-staging (`foqgydlgzjsdwclsbimu`)

## Counts
- Workspaces: 4 → 4
- Projects: 5 → 5 (same 5 SoT rows; none invented)
- Open/in-progress/blocked todos: 6 → 7
- Blockers: 2 → 1
- Decisions (accepted, last ~30d in new export): 4 → 28
- Links: 6 → 23
- Environments: 3 → 5

## Project status / summary flips
- **hk-dev** (growpath): summary updated
  - Now: Supabase growpath-hk-dev is INACTIVE; kept in SoT for portfolio visibility. Supabase still INACTIVE
- **household** (halo-kakak): health yellow → red; summary updated
  - Now: Seeded from Sync Expert: active Supabase; _phase1_sql_staging RLS gap tracked as blocker todo. Supabase yevqwospotfujiziegpz INACTIVE (paused for free-tier); York not chosen restore path yet
- **main** (yorlio): rowVersion 2 → 18; summary updated
  - Now: PR #24 merged: reverted #23 demo/dashboard chat portfolio figures. Production Pages should follow main back to pre-#23 demo sample book. PR #25 open: demo hist daily closes chart awaiting merge | FB/IG drafts awaiting York publish | Live sm
- **path-a-self-host** (yorlio): rowVersion 2 → 110; summary updated
  - Now: Live Checkout smoke HK$39 PASS (refunded). Remaining: outreach/first paid customer; halo restore when quota; optional SEO/blog. Cutover day_of_complete_smoke_pass; live yorlio.com | Focus: yorlio.com, halo-kakak; paused: hk-paper-bot | Outr
- **sot-dashboard** (agent-meta): rowVersion 1 → 4; summary updated
  - Now: Notion Hub Projects PRJ-002–007 filled from ai-dashboard DEFAULT_DATA + Agent Sync (no invent). GitHub Pages currently 404; has_pages=false — needs re-enable after refresh push

## Key facts since Oct 19 (from SoT + live Supabase list)
- **Path A cutover complete** (2026-10-29): apex DNS → CF Pages; Fly prod healthy; live Stripe wired; assetlinks pass; GSC/sitemap OK.
- **Live Checkout smoke**: HKD39 pass then refunded; monetization next = first paid customer / outreach.
- **Fleet focus**: Yorlio.com + halo-kakak; **hk-paper paused** until York reopens.
- **halo-kakak Supabase (`yevqwospotfujiziegpz`)**: live status **INACTIVE** (paused for free-tier; free slots held by yorlio-staging + yorlio-prod). SoT workspace metadata still says ACTIVE_HEALTHY (stale). York has not chosen restore path.
- **growpath-hk-dev**: still INACTIVE / archived.
- **Yorlio PR #24** merged (revert #23). **PR #25** open for `/demo` DailyPerformanceChart (genuine hist daily closes + layout); awaiting York merge.
- **FB/IG drafts** (correlation topic, 2026-11-04) awaiting York publish OK.
- **M365 Personal** (yorkleung0512@gmail.com): renew by **2026-11-09 UTC+8** if desired (ops note; not a SoT project).
- **AI dashboard GitHub Pages**: currently **404**; repo `has_pages=false` (see PAGES.md).

## Todo / blocker changes (high level)
- Open-set size: 6 → 7
- New open todo ids vs Oct 19 task list: 5
  - path-a-self-host: Monetization sprint: first paid customer (payment path / pricing / outreach)
  - path-a-self-host: Outreach 3-day: 5–10 HK/Asia early adopters for Pro HK$39
  - household: HK-OFFLINE-002 | Apply verified migration candidate and prepare PR
  - main: Notion Decision Draft provisional defaults D1–D3
  - sot-dashboard: AS-GH-CONN-20261025-2123 | Github Expert direct central connection test
- Previously open todos no longer open/in_progress/blocked: 4
  - path-a-self-host: Do not merge PR #1 / no prod DNS yet
  - path-a-self-host: Remaining staging secrets / keys
  - path-a-self-host: assetlinks.json for Play TWA
  - sot-dashboard: Refresh GitHub Pages dashboard from SoT
- Current blockers:
  - [todo] household: Enable RLS on _phase1_sql_staging — Table still missing RLS per Sync Expert review

## Decisions
- Accepted decisions in last ~30 days now exported: **28** (Oct 19 dashboard showed 4 curated).
  - [2026-11-03T06:11:50.535772+00:00] path-a-self-host: Priority 2026-11-03: Yorlio + halo-kakak; pause hk-paper
  - [2026-10-29T18:14:38.549958+00:00] path-a-self-host: Monetization sprint: first paid customer
  - [2026-10-29T09:00:17.724131+00:00] path-a-self-host: admin-panel-missing-prod-role
  - [2026-10-29T07:19:30.528642+00:00] path-a-self-host: Path A apex DNS + live Stripe go
  - [2026-10-29T02:34:19.960123+00:00] path-a-self-host: Day-of: continue after Fly healthy; apex later today
  - [2026-10-28T12:00:33.280708+00:00] path-a-self-host: Pause halo-kakak to free slot for yorlio-prod
  - [2026-10-28T10:38:33.175669+00:00] path-a-self-host: Path A prod DB: create Singapore yorlio-prod
  - [2026-10-28T09:12:40.958162+00:00] main: Operating mode: Grok builder + Perplexity planner
  - … +20 more in default-data.json
