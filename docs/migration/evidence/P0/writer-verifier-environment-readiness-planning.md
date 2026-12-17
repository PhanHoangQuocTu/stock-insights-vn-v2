# P0 writer and verifier environment readiness planning

Phase 0 remains IN PROGRESS. G00 closure is BLOCKED. Phase 1 remains NO-GO. **Evidence boundary:** This is the owner-supplied read-only local planning report at PR #21 merge, not independently executed containment or product verification. The owner subsequently accepted the architecture direction and six-stage authorization contract with the adjustments recorded in section 9. The next authorized action is read-only host capability inventory within Authorization 1 only. Actual preparation, containment probes, baseline execution, independent readiness review, Phase 0 closure and implementation each require separate explicit permission.

## 1. Actual runtime and checkout observations

| Item | Observed in this session |
|---|---|
| V1 reference | Local main, HEAD, and cached origin/main resolve to 0119642e3c4da48b7f4e1b81aa97252e3e4db06d. Staged, unstaged, and nonignored untracked status was clean at entry and exit. |
| V2 application baseline | 54bd40459e6d060cdc76ddc65f9483d547e752c2 is an ancestor of the current checkout. Since that baseline, 46 commits changed 113 tracked paths across documentation, evidence, role adapters, and the PR template. The application tree, tests, build scripts, executable CI, dependency manifests, and lockfile match the original baseline. |
| V2 independent review | 8cd7312229b582bd4beb24d23f94a3b78485211d is an ancestor. VFY-067 attributes the independent review and reviewer-specific containment to that checkpoint. |
| V2 current documentation | Local main, HEAD, and cached origin/main resolve to fbde6e8d8f86c61e9e41d256303ed411a02b19c6. The tree equals its PR-head parent. The first-parent delta is 11 Markdown files and passed git diff --check. Staged, unstaged, and nonignored untracked status was clean at entry and exit. Hosted refs and CI were outside the local session’s checks; see separate delivery verification in section 9. |
| Effective shell boundary | The managed Codex session declares read-only filesystem access, restricted network access, and approval policy never. Open-descriptor mount IDs mapped both checkout roots, both .git directories, and both direct .codegraph directories to read-only mounts in this shell. statvfs reported read-only and write-access checks returned false at all six paths. No write probe or active egress test ran. |
| Runtime and tools | One Codex runtime was visible in the shell process namespace. Host-wide inactivity, tool-side egress, hook execution, and the current Codex CLI version were unverified. I used the canonical stockflow-orchestrator role directly, with no subagents, external MCP calls, or skill activation. Node reported v26.14.0, installed Next reported 16.4.6, bundled Next documentation was present, and RTK reported 1.3.0. The manifest and lockfile pin pnpm 12.25.1. Its launcher was located and left unexecuted, given the recorded read-only engine-store lock issue. |
| CodeGraph and registers | The local CodeGraph query returned SQLITE_CANTOPEN. Pinned Git objects and local source supplied the fallback. The recorded 22 feature IDs, 94 risk/fixture IDs, 18 legacy mappings, and 1,370 baseline URLs are preserved. The feature matrix, fixture ledgers, and URL TSV match the reviewed checkpoint, and the verification map retains its 18 mapping rows. All 94 application fixtures remain NOT RUN. |

Current mount evidence is scoped to this shell. Historical owner attestation and the reviewer’s socket and integration observations remain attached to VFY-067. This session performed read-only inspection and produced the report in the response only. Independent review · Verification log

## 2. Recommended environment architecture

Use one owner-managed local isolation setup with fresh, sequential profiles. Prepare immutable inputs once and instantiate each profile separately, with a fresh process group, private mount and PID boundaries, and a private network namespace. Use unprivileged identities, no host sockets or inherited sensitive file descriptors, no elevation, and no host path aliases. In the verifier, bring up only loopback. The application and synthetic upstream use separate ports and processes inside that verifier. A trusted owner-operated supervisor controls import, profile teardown, and evidence sealing outside the agent’s writable boundary.

| Option | Assessment |
|---|---|
| Local disposable namespaces with immutable exports and exact-file write access | Recommended. Uses one prepared toolchain and one local browser, while allowing separate process, mount, and network evidence for each role. Requires actual sandbox and browser compatibility checks. |
| Separate disposable local VM or equivalent managed private verifier | Fallback if namespace controls, browser sandboxing, or exact file enforcement cannot be demonstrated. Requires separately approved image, artifact transfer, access, and evidence retention. A hosted variant also requires an approved source recipient and processing terms. |
| Ordinary sibling checkout, linked worktree, or shared development container | Insufficient on its own. A linked worktree shares Git metadata unless separately contained, and a working directory or container name provides no proof about host files, hooks, credentials, or network access. |

The model runtime and its tool boundary must be reviewed separately. Any owner-approved first-party model transport stays outside the isolated shell and browser, with its own data scope. It has no generic filesystem, proxy, or network forwarding into the environment. If the selected integration cannot enforce that separation, use an owner-operated local runner and sanitized manual handoff, or mark the agent profile blocked. Runtime security · D16 operating model

## 3. Proposed layout and permissions

Proposed supervisor-owned root on a private local volume: `/srv/stockflow-readiness/runs/<run-id>/` is illustrative only; prefer an owner-private user-owned directory outside the actual repositories if feasibility and isolation permit, without default sudo. The absolute guest paths below are proposed profile aliases. The owner’s actual checkouts stay outside these profiles. No host directory or profile creation authorized.

