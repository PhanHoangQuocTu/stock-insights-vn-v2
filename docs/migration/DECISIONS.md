# Decisions and clarification register

Owner confirmed: SEO highest acquisition priority; preserve V1 features, stability and financial accuracy; use V2 Next.js module/BFF patterns and reusable components; coherent style system and semantic HTML; use Claude Code and Codex with cross-verification; ask before implementing uncertain material requirements. Previously approved direction includes preserving current URL prefixes/domain, server-first rendering and route-specific strategy, no new separate backend by default, docs before code. No runtime actions approved yet.

## Open decisions (do not implement affected change until clarified)

| ID | Question for owner | Default safe documentation direction / blocker |
|---|---|---|
| D01 | V2 keep V1 dark-only + green identity? Choose V1 Inter/JetBrains Mono or V2 Geist/Geist Mono; should light theme remain a foundation only or exposed? | Preserve existing product brand, no new user-facing theme or font swap until confirmed; design token proposal only |
| D02 | Confirm production deployment domain/origin, hosting (Vercel vs VPS/Docker), staging and rollback arrangement; any domain change planned? | Preserve V1 URL/origin; no DNS/deploy or destructive storage migration |
| D03 | Confirm actual upstream endpoints, terms/quotas, environment names and how secrets/config are provisioned; no secret values in chat/repo | Reuse contract from source after verification; no new env/provider or API keys without approval |
| D04 | Is shared cache/worker infrastructure available or desired? Cache Components adoption only after baseline proof | No additional service/dependency or global cache mode by default; preserve V1 freshness contract |
| D05 | Preserve both existing AI paths (Vercel handler/Supabase edge) or consolidate? What provider/model and quota policy? | Preserve behavior and no-key fallback; no removal, model switch, cost assumption |
| D06 | Keep MCP integration and existing service-worker/PWA offline behavior? Any known external consumers? | Inventory and preserve until approved exception; old SW cutover safety mandatory |
| D07 | Confirm AdSense, GA4, cookie consent, author/contact/donation details and Search Console/Bing access; any changes? | Preserve verified existing behavior; no new tracking or public claims; no actual access assumed |
| D08 | Any intentional V1 feature removals, changes to recommendation algorithms, or known bugs to correct separately? | No silent changes; parity first; file separate approved issues |
| D09 | Approval of E2E tooling/dependencies, numerical tolerances, measured performance budgets and deployment rollback thresholds after baseline | Use existing tools and evidence first; no package upgrade or loosened gate |

Ask focused questions when a decision is required; a question is not a blocker to independent read-only inventory. Record owner reply, date, reason, scope and affected tests; only owner-approved change closes a decision. Never ask for raw secret values. Status: all open unless explicit existing approval resolves a particular item; verify current requirements before changing product code.
