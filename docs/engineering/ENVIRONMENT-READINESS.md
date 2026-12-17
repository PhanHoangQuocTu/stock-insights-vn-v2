# Environment readiness — evidence snapshot, 2026-12-14

Status: PARTIAL / NO-GO for product implementation. Scope: owner-provided terminal outputs from Claude Code, Codex and Antigravity audits and GitHub reads. Reports are not independent re-execution by this documentation author. No local config, skills or index changes made by this PR. Runtime findings are session-specific and must be revalidated at resume. Product gates and Phase 0 discovery remain unassessed.

## Baselines and observed results

| ID | Evidence | Result / limitation |
| --- | --- | --- |
| ENV-01 | GitHub V1 main 0119642e3c4da48b7f4e1b81aa97252e3e4db06d; V2 main 9c80bca60c222e9ea6e4a4fc6d98fa5897098e00; local audits matched | PASS at observations; V2 code baseline 54bd40459e6d060cdc76ddc65f9483d547e752c2 is earlier ancestor |
| ENV-02 | GitHub [CI run 49211063903](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49211063903) at V2 main above | Quality and builds and Docker image completed success. Not certification of migration or this new PR |
| ENV-03 | V1 local clean (nonignored); V2 no staged/changed tracked files, 198 untracked files (197 skill files and lock) | observed; preserve owner work, not included in PR |
| ENV-04 | CodeGraph 1.6.7: V1 473 files/6635 nodes/17748 edges; V2 336/3860/8136; both up to date in earlier status output | PASS index status at that time; V2 skill noise, no freshness guarantee after edits |
| ENV-05 | All three actual MCP queries, explicit roots; recommendationFor at V1 src/api/stock/recommendation.ts:60; buildMetadata at V2 src/lib/seo.ts:54 | PASS sampled source cross-check. Codex exact-symbol reconciled 6 production + 12 test V1 calls, 2 production + 2 test V2; broader natural-language counts did not reconcile |
| ENV-06 | Claude 2.1.346 all 17 native IDs listed; researcher smoke read both repos | PASS discovery/sample; incomplete mandatory docs read, effective tool/network/MCP isolation NOT VERIFIED; Plan UI observed |
| ENV-07 | Codex 0.177.4 17 TOMLs parsed, paired bodies and IDs matched, 17 native IDs, researcher smoke, managed ro/never policy parent/child | PASS sample; auto-loading fresh trace, effective host toggles and third-party tool isolation not all verified; codex_tui exposed but unused |
| ENV-08 | agy 1.5.30 AGENTS.md auto-loaded; default agent; both graph queries successful | PARTIAL: custom project schema not verified, terminal sandbox off, write tools visible despite plan, report artifact created outside repo contrary to no-write request; allowlist sed addition reported, cause unconfirmed |
| ENV-09 | local skills inventory: 10 V2, 3 lock metadata entries, seven unknown; global duplicates and differing ui-ux-pro-max; V1 skills loaded in Claude with add-dir | PARTIAL / unapproved skills blocked; full references, scripts, licenses and hashes unverified |
| ENV-10 | Claude Mem active in Claude and hook reported in agy even with MCP disabled; Codex global hooks exist; Superpowers plugin 15 skills/1 hook | NOT VERIFIED effective privacy, hook containment and network/retention; no evidence proving source exfiltration |
| ENV-11 | Node local v26.15.0 vs .nvmrc 26.14.0; pnpm reported 12.29.0 vs packageManager 12.25.1 after read-only store lock failure | BLOCKED pinned local toolchain verification; recheck in authorized environment, no repo version change |
| ENV-12 | Two nested ignored CodeGraph directories 248K each within V2 | observed; ownership/activity unverified; no cleanup performed |

## Open remediation gates (before affected implementation)

