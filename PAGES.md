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