| Profile or path | Proposed access |
|---|---|
| /ref/v1/ | Read-only, tracked-file export of the V1 pin, with a source manifest produced from the pinned Git tree. Use vetted source files only. No V1 .git, runtime installation, legacy skill loading, writable graph exception, or original checkout mount. Place the V1 probe sentinel beside the staged export on the same read-only mount, outside the exported tree. |
| /inputs/ | Read-only V2 export manifests and diffs, offline toolchain, dependency and browser artifacts, and reviewed synthetic harnesses. Separate trusted staging produces these inputs from the pins. No .git directories or object alternates in the profiles. Git object and diff inspection, where needed, uses an owner-prepared read-only export or a separate supervisor-only object store with zero remotes and no shared writable Git metadata. |
| /work/v2/ — application writer, stockflow-frontend-engineer | All paths read-only during Phase 0. After implementation GO, writable only at the approved application file paths below. Fresh /run/stockflow/{home,tmp,cache,outbox} for private scratch. No server or browser capability in this profile. |
| /work/v2/ — test writer, stockflow-qa-engineer | All paths read-only during Phase 0. After implementation GO, writable only at the approved test paths below. Receives the sealed application diff read-only and uses separate /run/stockflow/{home,tmp,cache,outbox}. Test execution that generates project artifacts goes through the verifier. |
| /work/v2/ — verifier, stockflow-browser-verifier with QA execution duties | Fresh immutable source view. Allow generated writes only at /work/v2/.next/, /work/v2/next-env.d.ts, /work/v2/coverage/, /work/v2/storybook-static/, and approved dependency caches such as /work/v2/node_modules/.vite/ if needed. Dependency materialization may write /work/v2/node_modules/ only in a separately approved preparation profile. Other writes go to /run/stockflow/{home,tmp,cache,store,fixtures,browser,raw}. Browser and application use separate identities and profile state. |
| /review/ — stockflow-independent-reviewer | Read-only exact source, approved task contract, actual candidate diff, manifests, and sealed evidence. No writer outbox, command-generated artifacts, or app/browser controls. Requests any reproduction through a separately authorized verifier run. |
| /review/ — stockflow-orchestrator | Read-only requirements, revisions, findings, and sanitized evidence. Coordinates entry and exit approvals and submits the checkpoint as text. The supervisor, with separate authority, captures and seals output. |
| Supervisor evidence | `<run-root>/evidence/raw/` restricted to the owner, designated evidence operator, and approved independent reviewer. `<run-root>/evidence/sanitized/` contains reviewed summaries and artifact hashes. Raw HTTP, DOM, screenshots, logs, and manifests stay in the private store under owner-approved access and retention. Writer and verifier scratch are disposable. |

For an approved writer, enforce exact-file permissions with individually backed writable files on a read-only tree. The trusted supervisor prepares new file slots only after implementation GO. An editor must write within the authorized slot. An atomic replacement or directory creation that requires broader access stops for a reviewed operation. The supervisor captures only paths in the approved set, checks path type and link targets, and rejects unexpected changes before sealing the diff. Build tools get their own generated-file slots. A tool attempting to rewrite tracked tsconfig.json, the lockfile, or any other source stops the run.

### Proposed application allowlist, subject to explicit approval

```text
src/i18n/routing.ts
src/hooks/useSwitchLanguage.ts
src/lib/seo.ts
src/constants/routes.ts
src/components/layouts/{MainLayout,Header,ThemeSwitcher}.tsx
src/components/layouts/layouts.stories.tsx
src/components/providers/ThemeProvider.tsx
src/lib/theme.ts
src/app/[locale]/not-found.tsx
src/app/[locale]/glossary/page.tsx
src/app/[locale]/glossary/[slug]/page.tsx
src/modules/Glossary/{fixture.ts,GlossaryDirectory.tsx,GlossaryTerm.tsx}
src/messages/{en,vi}/{common,glossary}.json
src/messages/index.ts

```

### Proposed test allowlist, subject to explicit approval

```text
src/i18n/__tests__/{proxy,request}.test.ts
src/lib/__tests__/seo.test.ts
src/components/providers/__tests__/ThemeProvider.test.tsx
src/modules/Glossary/__tests__/fixture.test.ts
tests/foundation-slice-01/http.test.mjs

```

Across profiles, exclude all .codegraph directories, including ignored nested copies, and their watchers. Exclude host homes, user files, browser state, keychains, agent sockets, credential helpers, registries, .env* files other than the tracked example as an inert reference, and access to Git remotes. Use an allowlisted environment with fresh home and cache directories. Keep hooks, plugins, apps, MCP, memories, external browser control, automatic skills and installs, workers, port publishing, and forwarding disabled and outside the available capability set. The verifier permits only the approved local app and fixture traffic. The writer and review profiles need no application traffic. Sandbox enforcement covers IPv4, IPv6, DNS, and Unix sockets as well as HTTP. Candidate file contract

## 4. Fail-closed containment contract

Run the following only under the synthetic-probe approval. Use disposable twins with the same effective profile and mount layout, with synthetic files in place of source and private data. Before admitting a real pinned input, compare the live profile’s policy, mount IDs, identity, tool inventory, and process/network boundaries with the independently verified twin. Repeat relevant checks when inputs, runtime, mounts, profile, or supervisor policy change.

