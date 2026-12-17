# Phase 0 independent sequential review — 2026-12-17

**Status:** independent read-only evidence review delivered; findings and owner decisions remain open. P0 IN PROGRESS; P1 NO-GO. This is a sanitized record of the owner's local Codex reviewer report, not a new product implementation, full financial certification, or release approval. The documentation delivery self-review and hosted CI corroboration below are distinct from the independent reviewer.

## 1. Scope, exact revisions and provenance

| Boundary | Evidence |
| --- | --- |
| V1 behavior reference (immutable pin) | `0119642e3c4da48b7f4e1b81aa97252e3e4db06d` |
| V2 original boilerplate application baseline | `54bd40459e6d060cdc76ddc65f9483d547e752c2` |
| Consolidated discovery base (PR #18 merge) | `2acb94841581af9c5f5293cd39959b4b508b28f6` |
| PR #19 reviewed head | `5bb3850dddf4b0843a537660a4fe033afe5d04d0` |
| V2 reviewed merge / task base | `8cd7312229b582bd4beb24d23f94a3b78485211d` |
| Review | Local Codex 0.178.0, canonical stockflow-independent-reviewer role invoked directly; distinct agent instance with owner-attested separation, no native worker. Public record retains role/runtime/pins, not private session/account identifiers or full transcripts. |
| Authorized scope | Read-only direct Git, local pinned source and in-memory synthetic checks; no product edits, new tools, external MCP, live provider calls, credentials, actual user data or deployment. |

Prior interrupted review stopped before private-source reads. After host diagnostics and owner attestation, the same independent reviewer preflight/session resumed the previously blocked review. This is not the author's self-certification. [D16](../../../engineering/MULTI-RUNTIME.md), [runtime security](../../../engineering/RUNTIME-SECURITY.md), [final discovery base](final-phase-0-readiness-and-decision-review.md), [handoff](../../../progress/HANDOFF.md).

## 2. Reviewer independence and effective boundaries

| Evidence class | Observation and limit |
| --- | --- |
| Owner-attested sequential handoff | Previous StockFlow author sessions, outstanding commands and related workers stopped; other observed Codex/Claude processes served unrelated tasks, not StockFlow. Reviewer instance did not author the reviewed documentation or resume author's context. Working-directory samples alone do not establish inactivity. Owner authorized exact pinned-source read-only inspection. |
| Owner host diagnostics, 2026-12-17 ICT | Initial V1 host mount was RW; restored dedicated RO bind mount and verified V1 and its CodeGraph path RO, V2 host RW. Both pins/clean status matched. This mount is temporary; recheck after restart or resume. No blanket host-wide isolation claim. |
| Owner active-session diagnostics | V2 cwd, Read Only (never), both user/project AGENTS.md shown. Session flags disabled hooks, plugins, apps, computer use, memories, goals, skill MCP dependency installation and web search. Visible hook events active zero; owner attested lifecycle hooks inactive; Stop was not visible in supplied hook screenshot, so inactivity rests on owner attestation and disabled feature flag. CodeGraph, Context7, OpenAI Developer Docs and Unity MCP disabled, each zero tools. Internal codex_tui remained connected (13 tools) but was not invoked. No inference about global removal, other sessions or first-party platform data policy. |
| Independently observed by local reviewer | Managed shell read-only/never; both checkout and index paths read-only; local IPv4/IPv6 TCP/UDP socket creation denied (EPERM), Unix sockets permitted; no connection or network request. Both pinned commits and clean working trees matched entry/exit, direct Git and in-memory checks. No external MCP, plugin, skill, native worker, credential or real user-data access. Canonical manual role, no native adapter execution claim. Earlier read-only temporary-file/PATH-alias diagnostic rejected writes; no created file reported. |
| Boundary of PASS | ISR-01/ISR-02 evidence supports only this selected reviewer and this reviewed SHA. Not a write-enabled runtime or cross-runtime/host privacy certification. MR-02/MR-03/MR-05/MR-06 and applicable ENV prerequisites remain open for future scope; D11 PARTIAL and D16 unchanged. |

## 3. Baselines retained and review limitations

| Invariant | Result attributed to local reviewer |
| --- | --- |
| Canonical feature IDs | 22 (F01–F22 once each) |
| Canonical risk/fixture specifications | 94 unique definitions: 57 original + 17 SEO + 6 SRP + 7 FDA + 7 SPD; all five definition ledgers unchanged from first parent, G00–G10 reference coverage |
| Legacy verification | 18 command bindings, script paths and blob IDs reconciled against V1 pin; actual scripts not executed |
| URL baseline | Unchanged source manifest, 685 neutral paths / 1,370 localized URLs / 4,110 expected alternate relations, eight bilingual sitemap entries and alternate relations spot-checked against pinned V1. Full XML equivalence separately corroborated at prior VFY-065; full deployed crawl not performed. |
| Role inventory | Earlier review counted 17 canonical, 17 Codex and 17 Claude IDs/paired bodies; agy fallback only. Local reviewer used canonical role; not native role parity. |
| Git delta | Original V2 baseline to reviewed merge: 42 commits, 111 paths, including 69 documentation/evidence, six root docs, 17 Codex adapters, 18 Claude agent files (including existing search adapter), one PR template. No application/dependency/lockfile/executable CI/build-config delta. First-parent change 12 Markdown paths, equal to reviewed PR-head tree; diff --check and relative Markdown target checks passed in local review. |
| Synthetic checks | 16 in-memory arithmetic and behavior assertions passed as reported by reviewer. Initial ledger parser miscounted cross-references as definitions; corrected scope and rerun passed. The individual 16 inputs/outputs were not enumerated as standalone fixtures; retain named reproduced samples below and aggregate observation, not invented subcases or executed test results. |

All 94 application fixtures remain NOT RUN. Baseline identity, existing behavior and documented test intent are not product parity or financial correctness. [Feature matrix](../../FEATURE-MATRIX.md), [verification map](verification-map.md), [URL manifest](url-manifest.md), [oracle](independent-financial-oracle-and-verification-architecture.md).

## 4. Finding disposition register

| Finding | Severity | Independent review status | Required disposition and scope |
| --- | --- | --- | --- |
| ISR-01 | High | PASS (reviewer only) | Owner attestation and exact session separation establish D16 handoff for this read-only review. Recheck at future handoff. |
| ISR-02 | High | PASS (reviewer only) | Effective disabled external integrations and shell evidence support current read-only scope; future writer containment separately BLOCKED under SPD-07 / D11. |
| ISR-03 | High | BLOCKED | Proposed bounded F19/F14 synthetic Foundation Slice 01 below; owner must approve exact assertions, deferrals, paths and isolated writer/verifier environment before edits. No whole-case fixture credit. D02/D04/D07/D08/D09/D11; D01-F before final choice/full P1 exit. |
| ISR-04 | High | BLOCKED | Provider meanings/rights, fees, ticks, settlement, rounding, oracle independent expectations and conformance require authority and execution. D03/D09/D10/D12. No financial output or publication acceptance. |
| ISR-05 | High | BLOCKED | Actual previous reader/worker compatibility, interrupted writes, deletion, stale tabs, rollback and sentinel cache restoration. D02/D06/D08/D09/D12, M14–M17/SPD-06. No writable cutover. |
| ISR-06 | Medium | BLOCKED | Preserve two approved F09 triggers, distinguish new requests from cached display; D05/D08 provider, crawler admission, refresh/failure and provenance decisions before implementation. |
| ISR-07 | Medium | PARTIAL | Canonical IDs/mappings intact and static assertion traceability established; executable V2 replacement/assertion-level parity and negative controls remain outstanding. |
| ISR-08 | Medium | PARTIAL in local reviewer; PASS for exact revision/hosted CI attribution after delivery corroboration | Local ancestry, merge-tree equality and 12-document delta verified; hosted CI unverified by reviewer. Separate hosted evidence below resolves attribution only. Preserve discovery, review and CI SHAs; no product gate pass. |

## 5. Risk-critical pinned-source observations (local reviewer)

The following are sanitized paraphrases of independently inspected V1/V2 behavior at the pins above. No live provider request and no real financial dataset accessed. Any methodology choice remains unapproved.

- **ISR-04 financial provider and oracle** — V1 stock parser scales prices by 1,000 and rounds before analytics; legacy quote tool uses raw closes then rounds output separately. Board selects the first ratio per issuer/code; Detail's reducer takes the last accepted ratio per code without issuer validation. Synthetic order gave board/Detail 12/20, reversed 20/12; a wrong-issuer final row changed Detail alone. An interior-bar correction collided with the observed count/tail-time/tail-close fingerprint. C3 synthetic entry-notional vs proceeds fee examples yield 196,000 vs 195,500 VND (500 VND difference). These are observed sensitivities, not approved semantics. V1 indicator reference skips nonfinite expectations and permits a last-place display difference; independent raw expectations, explicit missingness, exact money/discrete outcomes and approved indicator tolerances needed. Bind field units/period/finality/revision/adjustment/rights to dated authority, freeze separate expected values and negative controls for wrong scale/seed/fee/tick/threshold. [Provider evidence](provider-semantics-and-financial-data.md), [financial engine](financial-engine.md), [oracle](independent-financial-oracle-and-verification-architecture.md).
- **ISR-05 storage & rollback** — V1 reader chooses current transactions only for nonempty sanitized array. Clearing writes an empty array; populated legacy key can reimport on reload. V2-only marker cannot change previous reader. Original key preservation helps pre-cutover but does not guarantee round-trip after edits/deletion. Legacy worker activation removes other CacheStorage names. Require actual previous-reader and worker restoration, interrupted commit, stale tabs, deliberate final deletion, unrelated sentinel cache retained under M14–M17/SPD-06. IndexedDB candidate only. [Deep storage review](storage-migration-deep-review.md), [data migration](../../DATA-MIGRATION.md).
- **ISR-06 F09** — Stock Detail new report requires explicit action; standalone picker/deep link auto-requests after context ready. Cache can display prior report without new request; track fresh requests separately from cached display. Static noindex and raw GET cannot prove hydrated crawler admission. Direct fallback omits regeneration flag and snapshot session; parser can attach current caller asOf to cached text; failing configured edge transport does not automatically switch direct. A08/L01–L02/SEO-08/14 require zero report calls during raw GET, metadata, prefetch/build; legitimate hydrated auto-generation, bounded crawler admission, no-key/quota/unavailable, cancellation and failed refresh fixtures. Keep both triggers; settle D05/D08 first. [Legacy integration](legacy-integrations.md), [SEO deep review](seo-ssr-dynamic-routing-deep-review.md).
- **ISR-07 parity and verification** — aggregate V1 verify does not invoke the 18 specialized scripts; verify:semantics can report violations without failing; verify:stock-seo outage case can accept missing H1/robots evidence. Replacements must fail on missing evidence, cover guide progress/reset, share/clipboard outcomes, news-dialog focus and exact CSV export content; retain F14 grouped browse, 19 term pages per locale, links and real invalid-term 404. New Glossary search deferred. [Feature matrix](../../FEATURE-MATRIX.md), [verification map](verification-map.md).
- **ISR-08 revision** — first-parent 12 docs paths, PR-head tree equality and diff check as above. PR #17/#18 historical main runs cannot certify PR #19. Hosted attribution resolved separately below.

No new canonical fixture IDs. New findings refine acceptance/attribution rather than replacing source risks.

## 6. Foundation Slice 01 proposal (not approved)

Candidate only: F19 shell/localization and a fixture-only F14 dynamic route proof. Reuse layout, components and baseline font assets; Light/Dark/System, both locale prefixes; one native glossary detail template; known synthetic pair /vi/glossary/rsi and /en/glossary/rsi; unknown slug in each locale; fixture directory linking to known term. Existing V2 pin uses English default/as-needed prefix and Home only in indexable routes; reviewer observed installed Next docs about late notFound() and HTTP 200. Require actual production-mode status rather than relying on a page appearance. No public rollout, real provider data, product claims, final font selection, tracking, AI, PWA or business-data writes. Explicit prefix/redirect/canonical/host/rendering rules, fixture ownership and isolated writer and verifier environment need owner disposition. This does not approve route membership, rendering strategy, TTL/cache, dependencies, host or implementation.

| Existing parent IDs | Proposed assertion variants within candidate only | Explicitly deferred / no parent credit |
| --- | --- | --- |
| SEO-01, SEO-02, SEO-03, SEO-04 | Exact fixture set and source dates, both locale prefixes authoritative despite conflicting preference/headers; approved root/unprefixed redirect status/location/query preservation, known pair and unknown slug real 404 before streaming, useful error HTML and zero upstream calls. | Full 1,370 URL set, stock/sector/removed-entity and malformed-route matrix, public origin/redirect policy and exact crawl. D02/D08/D09. |
| SEO-06, SEO-07 | Localized metadata/alternate consistency, Vietnamese x-default, fixture member links, controlled nonproduction index protection; compare raw HTML/header/sitemap behavior under approved isolated policy. | Final public host, crawler/rights/robots and index policy, images and full route family; D02/D07. |
| SEO-09, SEO-10, SEO-12 | Useful no-JS HTML, localized landmark/H1/anchors, fixture-only same-locale link graph, metadata/schema facts match synthetic visible content and dates. | Full directory reachability, real identity/publication claims, filtered/financial/AI pages, factual verification; D07/D10/D12. |
| SEO-15, SEO-16 | Raw/no-JS/hydrated consistency; scoped build and route timing/call counters, zero financial/AI calls during build, metadata, sitemap and route loads. | Full rendering/build/cache/outage/performance, approved budgets and topology; D04/D09. |
| M13, M18; FDA-04, FDA-05, FDA-07 | Shell preference variants only: denied storage, invalid prefs, reload/locale, first paint/hydration, keyboard focus/dismissal, localized reflow/reduced motion; both locales, Light/Dark/System with both OS preferences, required viewports. | Portfolio persistence, personal storage/session/rollback, broader interaction scope, full font comparison and financial display; D01-F/D08/D09. |
| SPD-07 | Future scoped writer and verifier environment independently verified, separate reviewer boundary for changed SHA. | Current reviewer portion only passed, no future writer grant. D11/D16, ENV prerequisites. |

All parent IDs retain original meaning. Explicitly record partial assertion level, expected/actual, permitted isolated environment, deferred variant, responsible role, gate and decision dependency; no application fixture has run. Full F19 includes routing, search, footer/legal, header/mobile navigation, skip link and 404; full F14 grouped browsing and all 19 term pages per locale remain required. Full P1 font evaluation and route family proof remain requirements. [Roadmap](../../ROADMAP.md), [SEO fixtures](seo-ssr-dynamic-routing-deep-review.md), [font/design/accessibility fixtures](font-design-system-accessibility-deep-review.md), [security fixtures](security-privacy-deployment-readiness.md).

## 7. Separate hosted CI corroboration (documentation delivery)

The delivery self-review queried exact V2 main, PR #19 metadata, workflow runs by SHA and trigger and jobs through the GitHub connector. It is not the local reviewer and did not repeat its private-source inspection.

| Event | Exact SHA | Run | Actual outcome |
| --- | --- | --- | --- |
| PR #19 pull_request | 5bb3850dddf4b0843a537660a4fe033afe5d04d0 | [49785180735](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49785180735) | Completed success; Quality and builds, Docker image both success |
| PR #19 merge/main push | 8cd7312229b582bd4beb24d23f94a3b78485211d | [49785644315](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49785644315) | Completed success; both jobs success |

Remote V1 main matches immutable pin; V2 main matches reviewed merge at task entry; PR #19 merged; base-to-merge exactly 12 documentation paths. Historical [PR #18 main CI 49782020721](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49782020721) and [PR #17 main CI 49778141935](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49778141935) retained at their own revisions. These checks resolve ISR-08 attribution only. No financial/SEO/storage/security/product gate credited from boilerplate CI.

## 8. Gate assessment at reviewed checkpoint

| Gate | Status | Remaining evidence |
| --- | --- | --- |
| G00 | BLOCKED for closure | Persist SHA-bound dispositions, address material findings and owner closure. Documentation checkpoint is scoped acceptance, not P0 closure. |
| G01 | NOT RUN | Native routes/registry and client/server boundaries, D15 exclusions on candidate. |
| G02 | NOT RUN | Executable parity and journeys including F09/F14. |
| G03 | BLOCKED | Authority, rights, independent conformance and cross-surface checks. |
| G04 | BLOCKED | Provider/contract qualification, failure and migration/recovery fixtures. |
| G05 | BLOCKED | Production-mode status, no-JS content, canonicals/alternates and full exact crawl. |
| G06 | NOT RUN | Browser/accessibility, localization, themes, reflow and font evidence. |
| G07 | NOT RUN | Measured baselines and approved D09 budgets. |
| G08 | BLOCKED for writer/product | Reviewer boundary scoped PASS only; writer and product effective security/data flow. |
| G09 | NOT RUN for product | Exact PR #19 boilerplate CI separately PASS; applicable exact implementation candidate quality/test/browser checks remain. |
| G10 | BLOCKED | Topology, immutable artifact, previous-reader/worker restoration and monitoring/owner release. |

[Quality gates](../../../engineering/QUALITY-GATES.md); no application fixture executed.

## 9. Next authorized action — Findings Disposition & Owner Decision Resolution

1. Review the ISR register and all OPEN/PARTIAL decisions in [DECISIONS](../../DECISIONS.md); define which are material to P0 closure, exact first candidate slice, or later affected scope. No automatic closure or owner choice. Identify missing field/interaction traceability and necessary assertion subsets; use existing IDs and map each deferred assertion, gate, role, decision and future phase. Distinct recheck any material correction at its resulting SHA.
2. Prepare focused owner questions/options/impact/evidence for D02, D04, D07, D08, D09, D11 and exact Foundation Slice 01 scope, including safe isolated writer/verifier environment. D01-F remains open before final choice/full P1 exit; D03/D05/D06/D10/D12 and remaining rollout/rollback/provider/finance/storage decisions block their dependent work. Do not infer public host/policy, cache, provider or methodology from proposed fixture-only verification.
3. Obtain explicit owner disposition of material findings and P0 closure; independently recheck scope-specific prerequisites and verified writer permissions before any proposed P1 authorization. Full implementation and release gates remain separate.

Owner approved this documentation checkpoint, ISR-01–ISR-08, VFY-067, reported 16 synthetic assertions and exact PR #19 CI; retain 22/94/18/1,370 baselines and every OPEN/PARTIAL decision; self-review, exact-head CI and conditional merge; next P0 Findings Disposition & Owner Decision Resolution. Foundation Slice 01 is only a proposal. No source/CI/build config/dependency/permission changes, live data, deployment, P0 closure or P1 authorization.
