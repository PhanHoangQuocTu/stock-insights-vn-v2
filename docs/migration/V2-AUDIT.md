# V2 foundation audit

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

Observed 314 tracked blobs, Next.js 16 App Router, React 19, strict TypeScript, Tailwind v4, shadcn/ui, next-intl, TanStack Query, Zustand, Axios, BigNumber, Vitest, Storybook, Biome, Docker and CI. Health and Posts are demo examples, not product features.

| Existing | Assessment / migration action |
|---|---|
| src/components/ui, form-field, common, layouts | Reuse as baseline; verify rendered semantics, variants, stories before introducing wrappers |
| src/styles/globals.css | Neutral light/dark tokens and responsive spacing; adopt StockFlow semantic roles for approved Light/Dark/System and evolved green brand (D01) |
| src/config/fonts.ts | Existing font pipeline; compare Geist/Geist Mono with Inter/JetBrains Mono per D01-F and font evaluation; final owner choice pending |
| src/modules/Health, src/api/posts | Pattern reference only; remove demos after replacement and owner scope confirmation |
| src/api/axios.ts | Direct + BFF clients exist; isolate server-only credentials and multi-provider access |
| src/proxy.ts | next-intl middleware; no heavy API requests here |
| src/i18n/routing.ts | default en / as-needed conflicts with V1 vi and both prefixes |
| src/lib/seo.ts | helper independently strips default-locale prefix; must update along with routing |
| src/app/sitemap.ts, src/constants/routes.ts | home-only indexable route list; add validated dynamic manifest |
| src/app/robots.ts, next.config.ts | non-production noindex/disallow; verify production settings, narrow image allowlist |
| src/stores, hooks, utils | reuse selectors, form/decimal/date/helpers; avoid duplicating source of truth |
| .github/workflows/ci.yml | pnpm verify, coverage, Storybook and Docker build; add SEO and parity gates |
| AGENTS.md, CLAUDE.md | existing engineering rules retained; new migration contracts take precedence for product specifics |

Open: actual dependency versions, baseline build/test output, browser runtime, deployment environment and provider contracts. Run existing quality gates at pinned baseline before code changes. Document incompatible V1/V2 assumptions rather than guessing. No package upgrade solely for migration.

Phase 0 also verifies actual Claude/Codex versions, native role adapter discovery and effective permissions, approved MCP/skill/plugin availability and fallback per [TOOLING](../engineering/TOOLING.md); no local tools assumed. Review shared component/style catalog against [UX-QUALITY](../design/UX-QUALITY.md) and risk-based gate applicability. Native adapters in the docs branch are configuration artifacts, not tested runtime behavior.

Static baseline rechecked 2026-12-14: `.nvmrc` = `26.14.0`; packageManager = `pnpm@12.25.1`. CI triggers on pushes to main and pull requests; its quality job installs frozen dependencies, runs `pnpm verify`, `pnpm test:coverage`, `pnpm build-storybook`, then Docker build job. No dedicated product financial differential, raw SEO crawl, browser E2E, agent-contract or release-evidence job is present in the inspected workflow. These are gaps, not failures of existing CI. Do not claim a docs-branch push ran this CI. See [automation plan](../engineering/AUTOMATION-PLAN.md). Root README baseline instructions about auth must not override no mandatory login/local data.
