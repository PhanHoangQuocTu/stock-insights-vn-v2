# Font evaluation — D01-F

Status: owner approved evaluating both candidates on 2026-12-14. Final font choice is OPEN. This is an evaluation protocol, not test results or authorization to change production fonts. Keep existing V2 font pipeline as the baseline until selection is approved.

## Candidates

| Candidate | UI/body | Financial numbers / mono | Baseline |
|---|---|---|---|
| A | Inter | JetBrains Mono | V1 DESIGN.md |
| B | Geist | Geist Mono | V2 src/config/fonts.ts and globals.css; verify actual files/weights |

Inspect actual font versions, licenses, available weights, subsets and local assets in both pinned repositories. Avoid external runtime font requests where the existing self-hosted pipeline can support the candidate. Do not install dependencies, change committed font assets or switch production configuration during Phase 0 without approval. Use isolated prototypes or existing assets; report any missing artifact or tool. P1 may execute approved evaluation before final implementation.

## Controlled comparison

Use identical content, semantic markup, component layout, color tokens, font sizes, line heights, network/CPU throttling, browser and viewport for both candidates. Capture both Light and Dark, vi/en, mobile (320/375/390px), tablet (768px) and desktop (1440px). Include a dense Market table, StockDetail chart labels and key facts, long Vietnamese company names and glossary/guide paragraphs. Use synthetic sample values or pinned fixtures, not misleading live claims. Record exact files, weights, subsets, test device/browser/build/commit and cold/warm conditions.

| Criterion | Weight | Evidence |
|---|---:|---|
| Vietnamese and English legibility | 30% | diacritics (ă â ê ô ơ ư đ, tone combinations), clipping, glyph fallback, readability at small and body sizes, zoom |
| Financial data readability | 25% | tabular digits, decimal alignment, VND and percent, signed changes, similar glyphs 0/O and 1/l/I, stable widths on quote refresh |
| Loading and rendering performance | 25% | transferred WOFF2 bytes and request count, preload behavior, cold/warm LCP and CLS, fallback metric match, no layout shift/font flash regression |
| Visual coherence and responsive fit | 15% | headings, dense tables, long labels, wraps, whitespace, hierarchy in both themes |
| Maintenance and licensing | 5% | available license, reproducible assets/version, next/font integration, supported weights/subsets, dependency cost |

Score 1–5 per criterion using explicitly documented observed evidence (1 poor, 3 adequate, 5 excellent); weighted score = sum(weight × score / 5). The weights are proposed evaluation rubric, not measured findings. A candidate with missing licensing, missing essential glyphs or unapproved material performance regression cannot win solely by score. No automatic winner: show the measured results, tradeoffs, screenshots and recommendation to the owner, then wait for final selection. If a criterion cannot be measured, mark NOT RUN and do not invent a score. Prefer one coordinated sans/mono pair rather than loading both pairs in production.

## Report template

- Baseline SHAs, font assets/weights/subsets/licenses, test environment and commands.
- Side-by-side screenshots and measurements for both themes/locales and representative viewports.
- Raw per-candidate results; weighted scoring with rationale only for measured criteria.
- LCP/CLS lab results and transfer bytes; do not claim field CWV without field data.
- Glyph, numeric alignment, overflow and accessibility findings.
- Recommendation, limitations, unresolved owner questions and approval record.
- After approval, update D01-F and design tokens/config plan, rerun regression and theme/SEO/performance checks.

No ranking benefit is promised by choosing a particular font. Readable text, stable rendering and meaningful server-rendered content are the goals.

## P0 vendored asset inspection — 2026-12-16

See [component/style evidence §5 and §10](../migration/evidence/P0/component-and-style-inventory.md) for the exact pinned font blob IDs, bytes and cmap/fvar/name findings. Both current Geist WOFF files are Version 1.200, wght 100–900 (400 default), but lack tested Vietnamese code points including ơ, ư, ắ, ệ, ộ, ờ, ữ and ₫, plus U+0309/U+0323. The checkpoint reviewer independently decoded the same blobs and reproduced the coverage findings. V1 package lock versions are not exact font-face revisions; V1 binary subsets/license still need reproducible evidence. Font fallback/shaping, payload, preloading, LCP/CLS, contrast and controlled comparison are NOT RUN. Evaluate complete essential glyph coverage before a permanent font selection; actual transferred font bytes/format (not assumed WOFF2) must be measured. No final D01-F choice, dependency change or asset replacement approved.

## P0 comparative static discovery — 2026-12-16

See [font, design system and accessibility deep review](../migration/evidence/P0/font-design-system-accessibility-deep-review.md). The integrity-checked local pnpm cache report supplies candidate A's face metadata, subsets, license notices and 187/187 precomposed repertoire coverage; original locked tarball integrity was not independently reproduced. The delivery review independently decoded both pinned candidate B files, excluding U+FFFF's terminal segment (645/648 mapped code points) and reproduced coverage 98/187, missing 89 including ₫, and Geist Sans tnum/Mono default 600-unit advances. Combining marks, complete qualified binary assets and fixture shaping/fit require verification. Inspect identical content and layout for family comparison, then compare packaging/preloads separately; .next artifact observations have no independent build provenance or transfer measurements. No empirical weighted score/final selection. FDA-01–FDA-03 proposed, NOT RUN. Prior unavailable V1 face metadata is now supplemented by local cache evidence, not verified original tarball provenance. D01-F OPEN; no new font assets, configuration, typography tokens, palette, performance budgets or implementation approved.
