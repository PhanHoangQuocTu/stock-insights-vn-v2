# Next.js-native dynamic SEO architecture — D14

Status: owner-approved architecture direction, not implemented or benchmarked. SEO is the highest acquisition priority. Financial truth, stability, accessibility, security and feature parity remain release gates. D04 cache/runtime strategy and D09 budgets remain evidence-dependent. Related [SEO migration](../migration/SEO-MIGRATION.md), [SEO acceptance](SEO-ACCEPTANCE.md), [content trust](CONTENT-TRUST.md), [semantic HTML](SEMANTIC-HTML.md), [server reliability](../architecture/SERVER-RELIABILITY.md), [financial data integrity](../business-rules/DATA-INTEGRITY.md), [decisions](../migration/DECISIONS.md), [legacy exclusions](../migration/LEGACY-EXCLUSIONS.md).

## 1. Source evidence and objective

V1 pinned `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`: 1,370 unique committed sitemap URLs, 685 each locale; 624 stocks, 33 sector detail slugs and 19 glossary detail slugs per locale, plus 9 fixed public routes (including sector/glossary indexes). This is repository baseline, not Google index coverage/live status. Reconfirm actual production and current data manifest before release. V1 static shells/prerender/React Helmet and Vite rewrites were framework workarounds. Preserve outcomes, not their implementation.

V2 baseline `54bd40459e6d060cdc76ddc65f9483d547e752c2`: existing src/lib/seo.ts (buildMetadata, getLocalizedPath, getAbsoluteUrl, getLanguageAlternates, getRobots, JSON-LD builders), src/app/sitemap.ts, robots.ts, src/constants/routes.ts (currently Home only), locale layout metadata template/generateStaticParams, src/components/seo/JsonLd, existing i18n and server/client conventions. Inspect current local feature work and installed Next version before edit; GitHub baseline does not prove local source state. Reuse and evolve these contracts; do not build a parallel SEO library or rewrite unrelated components.

## 2. Route and module architecture

Use App Router native segments and thin page composition:
```text
src/app/[locale]/
  layout.tsx
  page.tsx
  market/page.tsx
  stock/[symbol]/page.tsx
  sectors/page.tsx
  sectors/[slug]/page.tsx
  glossary/page.tsx
  glossary/[slug]/page.tsx
  guide/page.tsx
  portfolio/page.tsx
  watchlist/page.tsx
  compare/page.tsx
  ai-analysis/page.tsx
  about/page.tsx
  privacy/page.tsx
  terms/page.tsx
  donate/page.tsx
src/app/sitemap.ts
src/app/robots.ts
```

Proposed paths follow verified V1 URL contracts. One dynamic page template per entity type, not a file for each ticker or locale. Distinct business features retain distinct page entry points; do not turn every route into a generic catch-all dispatcher or recreate React Router SPA. Pages compose src/modules feature views, shared UI/finance/layout primitives and validated server services. RSC by default, small client islands for interaction. No client-only Helmet/SEO provider or postbuild HTML cloning. No dynamic feature subpages or indexable filter/compare combinations without separate owner scope.

## 3. Shared entity/URL registry and resolution

One verified data source per domain (migrate pinned stock symbols/metadata/names, sector mapping and glossary content after auditing definitions and rights). Derive typed registry views rather than copying the same entity arrays into metadata, sitemap, navigation and page components. Stable IDs, canonical path/slug, locale availability, verified display name, entity identity/exchange/sector, public index policy, content version/date when known, status and redirect mapping when explicitly approved. No invented fields, slugs, names or data. Registry storage/runtime strategy depends on approved data source; no new database or cache service by default.

Resolver distinguishes valid, unknown, retired/renamed, temporarily unavailable source and invalid input. Normalize known ticker case consistently, validate decoded path/locale/slug, reject malformed/unknown values and unsafe path interpolation. Do not create indexable routes just because a path matches a regex. Known company identity remains usable during quote/API outage, with truthful missing/stale state. No redirect to home for invalid entity. Retired/renamed handling requires verified identity and approved equivalent destination; do not silently remove old URLs. Locale availability reflects actual equivalent content, not guessed translations. Sitemap contains only eligible known canonical entries; no dynamic arbitrary query crawling.

Use registry for navigation/link helper, route resolution, generateStaticParams where appropriate, metadata, breadcrumbs, sitemap, OG and verification manifest. Avoid a single huge client bundle containing all registry/data; keep server-only where appropriate; provide minimal typed search data when feature requires it. Pure helpers and validated snapshots shared without importing server credentials into client code.

## 4. Central metadata contract

