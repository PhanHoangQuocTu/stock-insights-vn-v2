# P0 requirements and feature parity — discovery pass 1

Date: 2026-12-14 (Asia/Bangkok). P0-DISCOVERY, IN PROGRESS / INVENTORY ONLY. Owner authorized a documentation checkpoint and merge, not product implementation or decision closure. This record supplements [FEATURE-MATRIX](../../FEATURE-MATRIX.md) and [DECISIONS](../../DECISIONS.md); it does not override them.

## Evidence and limits

- V1 pinned [0119642e3c4da48b7f4e1b81aa97252e3e4db06d](https://github.com/PhanHoangQuocTu/stock-insights-vn/tree/0119642e3c4da48b7f4e1b81aa97252e3e4db06d). V2 original application baseline 54bd40459e6d060cdc76ddc65f9483d547e752c2; discovery base [499758820b07bf7396e494fefd3b2d059eb1c033](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/tree/499758820b07bf7396e494fefd3b2d059eb1c033).
- Primary evidence: owner-supplied Claude Code pass 1 report (previously observed version 2.1.346; manual orchestrator/BA/researcher fallback, safe/plan mode, Read/Grep/Glob). Agent reports reading V1 HEAD/ref matching pin; V2 session snapshot matched short SHA. Write and ExitPlanMode attempts were blocked; agent reported no edits or persisted plan. Outgoing process state and post-discovery local diff not independently verified.
- Agent reports reading all 13 requested preparation files (AGENTS, CLAUDE, PRODUCT, DESIGN, SECURITY, migration README/DECISIONS, engineering ROLE-CATALOG/OPERATING-STANDARD/PHASE-0-READINESS, progress CURRENT-STATE/TASK-BOARD/HANDOFF), plus V1-AUDIT, FEATURE-MATRIX, API-MAPPING, DATA-MIGRATION, LEGACY-EXCLUSIONS, SEO-MIGRATION, DATA-INTEGRITY, FINANCIAL-INVARIANTS, QUALITY-GATES and AGENT-CONTINUITY. TEST-STRATEGY, VERIFICATION, TOOLING, SEMANTIC-HTML, UX-QUALITY, DYNAMIC-SEO-ARCHITECTURE, ENVIRONMENT-READINESS and VERIFICATION-LOG not read in that pass. Read before dependent work.
- Checkpoint author separately checked both remote main SHAs, tracked trees, canonical docs, selected V1 source excerpts and static sitemap. All other source observations/line references below are agent-reported; not independently re-executed. No discovery shell, tests/build, CodeGraph MCP, browser, rendered HTML, live API, Search Console or independent product review.
- All existing rows remain INVENTORIED. Candidate IDs F00/F05b/F05c/F23 are provisional subdivisions/additions, not approved matrix changes. Do not count as BASELINED, IMPLEMENTED or VERIFIED.

## Interaction inventory

V1 source paths relative to pinned repository. Expand all valid/empty/error/stale/loading, responsive, keyboard and bilingual cases. Existing matrix coverage is not a completed verification.

| Feature | Reported behavior / detail to preserve or investigate | V1 evidence / limit |
| --- | --- | --- |
| F00 (candidate under F19) | Root/unprefixed redirect uses persisted locale; locale guard; known segment survives client redirect; selected server redirects to vi, apex to www. Audit query and unknown-path behavior. | `src/App.tsx:44-50,76-87,152-173`; `src/i18n/localeRoutes.ts:10-56`; `vercel.json:76-147`; HTTP untested. |
| F01 Home | Hero stats, how-it-works, buy list, top 5 movers, lazy indices/spotlight, features, FAQ/FAQPage, CTA. Metadata-only rows must not look unchanged. Matrix already includes index snapshots; expand detail/cadence. | `src/pages/Home/HomePage.tsx:26-120` selected excerpt independently checked; `src/api/stock/constants.ts:187-209` confirms 30 s index cadence, not runtime polling. |
| F02 Market | URL exchange (HOSE default omitted), q, signal buy/hold/sell, sector list; seven min..max screeners pe/pb/mcap/liquidity/riskReward/confidence/change; malformed params reportedly no filter. Matrix already covers numeric screener, sorting, pagination and cards/table. | `src/pages/Market/MarketPage.tsx`, `boardFilters.ts:36-300`, `screener.ts:27-194` in same directory; deeper UI/edge cases pending. |
| F03/F04 Sectors | Heatmap/rankings/constituents/navigation and invalid slug; 33 detail slugs. | `vercel.json:194`, static sitemap; not deep-read. |
| F05 Stock detail | Header/live badge, verdict/key facts, chart/timeframes, recommendation, indicators, share, five tabs. Intraday reported chart-only. Loading emits SEO; known quote failure unavailable/indexable; unknown symbol noindex/not-found UI. | `src/pages/StockDetail/StockDetailPage.tsx:60-66,94-161,219-250,253-445`; real status/raw HTML untested. |
| F05b candidate | Perspective short/long-term upstream technical signals and gauge; separate BUY/SELL/NEUTRAL computed by indicator count. | `src/pages/StockDetail/components/PerspectiveSection.tsx:225-245,334-352`, `api/technical-signals.ts`; count logic independently read. See C5. |
| F05c candidate (overlaps F05/F07) | Trade plan, backtest, money flow, tick-size ladder. Existing matrix covers trade plan/backtest, add money-flow detail. | `src/lib/tradePlan.ts`, `backtest.ts`, `moneyFlow.ts`, `tickSize.ts` in same directory; no numerical verification. |
| F06–F08 | Financial health six pillars, backtest UI, news/profile including source/time/sentiment and missing states. | Existing matrix; not deep-read. |
| F09 AI | Detail click-to-generate; standalone /ai-analysis?symbol= reported auto-generate/noindex. Direct and Lovable edge contracts not diffed. | `src/pages/AIAnalysis/AIAnalysisPage.tsx:21-72`, `api/stock-analysis.ts`, `api/_lib/ai/service.ts`. D05/D15 preserve report, not Lovable. |
| F10 Portfolio | Weighted-average cost, chronological replay, SELL clamped to held shares, realized P&L incl fee/tax, closed positions, legacy buyPrice fallback; edit-SELL limits. | `src/pages/Portfolio/utils/portfolio.ts:29-58,80-109,116-208`; UI, CSV and `src/pages/Portfolio/hooks/usePortfolio.ts` write path pending. |
| F11/F12 Watchlist / alerts | Price snapshot; above/below alerts deactivate on fire and remain history; absent/nonpositive price never fires; notification gesture; board polling while active alerts. | `src/contexts/WatchlistContext.tsx`, `priceAlerts.ts:89-113`, `PriceAlertContext.tsx:58-130` in contexts; cross-tab/dedupe, UI/CSV pending. |
| F13 Compare | Three positional slots (A,,C), uppercase alphanumeric 1–10 chars, duplicate/invalid symbols become gaps. | `src/pages/Compare/compareSymbols.ts:6-47`; picker/aligned rows/UI pending. |
| F14–F18 | Glossary 19 detail terms, guide/progress, about, legal, donate. | `vercel.json:199`, `src/pages/Guide/hooks/useGuideProgress.ts:3`, `src/pages/Donate/bankInfo.ts` path only; no payment details copied. Full content and interactions pending. |
| F19 | Locale/layout/navigation/skip/keyboard/footer/404; D01 Light/Dark/System supersedes V1 dark-only. | Matrix + F00; full layout/a11y inventory pending. |
| F20 | GA4 reported opt-out default, rejection disables hits/clears _ga* cookies, manual page_view; AdSense Auto ads. | `src/lib/analytics.ts:21-28,51-126`, `src/components/cookie/CookieConsent.tsx:10`, `index.html`; consent policy/accounts/traffic not verified. |
| F21 | SW cache stockflow-v1; precaches /, navigation network-first, excludes /api/. Old shell cutover risk; external MCP scope separate. | `public/sw.js:17-163`; D06/D15; full SW/manifest/consumer audit pending. |
| F22 | Price-proxy D/W/M and intraday 1/5/15/30/60, exchange-stocks, origin allowlist, API noindex. | `api/*.ts`, `api/_lib/http.ts:12-43`, `vercel.json`; most handlers not deep-read. |
| F23 cross-cutting candidate | vi-VN numbers even EN UI; UTC+7 convention; polling 60 s open / 15 min closed; indices 30 s. | `src/constants/app.ts:18-21`, `src/api/stock/constants.ts:187-209` corrected path, intervals independently read. |

## Findings and dependent decisions

Retain C1–C13 identifiers from report for continuity; not severity rankings. No new financial rule or owner decision approved.

| ID | Evidence / concern | Disposition |
| --- | --- | --- |
| C1 | V1 dark-only vs D01 Light/Dark/System. | Approved intentional design change, not parity defect. Font D01-F open. |
| C2 | Reported global Decimal.set, number return, zero fallback for nonfinite/invalid denominator (`src/lib/calc.ts:33-42`, portfolio.ts:91-94). V2 isolated bignumber.js clone/no missing-to-zero. | Differential rewrite with independent oracle, units and missing semantics; D08/D09/D10, affected G03 blocked. |
| C3 | Reported historical 0.0015 brokerage and 0.001 sell tax (`src/lib/tickSize.ts:187-194`), used in P&L. | Not verified current rates/universal costs. D08/D10 confirm fee/tax model/applicability; no silent port. |
| C4 | sanitizeTransactions reportedly drops malformed rows, SELL clamps to holdings (portfolio.ts:29-58,159-163); persistence overwrite unknown. | Audit hook/write path, preserve originals/rollback/no overwrite on parse failure; D08/D10. |
| C5 | Perspective count-derived verdict confirmed in source. | Different methodology is not yet canonical engine inconsistency. Trace labels/source and distinguish independent method; D08 if changing behavior. |
| C6 | GA4 defaults allowed until reject as reported; external admin config needed. | D07 confirm consent/ads/accounts/publication; no live hits/legal conclusion. |
| C7 | Same-origin legacy SW could serve stale Vite shell. | D06 upgrade/rollback/offline test; preserve independent PWA scope. |
| C8 | V1 client not-found state, rewrite whitelist; actual status/retired behavior unknown. | D14 true unknown-route 404 requirement; inspect `scripts/removed-symbols.json` (exists), owner clarify retired policy if needed. |
| C9 | Reported server/client split for unprefixed glossary/sector-detail, stored locale may choose en. | D14 and existing locale direction govern target; audit exact coverage/query, D02/D08 exceptions. |
| C10 | Six documented storage keys plus sf_cookie_consent_v1, i18n-locale, guide-progress-v1 and SW cache reported; grep non-test src only. | Full storage inventory/version/schema/units/write/rollback; D06/D07/D08/D10. |
| C11 | Report questioned V2 historical baseline, untracked file count and glossary path; registry/indicator counts unresolved. | 54bd404 is original code baseline, 4997588 discovery HEAD. Git short status groups paths; 2 paths vs historical 198 files not contradiction. Both `src/data/glossaryTerms.json` and `src/data/glossary.ts` confirmed in tree. Registry and indicators still pending. |
| C12 | Reported in-process cache 30 min, quota cooldown 5 min (`api/_lib/ai/service.ts:31,38,40-45`); allowlist not authentication, auto-generate cost. | D03/D04/D05 verify contract/limits/cache/provider, protect cost; D15 excludes Lovable gateway. |
| C13 | Proposed P0 evidence path absent at discovery base. | This file is a partial requirements artifact, not proof other artifacts exist or P0 complete. |

Other reported risks: filtered board URL/SearchAction canonical policy; V2 wildcard remotePatterns (not confirmed in this checkpoint); actual typography/contrast/gauge accessibility in both themes/locales; lazy Recharts and ~2 MB board (source comment, not a measurement). D09 evidence before performance budgets; no blanket 10 px text rule. Keep exact financial data and provenance.

## Draft acceptance — NOT RUN

- F00/F19: complete locale/deep-link manifest, approved permanent redirects preserve query without loops or avoidable chains; true unknown-route HTTP status under D14. Exact route count pending.
- F01: usable quotes only in breadth/movers, correct top five, lazy sections, state coverage, FAQ/visible content and schema agreement; measure layout/loading.
- F02: differential filter row sets with seeded boundary/negative cases, invalid/reversed/nonfinite/missing handling, URL round-trip, sorting/pagination. Report proposed 1,000 cases; not approved mandatory count (D09).
- F05/F05c/F07: same canonical snapshot/window gives consistent engine recommendation, indicators/plan across surfaces; distinguish and test Perspective separately, no forced equality between different methods. Intraday/chart-only and valid/unavailable/unknown states. Exact money/ticks, indicator tolerance pending D09.
- F10: independent golden buy/sell/replay/over-sell/closed/legacy cases, exact money per verified contract, fee/tax, CSV round-trip, corrupt/denied storage and preservation. No unresolved fallbacks/clamps assumed approved.
- F11/F12: threshold/equality/crossing/reset semantics confirmed from V1; no duplicate firing or invalid price firing, gesture and no alert-driven polling with zero active alerts. Cross-tab and exact once-per-crossing behavior remain unverified.
- F13: symbols=VNM,,FPT round-trips positionally, duplicate/invalid gaps as confirmed; shared aligned values.
- F20: rejected consent produces no GA requests, correct cookie clearing, no duplicate page_view per approved D07 policy. F21: old SW cutover/rollback fixture, no broken assets, D06. F22: contract/status/timeout/quota/cache/unavailable data/consumer scenarios, controlled fixtures.
- SEO: exact URL set and approved exceptions, real HTTP status, server-rendered entity content/h1 without JS, reciprocal canonical/alternates, private tools portfolio/watchlist/compare/ai-analysis noindex. D14 native templates, not Vite shell. Compare production separately.

## Independently checked static evidence

- Remote main refs match discovery pins. V2 tree has 17 tracked stockflow Claude role Markdown files; prior estimate of 20 runtime agents not verified, no inference all roles executed.
- Parsed pinned V1 [sitemap](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/public/sitemap.xml): 1,370 unique locs; 685 per locale; each 624 stock details + 33 sector details + 19 glossary details + 9 fixed pages (home, market, sectors, guide, glossary, about, donate, privacy, terms). Report's 624+34+20+7 grouping equivalent (index pages included in groups). Static count only, not complete exact target manifest or live status.
- Selected Home, constants and Perspective excerpts independently read as above; F01/F02 matrix already covers indices/numeric screener. V2 foundation [CI 49226263285](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49226263285) completed success at discovery base; not migration certification.

## Remaining work / questions

Deep-read F03/F04/F06–F08/F14–F19 plus incomplete F01/F02/F05/F10–F12/F22 interactions/handlers. Verify all 19 indicators, provider field dictionary units/scales/precision/timestamps/null/stale, actual portfolio persistence/CSV and alert behavior, direct vs Lovable AI report contracts, complete legacy exclusion inventory, external MCP consumers. Exact URL manifest vs registries/sitemap/retired symbols and production separately; map actual assertions of all 18 specialized V1 verify scripts; component/style inventory, API and storage contracts, environment/tools/roles, baseline results, decision log and gate report per [Phase 0 readiness](../../../engineering/PHASE-0-READINESS.md).

Open D01-F fonts; D02 host/origin/redirects; D03 upstream/rights/config; D04/D05 cache/provider/model/quota/auto-generation; D06 PWA/SW and external MCP; D07 consent/ads/publication; D08/D10 fallbacks/clamps/malformed rows/fee-tax/Perspective/units; D09 tolerance/fixtures/budgets; D11 tools/permissions; D12 editorial/provenance. Filtered/retired route policy needs scoped clarification under D02/D08/D14. Block only affected tasks. No new decision closure.

P0-DISCOVERY remains IN PROGRESS, paused for checkpoint. G00 incomplete, applicable product gates NOT RUN or BLOCKED, independent product review pending. Owner chose Claude first, deferred Codex/agy. See [state](../../../progress/CURRENT-STATE.md), [board](../../../progress/TASK-BOARD.md), [handoff](../../../progress/HANDOFF.md), [evidence log](../../../progress/VERIFICATION-LOG.md). No GO for P1. Resume only after owner-approved selected-runtime readiness scope; do not repeat verified inventory.
