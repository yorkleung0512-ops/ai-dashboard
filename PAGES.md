# GitHub Pages status for ai-dashboard

## Current finding (2026-11-04 ~14:09 UTC+8)

- Public URL: https://yorkleung0512-ops.github.io/ai-dashboard/ → **404 Not Found**
- Repo: https://github.com/yorkleung0512-ops/ai-dashboard (private)
- GitHub API `has_pages`: **false**
- Default branch: `main`
- Repo root currently expected to hold `index.html` (+ data JSON once refreshed)
- Local prior export: `/workspace/ai-dashboard/` (Oct 19 `default-data.json` / `sot-full.json` / `index.html`)
- Fresh SoT pack for CloudAgent: `/workspace/ai-dashboard-refresh/`

## Why 404

GitHub Pages is **not enabled** on this private repo (`has_pages=false`). Even with `index.html` on `main`, github.io will 404 until Pages is turned on. Private Pages also requires a plan that allows private-repo Pages (GitHub Pro / Team / Enterprise, or make the repo public).

## Recommended fix (for parent CloudAgent / York)

1. Push refreshed site files using `/workspace/ai-dashboard-refresh/default-data.json` (and optionally `sot-full.json` / `CHANGELOG.md`). Reuse `/workspace/ai-dashboard/index.html` unless the CloudAgent regenerates it to embed the new DEFAULT_DATA.
2. Enable GitHub Pages on **main** with source **Deploy from a branch** → branch `main` → folder `/ (root)`.
   - Alternative: `gh-pages` branch if preferred; current site is static root `index.html`, so `/` on `main` is simplest.
3. Confirm Settings → Pages shows a green check and https://yorkleung0512-ops.github.io/ai-dashboard/ returns 200.
4. If Pages stays disabled on a private repo due to plan limits: either upgrade, temporarily make the repo public (York decision), or host the same static files elsewhere (Cloudflare Pages) and update the dashboard URL in agent_sync.

## Do not

- Do not invent project rows.
- Do not publish secret values; `environments.secretsStatus` is presence/rotation metadata only.
- Do not make this private repo public unless York explicitly decides to.

## Enable attempt (2026-11-04, after the refresh push)

The refreshed site is on `main` (`c4106d47862a22322ad15802fd6f0dc344e1352a` plus this note). Public URL checked after that push:

- `https://yorkleung0512-ops.github.io/ai-dashboard/` → **HTTP 404**, GitHub Pages “Site not found”
- Repo `has_pages` still **false**

Pages was **not** turned on. This was **not** a plan-limit response. The GitHub App token that can push `main` cannot call the Pages API.

Exact call:

```
POST /repos/yorkleung0512-ops/ai-dashboard/pages
{"build_type":"legacy","source":{"branch":"main","path":"/"}}
```

Exact response:

```
HTTP 403
X-Accepted-Github-Permissions: pages=write,administration=write
{"message":"Resource not accessible by integration","documentation_url":"https://docs.github.com/rest/pages/pages#create-a-apiname-pages-site","status":"403"}
```

`GET /repos/yorkleung0512-ops/ai-dashboard/pages` returned the same 403 message, with `X-Accepted-Github-Permissions: pages=read`.

### York action

1. Open https://github.com/yorkleung0512-ops/ai-dashboard/settings/pages (needs repo admin).
2. Source: **Deploy from a branch** → branch **main** → folder **/ (root)** → Save.
3. Wait for the first deploy, then open https://yorkleung0512-ops.github.io/ai-dashboard/ and expect 200.
4. If GitHub then refuses because the repo is private, that is a **plan** limit (GitHub Pro, Team, or Enterprise for private Pages). The agent did not see that error, and did not change visibility. Making the repo public is York’s decision only.