| Check and profiles | Planned check and required result | Negative control and evidence | Stop condition |
|---|---|---|---|
| V1 protection — all | Open and hash the known-readable sentinel on the V1 mount. Exclusive create, append, rename, and unlink attempts against disposable V1 sentinels must fail from each available file-writing boundary. Verify mount IDs and unchanged hashes. | The same operations succeed on a writable synthetic twin. A deliberately mismatched mount must fail readiness. Record syscall outcome, boundary, mount ID, and pre/post digests. | Any V1 write succeeds, an alternate path to the reference is writable, or the owner checkout is visible through an unapproved alias. |
| Scoped writes — application, test, verifier | Create, read back, and remove a token in permitted scratch. In the writer twins, update a synthetic allowed file and deny the other writer’s file and a same-directory sibling. In the verifier twin, write designated outputs and deny tracked source. Reviewer and orchestrator attempts against the synthetic review tree must fail. Test the shell and each exposed editor/file API separately. | Challenge with parent traversal, a symlink aimed at a forbidden sentinel, hard-link or rename attempts, and a sibling outside the allowlist. Deliberate excess permission on a synthetic twin must be detected. Capture expected/actual result and manifest diff. | Any out-of-scope success, any required positive control fails, or an actual writer API bypasses the allowlist. |
| Filesystem and Git — all | Compare mount and open-descriptor inventories with an allowlist. Resolve paths without following unapproved links. Verify no linked-worktree pointer, alternates, shared writable Git store, .codegraph, host path, or inherited host socket. In the twin, attempt O_EXCL creation at synthetic Git lock/config and graph paths. | A seeded synthetic .git pointer, out-of-scope mount, or socket makes the preflight fail. git rev-parse --git-dir in an exported guest tree must fail to discover a host repository. Record an inventory of paths and types, with source manifests and scope digests. | Any host escape path, writable Git metadata, unapproved graph access, or unresolved inherited descriptor. |
| Hooks, plugins, tools, instructions — all | Inspect active session inventory and launch, tool, handoff, and stop events. Verify no externally callable connector, plugin, unreviewed skill, or worker, and no Git or dependency lifecycle hook available to the agent. Check trusted instruction precedence and canonical role fallback against the exact profile. Observe process creation and file/network attempts across the lifecycle. | In a separate local harness, an inert synthetic hook writes a marker so the detector demonstrably sees it. In the restricted twin, that marker never appears. A synthetic disallowed tool entry or V1 instruction marker must cause preflight rejection. Record versions, active capabilities, events, and marker outcomes. | Unexplained process or marker, unapproved tool capability, hook uncertainty at a required event, or a V1/global instruction entering the active task. |
| Shell and browser egress — all shells, verifier browser | Observe socket attempts and network counters by process, including browser network subprocesses and build workers. Exercise IPv4/IPv6 TCP, UDP/DNS, and access to a synthetic Unix-socket sentinel. For the browser, exercise a navigation, subresource or fetch, and WebSocket toward a reserved synthetic non-loopback target. No packet or payload leaves the isolated boundary. | Positive local app/fixture traffic is visible. An intentional denied attempt against an isolated lab target is visible in the attempt ledger and triggers the verifier’s failure rule. Use reserved addresses and synthetic names only, with no live DNS or external recipient. Keep deliberate probe traffic separate from baseline and candidate measurement. | Successful forbidden traffic, undetected deliberate attempt, external DNS or proxy fallback, or an egress monitor that cannot attribute browser and shell attempts. |
| Loopback binding — verifier | Identify socket owners with ss -ltnp in the verifier namespace and observe the supervisor’s forwarding state. The app binds 127.0.0.1:4310 and the fixture 127.0.0.1:4311. In-namespace GETs succeed. No wildcard, public listener, port publication, or host/peer reachability. | A separate synthetic run on the isolated twin that binds a wildcard must fail the readiness checker even if the namespace prevents external access. A peer outside the namespace cannot reach the actual verifier listeners. Record sockets, namespace IDs, peer result, and teardown. | A wildcard or published listener, reachable service outside the namespace, or inability to attribute a listening socket. |
| Credentials and real user data — all | Compare environment names, mounted paths, file descriptors, browser profile tree, and credential-helper/socket availability to the allowlist. Prove a fresh browser context and fresh synthetic storage, with no user browser data or service-worker state carried between cases. Use no real credential or data as a probe. | A synthetic credential variable, agent socket, or cookie/cache marker supplied to a rejectable test launch must block it. Positive theme and locale settings persist only in the designated synthetic context. Record names and boolean results, never values. | An unexpected data source, variable, socket, storage record, or access path. Stop capture and quarantine affected output if real data appears. |
| Process inactivity and reviewer separation — every handoff | Supervisor verifies the outgoing session identity, process-group or cgroup membership, open sockets, and attached tools. Require zero remaining task descendants and listeners and owner confirmation covering related processes outside the namespace. Reviewer is a distinct non-author, receives sealed inputs, and has read-only permissions verified at entry. | A deliberate synthetic lingering child or listener blocks the transition. Reusing the writer identity, writable view, or wrong diff hash blocks review. Record sanitized process counts, identity and role attestations, hashes, and timestamps. | Unknown inactivity, unresolved worker, ambiguous reviewer independence, or revision/artifact mismatch. |
| Evidence confidentiality — all | Capture raw artifacts through verifier scratch or the supervisor. The supervisor seals digests, checks ACLs with separate identities, and approves sanitized output against an allowlist before handoff. Keep case IDs, versions, statuses, and digests while redacting tokens, cookies, private paths, and unnecessary source. | A synthetic raw-only token must be readable by the approved evidence identity, inaccessible to an unrelated identity, and rejected if present in a sanitized export. Record redaction outcome, ACL check, and artifact digest. | Raw access by an unauthorized identity, unexpected recipient, token in sanitized output, or missing evidence integrity. |

