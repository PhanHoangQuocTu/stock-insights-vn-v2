# AGENTS.md

Instructions for Claude Code, Codex and Google Antigravity CLI (`agy`), interchangeable when usage limits are reached. Only one active top-level coding runtime at a time (D16); no permanent developer/reviewer assignment. Claude Code reads `CLAUDE.md`, which imports this file. Verify effective loading in every runtime. Put shared instructions here.

**Resume first:** read [multi-runtime policy](docs/engineering/MULTI-RUNTIME.md), [continuity](docs/engineering/AGENT-CONTINUITY.md), [current state](docs/progress/CURRENT-STATE.md), [task board](docs/progress/TASK-BOARD.md), [handoff](docs/progress/HANDOFF.md), [verification log](docs/progress/VERIFICATION-LOG.md) and actual Git diff/HEAD before changing anything. Verify previous runtime/workers stopped. Preserve dirty work; no automatic reset/stash/commit or restart. Checkpoint at meaningful milestones when authorized. Read [runtime security](docs/engineering/RUNTIME-SECURITY.md), [compatibility](docs/engineering/RUNTIME-COMPATIBILITY.md), [skill governance](docs/engineering/SKILL-GOVERNANCE.md) and [readiness](docs/engineering/ENVIRONMENT-READINESS.md); plan mode or role text is not a security boundary. No write-enabled work without verified V1 isolation and scoped V2 permissions. Unreviewed skills/hooks and V1 legacy skills are not V2 instructions.

## What this repo is

StockFlow Vietnam V2 migration target built on the existing **Next.js 16 frontend boilerplate**: App Router, React 19, strict TypeScript, Tailwind v4, shadcn/ui, next-intl (`en`, `vi`), TanStack Query, Zustand, Storybook, Vitest, Docker, CI. The code is still a boilerplate at the documentation baseline. `src/modules/Health` and `src/api/posts` are patterns, not product features.

## Migration rules — mandatory

Read [migration handbook](docs/migration/README.md), [PRODUCT](PRODUCT.md), [DESIGN](DESIGN.md), [SECURITY](SECURITY.md), [decision register](docs/migration/DECISIONS.md) and relevant linked contracts before work. Owner priority: SEO-first with mandatory feature parity, financial accuracy and production reliability. V1 pinned source defines existing behavior; V2 defines engineering conventions. No guessing; ask before implementing materially unclear requirements. Keep V1 read-only. No silent feature removal, formula change, new external service, dependency or irreversible data change. Respect approved scope and phase; Phase 0 is discovery/documentation only. Reuse V2 components/variants/tokens; follow semantic HTML contract and small client islands. D01 requires Light/Dark/System support and an evolved green StockFlow identity; verify both themes and never introduce dark-only assumptions. D01-F requires evidence-based comparison of Inter/JetBrains Mono versus Geist/Geist Mono; do not select or permanently change fonts before owner approval. Browser uses same-origin BFF, server calls shared server-only service directly. Preserve locale-prefixed existing public URLs and real status/canonical/hreflang. Distinguish target from implemented behavior; never claim unrun gates passed. Follow independent sequential review under the shared three-runtime workflow and record evidence. Where existing boilerplate rules describe the current demo rather than the migration target, follow the approved migration contracts; do not change source until phase authorized.

## Mandatory task contract and roles

**Start here:** [Phase 0 readiness and execution protocol](docs/engineering/PHASE-0-READINESS.md). Before delegation, verify effective instructions (including user/global or nested overrides), actual tool permissions and loaded role IDs; do not assume a file was automatically loaded. If the instruction context is compacted or the session resumes, reread this entrypoint and the current evidence/decision/task record before editing. Load canonical core rules and task-relevant specialist contracts, not every unrelated file for every small task. The [automation enforcement plan](docs/engineering/AUTOMATION-PLAN.md) distinguishes existing checks from proposed checks; never claim an unimplemented CI gate runs.

