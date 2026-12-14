# Regression, verification and quality gates

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

V1 is a behavior baseline, not proof of correctness. Independent reference fixtures, verified source definitions and independently calculated expected values are the correctness oracle. Follow [financial data contract](../business-rules/DATA-INTEGRITY.md), [quality gates](../engineering/QUALITY-GATES.md) and [verification protocol](../engineering/VERIFICATION.md). V2 conventions: Vitest/Testing Library, Storybook, pnpm verify, pnpm build-storybook, existing CI; add E2E/SEO harness after dependency decision. Run existing baseline first. Do not claim tests passed unless run. Use deterministic fixture server, then separate real upstream integration smoke. No tests skipped, thresholds weakened, warning suppressed or fixtures copied from output under test to get green.

| Gate | Required evidence |
|---|---|
| Architecture | dependency boundaries, RSC/client bundle, module conventions, reuse |
| Feature parity | interaction-level matrix all VERIFIED or explicit owner exception |
| Financial | independent conformance + differential fixtures + money/tick/degenerate cases + cross-surface |
| API/data | contract, validation, error/timeout/429/partial, cache/ETag, no secret, storage migration |
| SEO | full URL manifest, raw HTML crawl, status, canonical/hreflang/sitemap/robots/schema |
| Performance | V1/V2 measured baseline, build budgets, representative cold/warm lab, field monitoring |
| Security | static/dependency scan, SSRF/XSS/secret/API abuse, privacy |
| UI/a11y | Storybook states, DOM semantics, keyboard/zoom/contrast, mobile and both locales |
| Regression | unit/integration/E2E, real smoke, no unapproved differences |
| Release | production build, staging, rollback and monitoring evidence |

Test matrix: Home/Market/Stock/Sector/Glossary/Guide/Portfolio/Watchlist/Compare/AI, both locales and both themes/System behavior, direct/reload/client navigation, 320/375/390/768/1440 widths, slow/failed upstream, invalid symbol, stale/missing, empty/large data, malformed storage, no JS for public content, keyboard focus/touch/reduced motion. Cover sorting/search/filters/pagination, price change, duplicate alerts, portfolio legacy/CSV/rounding, AI no-key/quota, cookie consent and analytics dedup.

Commands currently documented in V2: pnpm install --frozen-lockfile; pnpm check; pnpm verify; pnpm test:coverage; pnpm build-storybook. For scoped test pnpm exec vitest run <path>. Verify script names against package.json. New SEO/E2E commands must be implemented and documented before claiming they exist. Review warnings and exit codes; no red/unrun mandatory gate can be described as PASS. Docs-only changes: link/path/command, role adapter syntax, rule consistency and contradiction checks, no assertion of runtime tests. Agent-configuration discovery checks are separately required on actual installed runtimes; if not available mark NOT RUN. Independent reviewer reproduces results, includes commit SHA, environment, command/output counts, browser/screenshots, findings severity and not-run items. CI required before release, not a substitute for live smoke.
