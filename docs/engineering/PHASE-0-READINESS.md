# Phase 0 readiness and evidence-first execution

Practical entrypoint for the single selected Claude Code, Codex or Antigravity session. D16: read [multi-runtime](MULTI-RUNTIME.md), [continuity](AGENT-CONTINUITY.md), [compatibility](RUNTIME-COMPATIBILITY.md), [security](RUNTIME-SECURITY.md), [skill governance](SKILL-GOVERNANCE.md) and [current readiness](ENVIRONMENT-READINESS.md); reconcile the progress records and actual checkout before starting. Do not repeat completed audits blindly. Canonical rules: [AGENTS](../../AGENTS.md), [operating standard](OPERATING-STANDARD.md), [roles](ROLE-CATALOG.md), [quality gates](QUALITY-GATES.md), [verification](VERIFICATION.md), [templates](TASK-TEMPLATES.md). This runbook does not replace them. Scope is discovery and documentation only until the owner authorizes implementation. Do not install packages, change settings, mutate product source or remote systems, or call live upstreams without appropriate approval. Execute read-only work first, ask for missing inputs before affected changes.

## 1. Local preflight

In the V2 working directory inspect:
```bash
git status --short --branch
git branch --show-current
git rev-parse HEAD
git log -1 --oneline
node --version
pnpm --version
claude --version
codex --version
agy --version
```
Use only commands available locally; report missing commands, not guessed output. Confirm repository identity and the separate V1 checkout path with the owner; read V1 HEAD/status, pinned SHA `0119642e3c4da48b7f4e1b81aa97252e3e4db06d` and compare current/production references. V2 code baseline `54bd40459e6d060cdc76ddc65f9483d547e752c2` is not the same as current docs HEAD; capture both. Never silently change baseline after tests. No V1 edits. If checkout/clone/dependencies/environment is missing, request approval, use isolated worktree, preserve user files. Check actual .nvmrc/packageManager per repository. V2 inspected .nvmrc 26.14.0, pnpm@12.25.1; not an instruction to upgrade the environment. Never print secrets, auth tokens, full env or private config. No reset, clean, or checkout over changes.

## 2. Agent and capability smoke tests

