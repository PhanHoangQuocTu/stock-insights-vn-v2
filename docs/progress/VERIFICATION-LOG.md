# Verification evidence register

Initial sanitized entries, 2026-12-14. Append new evidence or superseding/stale status; never overwrite failed checks. No credentials, user account paths or private data. See [templates](../engineering/TASK-TEMPLATES.md) and [quality gates](../engineering/QUALITY-GATES.md). Evidence below is historical and scoped; PASS does not roll forward automatically.

| ID | Revision / environment | Evidence | Status and limitation |
| --- | --- | --- | --- |
| VFY-001 | V2 main 9c80bca60c222e9ea6e4a4fc6d98fa5897098e00 | GitHub [CI run 49211063903](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49211063903); Quality and builds + Docker image conclusions success | PASS for those jobs at that revision; raw local commands not independently rerun |
| VFY-002 | pinned V1 and pre-D16 V2 main; CodeGraph 1.6.7 | owner CLI reports: explicit projectPath exact-symbol queries/source cross-check in Claude, Codex, agy; see ENV-04/05 | PASS sample; not comprehensive graph or product verification |
| VFY-003 | Claude 2.1.346 | 17 IDs, native researcher, source reads; ENV-06 | PARTIAL audit (not a gate pass); tool isolation and full context gaps |
| VFY-004 | Codex 0.177.4 | 17 TOMLs parsed, native researcher with managed ro/never policy, source calls cross-checked; ENV-07 | PARTIAL audit; effective host toggle/external tool gaps |
| VFY-005 | agy 1.5.30 | AGENTS.md load, graph sample, plan UI, external report created; ENV-08 | PARTIAL audit; no-write constraint failed; sandbox/permissions unresolved |
| VFY-006 | local skill/hook/toolchain state | ENV-09 through ENV-12 | BLOCKED affected execution; no full integrity, privacy or pinned environment validation |
| VFY-007 | Step 11 PR | static docs review / CI / independent review at actual PR head | NOT RUN in initial snapshot; inspect PR checks and record actual evidence after execution |
| VFY-008 | Product migration gates G00–G10 | P0 evidence and applicable builds/tests/browser/financial/SEO/security evidence | NOT RUN for product migration; prior baseline CI is not migration certification |

For each new check record task, gate, applicability, exact SHA plus dirty diff/fixture/config/environment versions, command, exit code, counts/warnings, artifact reference/hash, writer/verifier/reviewer, findings and status (PASS/FAIL/BLOCKED/NOT RUN/N/A with justification). An audit summary's PARTIAL is not a gate status; classify mandatory missing evidence as BLOCKED/NOT RUN. [Full readiness snapshot](../engineering/ENVIRONMENT-READINESS.md).

## Superseding checkpoint entries — 2026-12-14 (Asia/Bangkok)

