# V1 audit — initial evidence and completion plan

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

## Observed
Vite/React 18 SPA, React Router, i18next, Vercel functions in api/, Express self-hosting, Supabase edge AI/MCP. Source tree inspected (560 tracked blobs at observed main). App.tsx declares 16 product route patterns (index plus 15 named paths) and a product catch-all, with separate top-level locale redirect/guard routes. README, AGENTS, PRODUCT, DESIGN, QA, dev/SEO guides, storage and selected handlers inspected. V1 has substantial prerender/static-shell SEO, not a bare SPA. It has tests for indicator conformance, recommendations, API cache/origin, storage, portfolio, responsive and SEO behavior.

| Area | Evidence in V1 | Preserve / verify |
|---|---|---|
| Routing | src/App.tsx, src/i18n/localeRoutes.ts | Both /vi and /en, deep links, invalid routes |
| Stock universe | src/data/stocks/{symbols.ts,stockMeta.json,companyNames.json} | Exact tracked universe, valid sector/slug mapping, retired symbols |
| Data | api/*.ts, api/_lib/{http,upstream,exchangeStocks}.ts | All contracts, allowed origins, timeout/budget, ETag, stale/failure semantics |
| Engine | src/lib/{stockAnalytics,calc,tradePlan,financialHealth,backtest,moneyFlow,tickSize}.ts, src/api/stock/recommendation.ts | Independent oracle and differential snapshots |
| Personal data | src/constants/app.ts, src/lib/storage.ts, contexts, Portfolio hooks | All keys, migration, denied/malformed storage, alert dedupe |
| SEO | scripts/generate-*.mjs, scripts/seo-audit.mjs, public/sitemap.xml, scripts/verify-stock-seo.mjs | URL manifest and raw HTML parity |
| Integrations | .env.example, src/lib/analytics.ts, cookie UI, public/ads.txt, public/sw.js, supabase/functions/ | Verify consent, AdSense, service worker, AI, MCP decision |
| UI | src/pages, src/components, DESIGN.md | Behavior and accessible states, not blind visual copying |

## Required evidence before coding
Clone V1 read-only at the pinned SHA. Read the full relevant files, package scripts, manifests and fixtures. Run its documented quality/SEO/browser checks where possible; record commands, results and blockers. Inventory each route, interaction, API parameter/shape/status/cache/units, external link, analytics event, storage key, locale message and accessibility state. Capture representative screen journeys and rendered HTML in both locales. Obtain Search Console export, sitemap and production telemetry from owner if available. Capture deterministic API fixtures without secrets or user data; include real integration smoke checks separately. Map every verified fact to source path and line/commit. Record known V1 defects separately; no silent fixes during parity. Do not claim full audit until those records and tests exist.

Phase 0 additionally produces the field-level financial dictionary and independent reference evidence required by [DATA-INTEGRITY](../business-rules/DATA-INTEGRITY.md); inventory the availability, provenance and rights of each source, including unresolved adjustments/units/periods. Never confuse parity with financial correctness. Use the [role catalog](../engineering/ROLE-CATALOG.md) and [tooling policy](../engineering/TOOLING.md) to assign and record discovery evidence.

Static source evidence rechecked 2026-12-14: pinned `public/sitemap.xml` contains 1,370 distinct loc URLs, 685 per locale, with no unmatched locale-neutral path between vi/en. Per locale: 624 stock URLs, 34 sector URLs including index, 20 glossary URLs including index, and 7 other routes (home, market, guide, about, donate, privacy, terms). These are committed sitemap counts, not verified live/indexed URLs. V1 package.json has 18 `verify:*` specialized scripts (see the readiness protocol for exact names and migration mapping). `pnpm verify` does not include V1 build or these specialized checks; inspect requirements and run separately where applicable. Never use an approximate shell count as sitemap acceptance baseline.

Lovable audit at pinned V1 SHA: `package.json` declares `@lovable.dev/mcp-js` and `lovable-tagger`; `vite.config.ts` imports and registers both; `.lovable/mcp/manifest.json` declares four stock/market/news tools; `src/lib/mcp/index.ts` and `supabase/functions/mcp/index.ts` use Lovable SDK, latter is generated; `src/integrations/supabase/previewAuthStorage.ts` brokers auth to Lovable editor; `src/api/aiReport/request.ts` chooses optional Supabase/Lovable edge report or same-origin direct report; `supabase/functions/stock-ai-report/{index.ts,report.ts}` depend on Lovable Gateway/credential. All are behavioral/source evidence only under D15; do not port these integrations. Full repo-wide reference/lockfile/config audit remains Phase 0 work. See [legacy exclusions](LEGACY-EXCLUSIONS.md).
