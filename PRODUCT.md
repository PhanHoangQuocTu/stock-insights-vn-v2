# Product: StockFlow Vietnam V2

## Mission

Help Vietnamese retail investors understand HOSE, HNX and UPCOM equities with useful, accurate, accessible analysis. Migration is not a feature rewrite: preserve V1 behavior and improve discoverability, reliability, accessibility and engineering consistency. SEO is the highest acquisition priority; correctness, security and parity are non-negotiable co-release gates.

## Product baseline

V1 [product specification](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/PRODUCT.md) describes two audiences: new investors on phones and active traders scanning dense desktop tables. Maintain Vietnamese and English, Vietnamese market formatting (VND), mobile-friendly summary and desktop detail, free use, no mandatory account, local personal data, one recommendation across all surfaces, visible source/freshness and non-advice disclaimer.

Product capabilities: market overview and screening, sectors/heatmap, stock detail, 19 indicators, trade plan, backtest, financial health, company news/profile, AI commentary, comparison, portfolio transactions/CSV, watchlist/alerts, glossary/guide, about/legal/donate, analytics consent and AdSense Auto ads. See [feature matrix](docs/migration/FEATURE-MATRIX.md).

## Experience and quality

- Explain each figure and signal; show insufficient/old data without pretending it is live. AI narrates facts, not a competing recommendation.
- Keep existing public URL/domain and bilingual search footprint; no accidental account or tracking migration.
- Approved V2 design direction (D01): retain StockFlow's green identity and numbers-first, calm hierarchy while upgrading the full UI/UX. Support Light, Dark and System appearance using the existing V2 theme foundation. Both themes must have equal functional and accessibility quality. Evaluate V1 and V2 font pairs before a final owner-approved choice (D01-F). See [decision register](docs/migration/DECISIONS.md).
- No speculative features, fabricated market data, brokerage execution, investment guarantees or invented endorsements. No migration of user data to an external server.
- Existing monetization and tracking behavior must be inventoried, then ported without weakening consent or performance; credentials/configuration require owner approval.
- New features after parity require separate scope and evidence.

Success: every in-scope V1 capability is independently verified in V2; all valid indexable V1 URLs retain useful rendered content; financial outputs are consistent on identical snapshots; production is measurable and reversible.

D13 quality direction: [data integrity](docs/business-rules/DATA-INTEGRITY.md), [SEO trust](docs/seo/CONTENT-TRUST.md), [professional UI/UX](docs/design/UX-QUALITY.md) and [quality gates](docs/engineering/QUALITY-GATES.md) apply to every release. Consistency on identical snapshots does not alone prove numerical correctness: verify independently against authoritative source definitions and expected values. Withhold unverified financial results instead of guessing; do not trade trust for SEO. All agents share the same rules, styles, components and evidence requirements.

Approved D14/D15: use native Next.js dynamic entity templates and centralized SEO instead of Vite/SPA workarounds. StockFlow V2 is independent of Lovable; do not copy platform-generated integration or require Lovable credentials/hosting. Keep actual user-facing financial analysis and report functionality, URL/SEO parity and browser-local personal data. Provider choice and independent external MCP consumers remain subject to D05/D06. See [legacy exclusions](docs/migration/LEGACY-EXCLUSIONS.md).
