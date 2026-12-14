# Risk-based quality gates and release blockers

Gate status: PASS / FAIL / BLOCKED / NOT RUN / N/A. N/A requires a specific reason tied to unchanged boundaries and independent review; no N/A for required release gates. Pass requires reproducible evidence from the reviewed SHA and relevant environment. Docs-only work uses G00 and applicable agent config checks; no claim about application runtime. All gates apply to release, with genuinely irrelevant checks identified (e.g. feature-specific interactions). SEO is top acquisition priority but cannot override financial correctness, security, functionality or trust.

| Gate | Trigger / evidence | Accountable specialist | Pass / stop |
|---|---|---|---|
| G00 Scope and docs | task contract, role assignment, decisions, links, source/version references | orchestrator + independent reviewer | no conflicting rules, unresolved affected input or unauthorized scope |
| G01 Architecture | RSC/client boundary, dependency/import graph, source conventions, BFF direct service, reuse | architect | no unapproved architecture, duplicate engine, client secrets or invalid boundary |
| G02 Feature parity | V1 interaction manifest, deterministic expected, V2 tests and browser journeys | business analyst + QA | 100% approved scope VERIFIED; report approved removals separately; no lost functionality/data |
| G03 Financial accuracy | field dictionary, provenance, exact decimals and ticks, independent oracle, seeded differential, cross-surface, null/edge cases | financial-data-reviewer | zero incorrect monetary/tick/code results, no unapproved tolerance or unknown critical semantics |
| G04 API/data | contract/schema/status, retries/timeouts/cache/ETag, stale/partial/missing, storage/rollback | server engineer + QA | no invalid/fabricated data, secret leakage, duplicate calls, destructive migration or unbounded workload |
| G05 SEO | full route manifest crawl in prod-mode controlled environment, raw HTML, status, canonicals/hreflang, sitemap, robots, schema, links | SEO engineer + reviewer | 100% approved URL mapping, no critical indexability/soft404/duplicate canonical/false content, no private routes indexed |
| G06 UI/UX/a11y | existing components/tokens, stories, actual DOM, both themes/locales, real browser, keyboard/zoom/reduced motion | designer + browser verifier + user advocate | no unresolved major flow, overflow, semantic, contrast, focus or misleading financial display defect |
| G07 Performance | measured V1/V2 baseline, cold/warm route builds, network/JS/CPU/memory, concurrency/caching | performance engineer | meets approved budgets, no unexplained regression; targets in PERFORMANCE.md not fabricated measurements |
| G08 Security/privacy | threat model, SSRF/XSS, secret/client build, abuse, dependency/consent/license review | security reviewer | no critical/high exploitable issue, unauthorized data transfer, secret or privacy violation |
| G09 Regression/dev | actual pnpm verify, relevant tests, coverage risk, Storybook, E2E, production build, CI and browser console | QA engineer + independent reviewer | all mandatory pass, no unapproved skipped tests/warnings/errors; no test weakening |
| G10 Release/reliability | staging, rollout/rollback, previous deploy and storage compatibility, production-mode smoke, monitoring | release engineer + owner | owner go/no-go, no unrun mandatory gate; rollback and monitoring ready |

## Gate applicability and enforcement

A specification is not an executable gate. See [automation plan](AUTOMATION-PLAN.md) for current CI vs proposed enforcement and [Phase 0 readiness](PHASE-0-READINESS.md) for prerequisites. Discovery can end with a truthful BLOCKED report; implementation GO requires applicable prerequisite gates/decisions, and release GO requires all applicable release gates. Do not mark future runtime checks PASS just because docs or proposed tests exist. Field CWV requires observed traffic and is distinct from the pre-release lab gate; no field data means record the limitation and monitoring obligation, not fabricate a value. A hard failed release gate remains NO-GO. For changes spanning phases, require risk-specific checks early, not only at P8/P9.

## Risk classes (combine checks, do not choose only one)

- DOC: docs/instructions/roles → G00; validate local links, role ID mapping and syntax/discovery as applicable.
- UI: visuals, components, layout, translations → G00 G01 G06 G09; G05 for public markup/content and G07 if loading/bundle affected.
- BEHAVIOR: state, routing, forms, storage → G00 G01 G02 G04 G06 G09; G05 for public routes; G03 if financial.
- FINANCIAL: any price, ratio, formula, rounding, verdict, portfolio, chart data, AI facts → G00 G01 G02 G03 G04 G09 plus G05/G06/G07/G08 where relevant.
- SERVER: providers/cache/BFF/AI/network → G00 G01 G03 when financial G04 G07 G08 G09, G05 for indexed content impact.
- SEO: routing, metadata, HTML, content, sitemap, deployment → G00 G01 G05 G06 G07 G09; G03 for finance content.
- RELEASE: all applicable gates, G10, independent review and owner authorization.

## Severity and blockers

Critical (P0): any known incorrect financial result or materially misleading price/signal/source, corruption/loss of user data, exposed credential/critical exploit, widespread broken core function or accidental production deindexing, blocked production rollback. High (P1): major functionality/regression, wrong canonical/404/indexability for affected template, unbounded provider abuse, serious a11y/access failure, major performance or privacy issue. Medium (P2): localized noncritical defect, maintainability or UX issue with measurable impact. Low (P3): minor refinement. Assign based on actual impact; do not downgrade to merge. Unresolved P0/P1, any wrong financial value, failed/blocked/not-run mandatory gate or unapproved material unknown is NO-GO. Owner can accept documented noncritical residual risk or change scope, but not declare false correctness or fake pass.

Targets: exact money and discrete signal/tick outputs; 100% approved feature/URL parity; zero console/hydration/build/lint errors and actionable warnings; field p75 LCP <=2.5s, INP <=200ms, CLS <=0.1; lab Lighthouse mobile Performance >=90, SEO 100, Accessibility/Best Practices >=95 targets as applicable. Establish reproducible baseline and obtain D09 budget/tolerance approval; no score alone substitutes for real usability, correctness or field evidence. No automatic pass if field data unavailable; distinguish pre-release lab gate and post-release field tracking. Require no unauthorized performance regression and record limitations.

Every gate output includes gate ID, applicability, commit/build/config, commands, raw result/exit/count, artifact/reference, finding severity, independent reviewer, status and unresolved questions. See TASK-TEMPLATES.md. Release checklist cannot be completed by one agent asserting confidence.

D14/D15 gate extension: G01/G05 enforce native shared dynamic route/registry/metadata contract and no Vite shell-generation dependency; G03/G04/G08 require non-Lovable validated AI report path and verified data/freshness; G08/G09 check forbidden Lovable runtime, dependencies, auth bridge, config and network; G02 distinguishes approved implementation exclusions from unapproved product feature/consumer removals; G07 measures build fanout/caching. See [Dynamic SEO](../seo/DYNAMIC-SEO-ARCHITECTURE.md) and [Legacy exclusions](../migration/LEGACY-EXCLUSIONS.md). A textual mention of an excluded dependency in evidence/tests is not a runtime violation. Do not declare a new automated guard PASS until implemented and executed at reviewed SHA.
