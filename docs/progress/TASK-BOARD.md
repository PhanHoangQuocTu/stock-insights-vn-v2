# Task board — discovery checkpoint

2026-12-14 (Asia/Bangkok). Task status uses [continuity](../engineering/AGENT-CONTINUITY.md); gate status uses [QUALITY-GATES](../engineering/QUALITY-GATES.md). One active task per checkout. This snapshot is not permission or automatic phase transition.

| Task ID | Scope / acceptance | Depends on | Status |
| --- | --- | --- | --- |
| MR-01 | D16 documentation foundation PR #2, reviewed diff and CI | owner approved Step 11 and merge | DONE for documentation scope; merged at 4997588; baseline CI passed; no independent product sign-off |
| MR-02 | Effective security: V1 isolation, hooks/privacy, tool scope, allowlist and V2 writer isolation | MR-01 and separate owner scope | IN PROGRESS; Codex/agy terminal and named graph checks passed, agy context isolated in fresh session inventory; Claude native sandbox BLOCKED; full host/MCP/hook/privacy and writer boundaries unresolved |
| MR-03 | Skill provenance, licenses, references/scripts, safe dispositions and discovery, preserve user files | MR-01, D11 owner approval | IN PROGRESS; static audit and owner archive PASS; offline reference merged PR #4; other candidate admission/native discovery and independent review pending |
| MR-04 | Pinned Node/pnpm and baseline verification | MR-01, safe execution, install/test approval if needed | IN PROGRESS; CI and Docker pins aligned, main CI passed; exact local versions and installed Next docs pending |
| MR-05 | Handoff resume drill and actual role/tool smoke, no lost work | MR-01, selected-runtime MR-02 | IN PROGRESS; Codex native researcher and agy canonical fallback resume samples PASS; full role/permission and independent review not established; Claude deferred |
| MR-06 | Graph exclusion schema, skill noise and nested index ownership/activity, safe cleanup | MR-01, D11 | NOT STARTED remediation; CLI compatibility pass does not resolve noise |
| P0-DISCOVERY | 12 evidence categories; interaction/URL/field/API/storage/component/verification inventory and owner questions | scoped readiness and safe discovery | IN PROGRESS; [requirements pass 1](../migration/evidence/P0/requirements.md), [static URL evidence](../migration/evidence/P0/url-manifest.md), [18-script assertion-group map](../migration/evidence/P0/verification-map.md); live/runtime and remaining evidence incomplete |
| P1-FOUNDATION | Approved implementation scope, required P0 gates/review and decisions | P0 owner GO | BLOCKED |

Owner later prioritized Codex then agy; Claude hardening deferred, not waived. Owner delegated scoped verified PR delivery and merge; PR #4 merged after successful CI. No product gate waiver. Owner approved the exact offline reference and candidate evaluation, not installs/activation. See [runtime/skills evidence](../migration/evidence/P0/runtime-skills.md), [governance](../engineering/SKILL-GOVERNANCE.md), [verification log](VERIFICATION-LOG.md) and [historical readiness](../engineering/ENVIRONMENT-READINESS.md). D11 partially approved; all other unresolved decisions remain open. Next scoped MCP/plugin and pinned toolchain work requires owner authorization. No phase promotion from docs merge.
