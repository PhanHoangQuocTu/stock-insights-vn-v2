# Documentation review and hardening — 2026-12-14

Reviewed foundation docs at `73ea0f405df273240b54a9f11dd71f88f2e69d71` with pinned V1/V2 evidence, owner priorities and current agent/Next/Google guidance. Scope: documentation contracts and agent adapters, not runtime audit. Prior docs provided valuable baseline: feature matrix, preserved URLs, BFF, component reuse, theme decision, financial invariants, testing and phase gates. They did not yet prove a complete implementation or executable assurance.

| Finding | Severity for documentation readiness | Remediation |
|---|---|---|
| Roles and specialist responsibilities not operational; only generic workflow and search agent | P1 | shared role catalog, native thin adapters for both runtimes, role selection and writer/reviewer separation |
| No mandatory MCP/skills/plugin discovery, permission, evidence or fallback | P1 | TOOLING.md, actual tool inventory and least privilege, no auto installs |
| Financial rules lacked field-level mapping/provenance, adjustment/session definitions, precise fail-safe and independent acceptance | P0 | DATA-INTEGRITY.md, D10, independent oracle and explicit release blocker |
| Broad quality gates lacked risk triggers, severity, evidence and stop/go criteria | P1 | QUALITY-GATES, VERIFICATION, TASK-TEMPLATES |
| No detailed owner clarification protocol or cross-role handoff | P1 | OPERATING-STANDARD, task templates, decision updates |
| SEO trust/content quality and actual streaming/HTML/error/crawl requirements needed strengthening | P1 | CONTENT-TRUST, hard SEO gates, source/rights and no fake values |
| Component/style requirements not sufficiently tied to user tasks, accessible states and reuse evidence | P1 | UX-QUALITY, existing tokens/primitives, themes/locales, browser journeys |
| Server reliability details and production-dependent budgets insufficiently explicit | P1 | SERVER-RELIABILITY, field contract, security and measurements |
| Existing AGENTS boilerplate API/env/locale/story conventions could be misread as target or conflict with server framework | P2 | align wording, shared docs precedence, explicit native framework exceptions |
| Phase 0 docs could be mistaken for completed audit or installed tools | P1 | kickoff, statuses, explicit baseline and verification limitations |

Owner confirmed D13 quality direction; D01 approved, final font D01-F pending; D02–D12 open until resolved. No arbitrary provider facts, font choice, performance budget, tool installation or deployment authorization inferred. Remaining actual work: full V1/V2 source/runtime and dependency audit, field dictionary, executed tests, live provider rights/terms, real browser/SEO/benchmark, local runtime tool/adapter discovery, owner decisions and independent review. A documentation package cannot guarantee bug-free production, accurate external feeds or Google ranking. No product code, CSS, CI, dependencies, MCP servers or permissions changed. Agent adapter files define role instructions; actual local discovery/execution and permission enforcement are NOT RUN until verified in Phase 0.