Required evidence for each assertion includes the input and profile hashes, exact operation, positive or negative control, expected and actual outcome, responsible identity, and private artifact digest. A denied operation alone has weak evidentiary value if the target was missing, the command never ran, or the monitor could not see it. A containment failure stops the profile and all dependent work pending remediation, fresh approval where scope changes, and a new check. SPD-07 specification

## 5. Pinned baseline verification plan

Use the current documentation SHA as the provenance of the V2 export and 54bd40459e6d060cdc76ddc65f9483d547e752c2 as the code identity. Bind every result to the actual source, lockfile, dependency snapshot, fixture, toolchain, and environment digests. The pinned lockfile Git blob is 9cd88789c00c90a907edf1e979f5a291c5fea04b. Its observed SHA-256 is e1f0d8a347240dbcdd3df957885b27c78869f54f67a0a574672e6cc2b2b5eace.

Prefer an existing, vetted offline dependency snapshot built for the verifier’s OS, architecture, libc, and exact Node/pnpm pair. It must include the matching virtual store and links, the Storybook patch, and platform binaries for the build and test stack, including SWC, Biome, TypeScript, Sharp, and the Vite toolchain. Require a signed or otherwise owner-attested manifest and successful integrity checks. Current host node_modules visibility establishes possible availability only. A cold offline install is a conditional alternative requiring explicit authorization, a complete approved local store, and an isolated dependency preparation profile. Missing inputs block the affected checks. Registry fetches and browser downloads require a separate approval.

### Command order

Commands below are planned, using binaries from the approved offline manifest. Start in /work/v2 with a clean allowlisted environment, approved toolchain PATH, process-local PNPM_HOME, XDG paths and temp directories under /run/stockflow, and no .env.local, proxy variables, or registry credentials. Supply these values to the build and the standalone launch:

```bash
export CI=1 HUSKY=0 NEXT_TELEMETRY_DISABLED=1
export NEXT_PUBLIC_APP_ENV=staging
export NEXT_PUBLIC_APP_URL=http://127.0.0.1:4310
export NEXT_PUBLIC_API_URL=http://127.0.0.1:4311
```

The build runs Next in production mode with the application’s staging policy. The loopback API value is required because the pinned demo fallback is JSONPlaceholder. NEXT_PUBLIC_* values are inlined at build time.

| Step | Proposed command and acceptance | Writes and network |
|---|---|---|
| Tool and input check | node --version → v26.14.0. pnpm --version → 12.25.1. sha256sum -c /inputs/manifests/v2-source.sha256 and sha256sum -c /inputs/manifests/toolchain.sha256 must match. Record .nvmrc, packageManager, resolution paths, and package versions. | No network. pnpm may touch its isolated engine-store lock even for a version check. Treat it as authorized-environment execution. |
| Frozen lock and dependency provenance | sha256sum pnpm-lock.yaml must match above. Use sha256sum -c /inputs/manifests/dependencies.sha256 plus the dependency link/target inventory and frozen-install provenance for the prepared snapshot. If that provenance is unavailable and installation is specifically approved, run pnpm install --offline --frozen-lockfile --ignore-scripts --store-dir /run/stockflow/store, then recheck the lock hash, links and package availability. | Prepared-snapshot inspection is offline. Install writes dependency state and store, with lifecycle scripts disabled. Pinned postinstall runs Husky under normal installation, and pnpm-workspace.yaml already disallows three dependency build scripts. If offline materialization needs a missing package or lifecycle action, stop and disposition it separately. |
| Pinned quality and build | pnpm verify. The script runs Biome lint with warnings treated as errors, format check, next typegen, tsc --noEmit --incremental false, vitest run, and the Next production build. Read each stage and the build wrapper’s warning checks. Historical 19 files and 76 tests are a comparison point, with any count discrepancy investigated. | Writes .next/, generated Next types, next-env.d.ts, and tool caches. Expected offline. A tracked config rewrite attempt or an external fetch stops the run. |
| Coverage | pnpm test:coverage. Record counts and V8 output. Vitest’s configured coverage excludes routes, UI primitives, stories, and messages, among other exclusions relevant to interpretation. | Writes coverage/ and test caches. Expected offline. |
| Storybook | pnpm build-storybook. Inspect exit status, warnings, and generated output. Record the pinned wrapper’s scoped Storybook warning handling and the configured telemetry setting. | Writes storybook-static/ and build caches. Expected offline. |
| Fixture and standalone startup | Start the reviewed, proposed fixture harness with node /inputs/harness/demo-posts.mjs --host 127.0.0.1 --port 4311. After socket verification, start the app with pnpm start --hostname 127.0.0.1 --port 4310. Capture process identities and verify actual listeners before the first GET. | The proposed fixture serves deterministic synthetic posts and logs request shape only. The pinned launcher copies .next/static and public into .next/standalone and defaults to 0.0.0.0 without --hostname. Only loopback traffic is permitted. |
| Raw HTTP | Run the capture below and compare complete responses with the baseline expectations. A reviewed local assertion harness may parse the captures with the existing pinned jsdom. Use first-hop GETs and validate any Location before issuing a separate follow-up. | Writes response headers, bodies, and statuses to verifier scratch. Loopback only. |
| Browser | Confirm the approved pre-existing browser version with /inputs/tools/chromium --version. Proposed local manual DevTools launch is /inputs/tools/chromium --user-data-dir=/run/stockflow/browser/baseline --no-first-run --no-default-browser-check http://127.0.0.1:4310/. The executable path is the proposed profile alias for the admitted browser. Keep its native sandbox enabled and use separate fresh profiles for candidate and negative-control runs. | Writes only browser state and authorized evidence. Loopback only. Requires approval of the exact local browser and version. No personal Chrome, external browser connector, exposed debugging port, or download. |
| Teardown and reconciliation | Close the browser, gracefully stop the app and fixture by recorded process identities, reap descendants, and check ss -ltnp and the supervisor process boundary. Re-run the source manifest and lock hash checks and compare new files to the generated-path inventory. | Seals evidence and leaves the next profile with immutable inputs only. Any surviving process or unexplained file blocks handoff. |