Owner-provided local results are not independent re-execution by checkpoint author. Local checks are historical and session-specific. Actual checkpoint revision/CI must be resolved after merge. No local credentials, raw transcripts, or account paths retained.

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-009 | MR-01; V2 main 499758820b07bf7396e494fefd3b2d059eb1c033 | PR #2 merged; GitHub [CI 49226263285](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49226263285) completed success, head matched; both remote main refs checked (V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d). | PASS for baseline CI/remote refs at observation; supersedes initial VFY-007 missing merge evidence only; no independent product review. |
| VFY-010 | MR-02; owner local Claude 2.1.346 diagnostic sessions | Global metadata: Claude 142 allow rules, hooks PreToolUse/UserPromptSubmit; Codex three hook events, agy 15 allow rules, Claude Mem string detected in Claude/agy config. CLI session disableAllHooks/useAutoModeDuringPlan settings: UI reported 14 hooks off and Auto Mode disabled. | PASS for reported toggle UI in that session only; effective full permissions/privacy unknown; no global edits authorized by checkpoint. |
| VFY-011 | MR-02; Ubuntu 26.04.1, kernel 7.0.0-48, bwrap 0.11.1, socat present | Claude strict sandbox diagnostic Bash failed before execution (apply-seccomp /proc/self/setgroups permission denied); /doctor incomplete, Easel plugin MCP remained. User namespace restriction 1, bwrap-userns-restrict exists; basic bwrap profile test succeeded (bwrap//&unpriv_bwrap enforce); journal showed unpriv_bwrap sys_admin denial. | FAIL native Claude sandbox startup, BLOCKED shell verification; related AppArmor evidence not conclusive root-cause proof. No bypass/global weakening. |
| VFY-012 | MR-02 ENV-R01; pinned V1 and V2 discovery base | Owner `mount -o bind,ro` on V1, nested .codegraph bind remounted rw,nosuid,nodev,noexec after checking not tracked; V1 HEAD pin and short status clean; V2 rw. O_PATH/fdinfo mnt_id mapped to /proc/self/mountinfo: 6/6 PASS (V1 root/.git/src ro, .codegraph/database rw with flags, V2 root rw). | PASS for actual named path mount flags at observation, not comprehensive runtime isolation; temporary mount, recheck after reboot; no write probes; privileged/alternate paths not covered. |
| VFY-013 | MR-02/MR-06; CodeGraph 1.6.7 previously observed | V1 `codegraph status` initially exit 1 SQLITE_CANTOPEN after RO mount; after ignored index RW exception exit 0, 473 files/6635 nodes/17748 edges/19.34 MB WAL, up to date. V2 exit 0, 336/3860/8136/11.37 MB WAL, up to date. | PASS for CLI status compatibility after remediation; prior failure retained; MCP use and graph exclusions/nested index cleanup not verified. |
| VFY-014 | P0-DISCOVERY; V1 pin, V2 4997588, Claude safe/plan read-only session | Agent reported 13 preparation docs and selected sources, inventory/gaps/criteria; Write/ExitPlanMode unavailable, no persisted file or edits reported. See [requirements](../migration/evidence/P0/requirements.md). | NOT RUN product verification; partial inventory only; missing contracts, shell/browser/tests/live API, independent review and post-pass local diff. |
| VFY-015 | P0 static checkpoint review; exact pinned remote trees and source | Checkpoint author fetched main refs and trees, V2 matrix/readiness/state/continuity; counted 17 tracked role Markdown files, checked glossary paths; parsed V1 sitemap 1370 unique URLs (685 per locale), checked selected Home, polling constants and Perspective excerpts. | PASS for named static checks only; full source/registry/manifest/financial/API verification NOT RUN. No independent product sign-off. |
| VFY-016 | MR-02–06/P0; owner scope selection | Claude selected first; Codex/agy hardening deferred. P0 pass 1 completed within read-only discovery scope, not all P0 acceptance. | BLOCKED affected writer/toolchain/skill gates; product gates NOT RUN or BLOCKED; no P1 authorization. |

Historical next verification (pass 1): inspect checkpoint PR diff/CI, confirm actual local checkout and inactive outgoing runtime, retain user changes, recheck mount and selected tool scope before any new work. Record exact current SHA/diff; do not infer later gate results from this log.

## Runtime and skill checkpoint — 2026-12-14 (Asia/Bangkok)

Owner local results are reported evidence; checkpoint author did not re-execute them. See [runtime/skills evidence](../migration/evidence/P0/runtime-skills.md) for scope, limitations, archive and digests.

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-017 | MR-01/P0; V2 main db367a5de1ac54c53bbacf6cad0f990ce3e234da | PR #3 merged; GitHub [CI 49230178985](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49230178985) completed success at matching head; remote V1 pin unchanged, both main refs fetched. | PASS for prior baseline CI and refs; not current PR CI or migration certification. |
| VFY-018 | MR-02/MR-05; Codex 0.177.4, V2 task base | Owner reported read-only/never, disabled integrations, shell V2/V1 index RO, IPv4/IPv6 TCP/UDP socket creation denied; native researcher checkpoint resume, canonical IDs 17, both CodeGraph definitions/source matches; 198 untracked files preserved. | PASS named terminal and resume sample; full host hooks/MCP/privacy and writer isolation BLOCKED. |
| VFY-019 | MR-02/MR-05; agy 1.5.30 | Owner isolated five global Claude Mem hooks with identical backup; disabled three plugins; terminal sandbox namespaces, seccomp, lo-only, V2 RO/V1 hidden; host read_file outside terminal boundary; V1 pin via host read, graph source matches both, manual canonical researcher resumed. | PASS scoped terminal/graph/handoff; V1 status NOT RUN, native project roles unavailable; host registry command failed RO installation_id; host write/privacy BLOCKED. |
| VFY-020 | MR-02; agy fresh session | Initial memory context/empty server declaration and refreshed schema directory; owner removed exact GEMINI.md context block with backup, other instructions and shared rule preserved. New agent self-report: context absent, server header present, no enumerated tools or hook payload, CodeGraph available, three plugins absent. | PASS observed context/tool inventory only; active host registry, generic dispatch and actual data flow UNKNOWN; no egress inferred. |
| VFY-021 | MR-03; Codex read-only, owner report 15:53 ICT | Four native specialist reviews, 10 bundles/197 skill files + lock, 198 paths/content unchanged, no tracked edits; aggregate digest e0d2c98cefea20d773649bd5a0804d1e826881385f6c20a75d14ace0f4210d19; three lock entries; static risk findings and duplicate comparisons. | PASS static audit; FAIL noted license/reference/compatibility checks; no upstream equality except independently checked samples, execution/discovery/token metrics NOT RUN. |
| VFY-022 | MR-03; owner archive around 16:00 ICT | Pre/post archive verified 198 files, digest matched, original paths absent, global skills unchanged; manifest archive mr03-xm6o6f2l; git status --short empty. | PASS reversible archive, owner-provided; no global disablement or future restore authorized. |
| VFY-023 | MR-03/D11; pinned upstream and owner hash check | Connector verified Vercel wrapper commit/blob, matching bundled and independent web guidelines blob 3eb3a212b7b89493922ea418489d4c6f67ae8bd5, pinned MIT LICENSE b3575a3c1358eac4b9ee36a4c851872d81417760; owner local wrapper/blob/raw guideline SHA-256 matched. See [provenance](../engineering/references/web-interface-guidelines/README.md). | PASS named blob integrity and upstream reference license; separate wrapper license unestablished, no wrapper admitted. Other candidates BLOCKED admission. |
| VFY-024 | MR-03/MR-04; owner approval and local check | Owner approved portfolio/checkpoint; offline reference only, remaining evaluation candidates; node_modules/next/dist/docs not found. | APPROVED scoped documentation/reference (not a gate PASS); MR-04 exact versions/dependencies and MR-03 discovery/independent review BLOCKED/NOT RUN. |

Next verification: review this checkpoint PR diff, pinned vendored blobs and actual CI; independent sequential review, owner merge authorization and local reconciliation pending. Before local work confirm inactive outgoing runtime, actual HEAD/diff/ownership, mount and effective selected-runtime scope. Product gates remain NOT RUN/BLOCKED; no phase promotion.


## Verified PR #4 and P0 URL evidence — 2026-12-14

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-025 | MR-03; PR #4 head 01af5f7c74381c7c50e9a25b4ac4c6713a6a804c | [PR CI 49251194984](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49251194984) success, quality/builds and Docker jobs success; frozen install, verify, coverage, Storybook success; static review 10 docs paths, 51 relative destinations, previous evidence rows retained, exact vendored upstream blobs. Owner delegated merge; merged at dec73aaa356e9ab65b380d0bb7890fccceb3f9c0, tree 1532ee9ea4f7270c8b7fbca77c075389605ec0f8 unchanged from reviewed PR; [main CI 49251768791](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49251768791) completed success at exact merge SHA. V1 pin unchanged. | PASS scoped documentation and CI; not independent remediation/product review. |
| VFY-026 | P0/G05; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d | [Static manifest](../migration/evidence/P0/url-manifest.md): 1370 unique URLs, 685 pairs, exact source/rewrite set equality, 4110 alternate entries match, 15 historic removed symbols excluded; PIT missing name, BCG/PIT/VE8 missing floor. | PASS pinned static evidence; product HTTP/HTML, production/index baseline and independent review NOT RUN/BLOCKED. |
| VFY-027 | MR-04; V2 dec73aaa356e9ab65b380d0bb7890fccceb3f9c0 | .nvmrc 26.14.0, packageManager pnpm@12.25.1, CI uses pins and Docker defaults aligned; PR/main CI completed success. | PASS static pin alignment and observed CI; exact runner/local version output not independently measured; local MR-04 incomplete. |

Scoped PR delegation recorded in [decisions](../migration/DECISIONS.md); no mandatory product gate or independent review waived.

## P0 verification mapping — 2026-12-14

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-028 | P0 URL evidence; PR #5 head 50884e27781cdd490d7fe49822e0778a03f78a68 | [CI 49253224780](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49253224780) completed success, quality/builds and Docker success; exact eight docs paths, 52 relative destinations, serialized TSV expansion matched 1370 pinned XML URL/date pairs. PR #5 merged at 4be614ebb2d003478eb8a377fa4d5b97b6d6095c, tree 068b84fd68456faa8d846c9d8422bac743e9fc44 identical to reviewed PR; V1 pin unchanged. | PASS scoped docs/CI and exact merge tree; main CI independently verify; not product G05. |
| VFY-029 | P0 verification mapping; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d | [Verification map](../migration/evidence/P0/verification-map.md): package manifest and principal assertion/exit excerpts of 18/18 specialized scripts inspected, immutable source blobs recorded; mapped checks and limitations to V2 risk gates. Semantic survey does not fail on findings, hydration preview skips stock H1, feature numeric filter checks P/E only against captured data. | PASS entrypoint/major assertion-group inventory; full helper/control-flow review and actual tests NOT RUN; product gates BLOCKED/NOT RUN. No independent product sign-off. |

Continue safe P0 source inventory without repeating completed samples. Read full referenced source/fixtures before implementing replacement tests. No phase promotion.

## P0 personal-data contract review — 2026-12-14

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-030 | P0 verification map; PR #6 head a522c1620a5a397eeca2f3704e28a01a3f8e0af2 | [CI 49254060615](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49254060615) completed success; 18/18 specialized script names and source blobs, 41 relative destinations checked; five docs paths. Merged at 517d08fff42bfac7007e62111453e97f8369cb98, tree ee0b5771ffa1e1da04278ed33500f6fd595d6861 identical to reviewed PR; V1 pin unchanged. [Previous main CI 49253795626](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49253795626) success at PR #5 merge. | PASS scoped docs and CI; current main CI separately verify; product verification and independent review remain pending. |
| VFY-031 | P0 storage discovery; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d | [Storage contracts](../migration/evidence/P0/storage-contracts.md): direct source review of six centralized personal keys, three identified preferences, CSV and old service worker. Eight static risk hypotheses S01–S08, including legacy resurrection, malformed rows, oversell clamp, stale price state, history validation, watchlist refresh and alert dedup/freshness. | PASS named source inventory; runtime reproduction, full key enumeration, data migration/rollback decisions and all product gates NOT RUN/BLOCKED. No real holdings accessed. |

Do not repair historical data or change storage/consent/financial rules without applicable approval and fixture evidence.

## P0 API and financial field discovery — 2026-12-14

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-032 | P0 storage evidence; PR #7 head cce1929fd87372871cbe9320f2e2192a64262a20 | [CI 49254843023](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49254843023) success, 5 docs paths, 44 relative and 24 pinned source-path destinations checked; PR merged at e9e62e84776b001e34582ed00306be8e63622cda, reviewed tree 309006cf49dfe067c43e901fa4a827c89c6390eb exact; [main CI 49262919570](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49262919570) success at matching SHA. Prior main CI 49254619754 success at PR #6 merge. V1 pin unchanged. | PASS scoped documentation and CI; runtime data migration and product gates NOT RUN. |
| VFY-033 | P0 API contract review; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d | [API contracts](../migration/evidence/P0/api-contracts.md): seven handler bodies, shared HTTP, selected upstream/board/cache/client/AI sources and V2 baseline; nine static risk cases A01–A09 including stale row classification, shared-process profile cache collision risk, invalid input, body deadline, cache identity and validation. | PASS named static inventory; no provider calls, reproduction, performance measurement, independent review or implementation. G04/G08 NOT RUN/BLOCKED. |
| VFY-034 | P0 financial fields; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d | [Financial dictionary](../migration/evidence/P0/financial-dictionary.md): observed stock x1000 scaling, index point handling and board metadata/derived fields; machine-compared handler and health code arrays exactly equal 19 unique codes, 16 unique scored metrics and three valuation fields; six-pillar source review. | PASS named source interpretation/set equality only; authoritative provider units/periods/rights, full technical indicator/portfolio dictionary and independent financial conformance NOT RUN/BLOCKED. |

No provider egress, no changed financial rules or product code. Continue remaining P0 evidence; P1 NO-GO.

## P0 financial-engine discovery — 2026-12-14

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-035 | P0 API and financial fields; PR #8 head 86da8f6327275fe67019c786f51ee3b6ec593f6a | [CI 49263806310](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49263806310) completed success, both jobs; six docs paths, 59 relative links and 42 V1/5 V2 pinned source destinations checked; merge 63f8c21df18fed537978e45e60542497ff1cac01, exact reviewed tree 29045a75760ef2000b8f66a1dde89af048afe7e5; V1 pin unchanged. Main CI not yet verified. | PASS scoped documentation/CI; no product certification. |
| VFY-036 | P0 financial engine; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d | [Financial engine](../migration/evidence/P0/financial-engine.md): 19 unique technical indicator names extracted from catalogue, 60 fixture root rows counted; canonical recommendation, scoring, decimal, trade-plan, backtest, money-flow and selected test source reviewed. Synthetic integer arithmetic using V1 hardcoded rates: gross gain 200000 VND, backtest-style net 196000, portfolio-style net 195500, difference 500. | PASS named static inventory and synthetic arithmetic; TypeScript execution, independent oracle, current exchange/tax/provider semantics and rights, helper completeness and financial gates NOT RUN/BLOCKED. No financial policy changed. |

Continue P0 discovery; independent review and all required owner decisions remain applicable. P1 NO-GO.

## P0 local baseline and legacy integration reconciliation — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-037 | PR #9 merge/main 2ae2dc68704e89b7c452073eefb98afd24685301 | [Main CI 49265907547](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49265907547) completed success, exact commit run query; main ref comparison identical. | PASS CI at base, no product gate certification. |
| VFY-038 | MR-02/04/05/06 local owner evidence, V1 pin and V2 PR #9 base | [Runtime checkpoint](../migration/evidence/P0/legacy-integrations.md#runtime-and-local-baseline-reconciliation): owner Node/pnpm pin, frozen install, Next docs, pnpm verify exit 0 (19 files/76 tests), Storybook exit 0, mount protection, strict three-root graphs and exact CLI samples; active Codex /status and /debug-config override evidence, local session MCP and role report. | PASS owner-reported scoped baseline and strict graph samples; sandbox pnpm store-lock fallback, full host hook/MCP/permissions, nested indexes and writer isolation unresolved; no repeated tests claimed by checkpoint reviewer. |
| VFY-039 | P0 legacy integration/AI contract; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d | [Legacy integration evidence](../migration/evidence/P0/legacy-integrations.md): local Codex reported static inventory/callers and two-root MCP source match; separately corroborated cache identities, stale fallback, provenance substitution, four MCP handlers/unit differences, preview client/types and SW cache deletion at pinned source. Risks L01–L06 and D05/D06 questions recorded. | PASS named static source samples; full independent repo-wide inventory, deployed consumer/provider evidence, dynamic fixtures and product gates NOT RUN/BLOCKED. |

Continue scoped read-only UI/component/style and storage discovery. No phase promotion or new provider decision.

## P0 component/style inventory and F14 clarification — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-040 | PR #10 merge/main 29549a0db7baecb70a9805e5d763167d55f38df9 | [Main CI 49721811796](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49721811796) success; exact head query and two jobs Quality and builds / Docker image success; remote V1 and V2 main refs match pins before documentation edit. | PASS scoped base CI and pin alignment; not product certification. |
| VFY-041 | P0 UI/component/style discovery; V1 pinned 0119642 and V2 29549a0db7baecb70a9805e5d763167d55f38df9 | [Inventory](../migration/evidence/P0/component-and-style-inventory.md): owner-provided local read-only Codex report with 86 production component modules / 61 primitive modules / 54 explicit client modules / 61 story files / 21 hooks, F01–F22 mapping, token and UX risk register. Direct reviewer source samples corroborate URL prefix, formatter defaults, news card, theme storage, Glossary index; both vendored WOFFs' Git blob IDs/size and Unicode cmap checked independently (FontTools 4.61.1); essential Vietnamese/currency coverage gaps. | PASS named static samples and documentation scope; full independent ledger recount, UI rendering, font comparison, accessibility, contrast, performance, financial fixtures and product gates NOT RUN/BLOCKED. |
| VFY-042 | Owner D08/F14 decision 2026-12-16 | [Decision](../migration/DECISIONS.md) and [feature matrix](../migration/FEATURE-MATRIX.md): grouped term browsing parity; defer new search to later enhancement; owner separately approved this docs PR, self-review, CI and conditional merge. | APPROVED scoped clarification only; other D08 decisions open; no product changes or phase promotion. |

Next: deep storage migration review, scoped read-only; do not repeat passing baseline audits or access real user records. P1 NO-GO.

## P0 deep storage checkpoint — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-043 | PR #11 merge/main 2dec9d0d39997c539aadb142927ca95156ace856 | [Main CI 49736467607](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49736467607) success, exact SHA run, Quality and builds and Docker image success; remote V1/V2 main refs identical to pins. Owner terminal reported V2 fast-forward and both working trees clean. | PASS scoped base CI and pin alignment; no product certification. |
| VFY-044 | P0 deep storage discovery; V1 pinned 0119642, V2 2dec9d0d39997c539aadb142927ca95156ace856 | [Deep review](../migration/evidence/P0/storage-migration-deep-review.md): local managed read-only report with inventory and 939 V1/563 V2 sampled lines (15/11 files) matched pinned Git blobs; S01–S08 and M01–M19; reviewer separately corroborated high-risk Git source branches (legacy fallback, stored BUY total, SELL clamp, price cache/time, watchlist refresh, alert eligibility/side effects, V2 hook/theme/session, worker/consent). Illustrative synthetic gross P&L +80 vs -120 for inconsistent stored basis (not code execution or fee semantics). | PASS named static samples and arithmetic only; inventory completeness independent recount, synthetic browser fixtures, actual rollback, cross-tab convergence, policy and product gates NOT RUN/BLOCKED. No actual personal storage accessed. |
| VFY-045 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): docs checkpoint and 19 proposed fixtures, self-review/CI/conditional merge, continue provider semantics and financial data verification; IndexedDB evaluation only. | APPROVED for docs and next read-only task; no dependency/storage implementation, consumer/provider/financial policy closure, live requests or phase promotion. |