Before any product task, explicitly read [Operating standard](docs/engineering/OPERATING-STANDARD.md), [Role catalog](docs/engineering/ROLE-CATALOG.md), [Tooling policy](docs/engineering/TOOLING.md), [Quality gates](docs/engineering/QUALITY-GATES.md) and the affected domain contracts. Every agent, including spawned agents, must read them; do not assume parent context or native skill auto-loading. `AGENTS.md` is the single shared entrypoint; native agent files are thin role adapters, not separate rules. SEO is the highest acquisition priority; financial correctness, data provenance, stability, security/privacy, feature parity, accessibility and reliability are hard release constraints, never traded for traffic or a green score. A known incorrect number or unverified material input blocks affected calculation/publication and release. V1 is a behavior baseline, not independent proof of correctness. No invented values, units, formulas, provider semantics, test results or user decisions. When materially incomplete/conflicting, give an evidence-backed question to the owner and stop the affected implementation; subagents relay questions to the orchestrator. Do not wait on unrelated read-only work.

Assign named roles and a single writer for each file scope within the selected runtime; reviewer independent, no edits. Never operate multiple top-level coding runtimes concurrently. Use canonical role fallback where native adapters are unverified; never fake native execution. Discover available MCPs/skills/plugins at task start, use appropriate approved tools, record version/source/result and fallback; never install/enable/escalate permissions or send private source/secrets without approval. UI must reuse the same V2 tokens, primitives, finance views and localized content; no parallel component library. Follow [UI/UX contract](docs/design/UX-QUALITY.md), [financial data contract](docs/business-rules/DATA-INTEGRITY.md), [SEO trust contract](docs/seo/CONTENT-TRUST.md), [server reliability contract](docs/architecture/SERVER-RELIABILITY.md) and [verification protocol](docs/engineering/VERIFICATION.md). Every task has traceable requirements, acceptance, tests, evidence, review and stop conditions. Role adapters cannot override these rules. No merge, release or mandatory gate waiver for incorrect financial results, critical security, lost user data, broken core functions or critical indexability defects.

## Agent workflow

Act as a senior engineer responsible for the change from requirements through verification. For UI work, also review hierarchy, accessibility and interaction on the supported viewports. For API or data work, review contracts, validation and failure behavior.

1. Read the relevant code, tests and local instructions. For Next.js changes, check `node_modules/next/dist/docs/` for the installed version before choosing an API or file convention. Use the official documentation for that version if the bundled copy is unavailable.
2. Establish the scope and acceptance criteria from the request and evidence. If a material requirement is missing or conflicting, ask a focused question and wait before changing that part. This includes backend contracts, authorization, data changes, cache semantics, indexability and deployment behavior. Continue independent work with clear requirements.
3. For changes across multiple layers, state the plan, affected entry points and how you will verify them. Reuse existing patterns and cover success, invalid input and failure at the affected boundaries.
4. Run the applicable checks below, read their output and report actual results, warnings and blockers. For development servers, use browser evidence and the Next.js runtime tooling when available. Stop any server you started.

## UI implementation and review

- Read [DESIGN.md](DESIGN.md). Reuse the tokens in `src/styles/globals.css`, the layout utilities and the existing component variants. Use viewport breakpoints for page layout and container queries when a component depends on its slot width.
- Keep the CSS responsible for layout and input density. Reuse `useMediaQuery` when behavior needs a media query. Use existing shared constants, enums and types when they express the same domain concept. Keep single-use values local.
- Build from the smallest viewport. Check long translations, keyboard focus, touch input, reduced motion and valid loading, empty, error and disabled states for the affected surface.
- Verify changed UI in a browser at 320 or 375 CSS px, 390 CSS px, 768 CSS px and 1440 CSS px. Include landscape for overlays and drag controls. Check both Light and Dark themes, System preference and both locales; D01 confirms this scope. Use Storybook's viewport presets for isolated components and preserve a resizable story for layout regressions.
- Inspect rendered fit, controls and console. Verify that only intended regions scroll and that dialogs remain dismissible. Name the tested browser, viewports and states, and report any coverage gaps.

## Commands

Use the exact Node version in `.nvmrc` and pnpm version in `package.json`; verify actual versions. Do not assume LTS status or silently upgrade either. The README documents how to install both.