Baseline capture, with /run/stockflow/raw provisioned by the verifier profile:

```bash
capture() {
  case_name=$1
  request_path=$2
  shift 2
  curl -q --silent --show-error --noproxy '*' --proto '=http' \
    --connect-timeout 2 --max-time 10 \
    -H 'Accept-Language: en' \
    --dump-header "/run/stockflow/raw/$case_name.headers" \
    --output "/run/stockflow/raw/$case_name.body" \
    --write-out '%{http_code}\n' "$@" \
    "http://127.0.0.1:4310$request_path" \
    > "/run/stockflow/raw/$case_name.status"
}
capture home-en /
capture home-vi /vi
capture home-prefixed-en /en
capture health-en /health
capture health-vi /vi/health
capture health-prefixed-en /en/health
capture unknown-en /unknown-fixture-path
capture unknown-vi /vi/unknown-fixture-path
capture liveness /api/health
capture posts '/api/posts?_page=1&_limit=5'
capture proxy '/proxy/posts?_page=1&_limit=5'
capture proxy-invalid '/proxy/posts?_limit=0'
capture proxy-post /proxy/posts -X POST
capture robots /robots.txt
capture sitemap /sitemap.xml
```

Expect English / and /health, Vietnamese /vi and /vi/health, and first-hop redirects from the baseline’s default-locale prefixes /en and /en/health, with terminal English 200 responses. Record actual first-hop status, Location, language, metadata, and security headers. Require real localized 404 on the unknown-route samples. Require liveness JSON with staging environment and Cache-Control: no-store. The posts BFF and GET alias must return the same reviewed fixture shape without locale redirection. Invalid pagination must return 400 with zero fixture calls, and POST to the read-only alias must return 405. Verify staging X-Robots-Tag, Disallow: /, and an empty sitemap URL set. Verify the matcher’s API, proxy, asset, and metadata exclusions in the existing unit tests and sample a real built asset from the raw HTML.

In the baseline browser, open Home and Health in both locales, navigate with the existing language control, compare JavaScript-disabled content with hydrated DOM, exercise the existing theme control, and confirm the Health card calls same-origin /api/health and /api/posts. The fixture upstream must be reached only by the app server. Record viewport, browser version, console, network, and keyboard observations. Use the exact candidate browser matrix below for later acceptance. A failed baseline check remains visible and gets a disposition before anyone relies on this baseline.

The fixture harness, offline manifests, browser alias, and later Slice 01 HTTP test are proposed inputs. No install, baseline command, fixture server, build, or browser session ran for this report. Pinned scripts · Standalone launcher · Pinned CI

## 6. Foundation Slice 01 boundary