Next: P0 provider semantics/rights, financial data verification and unresolved oracle evidence in a safe scoped read-only session; P1 NO-GO.

## P0 provider semantics and financial data checkpoint — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-046 | PR #12 merge/main 6947b0a34954818993d12a79fe9dbbae5dcb81ad | [Main CI 49741682603](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49741682603) completed success at exact commit, both Quality and builds and Docker image; remote V1/V2 main refs identical to pins, owner terminal fast-forward and clean trees. | PASS scoped base CI/pin alignment; not product certification. |
| VFY-047 | P0 provider semantics; V1 pinned 0119642, V2 6947b0a34954818993d12a79fe9dbbae5dcb81ad | [provider semantics and financial data verification](../migration/evidence/P0/provider-semantics-and-financial-data.md): local read-only report, nine files/520 sampled lines reported matched pinned blobs; provider/field lineage, 19 codes/16 scored metrics/six pillars, FSD-01–FSD-12; reviewer separately sampled V1 stock parser/fingerprint/board loader, ratio selector/reducer/engine, MCP quote, Backtest/Perspective/Detail/Compare/AI and ran standard-library synthetic arithmetic for FSD-01/02/04/07/08/09/12, exit 0. | PASS selected static source corroboration and synthetic arithmetic; broad inventory not independently reproduced, authoritative provider definitions/rights absent, all application fixture execution and independent product gates NOT RUN/BLOCKED. |
| VFY-048 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): documentation PR, FSD-01–FSD-12, self-review/CI/conditional merge, next read-only Independent Financial Oracle & Verification Architecture; provider/unit/rights/methodology decisions remain open. | APPROVED docs only; no provider requests, policy/financial change, implementation, dependency, gate waiver or Phase 1. |

