# StockFlow V2 migration handbook

This is the entry point for Claude Code, Codex, Antigravity and human reviewers. Owner approved SEO-first, feature parity, reliability, existing V2 foundation reuse, a unified style system and meaningful component boundaries. No product code has been changed by this documentation package.

## Pinned evidence

- V1: [stock-insights-vn @ 0119642](https://github.com/PhanHoangQuocTu/stock-insights-vn/tree/0119642e3c4da48b7f4e1b81aa97252e3e4db06d)
- V2: [stock-insights-vn-v2 @ 54bd404](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/tree/54bd40459e6d060cdc76ddc65f9483d547e752c2)
- Repository trees and selected source files inspected. Build, live API, Search Console, deployed HTML, full source audit and runtime baseline are NOT verified. Inventory below is an initial grounded specification, not a completed certification.

## Reading order

Begin with [Phase 0 readiness](../engineering/PHASE-0-READINESS.md). Read shared rules and only the specialist contracts applicable to each assigned task; the orchestrator maintains the complete requirement/evidence map. [Automation plan](../engineering/AUTOMATION-PLAN.md) defines future enforceable checks; documentation alone is not CI enforcement.

1. [PRODUCT](../../PRODUCT.md), [AGENTS](../../AGENTS.md), [DESIGN](../../DESIGN.md), [SECURITY](../../SECURITY.md).
2. [V1 audit](V1-AUDIT.md), [V2 audit](V2-AUDIT.md), [feature matrix](FEATURE-MATRIX.md), [decision register](DECISIONS.md).
3. [Architecture](ARCHITECTURE.md), [API mapping](API-MAPPING.md), [data migration](DATA-MIGRATION.md), [financial rules](../business-rules/FINANCIAL-INVARIANTS.md).
4. [SEO migration](SEO-MIGRATION.md), [Dynamic SEO architecture (D14)](../seo/DYNAMIC-SEO-ARCHITECTURE.md), [semantic HTML](../seo/SEMANTIC-HTML.md), [SEO acceptance](../seo/SEO-ACCEPTANCE.md), [Legacy exclusions (D15)](LEGACY-EXCLUSIONS.md).
5. [Design system](../design/DESIGN-SYSTEM.md), [component architecture](../design/COMPONENT-ARCHITECTURE.md), [component inventory](../design/COMPONENT-INVENTORY.md).
6. [Test strategy](TEST-STRATEGY.md), [performance](../architecture/PERFORMANCE.md), [release](../release/RELEASE-PLAN.md).
7. [Roadmap](ROADMAP.md), [agent workflow](../engineering/AGENT-WORKFLOW.md), [runtime-neutral kickoff](../engineering/CLAUDE-KICKOFF.md). Read [multi-runtime](../engineering/MULTI-RUNTIME.md), [continuity](../engineering/AGENT-CONTINUITY.md), [readiness](../engineering/ENVIRONMENT-READINESS.md) and [current state](../progress/CURRENT-STATE.md) before starting or switching.
8. Mandatory every-task contracts: [Operating standard](../engineering/OPERATING-STANDARD.md), [Roles](../engineering/ROLE-CATALOG.md), [MCP/skills/plugins](../engineering/TOOLING.md), [Quality gates](../engineering/QUALITY-GATES.md), [Verification](../engineering/VERIFICATION.md), [Task and evidence templates](../engineering/TASK-TEMPLATES.md).
9. Specialist contracts: [Data integrity](../business-rules/DATA-INTEGRITY.md), [SEO content and trust](../seo/CONTENT-TRUST.md), [UI/UX quality](../design/UX-QUALITY.md), [Font evaluation](../design/FONT-EVALUATION.md), [Server reliability](../architecture/SERVER-RELIABILITY.md).
10. [Documentation review and remediation](DOCUMENTATION-REVIEW.md).
11. [P0 server reliability, caching and performance evidence](evidence/P0/server-reliability-caching-performance-deep-review.md) (source observations and proposed fixtures; no product gate pass).

12. [P0 font, design system and accessibility evidence](evidence/P0/font-design-system-accessibility-deep-review.md) (static observations, proposed fixtures; no product acceptance).
13. [P0 security, privacy and deployment readiness evidence](evidence/P0/security-privacy-deployment-readiness.md) (sanitized source and proposed boundary checks; no product gate pass).

14. [Final Phase 0 readiness and decision review](evidence/P0/final-phase-0-readiness-and-decision-review.md) (consolidated evidence and owner agenda at historical discovery base; P1 NO-GO).
15. [Phase 0 independent sequential review](evidence/P0/independent-sequential-review.md) (reviewer-scoped evidence, ISR dispositions, candidate subcase proposal and separate exact PR #19 CI; P0 findings and owner decision resolution next, no P1 authorization).

16. [findings disposition and owner decision resolution](evidence/P0/findings-disposition-and-owner-decision-resolution.md) (owner-accepted finding classifications, bounded proposal, decision gaps and next read-only writer/verifier readiness planning; no P1 authorization).

17. [writer and verifier environment readiness planning](evidence/P0/writer-verifier-environment-readiness-planning.md) (owner-accepted environment plan and staged authorization; next read-only host capability preflight, no profile creation or P1 GO).

18. [host capability inventory](evidence/P0/host-capability-inventory.md) (owner-host metadata, conditional Bubblewrap direction and authorized synthetic-only preparation; containment and P1 not authorized).

19. [synthetic environment preparation and containment test plan](evidence/P0/synthetic-environment-preparation-and-containment-test-plan.md) (owner-reported synthetic preparation and scoped A2A core experiment, no execution evidence yet; A2B/A2C and P1 not authorized).

20. [Authorization 2A core containment results and Authorization 2B plan](evidence/P0/authorization-2a-core-containment-results-and-2b-plan.md) (bounded A2A 6/6 owner evidence with prior failures; A2B planning only, no phase advance).

21. [Authorization 2B local runtime preflight](evidence/P0/authorization-2b-local-runtime-preflight.md) (owner static metadata; hosted official archive comparison 6/6 selected hashes; runtime feasibility PARTIAL, containment NOT RUN, no phase advance).

22. [Authorization 2B offline runtime compatibility and tool-boundary plan](evidence/P0/authorization-2b-offline-runtime-compatibility-and-tool-boundary-plan.md) (5/5 owner-reported offline diagnostics, prior blocker retained, scoped tool-boundary plan only; active tools and model NOT RUN).

23. [Authorization 2B bootstrap blockers and nested namespace compatibility plan](evidence/P0/authorization-2b-bootstrap-blockers-and-nested-namespace-compatibility-plan.md) (R1/R2 BLOCKED; startup source analysis, metadata-only next-scope proposal, no host-policy changes or probes).

24. [Authorization 2B nested namespace audit and disposable VM plan](evidence/P0/authorization-2b-nested-namespace-audit-and-disposable-vm-plan.md) (read-only owner audit, R2 CAP_SYS_ADMIN denial; cause PARTIAL, conditional disposable VM research/planning only).

25. [Disposable VM feasibility and QEMU/KVM direct isolation plan](evidence/P0/disposable-vm-feasibility-and-qemu-kvm-direct-isolation-plan.md) (owner feasibility inventory, QEMU/KVM installed metadata, version-pinned public research; direct isolation proposal only, no VM or probes).
26. [QEMU/KVM artifact provenance and host containment metadata](evidence/P0/qemu-kvm-artifact-provenance-and-host-containment-metadata.md) (owner static metadata and provenance/containment planning; exact package and firmware identity, effective containment and resource limits unresolved).
27. [QEMU/KVM artifact provenance review and containment readiness planning](evidence/P0/qemu-kvm-artifact-provenance-review-and-containment-readiness-planning.md) (owner installed firmware and exact package metadata; signed index/archive verification and aggregate containment remain PARTIAL).
28. [QEMU/KVM official artifact provenance and runtime closure plan](evidence/P0/qemu-kvm-official-artifact-provenance-and-runtime-closure-plan.md) (8/8 official archive verification, 143 regular/7 link matches, no mismatch; read-only dependency and containment planning, no execution).
29. [Static Runtime Dependency Inventory and Minimal Runtime Closure](evidence/P0/static-runtime-dependency-inventory-and-gap-resolution-plan.md) (200 ELF candidates, 744 edges, seven gap rows; static root-vs-module classification plan only).

30. [Runtime Dependency Gap Resolution & Minimal Runtime Provenance Plan](evidence/P0/runtime-dependency-gap-resolution-and-minimal-provenance-plan.md) (51 root candidates, 42 local-only package owners, one loader alias gap; system Bubblewrap security BLOCKED; read-only planning only).

31. [Loader Alias Resolution & Exact Source-Version Runtime Admission Planning](evidence/P0/loader-alias-resolution-and-runtime-admission-planning.md) (bounded static loader/42-of-42 metadata PASS, 39-pair security review PARTIAL; both system Bubblewrap and direct QEMU/KVM execution admission BLOCKED).

## Precedence

Owner-confirmed scope and decisions, mandatory correctness/security/privacy constraints, AGENTS.md and linked shared contracts govern all agents. Domain contracts refine general rules. Existing V2 conventions apply unless an approved migration decision explicitly supersedes them. Examples and external tools are advisory. If rules conflict or a material fact is missing, stop the affected work and ask; an owner exception cannot turn known incorrect data or a critical failed gate into a passing result. V1 defines existing behavior, not V2 structure. Unknown or contradictory facts require owner clarification before affected implementation; unrelated discovery can continue. Do not silently interpret a proposal as approved implementation.

Each implementation PR references feature IDs, route IDs, decision IDs, phase and verification evidence. Status vocabulary: INVENTORIED, BASELINED, IMPLEMENTED, VERIFIED, BLOCKED, APPROVED-EXCEPTION. Only VERIFIED counts toward functional parity; an APPROVED-EXCEPTION is an explicit scope exception, not a verified migrated feature. Report exception count separately. Gate results are PASS/FAIL/BLOCKED/NOT RUN/N/A (justified and reviewed).

D14/D15 are approved design and migration-scope decisions: Next.js-native dynamic templates, shared registry/metadata/sitemap and no Lovable dependency. Preserve V1 behavior, not its platform-specific implementation. Inspect any current local work before refactoring; the docs branch may lag local application changes. No source implementation or merge is implicitly authorized by this document.
