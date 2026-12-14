# Current project state

Checkpoint 2026-12-14 (Asia/Bangkok). Supersedes pass 1 snapshot; history retained in Git and verification log. This record is not permission.

| Field | State |
| --- | --- |
| Product | StockFlow Vietnam V2; Next.js boilerplate; migration application code not authorized or reported changed |
| Current scope | Owner-approved MR-03 documentation-only checkpoint PR and exact offline reference; no automatic merge |
| Product phase | P0 requirements/parity pass 1 partial, IN PROGRESS; P1+ NO-GO |
| V1 reference | 0119642e3c4da48b7f4e1b81aa97252e3e4db06d; temporary RO host mount with RW ignored CodeGraph exception, recheck on resume |
| V2 original code baseline | 54bd40459e6d060cdc76ddc65f9483d547e752c2 |
| V2 discovery/task base | db367a5de1ac54c53bbacf6cad0f990ce3e234da; PR #3 merged, remote main and owner local audit base matched |
| Actual HEAD/branch | Resolve from Git on resume; do not infer checkpoint commit, merge or local pull |
| Selected runtime | Codex 0.177.4 preferred for next scoped read-only task; agy 1.5.30 conditional fallback; Claude Code hardening deferred by owner; D16 unchanged |
| Active task | MR-03 audit/archive complete; checkpoint PR review pending; confirm outgoing runtime stopped before next launch |
| Readiness | PARTIAL; Codex/agy terminal sandbox and handoff samples passed; agy context remediated; full host/MCP/hook and writer isolation, Claude sandbox, toolchain, graph hygiene and independent review unresolved |
| Local owner files | Owner archived all 198 untracked skill/lock files with matching digest and clean Git status; archive mr03-xm6o6f2l retained, global skills unchanged; recheck local state |
| Skills | One approved offline MIT reference; three evaluation candidates, no native skill admission or adapters; D11 partial |
| Latest verified baseline CI | [49230178985](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49230178985) success at db367a5de1ac54c53bbacf6cad0f990ce3e234da; not P0 or release certification |
| Next action | Review checkpoint PR and CI, owner merge authorization and safe local reconciliation; then scope MCP/plugins and exact pinned toolchain (MR-04), graph hygiene and remaining P0 evidence; no installation/activation or product writes implied |

See [requirements pass 1](../migration/evidence/P0/requirements.md), [runtime/skills evidence](../migration/evidence/P0/runtime-skills.md), [skill governance](../engineering/SKILL-GOVERNANCE.md), [task board](TASK-BOARD.md), [handoff](HANDOFF.md), [verification log](VERIFICATION-LOG.md), [historical readiness](../engineering/ENVIRONMENT-READINESS.md) and [continuity](../engineering/AGENT-CONTINUITY.md). D01-F and D02–D12 remain open outside recorded approvals; D11 partial; D13–D16 unchanged. Independent product review pending.