Next: P0 independent financial oracle and verification architecture; no product implementation. P1 NO-GO.

## P0 independent financial oracle and verification architecture — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-049 | PR #13 merge/main be1f990f76515726bb6d66b03211f05959180d21 | [Main CI 49750437967](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49750437967) success at the exact base; both Quality and builds and Docker image success; remote V1/V2 match pins, owner terminal confirmed local sync. | PASS scoped base CI/pin alignment; not product certification. |
| VFY-050 | P0 oracle architecture; V1 pinned 0119642, V2 be1f990f76515726bb6d66b03211f05959180d21 | [independent financial oracle and verification architecture](../migration/evidence/P0/independent-financial-oracle-and-verification-architecture.md): owner local read-only report records 2,545 V1 and 182 V2 sampled lines matched pinned source (six terminal blank samples excluded), 37 standalone synthetic checks, 19 indicators, 19 ratios/16 scored metrics/six pillars; delivery reviewer separately checked the complete unique 57-ID set, selected pinned sources and exact synthetic examples (grid, costs, partial sale, Health, confidence, drawdown, selected indicator vectors), exit 0. | PASS named ID/source/arithmetic samples only; full oracle review, authoritative provider/market definitions, all application fixtures, independent product review and gates NOT RUN/BLOCKED. |
| VFY-051 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): documentation PR preserving all 57 IDs, self-review, CI and conditional merge, next scoped read-only SEO/SSR/dynamic routing review. | APPROVED docs only; methodology/provider semantics/fees/rounding/tick rules/tolerances remain open; no implementation or phase promotion. |

