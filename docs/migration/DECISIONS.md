# Decisions and clarification register

Owner confirmed: SEO highest acquisition priority; preserve V1 features, stability and financial accuracy; use V2 Next.js module/BFF patterns and reusable components; coherent style system and semantic HTML; use Claude Code, Codex and Antigravity interchangeably when usage limits are reached (D16), with independent sequential verification; ask before implementing uncertain material requirements. Previously approved direction includes preserving current URL prefixes/domain, server-first rendering and route-specific strategy, no new separate backend by default, docs before code. No runtime actions approved yet.

## Approved design direction — 2026-12-14

| ID | Owner confirmation | Status |
|---|---|---|
| D01 | Theme: Light + Dark + System, using the existing V2 theme foundation. Brand: evolve — retain StockFlow's green identity while upgrading the entire UI/UX with a coherent design system. | APPROVED |
| D01-F | Font: evaluate V1 Inter + JetBrains Mono against V2 Geist + Geist Mono before selection. | EVALUATION APPROVED; FINAL CHOICE OPEN |

Both theme modes are product requirements, not optional demos. System preference must resolve correctly and respect explicit user selection. Keep current V2 font setup as a baseline until the owner approves a final choice. Exact palette values are design implementation candidates, not separately approved brand changes. See [design system](../design/DESIGN-SYSTEM.md) and [font evaluation](../design/FONT-EVALUATION.md).

## Approved quality direction — 2026-12-14

D13 (APPROVED): SEO is the highest acquisition priority; exact financial data and trustworthy provenance, feature stability, performance, professional financial UI/UX, shared style/components and independent verification are mandatory. All three interchangeable runtimes follow one canonical rule set and role contracts. Use appropriate existing approved MCPs, skills and plugins with evidence. Ask owner when material facts or inputs are missing; never guess or falsely pass gates. No implementation phase is implicitly authorized by this documentation decision.

## Approved Next.js-native SEO and independence — 2026-12-14

D14 (APPROVED): Adopt dynamic routes for stock, sector and glossary detail; centralized entity registry, metadata and URL/index policy; native Next.js metadata/sitemap/robots/structured-data integration and selective server rendering/caching. Preserve V1 public URL and behavioral contracts, not its Vite-specific generation or routing implementation. No per-entity page files, manual per-entity metadata or duplicated page engines. No blanket Cache Components enablement, arbitrary TTL or new indexable feature without evidence and approval; D04 and D09 remain open. See [Dynamic SEO architecture](../seo/DYNAMIC-SEO-ARCHITECTURE.md).

D15 (APPROVED): V2 must be independent of Lovable. Do not migrate Lovable dependencies, generated editor/preview authentication, Lovable Cloud AI Gateway, Lovable-specific MCP SDK/plugins/manifests or generated deployment glue. Do not copy Vite/SPA SEO workarounds. Preserve actual financial features, data correctness, personal data, public URLs and independent developer tooling. AI report remains in scope via a verified non-Lovable server-only BFF implementation; D05 still governs provider/model/quota and configuration. Existing external MCP tool consumers and PWA behavior are separate concerns under D06: no Lovable implementation is ported, any independent product MCP replacement requires confirmed scope; do not shut down V1 or its services. See [Legacy exclusion contract](LEGACY-EXCLUSIONS.md). This approves design/scope, not source changes, service deletion, deployment or new tooling.

## Approved runtime operating model — 2026-12-14

D16 (APPROVED): Claude Code, Codex and Google Antigravity CLI (agy) are substitutes when usage limits are reached; only one active top-level coding runtime at a time. No fixed developer/reviewer allocation. Preserve the same 17 canonical roles, quality gates, decisions and architecture. Shared checkpoint/continuity records support interruption recovery and independent sequential review. Native adapters are capability-specific; use canonical role fallback until Antigravity project-native schema is verified. See [multi-runtime policy](../engineering/MULTI-RUNTIME.md), [continuity](../engineering/AGENT-CONTINUITY.md) and [readiness](../engineering/ENVIRONMENT-READINESS.md). Owner authorized Step 11 documentation branch/PR, not automatic merge, local configuration changes, skill install/removal, permission escalation or product implementation. D11 remains open; security/privacy and gate requirements are unchanged.

## Open decisions (do not implement affected change until clarified)

| ID | Question for owner | Default safe documentation direction / blocker |
|---|---|---|
| D01-F | Which font pair should ship after the comparative evaluation? | Compare both candidates using the documented criteria; submit measured evidence and recommendation for owner approval; no permanent font swap before approval |
| D02 | Confirm production deployment domain/origin, hosting (Vercel vs VPS/Docker), staging and rollback arrangement; any domain change planned? | Preserve V1 URL/origin; no DNS/deploy or destructive storage migration |
| D03 | Confirm actual upstream endpoints, terms/quotas, environment names and how secrets/config are provisioned; no secret values in chat/repo | Reuse contract from source after verification; no new env/provider or API keys without approval |
| D04 | Is shared cache/worker infrastructure available or desired? Cache Components adoption only after baseline proof | No additional service/dependency or global cache mode by default; preserve V1 freshness contract |
| D05 | Which non-Lovable AI provider/model, quota, server credentials and output compatibility should the single V2 BFF report path use? | D15 excludes Lovable Cloud/Gateway; inventory V1 direct `/api/stock-analysis` and both report contracts as behavioral evidence; preserve report and no-key fallback; no invented provider/cost/model |
| D06 | Are there external consumers needing an independent non-Lovable product MCP replacement? What service-worker/PWA offline behavior remains required? | D15 excludes generated Lovable MCP implementation; inventory four tool contracts/consumers, no replacement dependency without approval, no V1 shutdown. Preserve PWA/user storage and old SW cutover safety independently. |
| D07 | Confirm AdSense, GA4, cookie consent, author/contact/donation details and Search Console/Bing access; any changes? | Preserve verified existing behavior; no new tracking or public claims; no actual access assumed |
| D08 | Any intentional V1 feature removals, changes to recommendation algorithms, or known bugs to correct separately? | No silent changes; parity first; file separate approved issues |
| D09 | Approval of E2E tooling/dependencies, numerical tolerances, measured performance budgets and deployment rollback thresholds after baseline | Use existing tools and evidence first; no package upgrade or loosened gate |
| D10 | Confirm unresolved provider field definitions, units/scales, timestamp/calendar, corporate-action adjustments, ratio periods, source-of-truth priority and data redistribution rights when source documentation is insufficient | No inferred conversion or calculation, no unlicensed publication; mark affected metric unavailable and block implementation until evidence/owner decision |
| D11 | Which additional agent tools, MCP servers, skills/plugins, browser environments or external accounts may be enabled if current approved tools cannot satisfy a gate? | Discover and use already available approved tools; request explicit approval only for new connection/install/permissions/cost/data transfer |
| D12 | Who owns authoritative methodology, editorial review and corrections for financial content, and what data provenance or publication scope may be displayed? | Preserve verified existing claims; no invented author/expert endorsement, methodology, data rights or public content claims |

Ask focused questions when a decision is required; a question is not a blocker to independent read-only inventory. Record owner reply, date, reason, scope and affected tests; only owner-approved change closes a decision. Never ask for raw secret values. Status: D01 theme and brand approved; D01-F evaluation approved but final choice open; D13/D14/D15/D16 approved; D02–D12 remain open in their updated scope unless separately resolved. Phase authorization is separate from design approval.
