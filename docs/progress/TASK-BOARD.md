# Task board — initial D16 checkpoint

Task status uses [continuity](../engineering/AGENT-CONTINUITY.md); gate status uses [QUALITY-GATES](../engineering/QUALITY-GATES.md). One active task per checkout. Status is snapshot, not permission or automatic phase transition.

| Task ID | Scope / acceptance | Depends on | Status |
| --- | --- | --- | --- |
| MR-01 | D16 documentation, rules, compatibility and continuity PR; review exact diff and links | owner approved Step 11 docs | IN REVIEW (proposed changes; owner/CI review pending) |
| MR-02 | Effective security: V1 isolation, hooks/privacy, tool scope, allowlist; actual evidence | MR-01 and separate owner scope | BLOCKED |
| MR-03 | Skill provenance, licenses, safe dispositions, discovery across chosen runtimes; preserve local files | MR-01, D11 authorization | BLOCKED |
| MR-04 | Pinned Node/pnpm; actual versions and baseline verification in authorized workspace | MR-01, safe permissions, install/test approval if needed | BLOCKED |
| MR-05 | Handoff resume drill using authorized synthetic/checkpoint evidence, no lost changes; role/tool smoke and fallback | MR-01, MR-02 | NOT STARTED |
| MR-06 | CodeGraph noise/exclusion and nested ignored index inspection; no unapproved cleanup | MR-01, D11 scope | NOT STARTED |
| P0-DISCOVERY | Complete 12 evidence categories, interaction/URL/field/API/storage/component/verification inventory, owner questions | readiness prerequisites; safe read-only inventory may proceed only in authorized scope | NOT STARTED in this register; reconcile prior work before restarting |
| P1-FOUNDATION | Approved implementation scope, required P0 gates/review and decisions | P0 owner GO | BLOCKED |

MR-02–06 are proposed remediation tasks, not delegated commands. [Readiness](../engineering/ENVIRONMENT-READINESS.md) records details; [verification log](VERIFICATION-LOG.md) holds evidence. D11 and all affected open decisions remain open. No phase promotion on docs merge alone.
