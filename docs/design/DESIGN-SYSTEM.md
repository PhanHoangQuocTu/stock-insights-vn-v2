# StockFlow design system specification

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

## Direction
V1 identity: numbers-first, quiet terminal, green accent. Owner-approved D01 evolves this identity into a cohesive, modern UI/UX with Light, Dark and System appearance, while reusing V2 Tailwind v4 + shadcn semantic tokens. Both light and dark are first-class product themes. Retain green as the primary brand accent; do not confuse market direction with actions. D01-F is the open final font choice; evaluate both candidate pairs using [FONT-EVALUATION.md](FONT-EVALUATION.md). No CSS source change in documentation phase. Build a single token source in src/styles/globals.css with @theme inline mappings; existing utilities and shadcn variants remain foundation. Use component variants for size/density, never hardcoded random classes. Do not copy V1 CSS wholesale or duplicate tokens.

## Token proposal (dark reference values grounded in V1 DESIGN; derive and validate both palettes in P1)
| Role | Existing/target role | V1 reference |
|---|---|---|
| background | --background | hsl(0 0% 3%) |
| surface | --card, --popover | hsl(0 0% 6%) |
| subtle | --muted | hsl(0 0% 8%) |
| raised | --secondary, --accent | hsl(0 0% 10–12%) |
| foreground | --foreground | hsl(0 0% 95%) |
| secondary text | --muted-foreground | hsl(0 0% 54%); increase if contrast fails |
| brand/action | --primary / --primary-foreground / --ring | green hsl(142 71% 45%) / near-black |
| direction up/down/flat | --market-up / --market-down / --market-flat | green / hsl(0 72% 60%) / neutral |
| signal | --signal-buy/hold/sell | green / amber / red |
| status | --success/--warning/--danger/--info | green / hsl(38 92% 50%) / red / hsl(217 91% 60%) |
| chart categorical | --series-* or --chart-* | distinct blue/orange/violet/teal/pink/slate |
| focus / border | --ring, --border, --input | test non-text contrast and focus |

The V1 dark reference is not a light palette. Derive a coordinated light palette with light neutral surfaces, dark readable text and appropriately darker green/red/amber status foregrounds; validate actual contrast rather than mechanically inverting dark colors. Keep the same semantic token names, variants, spacing, typography hierarchy and component contracts across themes. Chart canvas, grid, axis, tooltip, overlay and series tokens must adapt to each theme and remain distinguishable. Use the existing V2 ThemeProvider and CSS theme mechanism after verifying actual behavior: explicit Light/Dark selection persists using the existing preference contract; System follows OS preference, including changes while active; initial render resolves without a wrong-theme flash or hydration warning. Theme choice must not change URL, indexability or meaningful content; server HTML remains useful. Default selection and exact token values should follow existing V2 behavior and measured design review, not be invented. Keep brand, status, direction and chart semantics separate even if value shared. No color-only signals; signs, text, icons. CSS canvas bridges map tokens exactly; test. No arbitrary palette for finance views. Verify disabled, hover, selected, focus, error, stale states, chart contrast. Use approved AdSense Auto ads without ad placeholder fabrication; monitor layout shifts.

## Typography and layout
Reuse V2 responsive gutter/section/panel utilities, control height 2.25rem fine / 2.75rem coarse, radius scale, and container queries. Candidate typography: V1 Inter/JetBrains Mono vs V2 Geist/Geist Mono (D01-F). Compare with [FONT-EVALUATION.md](FONT-EVALUATION.md); retain V2 baseline until owner approves a winner. Evaluate Vietnamese glyphs, legibility of financial numbers, line metrics, license, payload and rendering stability in both themes. Use tabular-nums and right alignment for numeric columns, fixed units and consistent signed values, no jitter on refresh. Proposed scale: caption 12px, body 14–16px, label 12–14px, section title 18–20px, page heading 24–32px, landing display 32–56px responsive. Line-height >=1.4 body; avoid tiny muted text. Spacing 4/8/12/16/24/32/48/64; use responsive utilities, not magic pixel values. One visual hierarchy and gutter across modules. Mobile 320–390px summary-first; desktop dense but readable; use scoped table scroll and accessible controls. Reserve chart/card dimensions, no decorative movement on price updates; respect reduced motion.

## UI contracts
Use shared Button, Badge, Card, Table, Pagination, Skeleton, Empty, Alert, Dialog, Tooltip, FormField variants. Define finance wrappers by actual reuse: PriceValue, ChangeValue, SignalBadge, DataFreshness, Metric/KeyValue, RecommendationSummary, TradePlanSummary, StockLink (names proposed). Document props, formatting, semantic output and states. Reuse primitives; no bespoke button/card/table for every page. Empty states explain cause and next action; loading skeleton matches content; partial/stale distinct from empty/error; error retry only when useful; forms label/placeholder/help/validation, disabled/pending, no ambiguous toast. Localize all copy.

## Implementation acceptance
Token inventory and mapping, no raw colors except token definitions/approved exceptions, visual Storybook variants across both themes/locales/densities, typography and financial format tests, contrast, keyboard, reduced motion, mobile/desktop, System preference changes, persistence, no theme flash/hydration warnings, and consistent chart/status colors. Semantic HTML contract is mandatory. Theme scope and brand direction are approved in D01. Do not change the final font, add font dependencies or broaden the brand beyond that scope until the relevant decision is approved. Product style implementation is P1, not this document.

Both agents and all UI roles follow [UX-QUALITY](UX-QUALITY.md), one token source, shared variants and reuse inventory. No new theme-specific component tree or competing style library. Every visual change records reused/adapted/new components, semantics, accessibility and states in both themes/locales. See G06 and user-advocate role for actual journey evidence.

P0 [static component/style comparison](../migration/evidence/P0/component-and-style-inventory.md) records missing distinct market and signal tokens in the boilerplate, theme startup/storage edge cases, finance numeric typography gaps and candidate font coverage. These inform implementation acceptance; existing approved D01 visual direction and D01-F evaluation requirements are unchanged. No token values or theme behavior were implemented or measured by this checkpoint.

## P0 design system and theme evidence — 2026-12-16

[font, design system and accessibility deep review](../migration/evidence/P0/font-design-system-accessibility-deep-review.md) adds static font and token evidence, theme startup/storage mismatch, contrast pair arithmetic and proposed FDA-01–FDA-07. Keep one token/variant source and D01 Light/Dark/System, green identity direction. Separate brand/action, market direction, signal, quote availability and chart semantics; preserve signs and textual states. Verify explicit theme vs OS first paint, denied/invalid storage, cross-tab, actual rendered contrast/focus, typography and both locales. Token arithmetic is not rendered conformance. No final palette, typography, font choice, dependency or implementation approved.
