# Feature parity matrix

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

All rows initially INVENTORIED, not VERIFIED. Route prefix is /{vi|en}; index status follows V1 unless owner approves a change. IDs are stable for PRs and E2E cases. Expand rows into an interaction-level checklist during Phase 0. Acceptance includes both languages, valid/empty/error/stale cases, responsive and keyboard access where applicable.

| ID | V1 source / URL | V2 target module | Index | Parity acceptance |
|---|---|---|---|---|
| F01 | Home / | Home | yes | hero, index snapshots, top movers, buy list, FAQ, CTAs, related links |
| F02 | Market /market | Market | yes | exchange/signal/sector filters, search, numeric screener, sorting, pagination, cards/table, consistent recommendation |
| F03 | Sectors /sectors | Sectors | yes | heat map, rankings, sector navigation |
| F04 | SectorDetail /sectors/:slug | SectorDetail | yes | constituents, stats, related links, invalid slug |
| F05 | StockDetail /stock/:symbol | StockDetail | yes | company name, quote, chart/timeframe/overlays, key facts, share, recommendation, 19 indicators, trade plan |
| F06 | StockDetail FinancialHealth | StockDetail | yes (parent) | six pillars, scores, unavailable ratios |
| F07 | StockDetail Backtest | StockDetail | yes (parent) | same inputs/outputs, limitations, insufficient history |
| F08 | StockDetail News/Profile | StockDetail | yes (parent) | source, time, sentiment, pagination, dialogs, missing data |
| F09 | StockDetail AI + AIAnalysis /ai-analysis | AIAnalysis + shared report | parent yes; standalone no | contract, evidence, error/quota/no-key fallback; never override engine |
| F10 | Portfolio /portfolio | Portfolio | no | buy/sell lots, validation, aggregation, P&L, allocation/performance, transaction history, CSV, migrate legacy |
| F11 | Watchlist /watchlist | Watchlist | no | add/remove, refresh, cached snapshots, empty, CSV |
| F12 | PriceAlertContext | Watchlist/shared client island | no | create/remove/trigger/clear, permission, no duplicate alerts or unnecessary polling |
| F13 | Compare /compare | Compare | no | up to three symbols, picker, aligned rows, consistent values |
| F14 | Glossary /glossary and /glossary/:slug | Glossary | yes | search/navigation, term contents, internal links, invalid term |
| F15 | Guide /guide | Guide | yes | content, progress, anchor/navigation behavior |
| F16 | About /about | About | yes | methods, data, author, FAQ, principles |
| F17 | Privacy /privacy and Terms /terms | Legal | yes | exact approved legal/disclaimer copy, language |
| F18 | Donate /donate | Donate | yes | verified details, copy controls, no fabricated payment info |
| F19 | layout, localization, mobile navigation | layouts | n/a | route/deep-link/locale, keyboard skip, search, footer, legal links, 404 |
| F20 | GA4, consent, AdSense, ads.txt, verification | shared integrations | n/a | same approved consent, event dedup, no leakage, performance |
| F21 | service worker/manifest, MCP | platform integrations | n/a | inventory scope, owner decision D05/D06; preserve or approved exception |
| F22 | Upstream proxy, cache, errors | server/API | n/a | same contract and observable behavior across dev/production |

Each row requires V1 expected behavior, fixture SHA, V2 test IDs, screenshots/DOM evidence when applicable, independent reviewer and status. Any defect in V1: separate issue and owner-approved behavior change, not hidden in migration. Verify finer subfeatures (e.g. P&L rounding and CSV schema) against code; this table is not exhaustive proof.
