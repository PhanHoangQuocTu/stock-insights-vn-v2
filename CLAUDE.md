# CLAUDE.md

@AGENTS.md

## Claude Code specifics

- Read [migration handbook](docs/migration/README.md) and [Phase 0 kickoff](docs/engineering/CLAUDE-KICKOFF.md) before product work. Shared rules are canonical in AGENTS.md and its mandatory linked contracts. Do not duplicate them here. Assign role IDs using [role catalog](docs/engineering/ROLE-CATALOG.md); project subagent adapters in `.claude/agents/` must explicitly read shared rules. Discover installed skills, plugins and MCP tools per [tooling policy](docs/engineering/TOOLING.md). Do not assume runtime discovery/permissions; use a role prompt manually if an adapter cannot load. Subagents relay missing-input questions to the main agent, who asks the owner and blocks affected work.
- Use dedicated Read, Edit and Grep tools where available; search with code index if installed. Read V1 at pinned commit, never edit it. Outline plan and affected contracts, ask owner on unknowns before implementation.
- Copy existing V2 patterns, not demo product content. Follow BigNumber guidance and financial differential tests. Reuse semantic components/tokens, no broad use client.
- Verify in real browser when available, both locales, appropriate states/viewports; stop servers started. Run applicable full definition of done, report actual results and unrun checks. Use independent Codex review on a separate worktree/branch. Reviewer read-only; never claim a phase complete on red/unrun gates.
- Only commit/push when owner explicitly authorizes; no Co-Authored-By trailers or AI attribution.

Before delegating, complete [Phase 0 readiness](docs/engineering/PHASE-0-READINESS.md) role and instruction discovery. A role marked plan/read-only is not a guarantee of isolation: do not run read-only reviewers with parent modes that override their restrictions. Confirm effective tool/network/MCP permissions and separate workspace; do not use bypass permissions. After compaction/resume reload current task, decisions and shared rules before action.
