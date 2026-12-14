# Claude Code — Phase 0 kickoff prompt

Use this prompt in the V2 repository after reviewing the documentation branch. First follow [PHASE-0-READINESS](PHASE-0-READINESS.md); produce its evidence register, use actual loaded roles/tools, and distinguish docs readiness from implementation readiness. Read [AUTOMATION-PLAN](AUTOMATION-PLAN.md) and map every applicable V1 legacy check to an enforceable V2 equivalent. Do not add CI or dependencies in the read-only discovery phase. Keep V1 in a separate read-only checkout at 0119642e3c4da48b7f4e1b81aa97252e3e4db06d. Do not checkout or change V1 on the V2 branch. V2 foundation snapshot: 54bd40459e6d060cdc76ddc65f9483d547e752c2. Read the actual current V2 HEAD and document drift.

```text
Role: Senior Software Architect + Business Analyst + Technical SEO Engineer + QA Lead.
Task: execute Phase 0 discovery and baseline only for StockFlow V1 -> V2. Act as stockflow-orchestrator; explicitly assign relevant shared roles from docs/engineering/ROLE-CATALOG.md, use available approved tools per TOOLING.md, and obey OPERATING-STANDARD.md, QUALITY-GATES.md, VERIFICATION.md and TASK-TEMPLATES.md. If native agent adapters are unavailable, use the same role instructions manually. No agent may apply different rules.

Read AGENTS.md, CLAUDE.md, PRODUCT.md, DESIGN.md, SECURITY.md and docs/migration/README.md, then all linked contracts. Read V1 AGENTS, PRODUCT, DESIGN, QA, development/SEO/design skills, relevant code/tests and both pinned Git trees. V1 is source of truth for existing behavior; V2 is source of truth for conventions.

Do not implement production features, change CSS, dependencies, routes, APIs, env, storage, algorithms, deployment or remove examples yet. Do not commit/push unless owner explicitly asks. Read-only evidence collection and documentation updates only.

1. Identify exact baseline SHAs and setup scripts. If V1 not present, ask owner for local checkout or clone permission; don't invent paths. Record tooling, versions, discovered MCP/skills/plugins and actual baseline results; no secret values. Confirm adapters load, permissions and read-only/writer scopes. Record which applicable tools are used or unavailable; no unapproved installation.
2. Expand FEATURE-MATRIX to interaction-level IDs, acceptance and source references. Inventory routes and canonical URLs (both locales), actual sitemap and crawlability, API methods/params/response/status/cache/units, business rules, local storage keys, analytics/ads/consent, AI/MCP and service worker, all components with reuse decisions, translations, dependencies.
3. Inspect V2 foundation patterns and map to product, identify any conflict, propose minimal options. No blanket client components. Plan server-only services and shared BFF contracts. Preserve one recommendation path and money accuracy.
4. Establish executable regression plan and fixtures, including field-level financial data dictionary, source rights, exact units/scales, missing/freshness/adjustment semantics, independent oracle and baseline outputs; do not infer ambiguous formulas or financial data. Execute existing read-only tests/builds only as authorized and feasible; note any generated files and do not alter tracked V1. Capture V1 rendered HTML and browser journeys if environment allows. No claims without evidence.
5. Ask owner about DECISIONS.md items when needed before affected implementation. Do not block independent discovery. Record answers and status. Request Search Console/analytics export only if needed, no secrets.
6. Produce updated evidence-backed docs: audits, feature/SEO/API/data/component matrices, proposed rendering/cache plan, security risks, acceptance and roadmap. Mark exact PASS/FAIL/BLOCKED/NOT RUN/N/A (justified). Keep open issues visible.
7. Stop at Phase 0; return report, pending decisions and a review-ready handoff to Codex. Codex independently checks evidence before P1. Do not start P1 until owner authorizes it.

Success is complete evidence and a reviewable plan, not migrated code. SEO, feature parity, financial correctness and reliability are mandatory release gates. Use meaningful native semantic HTML, reuse V2 components and tokens, keep public content available in served HTML.
```

Independent Codex review: verify sources/SHAs, missing features and URLs, contracts and storage, engine assumptions, security, rendering, SEO, component reuse and semantic HTML. Reproduce baseline commands as available; list findings with severity, evidence and owner questions. Do not implement fixes or merge without approval.