Reuse src/lib/seo.ts existing buildMetadata and locale/site helpers. Add typed domain templates for stock, sector, glossary and fixed routes; split into small focused files only when complexity warrants. One policy for canonical, hreflang, x-default, robots and absolute URLs. One metadata builder per route type, not handwritten per-entity strings or repeated canonical logic. Layout owns site identity, title template and defaults; page exports native generateMetadata for dynamic/locale-specific content. Static metadata only where appropriate. In Next 16 await async params in page/generateMetadata; parent generateStaticParams receives resolved parent params per installed API. Reuse server translation helpers/typed en/vi keys; no hardcoded language text in metadata. Keep /vi and /en (D14), update next-intl and helper together; x-default follows approved vi policy, preserve production origin, approved legacy redirects. Validate metadataBase/absolute host/trailing slash/case/encoding and no duplicate suffix/site name.

Titles/descriptions: verified entity identity and accurate page purpose; localized useful phrasing, no unverified price, fabricated freshness/date/analysis, keyword stuffing or claims of guaranteed return. Metadata does not depend on volatile quote, AI report, personalized storage, theme or tracking. Cache or request-memoize stable identity only where appropriate; same resolver used by page and metadata (React cache is render/request memoization, not persistent data cache). Axios is not automatically Next fetch-cache. Do not call same-app BFF from RSC. Explicitly build nested Open Graph/Twitter objects to avoid shallow merge loss; use current layout/site defaults; if adopting dynamic OG files, test file-based metadata precedence, bounded image generation, safe validated inputs and fallback, no live data/remote image fanout. JSON-LD using existing safe serializer, real visible content, breadcrumb and supported types only; no false rich result eligibility. Use source/as-of and methodology in visible body.

## 5. Rendering and caching decision matrix

Dynamic routing is not synonymous with SSR. Metadata generation is not a cache mechanism. Choose per-route and per-data policy, measure actual runtime. Approved direction:
| Content | Preferred rendering direction | Constraints |
|---|---|---|
| Glossary detail, guide, legal/about/donate | static/SSG when content verified and stable | local validated data, complete meaningful HTML |
| Stock identity, methodology, links | server-rendered stable shell, static/on-demand cache where compatible | no live quote calls during build or metadata, identity available before streaming for invalid entity status |
| Stock quote, indicator, recommendation | server snapshot with approved freshness + client refresh where needed | same verified snapshot/engine, never stale-as-live, no AI generation on crawl |
| Market, sector, home | server-first composition, selective caching of stable/validated data | no unbounded fanout; meaningful HTML and links |
| Company profile, financials, history | resource-specific server cache if validated | verified report/adjustment/version/session metadata; no blanket TTL |
| Portfolio/watchlist/compare/AI | server shell plus scoped client state/on-demand server report | noindex per approved policy, no personal shared cache |

Start with existing Next configuration; Cache Components is currently not enabled at baseline. Standard caching mode: evaluate static generation of stable verified local entities, selective known param generation, on-demand rendering/ISR where compatible, explicit cache and invalidation by installed Next version and hosting. generateStaticParams is not called again on ISR; do not assume it discovers new symbols. Only pre-generate routes based on local/approved data and measured build budget. Do not set dynamicParams=false if valid future entities must resolve without rebuild; validate all runtime params regardless. True dynamic SSR is acceptable when necessary. No blanket force-static or force-dynamic. No static export if runtime BFF is required. Keep request memoization, persistent server data caching, rendered route cache and TanStack Query cache distinct; cache keys include source/symbol/exchange/interval/period/adjustment/version where relevant.

Evaluate Cache Components in an isolated proof of concept only with owner-approved D04 scope, installed docs and target runtime. With it enabled, route config/caching model differs (use cache/cacheLife, runtime Suspense, metadata constraints; do not mix legacy segment flags blindly). If generateStaticParams is defined in that mode it must provide at least one valid param in current official docs; verify installed version. Avoid fake placeholder entities; validate representative real known params and runtime paths. Without generated params, confirm required Suspense handling. Check next-intl, static shell/runtime, revalidation, metadata/OG, status, build and provider failure. Do not enable globally until evidence, reviewed design and owner approval. No arbitrary TTL or stale tolerance. Preserve data contract and verified as-of; no personal cache, no new distributed cache by assumption.

## 6. SEO crawl, HTTP status and sitemap

Entity existence must be resolved before response headers are committed. Do not assume notFound() inside a late streamed boundary yields HTTP 404; Next.js streaming can commit 200 first. Use appropriate early resolver/layout/page/loading-boundary arrangement, test actual GET and noindex for invalid routes; do not hide soft404 with a message. Proxy middleware remains lightweight locale routing/approved redirects, no expensive upstream fetch. For known identity with temporary upstream failure, truthful useful content and separate missing/stale status; do not label delisted or 404. For full service outage choose documented status/error handling; no fake success. Test native streaming metadata and supported bot handling; do not force user-agent cloaking or require browser JS to inject metadata. Verify raw response body, headers, no-JS DOM and hydrated browser; metadata may stream under supported Next behavior. Test appropriate crawler/social preview output.