Next: P0 SEO, SSR & Dynamic Routing Deep Review. G00 incomplete; P1 NO-GO.

## P0 SEO, SSR and dynamic routing checkpoint — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-052 | PR #14 merge/main 632df47452145c7f55eed44f094ba7fc83590e5d | [Main CI 49759565360](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49759565360) success at exact SHA, Quality and builds and Docker image; merge tree identical to tested head, remote V1/V2 match pins, owner terminal confirmed clean sync. | PASS scoped base CI/pin alignment; not product certification. |
| VFY-053 | P0 SEO/SSR/dynamic routing; V1 pinned 0119642, V2 632df47452145c7f55eed44f094ba7fc83590e5d | [SEO, SSR and dynamic routing deep review](../migration/evidence/P0/seo-ssr-dynamic-routing-deep-review.md): owner local read-only report 2,061 V1/348 V2 lines matched pinned blobs in 34/12 files; delivery review separately parsed pinned XML/TSV/rewrite/entity inputs: 1,370 unique URLs, 685 pairs, 4,110 correct alternates and 1,370 date matches, zero missing/extra/duplicates, exact 624/33/19 rewrite sets, confirmed identity gaps and selected source risks; all 57 prior and 17 SEO IDs retained. | PASS static source/set samples only; installed framework internals attributed to local report; actual deployment, raw HTTP/browser, G05, performance, product/integrated fixtures and independent review NOT RUN/BLOCKED. |
| VFY-054 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): docs PR retaining 57 existing plus SEO-01–SEO-17, F09 parity, self-review/CI/conditional merge, next scoped Server Reliability, Caching & Performance Deep Review. | APPROVED docs only; no URL membership, rendering strategy, TTL, cache infrastructure, product implementation, gate waiver or phase promotion. |

