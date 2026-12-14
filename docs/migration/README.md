# StockFlow V2 migration handbook

This is the entry point for Claude Code, Codex and human reviewers. Owner approved SEO-first, feature parity, reliability, existing V2 foundation reuse, a unified style system and meaningful component boundaries. No product code has been changed by this documentation package.

## Pinned evidence

- V1: [stock-insights-vn @ 0119642](https://github.com/PhanHoangQuocTu/stock-insights-vn/tree/0119642e3c4da48b7f4e1b81aa97252e3e4db06d)
- V2: [stock-insights-vn-v2 @ 54bd404](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/tree/54bd40459e6d060cdc76ddc65f9483d547e752c2)
- Repository trees and selected source files inspected. Build, live API, Search Console, deployed HTML, full source audit and runtime baseline are NOT verified. Inventory below is an initial grounded specification, not a completed certification.

## Reading order

1. [PRODUCT](../../PRODUCT.md), [AGENTS](../../AGENTS.md), [DESIGN](../../DESIGN.md), [SECURITY](../../SECURITY.md).
2. [V1 audit](V1-AUDIT.md), [V2 audit](V2-AUDIT.md), [feature matrix](FEATURE-MATRIX.md), [decision register](DECISIONS.md).
3. [Architecture](ARCHITECTURE.md), [API mapping](API-MAPPING.md), [data migration](DATA-MIGRATION.md), [financial rules](../business-rules/FINANCIAL-INVARIANTS.md).
4. [SEO migration](SEO-MIGRATION.md), [semantic HTML](../seo/SEMANTIC-HTML.md), [SEO acceptance](../seo/SEO-ACCEPTANCE.md).
5. [Design system](../design/DESIGN-SYSTEM.md), [component architecture](../design/COMPONENT-ARCHITECTURE.md), [component inventory](../design/COMPONENT-INVENTORY.md).
6. [Test strategy](TEST-STRATEGY.md), [performance](../architecture/PERFORMANCE.md), [release](../release/RELEASE-PLAN.md).
7. [Roadmap](ROADMAP.md), [agent workflow](../engineering/AGENT-WORKFLOW.md), [Claude kickoff](../engineering/CLAUDE-KICKOFF.md).

## Precedence

Owner-confirmed decisions > product invariants > architecture and design contracts > existing V2 engineering conventions > examples. V1 defines existing behavior, not V2 structure. Unknown or contradictory facts require owner clarification before affected implementation; unrelated discovery can continue. Do not silently interpret a proposal as approved implementation.

Each implementation PR references feature IDs, route IDs, decision IDs, phase and verification evidence. Status vocabulary: INVENTORIED, BASELINED, IMPLEMENTED, VERIFIED, BLOCKED, APPROVED-EXCEPTION. Only VERIFIED counts toward release parity.
