# P0 exact URL manifest — pinned repository evidence

Date: 2026-12-14 (Asia/Bangkok). V1 [0119642e3c4da48b7f4e1b81aa97252e3e4db06d](https://github.com/PhanHoangQuocTu/stock-insights-vn/tree/0119642e3c4da48b7f4e1b81aa97252e3e4db06d); V2 audit base [dec73aaa356e9ab65b380d0bb7890fccceb3f9c0](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/tree/dec73aaa356e9ab65b380d0bb7890fccceb3f9c0). Static source reconciliation against immutable GitHub files. No V1 mutation, generator execution, live crawl, API, browser or new data redistribution approval. Evidence only, not a future application registry or permission to begin P1.

## Exact set and reproduction

[Locale-neutral manifest](url-manifest.tsv) contains 685 distinct paths in ASCII lexical order and committed lastmod values (vi/en dates agree for every pair). UTF-8, LF, tab-separated, one header and 685 data rows. Root sentinel / expands to /vi and /en without a trailing slash. Otherwise concatenate https://www.stock-insights-vn.io.vn + /vi or /en + neutral_path. Every pair requires vi/en alternates and x-default vi. Do not import this evidence as a duplicate production registry; compare actual registry/sitemap against reviewed release baseline as exact sets.

| Check | Result |
| --- | ---: |
| URL blocks / loc elements / unique locs | 1370 / 1370 / 1370 |
| Locale-neutral pairs / missing locale | 685 / 0 |
| Stock / sector detail / glossary detail / fixed per locale | 624 / 33 / 19 / 9 |
| Missing expected / extra / duplicate paths | 0 / 0 / 0 |
| Alternate mismatches (3 per URL, 4110 total) | 0 |
| Stock / sector / glossary rewrite set differences | 0 / 0 / 0 |
| Logged removed symbols present (of 15) | 0 |
| Lastmod differences across pairs | 0 |

Procedure: extract committed url blocks and loc/lastmod/alternate entries using constrained extraction of observed XML format (not a general XML parser); require unique correct-origin paths, exactly two locales per neutral path and exactly three expected alternates. Independently reconstruct fixed routes from generator, symbols using its quoted-uppercase extraction, sector slugs from metadata (lowercase, replace ampersand with space, collapse non-alphanumerics to hyphens, trim; at least three members), glossary slugs from JSON. Compare exact sets and enumerated Vercel detail rewrites. Check logged removals against tracked symbols. No V1 script execution.

Pinned input Git blob SHA-1:
- [public/sitemap.xml](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/public/sitemap.xml) — `e19fdcd94f583975a870a460626f5941e87ce904`
- [scripts/generate-sitemap.mjs](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/scripts/generate-sitemap.mjs) — `08c245c36554a93fd6fdb2b1c6b7c196d67059c1`
- [src/data/stocks/symbols.ts](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/data/stocks/symbols.ts) — `48f950d77d551f928a2f2d5bb0dd64874951a3a6`
- [src/data/stocks/stockMeta.json](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/data/stocks/stockMeta.json) — `91ca0e7829a3ab2a05b2cb5a4e755480bec14e51`
- [src/data/stocks/companyNames.json](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/data/stocks/companyNames.json) — `e084f38e90a4bf5c9a570276e97f98f8d1b85e4c`
- [src/data/glossaryTerms.json](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/data/glossaryTerms.json) — `17486567f515abe96879464f198f6a424effb8f6`
- [scripts/removed-symbols.json](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/scripts/removed-symbols.json) — `1c6ef6acc91631f65a29952c1bd4f87bd1c85521`
- [vercel.json](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/vercel.json) — `7c50198eafc52d51068daf09eb7d2d5a8697e8b4`

## Findings and risks

- 624 tracked symbols and 624 stockMeta keys agree; company-name cache has 623 keys, missing PIT. BCG, PIT, VE8 have incomplete metadata (BCG: floor; PIT: floor; VE8: floor missing). Do not invent company names, exchange, sector or listing status. D03/D10 remain open.
- 35 derived sectors; tobacco (2 members) and real-estate-investment-trusts (1) below page threshold. Distinguish filter eligibility from detail-page eligibility. Historical classification is not current market truth.
- Removed log: ATB, BBC, BDB, BST, CAV, HAI, LCS, MIM, PME, RDP, RGC, SVI, TBX, TDN, TPH. Historic no-listing/OTC reasons are not proof of present status, nor approval for redirect or relisting. D08/D10 govern intentional changes.
- Committed lastmod dates: 2026-08-31, 2026-10-04, 2026-10-22. V1 generator falls back to today's date if Git history unavailable; D14 requires truthful meaningful lastmod or omission, not build-date fallback.
- Fixed public routes: /, /market, /sectors, /guide, /glossary, /about, /donate, /privacy, /terms. Four private/tool routes (portfolio, watchlist, compare, ai-analysis) excluded from sitemap; Vercel source declares noindex,nofollow headers. [App](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/App.tsx), [Vercel configuration](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/vercel.json).
- C8/C9: Vercel declares permanent apex-to-www and selected unprefixed fixed-route/stock redirects to vi. No explicit unprefixed glossary or sector-detail redirect there. Client locale guard preserves known route segment and query string, replaces unsupported first segment with detected locale. Self-host fallback uses detail-shell existence as allowlist, returns 404 for unknown routes/missing assets; root/known locale/private routes return 200. Source policy, not tested HTTP behavior. Do not silently unify variants or redirect invalid entity to home. [Locale guard](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/i18n/localeRoutes.ts), [shells](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/server/shells.ts), [server](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/server/index.ts#L175-L208).
- V1 robots permits API crawl to support SPA rendering with noindex headers. V2 production robots disallows /api/ and /proxy/. Reconcile renderer requirements under server-first D14 before changing crawler policy. [V1 robots](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/public/robots.txt), [V2 robots](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/blob/dec73aaa356e9ab65b380d0bb7890fccceb3f9c0/src/app/robots.ts).
- V2 default en/as-needed prefix, Home only in INDEXABLE_ROUTES, operational health excluded, x-default en, nonproduction empty sitemap, catch-all calls notFound. D14 requires explicit vi/en and x-default vi. [Routing](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/blob/dec73aaa356e9ab65b380d0bb7890fccceb3f9c0/src/i18n/routing.ts), [routes](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/blob/dec73aaa356e9ab65b380d0bb7890fccceb3f9c0/src/constants/routes.ts), [sitemap](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/blob/dec73aaa356e9ab65b380d0bb7890fccceb3f9c0/src/app/sitemap.ts), [SEO helpers](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/blob/dec73aaa356e9ab65b380d0bb7890fccceb3f9c0/src/lib/seo.ts). No source change or observed HTTP result.

## Acceptance

PASS pinned static set, locale pairs, alternates and rewrite reconciliation. Product G05 remains BLOCKED/NOT RUN: actual raw GET, rendered and no-JS HTML, canonical/meta, invalid/removed/case/encoded paths, redirect status/query preservation, actual HTTP 404 before streamed headers, private noindex, crawlable anchors, browser and production/index baseline. D02/D07/D10 still relevant; no production crawl or current listing/index claim. Compare exact sets, record intentional owner-approved deltas, preserve truth and user data. See [SEO migration](../../SEO-MIGRATION.md), [dynamic architecture](../../../seo/DYNAMIC-SEO-ARCHITECTURE.md), [requirements pass 1](requirements.md). Independent product review pending.