Next: P0 Server Reliability, Caching & Performance Deep Review. P1 NO-GO.

## P0 server reliability, caching and performance checkpoint — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-055 | PR #15 merge/main b67e81b6693192229534d9dc8384a0a6d421fa7d | [Main CI 49766584560](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49766584560) success at exact SHA, both Quality and builds and Docker image; both remote refs identical to pins; owner terminal confirmed sync and clean trees. | PASS scoped base CI/pin alignment; not product certification. |
| VFY-056 | P0 reliability, cache and performance; V1 pinned 0119642, V2 b67e81b6693192229534d9dc8384a0a6d421fa7d | [server reliability, caching and performance deep review](../migration/evidence/P0/server-reliability-caching-performance-deep-review.md): owner local managed read-only report records 2,098 V1 and 464 V2 matched lines across 23/10 files, with pnpm read-only lock fallback and runtime limits. Delivery reviewer separately read pinned board/cache/company/browser paths, corroborated selected deadline/body, shape collision, waiter cancellation, repeat-probe and stale-as-live risks, corrected guarded last-good eviction/receipt distinction, computed 648/1,296 full cold-load requests and six index BFF requests, verified 57 + 17 + 6 distinct IDs. | PASS selected source and synthetic arithmetic/ID-set checks only. All application fixtures, performance/load/HTTP/browser, topology/provider/rights, full runtime containment and independent product review NOT RUN/BLOCKED. |
| VFY-057 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): docs PR keeping 74 prior and SRP-01–SRP-06, self-review/CI/conditional merge, proceed read-only Font, Design System & Accessibility Deep Review. | APPROVED docs only; rendering strategy/cache infra/TTL/freshness/retry/deadline/rate-limit/quota/SLO/performance budgets remain open; no implementation or phase promotion. |