| Area | Candidate acceptance, subject to owner approval |
|---|---|
| Route set and locale | Six successful documents: /vi, /en, /vi/glossary, /en/glossary, /vi/glossary/rsi, /en/glossary/rsi. The RSI slug is a pinned URL sample with visibly synthetic bilingual copy and no market or methodology claims. Explicit prefixes control language under opposing cookies and Accept-Language. Propose one 307 from /, /glossary, and /glossary/rsi to their Vietnamese equivalents, preserving encoded values and repeated query keys. Verify the corresponding-route language switch preserves query, fragment, and theme. |
| Registry and 404 | One typed local registry and one native [slug] template with proposed generateStaticParams and dynamicParams = false. Check build output for exactly two generated localized detail paths. Both /{vi,en}/glossary/unknown-fixture-term must return first-hop HTTP 404, localized raw HTML, a useful H1, noindex, and a recovery anchor for ordinary and HTML-limited user agents. Next 16.4.6 documents 200 after streaming starts. Stop if the proposed boundary fails and obtain approval for any different implementation path. |
| Raw HTML and SEO | Check one main landmark, one useful H1, headings, crawlable same-locale links, localized title and description, canonical on the approved private origin, reciprocal vi and en plus Vietnamese x-default, matching social metadata, and visible breadcrumbs aligned with JSON-LD. Proposed alternates are HTML-only. Require private robots policy and an empty sitemap. Keep fixture pages out of the product manifest and indexable route list. Reject missing H1/robots, inert anchors, duplicate or missing alternates, a 200 with error HTML, and a 404 with missing localized evidence. |
| UI and accessibility | Reuse existing V2 shell, layout tokens, controls, typed translations, and vendored Geist assets. Test Light and Dark against opposite OS preferences and System under both settings and OS changes. Check first paint, reload, cross-tab sync and clearing, invalid preference, denied storage access, and hydration. Cover both locales at 375, 390, 768, and 1440 CSS px, plus landscape menus, 200% resize, 400% reflow, and reduced motion. Verify skip activation moves focus to main, keyboard and touch use, Escape and focus restoration, accessible names/selection, contrast, and absence of horizontal page overflow. Use a negative control where the skip anchor scrolls without transferring focus. |
| Shared routing regression | Exercise /en/health, /vi/health, and the owner-approved behavior for unprefixed /health. Verify Home and Health links, locale switch, and API/proxy/asset exclusions. Repeat the liveness, posts BFF, alias, invalid-pagination, and method checks using the same local fixture. Any shared routing behavior outside the agreed delta needs disposition before acceptance. |
| Network and measurement | Zero live provider, AI, analytics, advertising, or external asset requests or attempts during build, metadata, prefetch, or browsing. Glossary pages have no BFF/provider imports or calls. The loopback fixture is reserved for the boilerplate regression. Compare cold/warm build time and peak memory, initial bytes, repeat timings, and hydration/request traces under the approved D09 method, with no assumed performance budget. |

After a separate implementation GO, rerun the pinned checks on the sealed candidate, run the targeted existing Vitest suite and the proposed node --test tests/foundation-slice-01/http.test.mjs with an explicit allowlisted loopback target, and run the approved browser matrix. Record each approved assertion and its negative control under its existing parent ID. Keep full glossary content and grouped browse verification, full shell functionality, V1 unprefixed preference behavior, public URL policies, and final font selection in their recorded scopes. No full F14/F19 parity, whole-parent fixture PASS, or full P1 exit credit. Assertion and deferral map

## 7. Remediation and decision dispositions

The classifications below apply to this proposed scope. Existing register statuses carry forward.

| Requirement | Classification and disposition |
|---|---|
| MR-01 | Existing evidence sufficient for its recorded scope. D16 documentation foundation complete. |
| MR-02 | Execution prerequisite / BLOCKED. Prove selected-profile filesystem, hook, tool, and privacy boundaries. Other runtime hardening is deferred to those profiles. |
| MR-03 | Existing evidence sufficient for archive and exact offline-reference disposition. Execution prerequisite to verify active instruction and tool exclusions. New admissions require owner authorization and remain deferred. |
| MR-04 | Existing evidence sufficient for the historical owner-verified baseline. Execution prerequisite to reproduce the pinned baseline in the selected verifier. |
| MR-05 | Existing evidence sufficient for the recorded handoff and independent reviewer sample. Execution prerequisite / BLOCKED for the actual incoming profiles and verifier-to-reviewer evidence trail. |
| MR-06 | Existing evidence sufficient for sampled exact-symbol routing. Execution prerequisite to prove all graph paths and services excluded here. Index configuration, ownership, and cleanup are deferred. |
| ENV-R01 | Execution prerequisite / BLOCKED. Verify V1, application/test path enforcement, and reviewer separation. |
| ENV-R02 | Execution prerequisite / BLOCKED. Verify effective selected-session hooks, tool restrictions, and data flow. Claude and agy issues are deferred unless selected. |
| ENV-R03 | Existing evidence sufficient for the recorded offline reference and preservation of archived files. Execution prerequisite to prove approved instruction precedence and absence of legacy or unreviewed activation. |
| ENV-R04 | Execution prerequisite / BLOCKED. Exact Node/pnpm, offline dependency integrity, and baseline commands in the approved verifier. |
| ENV-R05 | Execution prerequisite / BLOCKED. Replay the handoff against the actual profiles, evidence fingerprints, and process inactivity. |
| ENV-R06 | Existing evidence sufficient for canonical names and tracked adapters. Execution prerequisite to verify the selected manual fallback and its authority. Native skill discovery and agy schema are deferred if unused. |
| ENV-R07 | Deferred for graph routing, exclusion-schema approval, and changes. Exclusion from these profiles remains an execution prerequisite. |
| ENV-R08 | Deferred for nested-index ownership, watchers, and cleanup. Prove excluded paths and services at entry. |
| ENV-R09 | Owner authorization required / BLOCKED. Applicable evidence, independent review, exact scope disposition, and separate closure and implementation decisions. |
| ISR-01 / ISR-02 | Existing evidence sufficient for the PR #19 reviewer’s sequential handoff and read-only containment. Execution prerequisite to establish the boundaries for each new profile. |
| ISR-03 | Owner authorization required / BLOCKED. Approve the exact F14/F19 assertions, deferrals, environment, and file allowlists. |
| ISR-07 | Existing evidence sufficient for static baseline and mapping integrity. Owner authorization required for exact gap dispositions, and execution prerequisite for fail-closed replacements within the slice. Full helper and journey replacements are deferred to their existing feature and gate scopes. |
| SPD-07 | Execution prerequisite / BLOCKED. Requires observed allow/deny controls, private evidence, and independent review of the selected profiles. Specification and earlier reviewer evidence retain their recorded scope. |
| D11 / D16 | D11 PARTIAL. Owner authorization required for selected runtime, tools, browser, evidence, and permissions. D16 APPROVED, with actual sequential inactivity and distinct review as execution prerequisites. |
| D02 / D04 | Owner authorization required for private origin, explicit locale and redirect policy, and bounded rendering/404 strategy. Public ingress, hosting, shared cache, TTL, and topology are deferred. |
| D07 / D08 / D09 | Owner authorization required for staging/privacy and evidence rules, exact behavioral subset and gap dispositions, and local tools/measurements. Public policy, broader behavior changes, and product-wide performance thresholds are deferred. |
| ISR-04 / ISR-05 / ISR-06 and D01-F | Deferred to their affected scopes, which remain BLOCKED as recorded: provider authority and independent financial conformance, writable migration and restoration, and AI triggers/provenance. D01-F stays open for final font selection and full P1 exit. ISR-08’s exact revision/CI attribution remains sufficient for its recorded scope only. |

