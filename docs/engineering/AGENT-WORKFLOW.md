# Claude Code and Codex workflow

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

AGENTS.md is common canonical rule set, CLAUDE.md imports it. V1 product/dev/SEO/QA/design guides are reference for behavior. V2 existing commands, code conventions, dependency rules, translation parity and stories remain binding.

- Agent A plans and implements scoped phase on its branch/worktree. Agent B independently reads pinned V1, requirements and actual diff, runs relevant checks and reviews assumptions; may swap roles per phase. No concurrent writers on same branch or file set. Reviewer read-only by default; implementation fixes assigned to writer. User authorizes commit/push/merge separately during coding.
- Before edit: read docs, identify feature IDs/routes/decision IDs, scope, risk, existing component reuse, server/client boundaries, test plan. Ask owner if unknown affects implementation; continue independent read-only discovery. No inventing financial rules, provider contract, design or deployment.
- During edit: minimal cohesive changes; use existing conventions, no unsolicited dependency, no new backend, no broad refactor. Preserve V1 fixtures and baseline; code & tests together. No secrets, false claims, disabled checks or bypass hooks.
- After edit: run actual tests, read output, browser evidence, independent review, fix findings, rerun, record blocked/unrun. No done until mandatory gates pass. Do not modify both repos; V1 read-only.

## Roles, tools and coordination
Follow [role catalog](ROLE-CATALOG.md), [operating standard](OPERATING-STANDARD.md), [tooling policy](TOOLING.md), [quality gates](QUALITY-GATES.md) and [verification](VERIFICATION.md). Native adapters are provided for both runtimes; the canonical role behavior lives only in ROLE-CATALOG.md. Main agent chooses the minimum relevant roles by risk, never delegates user approval, never lets a worker review its own change as independent. Use no more than four concurrent roles by default (workflow target, not a runtime configuration); one writer, independent read-only analysis in parallel, separate verification workspace for generated test artifacts. Handoff questions via orchestrator; never guess. Existing skills/MCP/plugins are discovered and used only when relevant and approved; missing capability is reported with fallback. No automatic installation or duplicate skill instructions. Product MCP integration D06 is distinct from agent tooling.

## Evidence report template
Phase/feature IDs; base and head SHAs; requirements and decisions; changed paths and rationale; reused/adapted/new components; tests commands/result/exit codes; parity/SEO/a11y/performance evidence; reviewer findings with severity and reproduction; not run/blockers; user decisions; release status. PASS/FAIL/BLOCKED/NOT RUN/N/A (only justified and independently reviewed), no guessed results. Use [templates](TASK-TEMPLATES.md).
