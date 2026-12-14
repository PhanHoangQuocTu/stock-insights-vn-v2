# Current project state

Checkpoint 2026-12-14 (Asia/Bangkok). Supersedes initial D16 snapshot; historical evidence retained in Git and verification log. This record is not permission.

| Field | State |
| --- | --- |
| Product | StockFlow Vietnam V2; Next.js boilerplate; migration application code not authorized or reported changed |
| Current scope | Owner-authorized documentation-only discovery checkpoint and merge |
| Product phase | P0 requirements/parity pass 1 partial, IN PROGRESS; P1+ NO-GO |
| V1 reference | 0119642e3c4da48b7f4e1b81aa97252e3e4db06d; temporary read-only mount with RW ignored CodeGraph exception verified by owner |
| V2 original code baseline | 54bd40459e6d060cdc76ddc65f9483d547e752c2 |
| V2 discovery/task base | 499758820b07bf7396e494fefd3b2d059eb1c033; D16 merged, remote main and prior local HEAD verified |
| Actual HEAD/branch | Resolve from Git on resume; do not infer checkpoint commit or local pull |
| Selected runtime | Claude Code 2.1.346 previously observed; Codex and Antigravity hardening deferred by owner; D16 unchanged |
| Active task | P0-DISCOVERY paused after pass 1; outgoing runtime inactivity unknown; confirm before next session |
| Readiness | PARTIAL; V1 mount and both graph CLI status checks passed; Claude native sandbox blocked, skills/privacy/scoped write/toolchain unresolved |
| Local user changes | Earlier 198 untracked skill/lock files, later short status grouped .claude/skills/ and skills-lock.json; preserve, recheck actual diff/count; not included in checkpoint |
| Latest verified baseline CI | Run 49226263285 success at 4997588; not P0 or release certification |
| Next action | Owner-authorized checkpoint merge; reconcile actual local Git and stopped runtime, then seek scoped approval for Claude skill governance (MR-03), MCP/plugins/roles and safe execution readiness; resume remaining P0. No tool install/activation or product writes implied. |

See [requirements pass 1](../migration/evidence/P0/requirements.md), [task board](TASK-BOARD.md), [handoff](HANDOFF.md), [verification log](VERIFICATION-LOG.md), [historical readiness](../engineering/ENVIRONMENT-READINESS.md) and [continuity](../engineering/AGENT-CONTINUITY.md). D01-F and D02–D12 remain open; D13–D16 unchanged. Independent product review pending.
