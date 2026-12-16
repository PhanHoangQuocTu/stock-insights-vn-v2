# Initial reuse and component migration inventory

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

Names below are contracts to evaluate, not required new files. Existing V2 primitives take precedence; inspect their rendered DOM, props and styles before reuse. V1 UI not a visual golden master, only behavior reference.

| V1 patterns | V2 candidate | Action |
|---|---|---|
| ui button, badge, card, select, dialog, table, skeleton | src/components/ui | REUSE existing primitives; review semantics |
| PageHeader, PageBreadcrumb, StatusPanel, Pagination | common/layouts + UI breadcrumb/pagination/empty | ADAPT shared conventions; no duplicate heading |
| AppHeader/Footer/MobileTabBar | layouts Header/Footer/MainLayout + feature nav | ADAPT product navigation and responsive shell |
| LanguageSwitcher, SEOHead/SEOProvider | existing i18n navigation, LanguageSwitcher, seo helper/JsonLd | REPLACE Vite-only, retain URLs and semantics |
| SignalBadge, RatingBadge, ChangePercent, PriceLadder | finance shared candidate | ADAPT one typed formatting/status contract |
| DataFreshnessBadge, RecommendationSummary, TradePlanSummary | finance shared candidate | ADAPT source/as-of/engine invariant |
| Market StockTable/StockCardList, WatchlistTable, PortfolioTable, CompareTable | existing UI Table + feature compositions | REUSE primitive; share row views/formatting where sensible |
| SearchFilter, ScreenerPanel, SymbolCombobox | existing form-field, combobox, debounce/pagination hooks | ADAPT accessible inputs, URL behavior |
| TradingViewChart, chart/*, Sparkline | finance chart client islands | ADAPT; confirm license, deps, a11y and bundle |
| Route/SectionErrorBoundary, RouteFallback | app loading/error/not-found plus shared ErrorState | REPLACE framework boundaries where valid |
| NewsCard, NewsPagination, NewsDetailDialog | module-local news + UI Dialog/Pagination | ADAPT article/time/link semantics |
| PortfolioForm, transaction history, charts | Portfolio local + form-field and UI | ADAPT no server personal data |
| AIReportCard/Sections | AIAnalysis shared report view | ADAPT typed validated facts and fallback |
| motion and hero effects | V2 FadeIn/Framer Motion where needed | REUSE only if measurable, reduced motion; no SEO blocking |
| CookieConsent, PageViewTracker | approved shared integration | ADAPT consent and dedup |

Phase 0 scoped static ledger is recorded in [component and style evidence](../migration/evidence/P0/component-and-style-inventory.md): local report counted 86 production component modules (61 primitive modules, 54 explicit client modules overall), 61 story files, and mapped F01–F22, callers/states and proposed REUSE/ADAPT/NEW/EXCLUDE/BLOCKED dispositions. This is not a rendered or exhaustive independent product audit. Distinguish availability from mounted usage and verify actual exports/callers at implementation. During P1 implement token map, reusable shells and foundational finance display contracts; Storybook acceptance before product rollout. No code copied wholesale and no new component merely to rename existing primitive.

## P0 follow-up: font/design/accessibility

[font, design system and accessibility deep review](../migration/evidence/P0/font-design-system-accessibility-deep-review.md) refines REUSE/ADAPT/NEW/EXCLUDE/BLOCKED dispositions for existing shell, theme, tables, charts, form wrappers, localized overlays, status and financial presentation without new parallel primitives or feature removals. Storybook story count is static; configured `a11y.test: 'todo'` and decorator differences from locale layout mean its build is not a route accessibility/font gate. Map FDA-01–FDA-07 to actual callers, both themes/locales and real journeys when authorized. D01-F and final palette/typography/financial presentation policies remain open; no component implementation.
