# Task board — discovery checkpoint

2026-12-14 (Asia/Bangkok). Task status uses [continuity](../engineering/AGENT-CONTINUITY.md); gate status uses [QUALITY-GATES](../engineering/QUALITY-GATES.md). One active task per checkout. This snapshot is not permission or automatic phase transition.

| Task ID | Scope / acceptance | Depends on | Status |
| --- | --- | --- | --- |
| MR-01 | D16 documentation foundation PR #2, reviewed diff and CI | owner approved Step 11 and merge | DONE for documentation scope; merged at 4997588; baseline CI passed; no independent product sign-off |
| MR-02 | Effective security: V1 isolation, hooks/privacy, tool scope, allowlist and V2 writer isolation | MR-01 and separate owner scope | IN PROGRESS, partially evidenced; Claude native sandbox BLOCKED; remaining Codex/agy work deferred; not ready for product writes |
| MR-03 | Skill provenance, licenses, references/scripts, safe dispositions and discovery, preserve user files | MR-01, D11 owner approval | NOT STARTED remediation; prior audit partial; proposed next Claude-focused scoped work, no install/removal authorized |
| MR-04 | Pinned Node/pnpm and baseline verification | MR-01, safe execution, install/test approval if needed | BLOCKED exact local toolchain verification |
| MR-05 | Handoff resume drill and actual role/tool smoke, no lost work | MR-01, selected-runtime MR-02 | NOT STARTED drill; previous role discovery/researcher sample not full proof |
| MR-06 | Graph exclusion schema, skill noise and nested index ownership/activity, safe cleanup | MR-01, D11 | NOT STARTED remediation; CLI compatibility pass does not resolve noise |
| P0-DISCOVERY | 12 evidence categories; interaction/URL/field/API/storage/component/verification inventory and owner questions | scoped readiness and safe discovery | IN PROGRESS, paused after pass 1; [requirements checkpoint](../migration/evidence/P0/requirements.md); remaining evidence incomplete |
| P1-FOUNDATION | Approved implementation scope, required P0 gates/review and decisions | P0 owner GO | BLOCKED |

Owner selected Claude Code first; Codex/agy security work deferred, not waived or marked passing. Only the checkpoint is authorized for remote writes/merge. Next local work requires scoped owner approval. See [verification log](VERIFICATION-LOG.md) and [historical readiness](../engineering/ENVIRONMENT-READINESS.md); D11 and other open decisions remain open. No phase promotion from docs merge.
