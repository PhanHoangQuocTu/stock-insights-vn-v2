# Component architecture — reuse, intelligent decomposition and rendering

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

Principle: reuse before creating; split by responsibility, change frequency, data dependency, interactivity and testability, not file length or every DOM element. Avoid both giant page components and tiny one-use wrappers with no contract.

## Ownership and dependency direction
- Existing src/components/ui: generic accessible primitives, no domain code. Keep generated component pattern and stories; no blanket overwrite.
- src/components/form-field, layouts, seo, common, utilities: app-wide generic abstractions. Finance shared components only after >=2 genuine uses or clear domain invariant. Proposed src/components/finance if needed; no circular imports.
- src/modules/<Feature>/components: feature-local sections, forms, charts, tables. Colocate hooks, schema, tests and const/type. Promote only stable common contracts.
- src/app: route/metadata and composition. src/api owns network client contracts, src/server owns data access, src/lib owns pure math. Components consume typed view models or domain results; do not calculate recommendations, normalize prices or fetch upstream in UI.

## Split rules
Server page/module renders heading, metadata, breadcrumb, explanatory copy, links and available snapshot. Interactive islands own filter inputs, chart gestures, dialogs, local data, polling; do not mark whole module client because a child needs hooks. Avoid broad provider at root for page-only state, re-exporting server code through client barrels or passing nonserializable values across boundary. Composition slots can keep server children in client layout. Use controlled props when caller owns state; local ephemeral state otherwise; URL for navigable filter state where justified. TanStack Query remote, Zustand client shared, no duplication. Narrow selectors and memoization only measured; stable keys (symbol/ID), no array index for reorderable items.

Example StockDetail: route page + metadata, StockDetail server composition, StockIdentity/KeyFacts server views, ChartIsland client (lazy chart lib), RecommendationSummary server view with snapshot contract, TradePlan/FinancialHealth/News server sections and small interactive islands, WatchlistToggle and ShareDialog client. Error/loading per independent section; keep meaningful HTML and textual chart equivalent. Market: initial server board snapshot and crawlable pagination/links, filter/table interaction island, shared stock row/price/signal views; virtualize only when measured and preserve discoverability/accessibility. Never pre-render two identical heavy datasets for desktop/mobile or request them twice.

## Component contract
Each new public component: typed props, variant/size/defaults, semantic HTML, accessible names/keyboard, localization, pending/empty/error/stale/success as applicable, Storybook story and test when behavior, responsive and SSR/client classification, stable height. Async RSC: story its pure view per existing V2 rule. Prefer existing primitives and tokens; no inline arbitrary style or CSS duplication, no polymorphic component used to conceal incorrect semantics. Do not introduce a generic DataTable mega-abstraction before real contracts are known; native table semantics first. Document intentional exceptions and why a new component is necessary.

## Review gate
PR includes inventory of reused/adapted/new components and owner layer, server/client boundary reasoning, browser DOM/a11y evidence, bundle before/after when changing heavy client dependencies. Delete duplicate only when callers/tests migrated; do not remove unused boilerplate globally without scope. Check translation length, empty states, error isolation, hydration and Storybook.

## P0 static checkpoint

See [component and style evidence](../migration/evidence/P0/component-and-style-inventory.md) for the scoped inventory, feature mappings and risk register. The finance presentation boundary must receive an explicit availability/validity state, normalized units, precision convention, provenance and applicable timestamp before any formatter. A valid zero must never be substituted for missing or invalid data. Existing generic number helpers default to zero fallback for invalid input, USD/en-US and ratio input for percentage formatting; do not reuse these defaults as an implicit market contract. Use typed views and shared number/status conventions, not new calculation engines in components. Verify parity, raw HTML and accessibility before product acceptance; no product implementation authorized here.

## P0 font, presentation and accessibility traceability

[font, design system and accessibility deep review](../migration/evidence/P0/font-design-system-accessibility-deep-review.md) specifies candidate shared financial presentation, chart selected-range text/data equivalent, native table/header relationships, form label/description/error and first-invalid focus contracts, and theme/locale/Storybook evidence. Generic ratio vs percentage-point and invalid-to-zero defaults cannot become a domain contract. Keep native semantics, reuse actual callers and existing primitive contracts, and avoid duplicate mobile/desktop fetching or exposed accessible content. FDA-02 and FDA-04–FDA-07 cover negative controls; no application fixture executed or new component/token/font approved.