Next: P0 Font, Design System & Accessibility Deep Review. D01-F final selection open. G00 incomplete; P1 NO-GO.

## P0 font, design system and accessibility checkpoint — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-058 | PR #16 merge/main a06fff97e20ce0fe917b9591a4b221627cf68d23 | [Main CI 49771234520](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49771234520) success at exact SHA, both Quality and builds and Docker image; remote refs identical to pins; owner terminal confirmed local sync and clean trees. | PASS scoped base CI/pin alignment; not product certification. |
| VFY-059 | P0 font, design system and accessibility; V1 pinned 0119642, V2 a06fff97e20ce0fe917b9591a4b221627cf68d23 | [font, design system and accessibility deep review](../migration/evidence/P0/font-design-system-accessibility-deep-review.md): local read-only report records 611 V1/433 V2 matched lines across 13/7 files, cache integrity and existing artifacts. Delivery self-review independently verified raw WOFF Git blob SHA/bytes, 645/648 actual cmap entries excluding U+FFFF terminal segment, 98/187 coverage for both, missing ₫, tnum/mono advances, calculated neutral contrast pairs and read selected formatter/theme/form/Storybook/V1 accessibility script risks; V1 package pins/imports verified, not candidate A cache files/original tarballs. 57 + 17 + 6 + 7 = 87 distinct proposed IDs. | PASS selected static source/binary/arithmetic/ID checks only. Local artifact provenance, actual fonts/shaping/contrast, browser/assistive technology/financial UI fixtures, lab/field performance and independent product review NOT RUN/BLOCKED. |
| VFY-060 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): docs PR keeping original 80 and FDA-01–FDA-07, self-review/CI/conditional merge, next read-only Security, Privacy & Deployment Readiness. | APPROVED docs only; D01-F OPEN, no final font pair/assets/palette/typography tokens/performance budgets, product change or phase promotion. |

Next: P0 Security, Privacy & Deployment Readiness. D01-F OPEN; G00 incomplete; P1 NO-GO.

