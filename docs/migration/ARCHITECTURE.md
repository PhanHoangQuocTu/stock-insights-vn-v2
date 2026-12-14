# Target architecture — server-first modular Next.js

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

## Boundaries

- src/app: route entry, layouts, metadata, status, loading/error/not-found, HTTP handlers; thin and no domain computations. Use [locale] and existing route helpers.
- src/modules/<PascalCase>: product feature composition, feature-local components/hooks/const/type; default Server Component, small client islands. Shared components belong outside only when genuine common contract exists.
- src/components/ui: existing shadcn primitives; no product logic. common/layouts/form-field/seo retain existing structure; a finance-specific shared namespace is allowed after demonstrating reuse.
- src/api/<domain>: V2 keys.ts, requests.ts, queries.ts, mutations.ts (only when needed), type.ts, schema.ts (as needed), index.ts. Typed BFF DTOs and client queries. Never export server-only implementation through browser-importable barrel.
- src/server (new, proposed approved architectural direction): provider adapters, service orchestration, caches, validation/security; mark server-only entrypoints. Dependencies: route/RSC -> service -> adapter -> configured host. No arbitrary URL proxy.
- src/lib: deterministic domain functions without React, network, locale formatting or browser state. Organize migrated logic into coherent domains only when needed. Preserve algorithm behavior before refactoring.
- src/stores: client-only local preferences/portfolio/watchlist/alerts selectors as appropriate; TanStack Query owns remote state, not Zustand.
- src/messages: typed namespaces en/vi; existing locale helpers; no user-visible hardcoded strings.

## Data flows

Browser -> TanStack Query -> src/api requests -> same-origin /api route -> server service -> upstream. RSC -> same server service directly (never self-fetch /api). Share normalized DTO, validation, keys and snapshot metadata. Existing getApiRequestClient() is a demo pattern; do not expose provider origins or secrets in a shared Axios bundle. Keep proxy.ts locale/redirect work only. The /proxy/posts demo alias is not the product BFF.

Initial public HTML includes company identity, text, relevant links and meaningful available facts. Server data can hydrate TanStack Query via request-scoped QueryClient/dehydrate/HydrationBoundary when useful; no cross-user query cache or immediate redundant fetch. Poll only data that needs freshness; use explicit staleTime matching source contract. Suspense boundaries isolate slow sections. Use server/client composition with serializable props; do not put use client on entire route or global barrel. Client chart can be lazy-loaded within a client boundary with stable reserved space and textual equivalent.

## Rendering matrix
Home/market/stock/sector: server-first, static stable content plus runtime/cached market snapshots, client interactivity. Glossary/guide/legal/about/donate: static where valid. Personal tools: static server shell + browser-only data, noindex. AI report: on demand, noindex standalone, never generate during build or crawler request. Use generateStaticParams only with local known route data and measured build budget; never perform one upstream call per ticker at build. ISR/cache directives depend on installed Next version and hosting semantics. Cache Components is an evaluation, not blanket enablement (D04).

## Architecture acceptance
No upstream secrets in client assets; no duplicated engines; no cycles or broad client boundaries; typed contracts and dependency direction; production-equivalent behavior. Existing V2 conventions in AGENTS.md continue. Check local installed Next docs before use; official reference links in SEO acceptance. All new architectural abstractions require rationale and a test. See API mapping and performance.

Mandatory companions: [SERVER-RELIABILITY](../architecture/SERVER-RELIABILITY.md), [DATA-INTEGRITY](../business-rules/DATA-INTEGRITY.md), [QUALITY-GATES](../engineering/QUALITY-GATES.md). Do not let separate agents create parallel APIs, stores, components or math engines; share contracts and assign one writer per overlapping scope. Treat unresolved provider definitions, hosting, cache semantics and numeric precision as blocked decisions, not implementation defaults.

D14: one typed entity registry and index policy feeds thin dynamic route modules, static params, shared metadata/JSON-LD, sitemap, internal links and breadcrumbs; reuse V2 helper before splitting, no hand-coded per-entity pages or metadata. See [Dynamic SEO architecture](../seo/DYNAMIC-SEO-ARCHITECTURE.md) for request/render/cache and status contracts. D15: reject Vite shell/prerender/SPA rewrites and Lovable-specific integration; migrate independently verified pure domain code/contracts, not platform glue. One non-Lovable server-only AI report service/BFF; no generated preview auth or Lovable MCP transport. See [Legacy exclusions](LEGACY-EXCLUSIONS.md). D05/D06 govern remaining independent provider/external interfaces, not permission to port Lovable.
