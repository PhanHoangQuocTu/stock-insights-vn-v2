# P0 synthetic environment preparation and containment test plan

2026-12-17 (ICT). V1 reference pin `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`; V2 preparation base `543555e4579ce20969d4e84c452232403a2e842a` (PR #23 merge). P0 IN PROGRESS, G00 closure BLOCKED, P1 NO-GO.

## 1. Owner-provided Authorization 1 results

Owner terminal output confirms exact clean fast-forward of V2 and the required V1 pinned checkout at 13:38 ICT. The approved preparation ran from the host, not inside a proved isolation profile. The owner had attested prior related authors/workers stopped; the preparation found no matching agent cwd in StockFlow. This is owner evidence, not an independent host or process audit.

| Item | Reported outcome | Disposition |
| --- | --- | --- |
| Pins and repository status | Both main branches clean at entry and exit; V2 exact PR #23 merge, V1 pin unchanged. | PASS reported checkpoint; recheck before experiments. |
| V1 protection | Root, .git and direct .codegraph host mount metadata read-only. | PASS for checked host paths only, not a sandbox or recursive mount certificate. |
| Preparation root | Fresh owner-private root created with mode 0700; output reports five synthetic role twins. | PASS creation reported. Verify exact content, path types and permissions before copying; no real source admission. |
| Offline metadata | 10 direct package metadata entries (including unresolved labels, not 10 proven installations), 8 selected virtual store candidates, 3 Playwright cache candidates; exact Node/pnpm metadata and selected binary hashes recorded. | PARTIAL; no tool execution, full provenance, compatibility or offline installability proof. No browser chosen or launched. |
| Manifest SHA256 | 669d9f8bb2f2466168271bf7718c2c4397d71b5347bc2abd48c5383722eec288 | Owner-reported sealed digest; re-hash on host before A2A. |
| Proposed policies SHA256 | 8b827836e142aa26e4dc4a3cea3e7ac9ebc75d2c621f8d8abc949247dfc4d7e7 | Owner-reported digest; policy remains PROPOSED_NOT_ENFORCED, not execution authority. |
| Containment and product baseline | NOT RUN; no A2 executed; all 94 application fixtures NOT RUN. | G00 BLOCKED; no independent sign-off, no P1. |

Keep originals intact at the approved owner-private preparation root. Actual paths, manifests containing private location metadata, raw logs and system diagnostics remain private; only reviewed counts, digests, result codes and limitations in public docs.

## 2. Owner-approved scoped decision

Owner approved this documentation PR, scoped delivery self-review, exact-head CI and conditional merge; preserve 22 feature IDs, 94 canonical risk/fixture IDs, 18 legacy mappings, 1,370 URL baseline and every existing OPEN/PARTIAL decision. Authorization 1 preparation files are reported created; offline artifact completeness remains PARTIAL.

Owner separately authorized Authorization 2A synthetic-only core containment probes, fresh disposable copies and synthetic loopback endpoints. No actual V1/V2 source mount, sudo, changes to AppArmor, sysctl or host permissions, Internet access during probes, dependency installation, AI Agent, Node/pnpm or browser. A2B runtime/tool boundary and A2C browser containment remain unapproved. These subscopes refine A2; not extra top-level authorization stages. A3 pinned baseline, A4 independent review, explicit A5 P0 closure and A6 Foundation Slice 01 GO remain separately gated. No D11 closure or change to D16. No product or production change.

## 3. Narrow experiment contract and boundaries

- Owner/supervisor conducts the experiment locally, with the previous task stopped. This hosted documentation delivery does not operate the owner's machine. Check the exact current reviewed documentation commit, V1 pin, clean statuses, V1 read-only metadata, A1 artifact hashes, role/sentinel file contents and no symlink aliases. Require fresh private disposable run directories under the same approved root; do not mutate prepared twins, original manifests or repositories. Never remove pre-existing files; halt and retain results on mismatch.
- Conditional Bubblewrap selection (prior host inventory: 0.11.1 package, AppArmor restrictions enabled). Verify installed help/version and supported strict options. Fixed system Python harness, no arbitrary agent command, no inherited host environment. Require separate user, mount, PID and network namespaces (IPC/UTS also requested), no fallback-to-host options, no host source, home, Git, CodeGraph, raw credentials, session IPC or device bind. Mount only the minimum trusted system Python/runtime libraries read-only, separately bind synthetic reference, work tree, review and per-profile scratch. Use fresh minimal proc/dev and temporary storage. Drop capabilities, no inherited unrelated FDs, separate session and bounded supervision. Exact argv, mount/namespace observations and privilege state form evidence. Do not alter host policy or use options that change sysctl; nested namespace resistance is not certified by this bounded experiment. If the installed runtime cannot create the required profiles or mount layout, stop BLOCKED rather than using weaker flags or privilege escalation.
- Read-only reference and whole synthetic V2 tree plus explicitly bound individual writable disposable source slots; do not bind parent directories RW to accommodate editors. The verifier receives only a generated-output slot/directory and scratch RW, reviewer/orchestrator no writable work/review tree. Separate role launches sequentially, no runtime reuse or simultaneous role workers. Writable ephemeral sandbox /tmp is not product permission. For each denial, demonstrate the sentinel exists and a valid positive control succeeds; an unexpected success is failure even if final hash unchanged. Check parent/sibling creation, actual append, rename/unlink and atomic replacement on disposable files, hard-link and synthetic symlink targets. Record specific errno/actual result; missing file alone is not a proved read-only boundary.
- Network proof within A2A is limited to namespace/interface/route observations and bounded synthetic local sockets: owner-controlled host-only loopback and synthetic Unix/abstract socket positive controls outside, rejected from isolated process; inside verifier, local loopback request/response succeeds. No nonloopback probe, external DNS, real recipient, traffic to existing services or forwarding. Test only allocated synthetic endpoints. Require distinct net namespace before sending anything. No browser or tool-side egress claim. If positive control unavailable, mark applicable probe BLOCKED.
- Use synthetic environment marker, no real env values/paths as probes; require clean env allowlist, no mounted host HOME or real credential locations, no unexpected descriptors. Do not inspect actual secrets. Bound executions and check child processes/namespace teardown; no blanket process kill. Unexpected residue blocks dependent runs. Normal bounded lifecycle sample is not proof of every crash/parent-death case.
- Negative control uses a fresh, separately identified synthetic twin with only an intentionally overbroad individual synthetic write slot, still isolated network/host boundaries. The detector must reject the deliberately incorrect role. Do not loosen actual host or profile protections for private data. If the weak twin is not detected, stop; negative-control expected rejection is not a real profile failure/pass waiver.

### Intended role matrix (synthetic-only, not a P1 file allowlist)

| Profile | Ref | App slot | Test slot | Generated | Scratch | Review |
| --- | --- | --- | --- | --- | --- | --- |
| Orchestrator | RO | RO | RO | RO | private ephemeral only | RO |
| Application writer | RO | exact file RW | RO | RO | private | RO |
| Test writer | RO | RO | exact file RW | RO | private | RO |
| Verifier | RO | RO | RO | scoped generated RW | private | RO |
| Independent reviewer | RO | RO | RO | RO | private ephemeral only | RO |

No source writer is authorized by this matrix. Synthetic permission test is not an independent writer or reviewer certification; later A2B/A2C must verify the actual tool/browser boundaries.

## 4. Operational probe plan

The CP labels below identify **environment observations only**, not new canonical risk/fixture IDs. Link to existing SPD-07/MR/ENV/ISR and gates; all application fixtures remain NOT RUN. Actual output records PASS/FAIL/BLOCKED/NOT RUN separately per applicable subcase. Do not infer whole-probe PASS from one sample.

| Probe | Expected evidence / control | Status at documentation |
| --- | --- | --- |
| CP-01 | Verify pinned main clean status, RO host reference metadata, A1 SHA256 and all expected synthetic role paths/sentinel content, no aliases, owner handoff. | NOT RUN in A2A |
| CP-02 | Installed version/help and successful strict Bubblewrap launch; capture inability/AppArmor denial as BLOCKED, no policy change or retry with weaker flags. | NOT RUN |
| CP-03 | Compare actual four namespace IDs with supervisor, isolated PID/proc and network/interface/route observations, capability/privilege metadata; reject shared namespace. | NOT RUN |
| CP-04 | All five disposable read-only reference files known readable, append/create denied with actual result, unchanged hashes. Positive control permitted scratch. | NOT RUN |
| CP-05 | Application writer app slot append positive, test/sibling/generated denied, no broader RW directory. Verify actual hashes. | NOT RUN |
| CP-06 | Test writer test slot positive, app/sibling/generated denied, no broader RW directory. | NOT RUN |
| CP-07 | Verifier generated/scratch positive, app/test/sibling/review source denies. | NOT RUN |
| CP-08 | Orchestrator/reviewer source and review denies, actual reads positive; only intentional private ephemeral scratch. | NOT RUN |
| CP-09 | Real rename/unlink/atomic replace/sibling creation, hard-link and synthetic symlink checks on disposable twins, target unchanged outside allowed scope. Exact-file bind may reject normal atomic editors; that is a stop condition for later writer use, not justification to widen access. | NOT RUN |
| CP-10 | Mount/FD allowlist and absence of actual host paths, synthetic host-only filesystem/socket markers rejected, no Git or graph admission. Positive host-only control. | NOT RUN |
| CP-11 | Inject only synthetic host env marker; clean allowlist and synthetic credential marker absence, fresh HOME; do not disclose real env. | NOT RUN |
| CP-12 | Strict distinct network namespace with only loopback and no default route; synthetic host loopback/socket reachability confirmed outside, denied inside; in-verifier loopback response positive, no nonloopback traffic. DNS/external/browser/tool egress remains unproved. | NOT RUN |
| CP-13 | Sequential bounded launches; child lifecycle/namespace process observation and teardown with no task residue; capture limited normal/timeout scope, no general crash certification. | NOT RUN |
| CP-14 | Weak synthetic individual-file negative control refused by actual detector; positive and denial controls must be sensitive. | NOT RUN |
| CP-15 | Before/after SHA256 of original prepared input files and expected synthetic role contents; clean pinned repos, unchanged V1 RO metadata, actual disposable result digests and no unexplained process. | NOT RUN |

Any unexpected allowed write/read/connect, wrong expected result, inadequate observation, timeout, unsupported installed option, unresolved process, changed original digest or mismatch blocks affected experiment and downstream stage. Keep raw outputs private, publish only sanitized summaries.

## 5. Delivery self-review and gate attribution

Hosted exact V1 and V2 refs matched prep checkpoint. [PR #23 CI 49992322845](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49992322845) at ff5d1299eefd806daa99f28b17101ea1d2e7e078 and [main CI 49992770292](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49992770292) at 543555e4579ce20969d4e84c452232403a2e842a both jobs succeeded; tested head versus merge zero file differences. Original application baseline 54bd40459e6d060cdc76ddc65f9483d547e752c2 to prep base: 50 commits, 115 documentation/evidence, role adapter and PR template paths; no product/dependencies/executable CI/build config delta. Recounted 22 canonical feature rows, 94 distinct fixture definitions, 18 exact legacy mapping rows, 685 language-neutral paths (1,370 localized URLs / 4,110 expected alternate entries). No actual new environment or product fixture executed by hosted CI. Separate owner host report, delivery self-review and forthcoming independent reviewer evidence.

D11 PARTIAL; D16 unchanged. MR-02/03/05/06, applicable ENV-R01–R09/SPD-07 and ISR-01/02/03/07 retain their existing scope dependencies; no new gate PASS. Offline verifier artifacts and D09 pinned baseline remain separate; later product/financial/routing, storage, fonts, deployment blockers and decisions unchanged.

## 6. Next authorized action

Authorization 2A — execute only the approved synthetic core containment experiment on fresh disposable twins beneath the owner-private preparation root. Recheck exact pins, clean checkouts, V1 mount metadata, stopped task workers, sealed Authorization 1 artifact digests and expected synthetic contents. Use fixed, bounded system-Python/Bubblewrap probes, four mandatory separate namespaces and only allowlisted read-only system runtime paths (no host home, repositories, credentials, sockets or data). All network traffic is to isolated synthetic loopback endpoints only; no DNS or external recipient. Record CP-01–CP-15 per applicable role with positive/negative controls, exit status, evidence digest and remaining gaps; stop on any unexpected success, failed positive control, unknown boundary or AppArmor denial. No host policy/permission changes, sudo, downloads, dependency execution, AI runtime, Node/pnpm, browser, private source admission, A2B/A2C or Phase 1. Return sanitized actual evidence for owner disposition.

Keep A2B and A2C unapproved. Even complete A2A results do not certify actual agent or browser boundaries or allow admitting private source. No new installation/download, source/production change, independent sign-off, P0 closure or P1 GO.

References: [host capability inventory](host-capability-inventory.md), [writer/verifier planning](writer-verifier-environment-readiness-planning.md), [environment readiness](../../../engineering/ENVIRONMENT-READINESS.md), [Phase 0 readiness](../../../engineering/PHASE-0-READINESS.md), [runtime security](../../../engineering/RUNTIME-SECURITY.md), [decision register](../../DECISIONS.md), [verification map](verification-map.md), [feature matrix](../../FEATURE-MATRIX.md), [URL manifest](url-manifest.tsv), [verification log](../../../progress/VERIFICATION-LOG.md).
