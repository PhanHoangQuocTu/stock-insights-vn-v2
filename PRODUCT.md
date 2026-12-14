# Product: StockFlow Vietnam V2

## Mission

Help Vietnamese retail investors understand HOSE, HNX and UPCOM equities with useful, accurate, accessible analysis. Migration is not a feature rewrite: preserve V1 behavior and improve discoverability, reliability, accessibility and engineering consistency. SEO is the highest acquisition priority; correctness, security and parity are non-negotiable co-release gates.

## Product baseline

V1 [product specification](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/PRODUCT.md) describes two audiences: new investors on phones and active traders scanning dense desktop tables. Maintain Vietnamese and English, Vietnamese market formatting (VND), mobile-friendly summary and desktop detail, free use, no mandatory account, local personal data, one recommendation across all surfaces, visible source/freshness and non-advice disclaimer.

Product capabilities: market overview and screening, sectors/heatmap, stock detail, 19 indicators, trade plan, backtest, financial health, company news/profile, AI commentary, comparison, portfolio transactions/CSV, watchlist/alerts, glossary/guide, about/legal/donate, analytics consent and AdSense Auto ads. See [feature matrix](docs/migration/FEATURE-MATRIX.md).

## Experience and quality

- Explain each figure and signal; show insufficient/old data without pretending it is live. AI narrates facts, not a competing recommendation.
- Keep existing public URL/domain and bilingual search footprint; no accidental account or tracking migration.
- Design direction inherited from V1: dark numbers-first workspace, green accent, calm hierarchy. Exact V2 visual decisions and theme scope are in [decision register](docs/migration/DECISIONS.md); do not add a user-facing light theme without approval.
- No speculative features, fabricated market data, brokerage execution, investment guarantees or invented endorsements. No migration of user data to an external server.
- Existing monetization and tracking behavior must be inventoried, then ported without weakening consent or performance; credentials/configuration require owner approval.
- New features after parity require separate scope and evidence.

Success: every in-scope V1 capability is independently verified in V2; all valid indexable V1 URLs retain useful rendered content; financial outputs are consistent on identical snapshots; production is measurable and reversible.