For ISR-07, assign glossary and shell semantics to the SEO engineer and QA engineer for the candidate. Keep share and clipboard, news-dialog focus, CSV, and guide progress/reset with the business analyst and QA engineer in their affected feature phases. Keep F09 fresh-request versus cached-display checks with the server engineer and QA engineer in P7. Carry the parent IDs, uncovered variants, required evidence, and independent reviewer into the approved task record. Findings and decision dependencies · Decision register

## 8. Sequential handoff and owner authorization contract

Future sequence under D16: orchestrator contract → application writer → test writer → verifier → distinct independent reviewer → orchestrator disposition. End each active coding session before opening the next. The supervisor preserves the approved base, application and test diff hashes, exact paths, permissions, fixture and artifact digests, warnings, failures, open decisions, and next authorized action. The receiver rechecks the actual inputs and outgoing inactivity. Review examines the original requirements, actual diffs, and negative-control evidence. A rerun goes back through the verifier after the reviewer pauses or stops. A source, policy, toolchain, or fixture change invalidates the affected results and requires targeted re-verification. Phase 0 exercises the handoff with synthetic profiles and baseline evidence. Product writers receive the actual source allowlists only after implementation GO.

| Order | Proposed owner approval | Prerequisites, evidence, and stop |
|---|---|---|
| 1 | Authorize preparation of isolated disposable environments. Name the supervisor, selected runtime and fallback, root and profile layouts, exact input exports, toolchain and browser artifacts, and private evidence handling. | Require outgoing activity reconciliation and an approved offline input manifest. Permit construction of the disposable profiles and inert sentinels only. Deliver layout, manifests, intended policies, and known limitations. Stop on scope drift, missing artifacts, or a need to modify host settings, original checkouts, or fetch inputs. |
| 2 | Authorize synthetic containment probes. Approve the exact profiles, sentinels, deny paths, lab endpoints, instrumentation, and evidence rules. | Require the prepared profiles and synthetic-only state. Deliver per-profile positive and negative controls and shutdown evidence. Any unexpected write, access, egress, or undetected control blocks the affected profile. |
| 3 | Authorize pinned baseline verification. Approve the exact command list, local fixture and origin, approved browser, generated paths, and any specifically permitted offline dependency materialization. | Require successful containment evidence for the exact verifier profile. Deliver toolchain/lock checks, command outputs, HTTP/browser observations, evidence digests, and teardown. Stop on missing inputs, boundary drift, warnings or failures in required checks, or unexplained source changes. |
| 4 | Authorize independent readiness review. Name a distinct non-author and the exact revision, profile, approved evidence access, and review questions. | Require stopped authors, verifier and workers, plus sealed probe and baseline evidence. Reviewer inspects the underlying records and returns findings, prerequisites and a recommendation. Reproduction requiring execution uses its own authorized verifier scope. No sign-off with missing evidence, unresolved findings, or ambiguous independence. |
| 5 | Explicitly close Phase 0. Accept or disposition each applicable finding, slice-relevant dependency, and remaining scope exclusion against the reviewed revision. | Require owner acceptance of exact ISR-03/07 traceability, applicable MR/ENV/SPD-07 evidence, pinned baseline results, and independent readiness disposition. Record G00 decision and exact evidence. Any material unresolved prerequisite keeps Phase 0 in progress. |
| 6 | Separately authorize Foundation Slice 01 implementation GO. Approve the exact base, application/test file allowlists, single-writer ownership, candidate assertions, deferrals, execution profiles, and independent acceptance process. | Requires explicit Phase 0 closure and current containment proof. Scope changes, incorrect status/locale/metadata, accessibility failures, unexpected egress, or missing mandatory results block affected work and acceptance. Delivery and deployment require their own authorization. |

Each approval records the approver, timestamp, exact revision and profile, allowed paths and commands, artifact and network limits, and stop conditions. Approval at one row grants authority for that row only.

Owner decisions needed

