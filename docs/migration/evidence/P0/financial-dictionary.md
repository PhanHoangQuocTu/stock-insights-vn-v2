# P0 financial data dictionary — observed source fields and unresolved semantics

2026-12-14 (Asia/Bangkok), V1 immutable pin [0119642e3c4da48b7f4e1b81aa97252e3e4db06d](https://github.com/PhanHoangQuocTu/stock-insights-vn/tree/0119642e3c4da48b7f4e1b81aa97252e3e4db06d). Focused static review of OHLCV/index fields, board overview and financial-ratio contract. This is not validated provider documentation, a complete indicator/portfolio/trade-plan dictionary, or financial advice. No live provider call, real-user record, independent oracle or formula change. Read [financial invariants](../../../business-rules/FINANCIAL-INVARIANTS.md), [data integrity](../../../business-rules/DATA-INTEGRITY.md), [API contracts](api-contracts.md), [storage contracts](storage-contracts.md) and [decisions](../../DECISIONS.md). D03/D09/D10 require authoritative units, definitions, rights, adjustments, freshness, tolerances and acceptance before publication or computation.

## Source-to-domain fields

| Source field | Observed V1 interpretation/normalization | Unresolved verification |
| --- | --- | --- |
| VPS s,t | s=ok + nonempty t considered usable; t numeric finite Unix seconds, Date(t*1000), local date d/m. | Exact exchange timezone, trading session/calendar, timestamp validity/order/dedup, completeness, adjusted/unadjusted and in-progress candle semantics. |
| VPS o,h,l,c (stock) | Finite number each, Math.round(raw *1000) => whole VND per share; drops row if any OHLC absent/nonfinite. | Provider confirmation of thousand-VND scaling and precision/tick grid, positive/bounded prices, high>=open/close/low etc, split/rights adjustments; raw value not independently verified. |
| VPS v | Stock volume finite number else 0, no unit conversion. | Shares/lots/other volume unit and missing-vs-zero; negative/partial data, consistency with turnover/liquidity. |
| Index c,v,t | Direct c in index points (no x1000), daily last/previous; prev defaults level if only one close, v missing->0. 15-day D +2-day 1m windows; intraday last local calendar day, values rounded two decimals, daily close fallback if fewer than2 intraday points. | Verify points, volume unit, timezone, fresh/session/fallback labels and array alignment. Do not display a daily series as live intraday. |
| Board symbol/floor/name/sector | Uppercase requested symbol; HSX->HOSE, UPCoM->UPCOM, unsupported floor absent; fallback name=symbol, sector Khác; client drops unknown floor. | Registry/actual provider identity, classification/floor source period, missing names/floor per [URL manifest](url-manifest.md). |
| Board marketCap | Raw ratio value or 0 when absent; no unit conversion at server/client mapper. | Currency/scale (not infer from field name), as-of/valuation basis, finite and null. Do not treat missing as actual zero. |
| Board pe/pb | Raw numeric values, absent if not supplied; first duplicate code+ratio retained in board loader. | Provider basis, negative/undefined ratio, period, identity; exact screen membership, compare with detail duplicate selection. |
| Derived price/change/changePercent | Latest close; change exact helper subtract(latest,previous); percentChange(prev,latest); 0 placeholders if fewer than2 bars; isLive true when enough parsed bars, not a timestamp freshness test. | Independent decimal conformance, denominator zero/invalid, same snapshot for all surfaces and stale status; preserve vi-VN formatting even English. |
| Recommendation fields | Shared recommendationFor(bars,symbol,exchange); board uses 90-bar tail from 180-day request, exposes signal/confidence/rating/risk/liquidity/trade plan/trend/regime/divergence. | Full 19 technical-indicator definitions, weights, warm-up, confidence, trade grid and independent oracle still pending; separate from provider ratio-code count. |

Sources: [src/api/stock/request.ts:22-74](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/api/stock/request.ts#L22-L74), [src/api/stock/request.ts:185-240](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/api/stock/request.ts#L185-L240), [src/api/stock/request.ts:350-450](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/api/stock/request.ts#L350-L450), [api/_lib/exchangeStocks.ts:100-182](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/api/_lib/exchangeStocks.ts#L100-L182), [api/_lib/exchangeStocks.ts:228-288](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/api/_lib/exchangeStocks.ts#L228-L288), [api/_lib/exchangeStocks.ts:600-647](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/api/_lib/exchangeStocks.ts#L600-L647), [src/api/stock/types.ts](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/api/stock/types.ts). Scope: source-observed units only, not actual upstream truth.

## Financial ratios — exact 19-code set, 16 scoring metrics

Static check independently extracted handler RATIO_CODES and financialHealth FINANCIAL_RATIO_CODES; both arrays identical (19 distinct codes, same order). The 16 metric/boolMetric calls in computeFinancialHealth use a unique subset; remaining three are valuation fields, not scored metrics. Do not conflate 19 provider ratio codes with the separate 19 technical indicators. Sources: [api/financial-ratios.ts](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/api/financial-ratios.ts) blob 84a9ddda838cf6ea855b892eb974beb279ccb7a0, [src/lib/financialHealth.ts:13-35](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/lib/financialHealth.ts#L13-L35) and [src/lib/financialHealth.ts:64-178](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/lib/financialHealth.ts#L64-L178) blob 1fe7d6e659b272329a4fc02d5bf8f09c9ab6b746.

| Code | V1 metric / pillar | V1 display interpretation (not verified provider unit) |
| --- | --- | --- |
| CURRENT_RATIO_AQ | currentRatio / liquidity | numeric ratio, 2 decimals |
| QUICK_RATIO_AQ | quickRatio / liquidity | numeric ratio, 2 decimals |
| ROAA_TR_AVG5Q | roaa / profitability | raw fraction ×100, percentage |
| NET_MARGIN_TR | netMargin / profitability | raw fraction ×100, percentage |
| GROSS_MARGIN_QR | grossMargin / profitability | raw fraction ×100, percentage |
| OPERATING_EBIT_MARGIN_TR | ebitMargin / profitability | raw fraction ×100, percentage |
| NET_SALES_TR_GRYOY | revenueGrowth / growth | raw fraction ×100, percentage |
| NET_PROFIT_QR_GRYOY | profitGrowthQ / growth | raw fraction ×100, percentage |
| NET_PROFIT_TR_GR3YR | profitGrowth3Y / growth | raw fraction ×100, percentage |
| DEBT_TO_EQUITY_AQ | debtToEquity / debt | numeric ratio, 2 decimals |
| INTEREST_COVERAGE_TR | interestCoverage / debt | numeric multiple, 1 decimal + x |
| CFO_TO_SALES_TR | cfoToSales / cashflow | raw fraction ×100, percentage |
| POSITIVE_CFO_NUM_CR_2YR | positiveCfoYears / cashflow | count displayed as rounded number /2 |
| DIVIDEND_PAYOUT_TR | dividendPayout / management | raw fraction ×100, percentage |
| EXCELLENT_IR_CR_3Y | excellentIR / management | yes if raw>=1, else no; score interpolation |
| EXCELLENT_REPORT_CR_2Y | excellentReport / management | yes if raw>=1, else no; score interpolation |
| PRICE_TO_EARNINGS | valuation P/E | unscaled ratio, not health metric |
| PRICE_TO_BOOK | valuation P/B | unscaled ratio, not health metric |
| MARKETCAP | valuation marketCap | raw numeric, actual currency/scale unresolved |

Raw response row code, ratioCode, itemName, value, reportDate ([src/api/financials/types.ts](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/api/financials/types.ts)). [src/api/financials/request.ts](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/api/financials/request.ts) accepts numeric non-NaN values, last duplicate wins by iteration order; drops code/reportDate/itemName, no per-row identity/period validation. Board loader keeps first duplicate. Confirm order=reportDate semantics and data completeness independently; never assume which duplicate is latest. Preserve raw ratio record with verified period/as-of and separate computed display. Require Number.isFinite and explicit null/absence policy, not NaN-only. Code suffixes (AQ/TR/QR/GRYOY/etc) must be defined from authoritative provider contracts; do not guess accounting definitions, denominators, sector applicability or periods.

## Six-pillar scoring observed, not approved new methodology

At [src/lib/financialHealth.ts:64-178](https://github.com/PhanHoangQuocTu/stock-insights-vn/blob/0119642e3c4da48b7f4e1b81aa97252e3e4db06d/src/lib/financialHealth.ts#L64-L178), piecewise-linear interpolation between raw-value knots, clamps to first/last score outside range. Missing undefined/null/NaN -> score null; averages only available metrics, no score when all missing. Weights liquidity1.0, profitability1.3, growth1.2, debt1.1, cashflow1.0, management0.8; excludes missing pillars, rounds weighted mean via Math.round. Rating thresholds >=80 excellent, >=65 good, >=50 average, >=35 weak, else risk; no score -> insufficient. Uses one decimal percent display after ×100; boolean labels >=1 but score uses actual numeric value. Some curves non-monotonic (dividend payout) or decreasing (debt-to-equity). No min coverage constraint beyond at least one present metric in available pillar(s).

Preserve observed behavior in pinned differential fixtures while independently reviewing accounting semantics and missingness (D10). Test each knot, between knots and boundaries, negative/extreme/infinite/missing values, duplicate identity/period, unit scaling, all missing vs partial, exact score weights and rating transitions. A one-metric high score must not be presented as a fully evidenced six-pillar assessment without approved coverage disclosure. Do not infer score accuracy from matching V1. Read complete financialHealth source and tests when implementing; not a new set of curves or investment claims.

## Still required

- Full technical-indicator/recommendation/ATR/backtest/money-flow/tick-size/portfolio field inventory and all consumers, independent references and deterministic fixtures (no reused implementation as sole oracle).
- Authoritative provider units, periods, currencies, adjustments, market calendar, source rights, error/stale policy and verified sample payloads (D03/D10); historical fees/tax and rounding policy, exact decimal conformance and approved tolerances (D08/D09).
- Fixture-backed boundary validation, quote/bar quality, provider/derived field lineage, exact independent oracle, runtime comparisons, raw/no-JS and user-data regression. No market data fetch or field-semantic clearance in this checkpoint.

PASS for static named field/scale observations and exact 19-code/16-metric extraction; provider semantics and whole dictionary incomplete; runtime/financial acceptance G03/G04 NOT RUN/BLOCKED, independent review pending. No P1/P3 promotion.

## Extension — 2026-12-16

[Provider semantics and financial data verification](provider-semantics-and-financial-data.md) expands the source-to-domain dictionary: stock/index/MCP scale and precision, volume and capitalization units, quote versus delivery freshness, ordered bar identity and revisions, 19 ratio code-specific authority gaps, period/issuer selection, downstream effects on UI/CSV/AI and corporate actions. The source-observed first-versus-last ratio record difference and 1-of-16 partial Health example are not approved corrections. FSD-01–FSD-12 are proposed, application fixtures NOT RUN; selected synthetic arithmetic was separately recomputed. D03/D04/D08/D09/D10/D12 remain open, including authoritative codebook, licensed scope, exchange calendar and source precedence. No finance/provider definitions or implementation selected.