| Task | Command |
| --- | --- |
| Install | `pnpm install --frozen-lockfile` |
| Dev server | `pnpm dev` (<http://localhost:3000>, copy `.env.example` to `.env.local` first) |
| Lint / format | `pnpm lint`, `pnpm format:check`, fix with `pnpm lint:fix` and `pnpm format:fix` |
| Types | `pnpm type-check` |
| Tests | `pnpm test` (one file: `pnpm exec vitest run path/to/file.test.ts`) |
| Quick quality checks | `pnpm check` (lint, format, types and tests) |
| Commit and push checks | `pnpm verify` (quality checks and production build) |
| Production build | `pnpm build` |
| Storybook | `pnpm storybook` (port 6006), `pnpm build-storybook` |

Run commands non-interactively. Do not start long-running servers without stopping them afterwards.

## Definition of done

Before saying a change is finished, run and read the output of:

1. Run `pnpm verify` for source, configuration and dependency changes.
2. Run `pnpm build-storybook` for changes to components, stories or their dependencies.
3. For routes, locale, BFF or SEO changes, check the affected paths in both locales as applicable. Verify redirects, HTTP status, relevant headers, rendered metadata and network requests. Use a local fixture for the upstream response when possible.

The project must stay at **zero errors and zero warnings** in all applicable checks and in the browser console; investigate baseline warnings rather than hiding them. Run the risk-specific mandatory gates in QUALITY-GATES.md in addition to these baseline commands. Use an explicit N/A only for genuinely inapplicable checks with documented rationale and independent review. A change that only "works" while printing warnings is not done. For UI changes, open the page (or the story) in a browser and check the console.

## Architecture map

```text
src/app/            routes only: layouts, pages, metadata, route handlers (api/), manifest, robots, sitemap, OG images
src/api/            axios clients + one folder per domain: keys.ts requests.ts queries.ts mutations.ts type.ts index.ts
src/components/ui/  shadcn/ui (generated) + a *.stories.tsx next to each component
src/components/     form-field, layouts, providers, seo, common, utilities (app-owned components)
src/constants/      const.ts, env.ts (zod-validated), routes.ts
src/enums/enum.ts   shared enums
src/types/          type.ts (shared types), translation.ts (message typing)
src/hooks/          generic hooks, barrel `@/hooks`
src/i18n/           routing, request, navigation
src/lib/            cn(), seo.ts, og-image.tsx, theme.ts, cookies, validation; pure financial domain logic when migrated
src/server/         proposed product server-only providers, services, cache, security (create only in approved phase)
src/messages/       index.ts (registry + locale parity check) and <locale>/<namespace>.json
src/modules/        page-level UI (Health is the example); pages in src/app stay thin
src/stores/         Zustand (session, modal)
src/utils/          number, date, string, object, array, api-error, common
src/proxy.ts        next-intl locale negotiation (Next 16 renamed middleware.ts to proxy.ts)
```

## Conventions

- Alias `@/*` is `src/*`. Single quotes, 2 spaces, 120 columns, formatted by Biome (not Prettier or ESLint).
- Shared types go in `type.ts`, enums in `enum.ts`, constants in `const.ts`. A feature may keep its own next to its code.
- Components `PascalCase.tsx`, hooks `useCamelCase.ts`, utils `lowercase.ts`, tests in `__tests__/`.
- Pages in `src/app` are thin: build metadata and render a component from `src/modules`. Locale is resolved centrally via `next/root-params` in `src/i18n/request.ts`.
- Prefer Server Components. Add `'use client'` only where state, effects or browser APIs are needed.
- Do not add dependencies unless the task needs them. Check whether the repo already has an equivalent.
- Do not leave debug code, commented-out code, or `any` without a reason.

## Translations (strictly typed)

- Use `useTranslations` from `@/hooks` in Client Components and `useTranslationsServer` from `@/hooks/useTranslationsServer` on the server (pass `locale` inside `generateMetadata`). Never import `useTranslations` or `getTranslations` from `next-intl` directly; Biome fails on it.
- Never hardcode user-visible strings. Add them to `src/messages/en/<ns>.json` **and every other locale** in the same change. A missing or extra key in any locale breaks `pnpm type-check` (error lists `missing` / `extra`). ICU placeholders must match across locales (tested).
- New namespace or locale: register it in `src/messages/index.ts` (and `LOCALES`, `LOCALE_LABELS`, `LOCALE_OG` in `src/i18n/routing.ts` for a locale).
- Use `Link`, `useRouter`, `usePathname` from `@/i18n/navigation` for locale-aware client routing. Native framework functions such as `notFound()` and server `redirect()` are allowed where appropriate after verifying installed Next/next-intl behavior; do not replace locale-aware navigation with an unlocalized path.
- Do not export `useTranslationsServer` from the `@/hooks` barrel: it would pull `next-intl/server` into client bundles.
- Pass an explicit locale to server translations in Route Handlers and Server Actions; `next/root-params` is unavailable in those contexts.

## API layer

- The browser never calls upstream directly. Browser code uses the BFF at `/api/*`. The current demo has `getApiRequestClient()` and a direct `request` client; product Server Components and Route Handlers share server-only services. `NEXT_PUBLIC_API_URL` is the demo setting, not a place for credentials. See migration API mapping.
- New domain: `src/api/<domain>/{keys,requests,queries,type,index}.ts` plus schema/mutations only when required and a mirroring Route Handler under `src/app/api/`. Reuse `src/api/posts` as a pattern, not its demo contracts.
- Validate parameters and bodies in Route Handlers, check authorization where protected data is accessed, and forward only the headers required by the upstream contract. Use `src/proxy.ts` for locale negotiation and lightweight request routing. Keep upstream calls and authorization in the relevant Route Handler or server code.
- `/proxy/posts` is a read-only alias for the bundled demo. The README lists the posts files and JSONPlaceholder configuration to remove or replace when adopting this boilerplate.
- Errors reaching callers are normalised `IApiError` (`status`, `message`, `code`, `details`).
- Token refresh is opt-in through `setRefreshTokenHandler`. There is no auth provider by design.

## SEO

- Every page exports `generateMetadata` that returns `buildMetadata({ locale, path, title, description, noIndex? })` from `src/lib/seo.ts`. Do not hand-write `openGraph` or `alternates`: Next replaces nested objects, so partial ones lose data.
- Indexable pages must be in the verified route manifest (currently `INDEXABLE_ROUTES` in `src/constants/routes.ts`; extend for dynamic product URLs). Operational or private pages pass `noIndex: true`.
- Non-production environments are `noindex` automatically and publish an empty sitemap. Check that canonical URLs, reciprocal `hreflang` (including `x-default`), and sitemap entries agree in production. Use accurate content modification dates when they are available.
- OG and Twitter image route handlers live in `src/app/opengraph-image/` and `src/app/twitter-image/`, outside `[locale]`. Verify share metadata and use JSON-LD where the page content supports it.

## shadcn/ui and Storybook

- Add components with `pnpm dlx shadcn@4.23.1 add <name>`. Review the diff before overwriting an existing component, then run `pnpm lint:fix` and `pnpm format:fix`.
- The CLI may write `from "cn"` imports: change to `@/lib/utils` and make sure no `cn` package lands in `package.json`.
- `src/components/ui/sonner.tsx` must import `useTheme` from `@/components/providers/ThemeProvider` (first-party provider; `next-themes` was removed on purpose). Re-apply after overwriting.
- Do not hand-edit `ui/` files for app behaviour; wrap them in `src/components` instead.
- Every new presentational/reusable UI component gets a `*.stories.tsx` next to it; for purely non-visual components or async Server Components, document N/A for a standalone story and test the actual route or a separated presentational view (see `LanguageSwitcherView`). Do not make server components client solely for Storybook.
- `useSwitchLanguage` does a full page load on purpose (avoids a React 19 script warning); do not change it back to `router.replace`.

## Environment

At the boilerplate baseline three variables exist: `NEXT_PUBLIC_APP_ENV`, `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_API_URL`, parsed in `src/constants/env.ts`. In the product, use validated public config and a separate server-only validated config boundary; never expose server config via client barrels. See D03 and the server reliability contract. Do not add variables, API keys or secrets without the user asking. `NEXT_PUBLIC_*` is inlined at build time, so Docker takes them as build args. Never commit `.env*` files except `.env.example`.

## Dependencies and tooling gotchas

- Use `bignumber.js` for precision-sensitive decimal arithmetic (especially money), not JavaScript floating-point operators. Construct values from decimal strings, keep results as BigNumber or strings, and choose division precision and rounding explicitly per domain. Never mutate global BigNumber configuration; use `BigNumber.clone` for domain-specific settings. Check division by zero and validate inputs at the boundary. `src/utils/number.ts` formatting helpers return `number` or display text and are not a substitute for exact arithmetic.
- TypeScript 7: incremental builds ignore JSON edits, so `type-check` runs with `--incremental false`. Do not remove that flag. It also runs `next typegen` first so a fresh checkout has the generated `next/root-params` types. In an editor, "Restart TS Server" clears stale translation errors.
- pnpm 12 normally rejects packages published less than a day ago and blocks dependency install scripts. Review `allowBuilds` before enabling a script. When upgrading, compare all direct dependencies with stable npm releases and check peers before changing the lockfile. Keep `@types/node` on the target Node major.
- `next build` rewrites `tsconfig.json` when it disagrees with Next's required settings; keep the committed file as is.
- Biome is relaxed only for `src/components/ui/**`, `src/app/**` and `src/lib/**` (see `biome.json`), do not widen it.
- Do not kill processes with `pkill -f <pattern>` from a shell whose own command line contains that pattern; kill by PID or port.

## Testing

Vitest + Testing Library (jsdom). Put tests in `__tests__/` next to the code. Pure logic (utils, hooks, interceptors, SEO helpers, translations) must have tests. Type-level guarantees are tested with `@ts-expect-error` (see `src/hooks/__tests__/useTranslations.types.test.ts`).

## Git

- Conventional Commits, enforced by commitlint: `type(scope): subject`, lowercase, imperative, header under 100 characters, English, no trailing period. Types: feat, fix, docs, chore, style, refactor, ci, test, revert, perf, release. See `commit-message-instructions.md`.
- **Never add `Co-Authored-By` trailers or any AI attribution** (no "Generated with ..." lines) to commits, PR descriptions or code.
- Do not commit, push, amend or rewrite history unless the user asks. Husky auto-fixes staged files, runs `pnpm verify` against the staged index, checks the commit message, and verifies the outgoing revisions before push. Keep the same checks in CI and let Husky run when making commits or pushes.
- Default branch is `main`. Do not touch `legacy-main` or the `gitlab` remote.

## Codex-specific notes

- Prefer targeted commands (`pnpm exec vitest run <file>`) while iterating, then the full definition of done once.
- The sandbox may block npm downloads and the demo API. Report any checks that cannot run and their actual errors.

## Approved framework-native SEO and legacy independence (D14/D15)

Follow [Dynamic SEO architecture](docs/seo/DYNAMIC-SEO-ARCHITECTURE.md) and [Legacy exclusions](docs/migration/LEGACY-EXCLUSIONS.md). One dynamic App Router page per entity type (`stock/[symbol]`, `sectors/[slug]`, `glossary/[slug]`), thin distinct page entry per distinct feature, one validated entity/URL registry, shared existing buildMetadata/JSON-LD/translation helpers; sitemap, metadata, breadcrumbs, static params and internal links agree. No one-page-per-ticker source files, duplicated title/description tables, client-only SEO, SPA catch-all for all features, postbuild Vite HTML shell generation or unbounded build-time upstream calls. Preserve actual public URLs/status and no-JS content; choose native rendering/cache mode per evidence. Do not enable Cache Components globally until isolated compatibility/freshness proof and D04 approval. No new indexed combinations or provider assumptions.

Do not migrate Lovable runtime, editor/preview broker, Lovable SDK/tagger, generated Lovable MCP manifest/handler, Lovable AI Gateway/Cloud, configuration/keys or Vite-specific glue. Keep actual business logic, verified data contracts, public SEO assets and features; AI reports go via non-Lovable server-only BFF with D05 confirmed provider and fallback. Product MCP transport excluded, independent external consumer scope/PWA pending D06. Developer MCPs/skills/plugins approved for the selected runtime are unaffected by D15; D11 and skill/security governance still apply. No deletion of V1 files/services or all Supabase usage by association; any remaining independent service needs evidence and owner scope. Audit source/dependencies/lockfile/config/network/build; docs/tests may mention forbidden names for migration evidence, not executable integrations. Do not mark parity complete by copying legacy code or deleting a real capability. No unapproved phase changes.
