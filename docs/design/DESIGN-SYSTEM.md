# StockFlow design system specification

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

## Direction
V1 identity: dark, numbers-first, quiet terminal, green accent. Preserve brand while reusing V2 Tailwind v4 + shadcn semantic tokens. Exact font/theme implementation D01; no public light theme until approved. No CSS source change in documentation phase. Build a single token source in src/styles/globals.css with @theme inline mappings; existing utilities and shadcn variants remain foundation. Use component variants for size/density, never hardcoded random classes. Do not copy V1 CSS wholesale or duplicate tokens.

## Token proposal (reference values grounded in V1 DESIGN; validate contrast and choose final OKLCH equivalents in P1)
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

Keep brand, status, direction and chart semantics separate even if value shared. No color-only signals; signs, text, icons. CSS canvas bridges map tokens exactly; test. No arbitrary palette for finance views. Verify disabled, hover, selected, focus, error, stale states, chart contrast. Use approved AdSense Auto ads without ad placeholder fabrication; monitor layout shifts.

## Typography and layout
Reuse V2 responsive gutter/section/panel utilities, control height 2.25rem fine / 2.75rem coarse, radius scale, and container queries. Candidate typography: V1 Inter/JetBrains Mono vs V2 Geist/Geist Mono (D01). Choose only after Vietnamese glyph/line metrics/license/payload verification. Use tabular-nums and right alignment for numeric columns, fixed units and consistent signed values, no jitter on refresh. Proposed scale: caption 12px, body 14–16px, label 12–14px, section title 18–20px, page heading 24–32px, landing display 32–56px responsive. Line-height >=1.4 body; avoid tiny muted text. Spacing 4/8/12/16/24/32/48/64; use responsive utilities, not magic pixel values. One visual hierarchy and gutter across modules. Mobile 320–390px summary-first; desktop dense but readable; use scoped table scroll and accessible controls. Reserve chart/card dimensions, no decorative movement on price updates; respect reduced motion.

## UI contracts
Use shared Button, Badge, Card, Table, Pagination, Skeleton, Empty, Alert, Dialog, Tooltip, FormField variants. Define finance wrappers by actual reuse: PriceValue, ChangeValue, SignalBadge, DataFreshness, Metric/KeyValue, RecommendationSummary, TradePlanSummary, StockLink (names proposed). Document props, formatting, semantic output and states. Reuse primitives; no bespoke button/card/table for every page. Empty states explain cause and next action; loading skeleton matches content; partial/stale distinct from empty/error; error retry only when useful; forms label/placeholder/help/validation, disabled/pending, no ambiguous toast. Localize all copy.

## Implementation acceptance
Token inventory and mapping, no raw colors except token definitions/approved exceptions, visual Storybook variants across locales/densities, typography and financial format tests, contrast, keyboard, reduced motion, mobile/desktop, dark theme. Semantic HTML contract is mandatory. Do not create broad theme or new dependencies until D01 resolved. Product style implementation is P1, not this document.
