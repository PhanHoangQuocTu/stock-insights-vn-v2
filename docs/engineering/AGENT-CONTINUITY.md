# Checkpoint, handoff and interruption recovery

Canonical procedure for D16. Use [task templates](TASK-TEMPLATES.md), [operating standard](OPERATING-STANDARD.md) and [quality gates](QUALITY-GATES.md). Applies to all three interchangeable runtimes, subagent handoffs and context compaction. Do not rely on private conversation history, a model's memory or a plugin's database.

## Durable records

- [CURRENT-STATE](../progress/CURRENT-STATE.md): concise current phase, baseline vs actual revision, readiness, active task and blocking decisions.
- [TASK-BOARD](../progress/TASK-BOARD.md): stable task IDs, authorization, status, dependencies, acceptance and evidence references. Exactly one active task per checkout; unrelated safe discovery does not expand scope.
- [HANDOFF](../progress/HANDOFF.md): latest resumable checkpoint for the active task (or explicitly idle). Keep previous durable evidence in verification log/history; do not overwrite unresolved findings.
- [VERIFICATION-LOG](../progress/VERIFICATION-LOG.md): append evidence and superseding entries; record failed/not-run checks rather than erase. Larger sanitized artifacts live in approved evidence locations. [DECISIONS](../migration/DECISIONS.md) owns owner decisions, not a competing handoff rule.

These records are tracked documentation, not an automation lock. Write only when documentation updates are in the authorized scope. A read-only audit outputs a proposed checkpoint in the terminal; the owner or authorized writer can persist it. No permission bypass or automatic commit to save a checkpoint. Never store secrets, user holdings, raw private provider payloads, private local account paths or full tool transcripts.

## Checkpoint contents and cadence

Update after task acceptance, each meaningful coherent change/test milestone, before a risky operation, before review, at any known usage limit/stop, and when finishing or blocking. Do not assume the runtime will be able to write a final message. Checkpoint contains:

- Task ID, phase, owner authorization/reference, feature/gate/decision IDs, acceptance, out-of-scope paths, role, active runtime and version.
- Actual repo root (relative alias preferred), branch/worktree, base and current HEAD, V1 reference SHA, V2 original code baseline; observed staged/unstaged/untracked paths with ownership and a reviewed diff reference. Do not paste raw secrets or auto-stage user files. If dirty, record relevant content fingerprint or diff reference and note that HEAD alone is insufficient.
- What was completed, in-progress work and remaining acceptance; exact changed files and why, reusable components/architecture choices, known assumptions and unresolved inputs; any commands/processes still running.
- Verification IDs, actual commands/exit/counts, environment/tool/fixture versions, artifacts/hash, failures, reviewer identity/role and reviewed SHA/diff, stale evidence and mandatory unrun gates.
- Next authorized action (small and specific), stop conditions, questions for owner, current status, outgoing runtime stopped/unknown, timestamp with timezone. Record work not completed and any new finding.

## Resume protocol (also after sudden quota exhaustion)

1. Confirm the previous top-level runtime and workers are inactive. If uncertain, stop writes and ask owner; do not kill unrelated processes. Do not start parallel writers.
2. Read canonical entrypoint and current records. Inspect actual Git root, branch, HEAD, staged/unstaged/untracked status and diff; compare V1 reference with pinned commit and protected reference path. Verify incoming runtime's effective permissions, approved tools and installed versions. Never discard changes (no reset/clean/stash/amend/checkout over user work).
3. Reconcile checkpoint with actual filesystem and source. Mark unrecorded edits UNKNOWN ownership until verified. If incomplete or missing, reconstruct from Git diff, tests, evidence and task authorization; distinguish observed facts from inferred intent. Ask for material ambiguity, including owner authorization. Do not redo verified completed work blindly.
4. Revalidate existing evidence at exact revision/diff and compatible environment. If changes/config/dependency/fixture/tool version affect a check, mark evidence stale and rerun relevant gates. Do not infer pass from a previous runtime's summary. Review critical findings and pending decisions before any edit.
5. Resume only the next authorized action; if permission or prerequisite missing, mark BLOCKED and continue only independent safe discovery. If reviewer authored the change, no independent sign-off; schedule review sequentially when owner permits. Update records if authorized. No automatic commit/push, phase promotion or unapproved new dependency.

## Done and interrupted status

Task board statuses: NOT STARTED, READY, IN PROGRESS, BLOCKED, IN REVIEW, DONE; DONE requires scoped acceptance and mandatory gate evidence, not just implementation or document creation. Gate statuses follow QUALITY-GATES. INTERRUPTED belongs in the handoff and does not imply task failure; keep task IN PROGRESS or BLOCKED as evidence dictates. On scope change record owner authorization, retain history and link affected tasks. No other runtime may assume a prior approval applies to different files, environment or phase.