sitemap.ts derives exact canonical paths and locale alternates from validated registry and fixed public routes. No manual per-ticker file or duplicate list. Include both languages only where corresponding content exists; no query filter variants/private/demo/API/invalid paths. Honest lastModified only when verified meaningful content update; no current build timestamp. At pinned 1,370 URLs a single sitemap is sufficient; split with native generateSitemaps only if future scale/evidence requires it. Non-production empty sitemap/noindex and access protection where appropriate; verify production policy. Internal links are native crawlable anchors, stable pagination/discovery path; no orphan stock/sector/glossary. No mass-generated thin content. Each page provides useful distinct identity/context, methodology, links and available validated facts, semantic headings and accessible chart/table alternative. Do not fabricate numbers for SEO.

## 7. Implementation and verification sequence

P0: audit actual local code and V1 route/source/SEO test assertions; exact entity/URL manifest, known vs unknown/retired status, current helper and rendering/cache/runtime constraints. Ask owner about data/rights/precision/provider/hosting when unclear. P1: establish shared registry/URL/metadata contract and representative route PoC using verified stable data, no financial live fetch in build, no new feature scope. P2/P3: validated server services and canonical engine/freshness. P4/P5: dynamic stock/sector/glossary templates, content/links, shared components. P8/P9: independent full parity + SEO/performance/reliability. Do not discard valid work already implemented locally; identify smallest safe refactor and evidence first. No phase promotion implicitly approved.

Acceptance:
- Exact V1 manifest set (currently 1,370 distinct paths at pinned baseline), reciprocal alternates and correct canonical, approved redirects only; additions/removals tested as sets, not counts alone.
- One shared template per entity kind; demonstrate adding a verified fixture entity requires no source page or new manual SEO entry, registry generates path/metadata/sitemap; unknown fixture never indexable.
- For both locales and representative known/invalid/encoded/case/legacy/retired routes, actual production-mode raw GET status and HTML, meaningful headings and links, canonical/hreflang/robots/schema, no-JS usability, hydrated no errors. Full manifest crawl in controlled environment before release; no unapproved live crawl/load.
- Instrument provider calls during build, sitemap and generateMetadata; no per-entity live price/news/AI call, no unbounded upstream work; compare cold/warm build and route timings/bundle/request counts, verify cache/freshness, failure isolation and no cross-snapshot contradictions.
- Component/style/semantic HTML gates unchanged; exact financial outputs and source/as-of; no fabricated data or false content claims. No Lovable runtime or Vite HTML-shell generators (D15).
- Existing pnpm verify and relevant tests plus approved new registry/metadata/URL/crawl/financial/browser checks. Run actual commands; record SHA, config, fixture inputs, outputs, failures, independent reviewer. No PASS based on plan.

Official Next.js references checked 2026-12-14; installed-version docs are required before coding:
- https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes
- https://nextjs.org/docs/app/api-reference/functions/generate-static-params
- https://nextjs.org/docs/app/api-reference/functions/generate-metadata
- https://nextjs.org/docs/app/guides/migrating-to-cache-components
- https://nextjs.org/docs/app/api-reference/file-conventions/loading
- https://nextjs.org/docs/app/getting-started/metadata-and-og-images

This contract is not proof of implementation, SEO rankings, runtime caching behavior or verified financial data.

## P0 deep-review evidence and unresolved implementation candidates

[SEO, SSR and dynamic routing deep review](../migration/evidence/P0/seo-ssr-dynamic-routing-deep-review.md) corroborates the exact historical manifest and identifies two framework-specific verification risks: (1) next-intl may emit a separate HTTP Link alternate channel, so test absent alternate relations if explicitly disabled, or exact agreement with HTML/sitemap, including canonical host and Vietnamese x-default if enabled; changing localePrefix alone is insufficient. (2) a notFound render after the earliest enclosing fallback commits headers may yield HTTP 200. Resolve identity before any enclosing stream flush; measure actual raw GET at the selected ingress. A closed static allowlist or lightweight validated registry check at Proxy is an evaluation candidate only, not an architecture decision. Preserve F09 click-to-generate on Stock Detail and standalone symbol/deep-link auto-generation after context readiness; no AI report requests from raw GET, metadata/build/sitemap/social images or prefetch. Hydrated crawler/abuse containment requires a parity-preserving decision (D05/D08), not a silent behavior change. Rendering strategy, TTL, infrastructure, header policy and URL membership remain open where not already approved under D14; G05 BLOCKED pending controlled runtime evidence.