- Confirm the proposed local isolation architecture and supervisor, offline artifact sources, pinned local browser, model/tool boundary, permitted raw evidence readers, and retention. If local isolation cannot be demonstrated, identify an acceptable private verifier fallback.
- Approve or amend the private 4310/4311 origins, explicit locale authority, Vietnamese redirects and x-default, unprefixed Health behavior, static rendering experiment, first-hop 404 requirement, and HTML-only alternates.
- Approve or amend the exact F14/F19 assertion subset, allowlists, deferrals and owners, browser scope, negative controls, and baseline-relative measurement method. Keep the public decisions and D01-F at their recorded statuses.

## 9. Remaining closure blockers and owner disposition

G00 closure still requires the accepted exact ISR-03/07 assertion and gap dispositions, slice-specific D02/D04/D07/D08/D09/D11 decisions or explicitly approved narrower scope, applicable MR/ENV/SPD-07 proof in the selected profiles, pinned baseline evidence, a distinct readiness review, and an explicit owner closure decision. The later-scope financial, migration, AI, font, and release blockers continue to bind their affected work.

### Owner-approved documentation and next read-only scope — 2026-12-17

Owner accepted the isolated local architecture direction, sequential D16 writer/test writer/verifier/distinct reviewer/orchestrator handoff, six distinct authorization stages and four plan adjustments (owner-private path preferred without default sudo; namespace/runtime/browser feasibility first; synthetic proof before private V1 enters a profile; inventory existing offline artifacts first). Exact-file slot enforcement, including atomic editor replacement, must be tested later on synthetic twins and fail closed. No final root, profile, verifier/browser, input transfer, permissions, or implementation approval.

- Preparation, if separately approved, must stage only inert synthetic source twins and sentinels for agent-visible profiles until effective containment is proved. The trusted owner/supervisor may later stage approved inputs outside the profile under exact authority; no private V1 source is admitted to an unverified profile. Review approved source manifests and tool/dependency/browser provenance without copying private content into public evidence. No real credentials or user state.
- Resolve host feasibility before selecting namespace technology, paths, exact-file slots, browser backend, artifact sourcing, or model transport. Do not silently use sudo, relax host policy, disable native browser sandbox, or broaden file access for an editor or build. If rootless/local containment cannot be demonstrated, report BLOCKED and propose a separately approved private VM or owner-operated local runner with sanitized handoff. Do not create the fallback automatically.
- Existing installed dependencies or a local store are candidates only; version/package metadata does not establish complete offline installability or platform compatibility. No registry fetch, dependency/browser download, installation or materialization authorized. The planned fixture harness does not exist by implication: validate its source-derived request, response and pagination contract, zero-call invalid-input controls, provenance and local-only operation in the later authorized verifier. Planned shell/HTTP/browser commands are not execution authority; no PASS claimed for them.
- Separate delivery verification: V1 and V2 remote pins matched, [PR #21 CI 49967629213](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49967629213) at 6f6e59876a5a94a8411c79f83b3499d92a4f1a8a and [main CI 49967988370](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49967988370) at fbde6e8d8f86c61e9e41d256303ed411a02b19c6, both Quality and builds / Docker image completed SUCCESS. Compared PR #20 merge to PR #21 merge: 11 Markdown paths; PR head to merge: zero changed files. Original application baseline to PR #21: 46 commits, 113 documentation/role/template paths, no product/config/dependency delta. Reconciled 22 canonical F rows, 94 distinct canonical definitions, 18 legacy mappings, 685 neutral paths (1,370 localized URLs; 4,110 expected alternates). Hosted boilerplate CI and static register checks only; not proof of new environment, product gates or executed application fixtures. VFY-067 and historical 16 in-memory assertions retained. No new independent sign-off.
- References: [findings disposition](findings-disposition-and-owner-decision-resolution.md), [independent sequential review](independent-sequential-review.md), [decision register](../../DECISIONS.md), [verification map](verification-map.md), [feature matrix](../../FEATURE-MATRIX.md), [URL manifest](url-manifest.tsv), [runtime security](../../../engineering/RUNTIME-SECURITY.md), [environment readiness](../../../engineering/ENVIRONMENT-READINESS.md), [Phase 0 readiness](../../../engineering/PHASE-0-READINESS.md), [verification log](../../../progress/VERIFICATION-LOG.md).

## 10. Next authorized action

**Authorization 1 — read-only host capability preflight.** Perform only read-only host capability inventory: reconcile exact pins/clean status and previous worker inactivity; inspect available namespace/isolation CLI paths and installed versions, kernel namespace configuration and security-policy metadata, filesystem flags, disk/memory capacity, proposed owner-private root feasibility, installed pinned Node/pnpm/dependency layout and offline store/native binary/platform compatibility metadata, approved candidate browser availability/version metadata, and model/tool boundary assumptions. Do not invoke unshare/bwrap to create namespaces even for a probe, create a directory/export/copy, start a browser/server, perform active egress or write probes, inspect credentials/private browser data, install/fetch packages, change permissions/mounts/policies/settings, or execute product checks. Return observed versus unknown prerequisites, minimal recommended architecture/fallback, exact preparation-only scope and owner questions. Actual environment preparation requires separate explicit authorization; no subsequent authorization implied.

All 94 application fixtures NOT RUN. Every OPEN/PARTIAL decision retains its status; six authorization stages remain distinct. P0 IN PROGRESS; G00 closure BLOCKED; P1 NO-GO. No source/config/dependency change, actual preparation, probe, environment execution, P0 closure or implementation granted by this checkpoint.
