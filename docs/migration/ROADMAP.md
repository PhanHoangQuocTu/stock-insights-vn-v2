# Execution roadmap and acceptance

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

Each phase has a single writer, independent reviewer, branch/worktree, evidence bundle and owner approval for material unknowns. Do not proceed through blocked dependency. SEO checks start now, not at the end.

| Phase | Deliverable | Exit condition |
|---|---|---|
| P0 | Full source audit, baseline tests, route/API/storage/component manifests, owner decision register, Search Console baseline if accessible | matrices expanded to interaction/field/URL/component level with evidence, tool and role discovery, baseline checks and owner questions; no product changes |
| P1 | Product foundation: Light/Dark/System and evolved green brand (D01), tokens, layout, font evaluation then owner-approved selection (D01-F), semantic components, locale/URL/metadata and shared dynamic SEO/registry foundation (D14) | Storybook & a11y in both themes, System preference/SSR checks, font decision evidence, locale/canonical/registry tests, dynamic-route proof of concept and no new unapproved branding |
| P2 | Server services/BFF, providers, validation, cache/freshness and security | API parity/failure/ETag tests, secret isolation, measured budget |
| P3 | Engine migration with fixtures/oracle | financial differential, cross-surface invariants |
| P4 | Home, Market, StockDetail, Sectors | core feature parity, server HTML/SEO, performance and responsive verification |
| P5 | Glossary, Guide, About, Legal, Donate | content and URL parity, internal links, static render, schema |
| P6 | Portfolio, Watchlist, Alerts, Compare | local migration, data retention and regression, noindex |
| P7 | AI via non-Lovable BFF, analytics, consent, ads, independent approved integrations | D05/D06 contracts, no-key/quota fallback, Lovable independence audit (D15), privacy and performance |
| P8 | independent full parity/security/a11y review | all mandatory gates pass; no P0/P1 or incorrect financial result; only approved noncritical residual risk/scope exception |
| P9 | SEO/performance final gate | full manifest crawl, CWV/lab baseline, no critical SEO defects |
| P10 | staging and production cutover rehearsal/release | owner go/no-go, rollback verified |
| P11 | post-release monitoring | record search and reliability deltas; triage regressions |

Current status: documentation specification and three runtime audit reports exist; P0 product discovery is incomplete. Earlier V2 baseline CI succeeded, but migration runtime/build/deployment is not verified. See [environment readiness](../engineering/ENVIRONMENT-READINESS.md), [task board](../progress/TASK-BOARD.md) and [runtime-neutral kickoff](../engineering/CLAUDE-KICKOFF.md). Do not mark P0 complete merely because docs exist.

All phases use [OPERATING-STANDARD](../engineering/OPERATING-STANDARD.md), [ROLE-CATALOG](../engineering/ROLE-CATALOG.md), [QUALITY-GATES](../engineering/QUALITY-GATES.md) and [TASK-TEMPLATES](../engineering/TASK-TEMPLATES.md). P0 must record actual CLI/tool/adapter availability, independent financial reference and field-level dictionary, verified command inventory, baseline evidence or explicit blockers. P0 documents alone are not a pass. Unresolved material decision blocks the affected work; do not start P1 or later until owner approves phase scope and required readiness.

Use [Phase 0 readiness](../engineering/PHASE-0-READINESS.md) for executable preflight, required evidence artifacts, legacy-check mapping and phase-specific exit conditions. Use [automation plan](../engineering/AUTOMATION-PLAN.md) to design fail-closed verification before migrating dependent features. The completed discovery report may contain explicit blockers; that does not grant implementation readiness or release approval. Unrelated approved work may proceed only when its own prerequisites are met. Do not wait until final release to introduce parity, data, SEO and component checks.

D14/D15 acceptance begins in P0/P1: inventory V1 workarounds and Lovable coupling, inspect current local feature work before any refactor, validate the shared entity registry and metadata on representative real known routes and invalid routes with production-mode HTML/status, measure build/cache behavior, and preserve behavioral assertions. Full 1,370-URL baseline parity at P9 is an exact-set check, not manual source generation. No copying platform integrations into V2. No blanket cache toggle or dependency removal from the boilerplate without evidence; independent service decisions remain open.

## Consolidated Phase 0 readiness checkpoint — 2026-12-16

See [final readiness and decision review](evidence/P0/final-phase-0-readiness-and-decision-review.md) for the proposed phase-specific dependency and gate matrix and owner decision agenda. Existing P0–P11 order and exit criteria remain authoritative; a candidate foundation slice with synthetic data and no final font/provider policy is a proposal only, not full P1 exit or authorization. Before any write-enabled P1, verify selected runtime/tool writer/reviewer boundaries, resolve material decisions for the exact slice, complete distinct sequential evidence review with findings disposed and obtain explicit owner GO. Later-scope questions remain OPEN/PARTIAL where applicable, not waived. Full P1 registry/font and native production-mode family proof and later release gates remain required. P0 IN PROGRESS; P1 NO-GO.

## Independent review checkpoint — 2026-12-17

[Independent sequential review](evidence/P0/independent-sequential-review.md) delivered at PR #19 merge. The proposed Foundation Slice 01 is F19 shell/localization and a fixture-only F14 native glossary detail template, both explicit locales, synthetic known pair and invalid slug; reuse current components/fonts. Subset acceptance and deferrals remain mapped to existing IDs. This does not approve implementation, route membership, final fonts, rendering/cache/host/crawler policy, real providers, tracking, storage writes or release; full P1 exit and later gates unchanged. Next P0 Findings Disposition & Owner Decision Resolution, then explicit P0 closure and separate scoped owner GO and verified writer/verifier readiness before P1. P0 IN PROGRESS; P1 NO-GO.

## Findings disposition checkpoint — 2026-12-17

[findings disposition and owner decision resolution](evidence/P0/findings-disposition-and-owner-decision-resolution.md) refines the F19/F14 fixture-only Foundation Slice 01 proposal. Owner accepted the ISR classification and direction, not implementation, final rendering/routing policy or changes to production. Preserve all parent fixture definitions, full feature acceptance and P1 exit. D02/D04/D07/D08/D09/D11 slice questions and D01-F final choice remain open/partial, with later scopes blocked by their own dependencies. Next: read-only P0 Writer & Verifier Environment Readiness Planning; explicit separate preflight execution, G00 closure and exact P1 GO required. P0 IN PROGRESS; P1 NO-GO.

## Writer/verifier environment readiness planning checkpoint — 2026-12-17

[writer and verifier environment readiness planning](evidence/P0/writer-verifier-environment-readiness-planning.md): owner accepted the direction and staged authorization, not execution. Owner accepted the isolated local architecture direction, sequential D16 writer/test writer/verifier/distinct reviewer/orchestrator handoff, six distinct authorization stages and four plan adjustments (owner-private path preferred without default sudo; namespace/runtime/browser feasibility first; synthetic proof before private V1 enters a profile; inventory existing offline artifacts first). Exact-file slot enforcement, including atomic editor replacement, must be tested later on synthetic twins and fail closed. No final root, profile, verifier/browser, input transfer, permissions, or implementation approval. Next Authorization 1 — read-only host capability preflight; actual preparation and subsequent stages require separate authority. No change to exact candidate decisions, 94 parent fixture specifications, full P1 exit or later gates. P0 IN PROGRESS; P1 NO-GO.