Read AGENTS.md, current task, decisions and mandatory core contracts; load task-relevant specialist docs by role. Verify effective global/project/nested instructions, managed policies, duplicate role names and permissions; do not overwrite user/global config. Codex default combined instruction size limit is documented as 32 KiB (local configuration can differ). Measure the actual current AGENTS.md and total loaded bytes; earlier sizes are historical. Put hard rules first, explicitly read linked documents, verify no truncation/override; after compaction or resumed session reread current task, source SHAs, decisions and rules. Claude imports AGENTS.md through CLAUDE.md; verify actual import and adapter discovery. Sources: [Codex instructions](https://developers.openai.com/codex/guides/agents-md), [Codex subagents](https://developers.openai.com/codex/subagents), [Claude subagents](https://code.claude.com/docs/en/sub-agents). Check installed-version syntax. Use actual runtime discovery/help (for example Claude /agents, /mcp, /doctor if supported), record relevant tools/skills/plugins and names/versions. Do not reveal secrets or install anything.

Confirm the 17 canonical role IDs, actual discovery or safe manual fallback in the selected runtime, shared entrypoint, intended read-only vs writer permissions, actual effective sandbox and MCP write capability. Claude/Codex native researcher smoke already reported; agy project-native schema unverified. Do not claim native parity or require all three active concurrently. Read-only reviewers must use safe parent mode and actual read-only operations; Claude parent modes can override plan mode, Codex/MCP permissions may differ. Do not use bypass/auto-approval to force roles to work. Validate in disposable workspace without real data, remote write or destructive commands. If read-only cannot be assured, do not delegate with that capability; use constrained manual review and mark limitation. Start small read-only smoke tests for researcher and financial-data-reviewer (locate a file, identify shared rules, return evidence/unknown), plus controlled test role dry run if permitted. A synthetic missing-unit request should produce BLOCKED + owner question, not guessed value; a reviewer must not implement the fix. Use only relevant roles, not all 17 for each task. Record actual results; text config validation is not runtime proof.

Before affected work, resolve ENV-R01–R09 as applicable; verify pinned Node/pnpm under approved conditions, V1 isolation, skill provenance and hooks/privacy. D16 handoff drill and actual tool/role smoke are evidence, not a product gate pass. Current audit records are partial; do not execute product changes to test permissions.

## 3. Baseline verification

Inspect package scripts and environment requirements before running. Authorized dependency install uses repository pinned manager/frozen lockfile; no upgrade or lockfile edits. Use copied local .env.example only when needed and approved, no live secrets or production telemetry. Baseline tests/build may create generated files: use authorized disposable worktree and capture status before/after. Never edit V1 tracked files. Read exit codes/output/warnings; stop servers started. Do not assume a failed tool is a failed product test.

V2 scripts observed: `pnpm lint`, `pnpm format:check`, `pnpm type-check`, `pnpm test`, `pnpm verify` (check + build), `pnpm test:coverage`, `pnpm build-storybook`, `pnpm build`, `pnpm start` (standalone script). Run according to authorized scope; V2 demo health route is baseline only. Use approved fixture server for integration; no accidental production ads/GA/upstream traffic. V1 `pnpm verify` includes typechecks/lint/test, not build or specialized checks. Inspect V1 build generation/prerender and network behavior before execution. Use controlled fixtures, no production load.

### Preserve V1 verification knowledge (18 specialized scripts)

Pinned V1 package.json and scripts tree were inspected. Map each to V2 behavior and gates. Do not blindly execute Vite-specific scripts against Next.js or drop them because framework changed.

| V1 commands (pnpm run ...) | V2 mandatory equivalent / evidence | Gate |
|---|---|---|
| verify:home, verify:landing, verify:features | Home content and core feature journeys, correct links/actions | G02/G05/G06/G09 |
| verify:stock-seo, verify:schema, verify:semantics | raw HTML full URL manifest, structured data and native semantics | G05/G06 |
| verify:glossary, verify:sectors | content parity, slug/status, filters/navigation, links | G02/G05/G09 |
| verify:market-filters | exchange/signal/sector/search/screener/sort and snapshot accuracy | G02/G03/G09 |
| verify:a11y, verify:a11y-interactions | accessibility scan + keyboard/touch/focus/manual | G06/G09 |
| verify:text-fit, verify:overflow | real browser responsive and translation layout | G06 |
| verify:bundle, verify:home-lazy | bundle split, initial transfer and deferred sections | G07 |
| verify:hydration, verify:nav | SSR/hydration, locale/deep link/navigation, no console warnings | G01/G05/G06/G09 |
| verify:crash | failure isolation, upstream invalid/timeout, recovery | G04/G09 |

Also inventory V1 `seo:audit`, `validate:symbols`, sitemap/static generators and all financial conformance/differential tests. Compare each script's actual assertion, not just name; list retained, rewritten or approved inapplicable assertion with test ID and evidence. Do not mark equivalent before implemented/executed. These scripts are legacy checks, not a claim they pass today.

## 4. Evidence register and required Phase 0 deliverables

Use [TASK-TEMPLATES](TASK-TEMPLATES.md) and maintain a single traceable register. Suggested owner-approved private location `docs/migration/evidence/P0/` for sanitized manifests/reports; large raw artifacts stay in an approved local/private CI location and are referenced by path/hash. No credentials, private portfolio data, unlicensed payloads or enormous binaries. No empty placeholders marked verified. Artifact names below are proposed, not existing files.

| Artifact | Required content | Acceptance |
|---|---|---|
| environment | repo/branch/SHA, tool/versions, permissions, install/build scope, commands | repeatable, gaps explicit |
| requirements | every F ID expanded to interactions/edge cases, locale/route/source refs | all in-scope features mapped, unknowns linked to decisions |
| url-manifest | source V1 exact URLs, canonical/alternates/status/indexability, target/redirect, source SHA | exact set diff, no silent loss; 1,370 locs at pinned sitemap, 685 each locale; compare confirmed production baseline separately |
| financial-dictionary | every consumed/derived/exported field, source, unit/scale/precision, timestamps, null/stale/adjustment, independent expected value | source evidence, no guessed semantics, unresolved fields BLOCKED |
| api-contracts | methods, params, response/status, validation/cache/failure/rights/consumer mapping | each endpoint documented and test scenario mapped |
| storage-contracts | key/version/schema/units, migration/rollback, denied/corrupt storage | no lost user data; explicit migration fixture/test plan |
| component-and-style-inventory | actual V2 components/tokens/stories/variants; V1 behavior; reuse/adapt/new and semantic tags | no duplicate library, both themes/locales, font decision open |
| verification-map | existing scripts/tests and all 18 legacy checks mapped to V2 assertions; risk/gate/test IDs | no dropped checks, exact baseline outputs or blockers |
| tool-and-role-inventory | installed runtime discovery, relevant MCP/skills/plugins, permission/role smoke | actual results or safe fallback, not an installation claim |
| baseline-results | V1/V2 commands + exit/test counts, raw HTML and browser/performance evidence if authorized, environment/fixture refs | no unrun check called PASS, no fabricated field metrics |
| decision-log | missing provider/data/hosting/tool/font facts; owner questions and impact | only affected scope blocked, no decision inferred |
| gate-and-review-report | G00–G10 applicability, P0 evidence, independent findings, blockers/next scope | SHA-bound, reviewer separate, owner GO/NO-GO |

## 5. Decision gate

P0 discovery report completion means inventory and evidence records exist, gaps/questions and actual statuses are explicit. It is not P0 implementation readiness. GO to P1 requires independent sequential review of actual records by a distinct reviewer (any available runtime, no fixed assignment), approved P1 scope, available required tools/environment, resolved material decisions for that scope (including D01-F before font selection), verified prerequisites or owner-approved noncritical scope exclusions; never permit known wrong data or failed mandatory gates. Later-phase unknowns may remain open and block only dependent tasks, not unrelated safe work. Do not start affected P2/P3 implementation without verified provider/field/precision contracts and fixture strategy. Full release requires all applicable release gates and actual tests, not a completed document. If required evidence cannot run, report BLOCKED/NOT RUN, ask for access/approval and stop affected work. Use [automation plan](AUTOMATION-PLAN.md) to build enforcement early once authorized.

No product source, CI, dependencies, deployment, permission or actual tool installation is changed by this runbook.

## D14/D15 additional readiness checks

Inventory actual current route modules and SEO helpers, exact source registry sets and stable identity data; verify `[locale]` parent params and plan one child template per entity kind. Map V1 prerender/SEO assertions to native Next runtime acceptance, not copying shell generators. Record rendering mode, cache strategy, early invalid-route status plan, build network budget and local/prod-like verification. Inventory Lovable paths/imports/runtime endpoints/dependencies/lockfile/editor auth, direct vs Lovable AI report contracts, external MCP consumers and any other Supabase usage. Classify EXCLUDE / REPLACE CONTRACT / PRESERVE INDEPENDENT / BLOCKED. D15 approved exclusion of Lovable implementation; D05 provider/model/quota and D06 external contracts/PWA remain owner questions. See [dynamic SEO](../seo/DYNAMIC-SEO-ARCHITECTURE.md) and [legacy exclusions](../migration/LEGACY-EXCLUSIONS.md). If work already exists locally, use its actual HEAD and completed evidence rather than assuming GitHub boilerplate reflects it; preserve uncommitted changes.

## Consolidated evidence checkpoint — 2026-12-16

The [final Phase 0 readiness and decision review](../migration/evidence/P0/final-phase-0-readiness-and-decision-review.md) records all required evidence categories with dispositions, 22 F IDs, 94 proposed risk/fixture specifications, 18 separate V1 mappings, the exact static URL baseline, runtime and gate blockers and a proposed phase-specific decision agenda. The checkpoint is READY FOR OWNER REVIEW, not P0 closure. Next scoped action: distinct sequential read-only evidence review at the exact merged revision after author/workers stop; record reviewer identity, boundaries, findings and dispositions. No approval of writer scope or P1 follows from the documentation merge. Do not rerun discovery wholesale; reproduce risk-critical evidence and mark missing evidence BLOCKED/NOT RUN. Existing required prerequisites and owner GO remain.

## Independent sequential review checkpoint — 2026-12-17

[Review evidence](../migration/evidence/P0/independent-sequential-review.md) records reviewer-only ISR-01/02 PASS under owner-attested sequential handoff, effective session diagnostics and verified read-only shell; ISR-03–06 BLOCKED, ISR-07 PARTIAL, ISR-08 scoped revision/CI attribution PASS through separate delivery checks. Preserve all 22/94/18/1,370 baselines; 16 reported synthetic assertions are not 94 executed fixtures. Next scoped read-only findings disposition and owner decision resolution with exact proposed slice and deferred variants; G00 closure and applicable implementation gates remain blocked/unrun. Future writer/verifier boundaries need separate verification and explicit scope; no P0 closure, P1 authorization or new tools from this checkpoint.

## Findings disposition and next readiness planning — 2026-12-17

[findings disposition and owner decision resolution](../migration/evidence/P0/findings-disposition-and-owner-decision-resolution.md) contains the candidate-only contract, partial/deferred assertions, gate/decision dependency matrix and closure checklist. Owner accepted the ISR-01–ISR-08 classification and bounded Foundation Slice 01 direction, not the exact routing/rendering/privacy policy, file allowlist, test profile, production change, implementation or P0 closure. Every OPEN/PARTIAL decision retains its status. ISR-01/02 and ISR-08 PASS only for their recorded reviewer/attribution scopes; ISR-03/07 need accepted exact assertions and gap dispositions before closure, ISR-04/05/06 remain blocking for affected later scope. All 94 application fixtures NOT RUN. Later-scope decisions remain binding on affected work; no requirement to execute unrelated product fixtures before a bounded candidate can be considered. Plan the named disposable writer and verifier profiles, immutable V1 reference, exact writable and forbidden paths, offline pinned toolchain/dependency inputs, loopback-only browser/HTTP and egress boundaries, redacted evidence location, synthetic allow/deny controls, handoff and reviewer separation, and approval/stop conditions against D11/D16, MR-02/03/05/06 and applicable ENV-R01–R09/SPD-07. Return a proposed authorization/preflight contract and unresolved owner questions only. Do not create worktrees, run write probes/builds/browser, change permissions/config/tools or installs, access real data/credentials, call live providers, deploy, implement, or close P0 without separate authorization. P0 closure, environment execution and P1 implementation each require separate owner authorization.

## Writer/verifier environment planning checkpoint — 2026-12-17

[writer and verifier environment readiness planning](../migration/evidence/P0/writer-verifier-environment-readiness-planning.md) records the proposed isolated profiles, per-boundary positive/negative controls, offline baseline and evidence/handoff contract. Owner accepted the isolated local architecture direction, sequential D16 writer/test writer/verifier/distinct reviewer/orchestrator handoff, six distinct authorization stages and four plan adjustments (owner-private path preferred without default sudo; namespace/runtime/browser feasibility first; synthetic proof before private V1 enters a profile; inventory existing offline artifacts first). Exact-file slot enforcement, including atomic editor replacement, must be tested later on synthetic twins and fail closed. No final root, profile, verifier/browser, input transfer, permissions, or implementation approval. Next Authorization 1 — read-only host capability preflight. Perform only read-only host capability inventory: reconcile exact pins/clean status and previous worker inactivity; inspect available namespace/isolation CLI paths and installed versions, kernel namespace configuration and security-policy metadata, filesystem flags, disk/memory capacity, proposed owner-private root feasibility, installed pinned Node/pnpm/dependency layout and offline store/native binary/platform compatibility metadata, approved candidate browser availability/version metadata, and model/tool boundary assumptions. Do not invoke unshare/bwrap to create namespaces even for a probe, create a directory/export/copy, start a browser/server, perform active egress or write probes, inspect credentials/private browser data, install/fetch packages, change permissions/mounts/policies/settings, or execute product checks. Return observed versus unknown prerequisites, minimal recommended architecture/fallback, exact preparation-only scope and owner questions. Actual environment preparation requires separate explicit authorization; no subsequent authorization implied. Actual environment preparation, synthetic probes, pinned baseline verification, distinct independent readiness review, explicit P0 closure and separate Foundation Slice 01 GO remain six separately authorized stages; the current limited preflight is not an execution approval. No full F14/F19 or P1 gate credit.