## P0 security, privacy and deployment readiness checkpoint — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-061 | PR #17 merge/main 713982fa71b20d45ba2fc3f0bc4e50636c526af8 | [Main CI 49778141935](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49778141935) succeeded at exact base; Quality and builds and Docker image; remote refs identical to pins, owner terminal confirms local clean sync. | PASS scoped base CI/pin alignment; not product certification. |
| VFY-062 | P0 security/privacy/deployment; V1 pinned 0119642, V2 713982fa71b20d45ba2fc3f0bc4e50636c526af8 | [security, privacy and deployment readiness](../migration/evidence/P0/security-privacy-deployment-readiness.md): local read-only report records 25 sampled graph/source lines and visible terminal scope; delivery self-review separately checked selected pinned ingress/egress, demo API/error, config, content, consent, worker, build/CI/Docker and staging/health source and reconciled 69/69 V1 and 59/59 V2 direct lockfile importer specifiers. Exact prior 57 + 17 + 6 + 7 IDs retained plus 7 SPD = 94. | PASS scoped static source, importer and set checks only. No local build/test rerun, dependency scans, actual privacy/security fixtures, live probes, incident/rollback, artifact/layer inspection or independent product review. Host/MCP/writer containment unverified. |
| VFY-063 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): docs PR retaining 87 and adding SPD-01–SPD-07, self-review, CI and conditional merge; next read-only Final Phase 0 Readiness & Decision Review. | APPROVED docs only; infrastructure/topology/security/consent/retention/provider/rollout/rollback decisions OPEN; no product changes or phase promotion. |

Next: Final Phase 0 Readiness & Decision Review. G00 incomplete, independent review outstanding; P0 IN PROGRESS, P1 NO-GO.

## Final Phase 0 readiness and decision review checkpoint — 2026-12-16

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-064 | PR #18 merge/main 2acb94841581af9c5f5293cd39959b4b508b28f6 | [Main CI 49782020721](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49782020721) success at exact SHA; Quality and builds and Docker image; remote refs match pins; PR-tested head and merge tree identical; owner terminal confirms clean sync. | PASS scoped baseline CI/ref and tree checks only. |
| VFY-065 | Final P0 readiness and decision review; V1 pinned 0119642, V2 2acb94841581af9c5f5293cd39959b4b508b28f6 | [final Phase 0 readiness and decision review](../migration/evidence/P0/final-phase-0-readiness-and-decision-review.md): owner local source/permission/report checks attributed. Delivery self-review independently counted 22 canonical F rows, 94 distinct fixture definitions with gate mapping, 18 V1 command/path/blob SHA matches, 685 dated neutral paths and 1,370 unique sitemap locs/4,110 matching alternates, and 17 canonical role/paired adapter names. Compared original baseline to base: 110 docs/evidence/role/template paths, no product/dependency/build changes. | PASS scoped static identity/register/manifest/evidence checks. Native role smoke, effective host/MCP/writer containment, actual application fixtures, rendered/financial/provider/security/release acceptance and independent review NOT RUN/BLOCKED. |
| VFY-066 | Owner scoped approval 2026-12-16 | [Decision](../migration/DECISIONS.md): docs-only consolidated review retaining 22 F, 94 IDs, 18 mappings, 1,370 URLs; self-review/CI/conditional merge; next distinct sequential read-only review. | APPROVED documentation only; all OPEN/PARTIAL decisions unchanged; P0 IN PROGRESS, P1 NO-GO. |

Historical next action: Phase 0 Independent Sequential Review; completed at PR #19 pins as recorded below.

## Independent sequential review checkpoint — 2026-12-17

| ID | Task / revision / environment | Evidence and result | Status / limitation |
| --- | --- | --- | --- |
| VFY-067 | Independent sequential P0 evidence review; V1 0119642e3c4da48b7f4e1b81aa97252e3e4db06d; V2 8cd7312229b582bd4beb24d23f94a3b78485211d (PR #19), Codex 0.178.0 canonical reviewer, owner-attested separate instance and handoff | [independent sequential review](../migration/evidence/P0/independent-sequential-review.md); owner host RO V1 including graph and UI session containment evidence; reviewer independently observed shell RO/never, network socket denial and clean exact pins, static 22/94/18 and unchanged 1,370 URL baseline, selected source observations, 16 reported in-memory assertions. Separate delivery verified [PR CI 49785180735](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49785180735) at 5bb3850dddf4b0843a537660a4fe033afe5d04d0 and [main CI 49785644315](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49785644315) at reviewed merge, both Quality and builds / Docker image success; exact 12-doc scope. | ISR-01/02 reviewer scope PASS; ISR-03–06 BLOCKED; ISR-07 PARTIAL; ISR-08 attribution PASS via separate delivery checks. All 94 application fixtures NOT RUN, product/gate acceptance and writer containment not certified. Owner approved docs-only checkpoint, self-review/CI/conditional merge, next P0 findings/decision resolution; no Foundation Slice 01 or phase transition authorization. |

Next: Phase 0 Findings Disposition & Owner Decision Resolution; Preserve baseline IDs and OPEN/PARTIAL decisions; G00 closure BLOCKED, P0 IN PROGRESS, P1 NO-GO.