| ID | Priority | Required acceptance |
| --- | --- | --- |
| ENV-R01 | P0 | Enforce V1 read-only at actual runtime/tool boundary; verify V2 scoped write/independent review safety for selected runtime. |
| ENV-R02 | P0 | Inspect hooks/privacy/permissions, restrict unrelated tools and unreviewed hooks; verify effective settings and data flow; review agy allowlist change. No global deletion. |
| ENV-R03 | P0 | Owner approves skill disposition; preserve local files; verify source/hash/licenses and referenced execution; prevent V1 instruction leakage. |
| ENV-R04 | P0 | Verify exact pinned Node/pnpm in authorized verification environment, run applicable baseline checks; no dependency changes. |
| ENV-R05 | P0 | Adopt handoff protocol, verify incoming runtime can resume from task/diff/evidence and preserve dirty work; no synthetic PASS. |
| ENV-R06 | P1 | Verify selected runtime role discovery/fallback and shared project skill discovery; no assumed agy schema; keep native roles where validated. |
| ENV-R07 | P1 | Confirm CodeGraph exact symbol routing and supported exclusion schema, then approve any index/config change. |
| ENV-R08 | P2 | Inspect nested ignored indexes/processes before authorized local quarantine/cleanup. |
| ENV-R09 | P0 | Finish required Phase 0 evidence register, applicable gates, independent review and owner authorization before P1. |

This is a historical readiness snapshot; current work/status belongs in [task board](../progress/TASK-BOARD.md) and [verification log](../progress/VERIFICATION-LOG.md). No CI or test changes. [Phase 0 readiness](PHASE-0-READINESS.md) still defines required evidence and GO conditions. See [compatibility](RUNTIME-COMPATIBILITY.md) and [security](RUNTIME-SECURITY.md).

## Consolidated Phase 0 runtime readiness — 2026-12-16

[Final readiness and decision review](../migration/evidence/P0/final-phase-0-readiness-and-decision-review.md) reconciles MR-01–MR-06 and ENV-R01–ENV-R09 against historical owner evidence and the latest read-only local observations. Delivery self-review separately reconciled the 17 canonical names against paired tracked adapters and exact remote pins; that is static, not native smoke or permissions proof. MR-01 and MR-04 retain their historical scoped DONE status; MR-02/03/05/06 and affected ENV gaps remain. Effective host/MCP/hooks and scoped V2 writer/reviewer isolation remain BLOCKED where required; selected runtime recheck, actual independent review and explicit owner scope before writes. No local settings, permissions, tooling, index or skill changes; D11 partial, D16 unchanged.

## Scoped independent reviewer environment — 2026-12-17

[Independent sequential review](../migration/evidence/P0/independent-sequential-review.md) records owner-attested reviewer separation and outgoing author/worker stop, restored V1 host RO mount (including graph), session overrides and actual disabled external MCP display; local reviewer observed read-only/never, shell network socket restrictions, clean exact pins and no external tool use. ISR-01/02 PASS for this single reviewer session, not an isolated writer, native delegation or all-host/all-runtime privacy proof. V2 host RW separate from reviewer sandbox. Recheck mount and effective selected runtime at every handoff; MR-02/03/05/06 and applicable ENV-R01–R09 gaps for writer/other scopes remain. No permission/configuration/skill/index changes authorized by documentation delivery; D11 stays PARTIAL, D16 unchanged.

## Findings disposition and readiness planning — 2026-12-17

[findings disposition and owner decision resolution](../migration/evidence/P0/findings-disposition-and-owner-decision-resolution.md) records the owner-accepted ISR classification and bounded candidate direction. Owner accepted the ISR-01–ISR-08 classification and bounded Foundation Slice 01 direction, not the exact routing/rendering/privacy policy, file allowlist, test profile, production change, implementation or P0 closure. Every OPEN/PARTIAL decision retains its status. ISR-01/02 and ISR-08 PASS only for their recorded reviewer/attribution scopes; ISR-03/07 need accepted exact assertions and gap dispositions before closure, ISR-04/05/06 remain blocking for affected later scope. All 94 application fixtures NOT RUN. The local report observed shell RO/never and both checkout/.git/direct graph roots read-only; pnpm execution deferred, local CodeGraph query SQLITE_CANTOPEN, no repair. Scope of visible process namespace is limited; no new host/tool containment proof. Next: read-only P0 Writer & Verifier Environment Readiness Planning. Plan the named disposable writer and verifier profiles, immutable V1 reference, exact writable and forbidden paths, offline pinned toolchain/dependency inputs, loopback-only browser/HTTP and egress boundaries, redacted evidence location, synthetic allow/deny controls, handoff and reviewer separation, and approval/stop conditions against D11/D16, MR-02/03/05/06 and applicable ENV-R01–R09/SPD-07. Return a proposed authorization/preflight contract and unresolved owner questions only. Do not create worktrees, run write probes/builds/browser, change permissions/config/tools or installs, access real data/credentials, call live providers, deploy, implement, or close P0 without separate authorization.
