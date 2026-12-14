# Runtime compatibility matrix

Observed local versions in owner-provided audits, 2026-12-14; not a guarantee for future versions. Do not infer technical parity from shared model names or copy config schemas across runtimes.

| Capability | Claude Code 2.1.346 | Codex CLI 0.177.4 | Antigravity CLI 1.5.30 |
| --- | --- | --- | --- |
| Canonical entrypoint | CLAUDE.md imports AGENTS.md; verify effective context | AGENTS.md in context; fresh autoload trace unverified | AGENTS.md auto-loaded per audit; CLAUDE.md explicitly read |
| Native role adapter | .claude/agents/; 17 listed; researcher smoke | .codex/agents/; 17 listed; researcher native spawn | default agent only; project custom-agent path/schema NOT VERIFIED |
| Role fallback | explicit ROLE-CATALOG playbook | explicit ROLE-CATALOG playbook | explicit ROLE-CATALOG playbook; no assumed native subagent or sandbox equivalence |
| CodeGraph | actual V1/V2 MCP queries | actual V1/V2 MCP queries | actual V1/V2 MCP queries |
| Skills | .claude/skills/ and global linked skills; V1 leakage observed with add-dir | global .agents/skills/ and .codex/skills/ observed; project .claude/skills/ not discovered | workspace .agents/skills/ advertised; global/shared skills observed; project discovery not exercised |
| Read-only | plan UI observed; effective tool permissions unverified | managed read-only + approval never observed in parent/child | plan UI observed; terminal sandbox off per report; write tool available |
| Context7 | direct connected, duplicate plugin auth needed | configured, runtime not tested in isolated audit | auth-needed UI, one lookup worked; actual auth unknown |
| Hooks | claude-mem present, privacy unresolved | global hook definitions; effective disabled state not independently proven | claude-mem hook reportedly fires despite MCP disabled; Superpowers plugin present |

Source: [environment readiness snapshot](ENVIRONMENT-READINESS.md). Canonical role count: 10 read-only/coordinator, 5 scoped writers, 1 test-only writer, 1 verification-workspace role. Native adapters are 17 paired Claude/Codex definitions, not permission grants. Antigravity local audit only established plugin agents/<name>.md documentation, not a supported project adapter schema with equivalent authority. Do not create .agents/agents/ or a plugin merely because it looks plausible. A future adapter requires version-matched schema evidence, owner-approved configuration, safe discovery and role smoke test. Until then use [ROLE-CATALOG](ROLE-CATALOG.md) manually and enforce actual operation scope; do not fake native delegation or independent review.

## Launch guidance (audit only; check local help and host policy)

From V2, one runtime at a time. Examples observed in owner audits: `claude --permission-mode plan`, `codex --sandbox read-only --ask-for-approval never`, `agy --mode plan`. Plan alone does not enforce read-only. Codex launch flags for hooks/plugins/apps/skill dependency installs and unrelated MCP disable were requested in the audit; effective state not all verified. Check actual sandbox, hooks, external tools and permissions before use, not just command flags. Do not use bypass options. If V1 access is unavailable via safe read-only commands, ask owner; do not automatically add writable roots. Review [security](RUNTIME-SECURITY.md). Product writes need separate scope and actual permission boundary, not these examples.

Official references for version-checking (not proof of installed capability): [Claude subagents](https://code.claude.com/docs/en/sub-agents), [Codex subagents](https://developers.openai.com/codex/subagents), [Codex CLI reference](https://developers.openai.com/codex/cli/reference). For agy use installed `agy --help`, built-in guide and actual runtime discovery; no invented schema.
