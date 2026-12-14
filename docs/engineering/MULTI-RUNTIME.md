# Multi-runtime engineering foundation

Status: D16 owner-approved operating model (2026-12-14). Documentation only; not an authorization to start product implementation, install tools, change local settings or merge. [AGENTS.md](../../AGENTS.md) is canonical.

## One active runtime

Claude Code (`claude`), Codex (`codex`) and Google Antigravity CLI (`agy`) are interchangeable tools, selected by the owner (including when a usage limit is reached). None is permanently the developer, reviewer or orchestrator. Antigravity is not Gemini CLI. One active coding runtime per StockFlow task/checkout across these tools; stop or confirm outstanding workers, commands and review activity before switching. Native subagents within the selected runtime are permitted only in the approved scope, with one writer per overlapping file scope and at most four concurrent roles by default. This limit does not permit multiple top-level runtimes.

All use the same 17 [roles](ROLE-CATALOG.md), approved phase, source-of-truth contracts, exact financial invariants, SEO policy, design tokens/components, risk-based quality gates, and decision register. No separate architecture or tests for each tool. A missing native capability does not remove a gate or grant permission. Manually adopt a canonical role only within verified authority; record the fallback. See [compatibility](RUNTIME-COMPATIBILITY.md).

## Session lifecycle

1. Owner chooses runtime and task; start in V2, with V1 an independently pinned read-only reference. Verify actual instructions, task/branch/HEAD, dirty changes, permissions, toolchain and relevant tool discovery. Do not add a writable V1 directory or activate legacy V1 skills.
2. Load [current state](../progress/CURRENT-STATE.md), [task board](../progress/TASK-BOARD.md), [handoff](../progress/HANDOFF.md), [verification log](../progress/VERIFICATION-LOG.md) and the canonical contracts. Confirm ownership and approved next action. Resolve material unknowns through owner. A template/record cannot grant new authority.
3. Execute only the current authorized task and role. Checkpoint at meaningful milestones; use actual diff and evidence, not hidden chat history or an agent memory plugin. See [continuity](AGENT-CONTINUITY.md).
4. For independent review use a distinct reviewer who did not author the change, preferably a fresh session or another runtime sequentially, with read-only scope and original requirements/diff/evidence. A new model or session alone does not prove independence; record writer/reviewer identities, role, revision and actual review. If independent review cannot be established, mark the gate BLOCKED. Never start a second top-level runtime just to satisfy review while the writer is active.
5. Stop on usage limit or interruption, preserve work and transfer only the existing authorization. No automatic commit, stash, reset, push, merge or deployment. Review and phase authorization remain separate.

## Workspace and scope

Preferred sibling checkouts: `<workspace>/stock-insights-vn` and `<workspace>/stock-insights-vn-v2`. Start from V2, not a parent that may load unrelated instructions. V1 reference SHA `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`; V2 code baseline `54bd40459e6d060cdc76ddc65f9483d547e752c2`; pre-D16 documentation main `9c80bca60c222e9ea6e4a4fc6d98fa5897098e00`. Record actual HEAD; do not reset to a historical baseline. V1 git reads and local CodeGraph exact-symbol queries must use correct explicit roots; no V1 tracked edits or legacy instruction adoption.

[Runtime security](RUNTIME-SECURITY.md) and [skill governance](SKILL-GOVERNANCE.md) apply regardless of selected model. [Readiness](ENVIRONMENT-READINESS.md) is an evidence snapshot, not a certificate. Phase 0 discovery and later implementation still follow [PHASE-0-READINESS](PHASE-0-READINESS.md).
