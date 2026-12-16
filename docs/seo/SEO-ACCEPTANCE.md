# SEO acceptance criteria and evidence

Status: migration specification; product implementation not started. Baselines: V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `54bd40459e6d060cdc76ddc65f9483d547e752c2`. See [decision register](../migration/DECISIONS.md) for unresolved items.

For each indexable V1 URL compare production-mode V2 status and raw HTML without JS. Manifest has path, locale, type, status, indexability, canonical, reciprocal alternates, expected heading, source and evidence. Assert every valid URL yields useful 200 content or approved one-hop permanent redirect; no 200 soft-404, loop or accidental noindex. Invalid tracked entities have genuine 404; transient outage must not convert valid identity into not-found. Test headers and streamed responses with real GET; inspect rendered browser separately.

Required suites:
- Full manifest crawl against controlled environment; HTML parser validates title/description, single canonical, hreflang, index directives, h1, meaningful content, internal anchor destinations and status.
- Sitemap diff vs V1, reciprocal locale paths, canonical host, no private/demo/invalid/filter URLs; honest lastmod.
- Structured-data parse/escape and visible-content agreement; validate eligible schema separately; OG/Twitter and verification files.
- SEO no-JS smoke on all route templates and full manifest automated checks; representative live/upstream-down pages, both locales, static/dynamic routes; no stale claim presented as current.
- Robots and headers production/staging; staging must not be publicly indexable. Test query/case/trailing slash/legacy locale redirects, invalid paths, refresh/direct links, CSS/JS crawl access.
- Crawlable pagination/internal links and no orphan stock/sector/glossary entries. Verify analytics consent and no duplicate page_view.
- Performance and a11y gates from TEST-STRATEGY and PERFORMANCE. Track search baseline/cutover with owner-provided Search Console data.

Acceptance: 100% in-scope SEO URL parity (approved redirects count only when destination is equivalent); zero critical canonical/hreflang/status/indexability/broken link errors; no unapproved thin pages; all fixtures passing, audit artifact and independent reviewer. Lighthouse SEO 100 target on applicable routes, not a promise of rankings. No test may be weakened to pass.

Reference docs (check current official docs and installed version before implementation; references not independently browsed for this package):
- Next.js metadata: https://nextjs.org/docs/app/getting-started/metadata-and-og-images
- Next.js server/client: https://nextjs.org/docs/app/getting-started/server-and-client-components
- Next.js BFF: https://nextjs.org/docs/app/guides/backend-for-frontend
- Google migration: https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes
- Google localization: https://developers.google.com/search/docs/specialty/international/localized-versions
- Google helpful content: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Core Web Vitals: https://web.dev/articles/vitals
- WCAG: https://www.w3.org/TR/WCAG22/

Mandatory companion: [CONTENT-TRUST](CONTENT-TRUST.md) and [G05](../engineering/QUALITY-GATES.md). Raw HTML, HTTP status and useful content must be verified independently; financial claims also pass G03. References to BFF/server components and Google helpful-content guidance were checked for the hardening review on 2026-12-14; verify remaining references and installed versions when implementing. No ranking guarantee.

D14 mandatory additional checks: exact registry-to-route/sitemap/metadata/alternate/anchor agreement for all confirmed public entities, unique canonical per locale, valid known identity at outage, invalid symbol/slug 404 with real GET before response is committed, case/encoded/legacy URL normalization without loops, safe unknown vs temporarily unavailable distinction, entity additions/removals with test fixtures, no per-entity source page or duplicate metadata table, no AI/live price fanout during metadata/sitemap/build, useful server HTML without JS, streaming metadata and status under actual target build/runtime. Validate OG file convention precedence and safe source-backed JSON-LD. Test both supported cache strategies only if selected by evidence and D04; do not enable Cache Components blindly. See [Dynamic SEO architecture](DYNAMIC-SEO-ARCHITECTURE.md). D15 prohibits Lovable preview or gateway references from emitted public metadata/HTML/bundles. Do not accidentally remove valid search ownership/verification assets.

## P0 scoped fixture inventory

[SEO, SSR and dynamic routing deep review](../migration/evidence/P0/seo-ssr-dynamic-routing-deep-review.md) adds SEO-01–SEO-17 (all proposed, NOT RUN) without replacing the existing 57 A/C/L/S/M/FSD IDs or requiring a new runner. Test exact sets, locale/alternate channels including HTTP Link conditional policy, pre-flush status, valid entity with unavailable data, raw/no-JS/hydrated HTML, structured-data consistency, user-trigger and standalone auto-generation parity under F09, perf and service-worker cutover. G05 remains BLOCKED until actual controlled production-mode raw HTTP and browser evidence, independent review and applicable owner decisions.
