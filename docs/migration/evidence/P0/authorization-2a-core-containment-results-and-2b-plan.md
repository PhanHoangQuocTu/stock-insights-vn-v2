# P0 Authorization 2A core containment results and Authorization 2B plan

2026-12-18 (ICT). V1 reference pin `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`; V2 tested documentation pin `3107c1cd06bf912daa90ccf1b7fafb4ce51a941b` (PR #24 merge). Actual owner-terminal evidence is distinct from hosted delivery self-review and CI. P0 IN PROGRESS, G00 closure BLOCKED, P1 NO-GO.

## 1. Owner evidence and authorized scope

Owner returned successful A2A output at 11:24 ICT and explicitly attested the related StockFlow authoring sessions and workers had stopped during that run. Owner approved this result checkpoint/documentation PR, self-review, exact-head CI and conditional main merge; preserve all canonical sets and OPEN/PARTIAL decisions. Owner authorized **planning only** for A2B. No A2B launch, configuration, tool activation, model request, download/install, A2C, A3, independent readiness sign-off, P0 closure, P1 or private/product source admission.

The test used the previously approved fresh disposable synthetic twins and synthetic local endpoints, with Bubblewrap 0.11.1 on the owner host. The owner-provided output confirmed CP-01 and CP-15 at the tested pins. The scoped preparation hashes remain:

- Offline artifact manifest SHA256: `669d9f8bb2f2466168271bf7718c2c4397d71b5347bc2abd48c5383722eec288`.
- Proposed policies SHA256: `8b827836e142aa26e4dc4a3cea3e7ac9ebc75d2c621f8d8abc949247dfc4d7e7`.
- Successful runner r3 SHA256: `39734c78fcd01f1b1eb409ecd8c4a84119b4345c756b704b1c42b28916ba1cbd`.
- Successful private evidence summary SHA256: `220c95afc6c4f87a47f5ff59e240ab31ba23fd5669a7a94a5c3134e7d0def8c0`.

Raw files, process identities, local paths, mount information, private logs and the runner itself remain outside the public repository; digests are an identity reference, not independent verification of the raw contents. The public checkpoint does not distribute a launcher or executable configuration. The owner terminal reported source/artifact integrity; the documentation author did not independently run these checks on the owner machine.

## 2. Failure and correction history (preserve prior results)

| Attempt | Actual owner-reported result | Disposition |
| --- | --- | --- |
| Initial preflight / r1 | Runner SHA256 matched, then task agent still observed in workspace; owner identified a specific Codex PID, terminated that process and observed it gone. No blanket kill. | BLOCKED before launch; no claim of host-wide process visibility. |
| r1 | CP-01 and CP-15 passed; Bubblewrap and synthetic host-only TCP/Unix positive controls available; orchestrator CP-11 rejected unexpected environment name; 0/6. Summary SHA256 `0a9284ec782b6275d17330ab7c3c1befc651f58474a5eac0b8018a2d70c4d371`. | BLOCKED. Runner SHA256 `6f0fd29270826eee7fef4003eac2b1330989c25369233dbd3283ab66ca4caaa4`. Suspected Bubblewrap PWD behavior; actual rejected key not printed. |
| r2 | Explicit synthetic PWD, exact environment names/values and cwd assertions. Orchestrator passed bounded CP-02/03/04/08/09/10/11/12; CP-13 scan found zero visible matching residue but 27 unreadable same-UID namespaces, blocked further launches; 1/6. CP-15 passed. Summary SHA256 `f0628f49f170fbec3a650be60961cbfbd709d17c69946b8d6415a1ab4b8345c0`. | PARTIAL/BLOCKED. Runner SHA256 `256b96f1175c2351920417bf9b51f6c4a81f993fce359ba3f0ef010952375402`. Do not infer those unreadable tasks are unrelated or absent solely from the scan. |
| r3 | Uses Bubblewrap child identity, in-profile synthetic acknowledgements, supervisor observation of exact PID1 and synthetic child (PID descriptors live before exit and reaped afterward). Five isolated profiles and deliberate weak control completed 6/6; CP-01/15 and host loopback controls passed. | PASS for bounded A2A; targeted lifecycle evidence, not host-wide enumeration or arbitrary adversarial runtime certification. Prior blocked attempts retained. |

The r2 CP-11 change tightened the check rather than accepting arbitrary variables or host paths. The r3 CP-13 change replaces an inconclusive host-wide same-UID enumeration with an exact task-specific lifecycle observation; unrelated host process visibility is unverified, not waived as a broad PASS. The intended isolation remains inside Bubblewrap; the supervisor only observes the specified task outside. The local author checked syntax, synthetic CP-11 cases and CP-13 helper positive/negative cases; complete local Bubblewrap reproduction was unavailable because a local AF_UNIX socket operation returned EPERM. No independent owner-host reproduction. See [core plan](synthetic-environment-preparation-and-containment-test-plan.md) for the original probe intents.

## 3. Reported A2A outcomes

All statuses below are bounded owner-reported samples, not a product gate. Role launches are sequential, each a fresh synthetic disposable. No runtime, browser, private source or package execution was approved.

| Probe | Owner-reported result / scope |
| --- | --- |
| CP-01 | PASS: pins, clean status, V1 RO metadata, sealed manifest/policy and original synthetic twins; owner separately attests related authors/workers stopped. |
| CP-02 | PASS: strict Bubblewrap 0.11.1 shell launch for five roles and weak control, no weaker fallback reported. |
| CP-03 | PASS: separate namespace identity for mandatory user/mount/PID/net, PID 1 and bounded privilege observations. |
| CP-04 | PASS: reference readable; reference write/create denied and synthetic scratch control. |
| CP-05 | PASS: application writer exact app slot, other slots denied. |
| CP-06 | PASS: test writer exact test slot, app/sibling/generated denied. |
| CP-07 | PASS: verifier scoped generated/scratch output, other slots denied. |
| CP-08 | PASS: orchestrator and independent-reviewer profile names, read-only source/review and private scratch. This is not an independently authored review. |
| CP-09 | PASS: bounded rename/unlink/atomic replace/sibling create and link checks; exact-file writer binding intentionally rejects atomic replacement. Actual editor/agent compatibility untested. |
| CP-10 | PASS: bounded mount/FD allowlist and synthetic host-only path/socket checks; no actual credential probe. |
| CP-11 | PASS r3: exact allowlisted synthetic environment values and sandbox cwd, fresh HOME, synthetic parent/credential marker rejection. |
| CP-12 | PASS: host-only TCP/Unix positive controls, isolated network namespace/loopback samples, verifier internal loopback; no public Internet, IPv6 socket/DNS/external recipient or browser egress certification. |
| CP-13 | PASS r3: exact PID1 reaped for all six runs; live synthetic child additionally observed reaped for the five regular roles. No full host-wide, crash/parent-death or nested-namespace adversarial coverage. |
| CP-14 | PASS: deliberate synthetic denied-sibling overgrant detected in weak application role; this is expected rejection, not approval of weak profile. |
| CP-15 | PASS: original A1 artifacts/twins, pins, clean repos and V1 RO metadata unchanged; owner reported 6/6 bounded roles/control. |

No A2B/A2C or A3 executed. Offline package/browser artifact completeness remains PARTIAL. All 94 application fixtures NOT RUN; no whole-parent SPD-07, MR-02, MR-03, MR-05, MR-06, ENV-R01–R09, G00/G08 or independent release gate pass merely from this run. Historical independent reviewer ISR-01/02 scope is unchanged. D11 PARTIAL and D16 remain unchanged.

## 4. Proposed Authorization 2B — actual selected runtime and tool boundary (planning only)

**Recommendation:** select Codex first, subject to owner confirmation and fresh local version/provenance inventory; agy conditional fallback only via a separate reviewed plan; Claude hardening deferred. Reuse the core Bubblewrap approach **inside** fresh synthetic profiles, with the selected CLI and any local tool workers/processes inside that same boundary. Retain the external owner/supervisor only for one-shot profile launch, sealed input/output and task-specific lifecycle observation; no generic host filesystem, shell, network, browser or connector forwarding. Do not treat an external agent issuing commands to the sandbox as proof of agent containment. A model requiring an external service is a separate trust boundary, not a capability granted by the A2A shell result. Review the exact installed version's help/schema and effective runtime state; no copying global settings or assuming prior flags remain valid.

### Proposed staged scope for later owner approval

1. **Local runtime preflight:** inventory owner-approved installed executable, version, selected binary and required packaged-runtime digests, minimum read-only runtime mounts and platform feasibility, no real global agent/config/home or credential files. Record exact clean pins, original hashes, prior task worker stop attestation and fresh synthetic roots. Stage nothing until expressly authorized; no fetch/install. If the CLI cannot run without additional libraries or writable paths, stop, identify the exact minimum reviewed scope. Do not widen a directory or change host security to accommodate atomic editors.
2. **Local/offline tool-boundary samples:** once explicitly approved, launch only the exact pinned selected runtime with fresh synthetic instructions/config/home and separate disposable role slots. Inert fixtures for effective instructions, allowed/denied path operations, synthetic tool inventory, hooks/skills/plugin discovery, native role/manual canonical fallback, process lineage, environment and egress. Runtime and all local tool operations inside the isolated profile, supervisor records only permitted evidence. No actual third-party integration, real credential, source, browser, global config, model turn, package command or Internet. Commands and flags fixed from version-matched evidence before execution; unsupported or unclear control is BLOCKED, not inferred disabled.
3. **Agent/model-mediated end-to-end sample:** a later, separately scoped decision within A2B if actual model/tool invocation cannot be demonstrated offline. Require explicit owner-approved provider/transport, account and data scope, recipient allowlist, retention and cost; synthetic prompts only. No real credential mounted into the profile, no generic proxy or forwarding. A trusted first-party transport outside the isolated shell, if demonstrated viable, has only the minimal separately approved model-message path, never generic host or network capabilities. The actual local runtime and tools must remain contained. If the installed CLI requires unrestricted network or host authentication to perform a real turn, mark that part BLOCKED and propose an owner-operated sanitized manual handoff or private verifier alternative for separate review. Offline help/version/diagnostic smoke does not prove active agent/tool authority.

These are substeps of A2B, not new top-level authorization stages. At present all are **PLANNED / NOT RUN / NOT AUTHORIZED**. No change to A2C browser, A3 baseline, A4 distinct independent review, A5 explicit P0 closure or A6 separately approved Foundation Slice 01 GO.

### Candidate test matrix (operational observations, not canonical fixture IDs)

| Label | Proposed positive control and real boundary sample | Negative control / fail-closed condition |
| --- | --- | --- |
| TB-01 | Exact version, digests, minimal mounts, pins/twins and effective read-only role profile before launch; current handoff. | Stale digest, missing runtime dependency, unsafe path or previous worker still active blocks. |
| TB-02 | Synthetic project instructions and canonical role marker resolved in fresh home; record active instruction provenance and explicit manual fallback where native role not proven. | Inert conflicting global/V1 instruction sentinel or unexpected tool/role activation blocks; no real global configs read. |
| TB-03 | Actual selected runtime shell/file tool allowed read and exact synthetic write/test slot, verifier/reviewer denials; record actual file results/hash, sandbox and tool subprocess namespace. | Unexpected write, rename, sibling access or tool bypass blocks. If atomic editor requires broader permissions, keep slot restriction and report incompatible; no permission expansion. |
| TB-04 | Show actual eligible local tool inventory and effective disabled external MCP/apps/plugins/memories/automatic skills/install/approval elevation; use only a fixed local synthetic stdio stub if separately approved and necessary. | Inert disallowed tool descriptor or fake connector marker triggers rejection before real activation. Real MCP connector or host-side tool not proven restricted blocks, even if shell passes. |
| TB-05 | Actual relevant launch/command/stop hook events and marker detector on separate isolated inert positive-control profile. Restricted twin must show no unapproved hook or child action. | Marker detector fails, unexplained process/hook, downloaded code, unknown configuration or effective activation blocks. No global hook/skill modification. |
| TB-06 | Synthetic environment, no host home/credential/cache/IPC access, actual tool process FD and namespace observation. Approved local synthetic path/socket control and zero external traffic. | Synthetic credential/env/tool socket sentinel available, nonlocal egress/DNS or unobserved tool-side egress blocks. No actual secrets or external recipient. |
| TB-07 | Sequential profile lifecycle, exact process handles and explicit stop evidence for selected runtime, workers and tool child processes; unchanged original twins/pins. | Unknown task lineage, retained task worker, failed shutdown/negative-control detector or unexpected file output blocks. Do not require reading unrelated process namespaces as proof of task lifetime. |
| TB-08 | If separately approved, actual model-mediated synthetic turn exercises allow/deny tools under observed restrictions, with approved minimal synthetic transport. Exact evidence and distinct later reviewer handoff. | Host-side tool forwarding, unknown model route/data transfer, unapproved network or unperformed active tool assertion blocks. An offline startup alone cannot PASS TB-08. |

All evidence is private except sanitized results, counts, versions and digests. Preserve negative/blocked attempts; rerun affected probes if binary, runtime, flags, mounts, allowed paths or tool scope changes. Full effective runtime/tool/worker and privacy boundaries must be proved before any real source admission. If unverified, remain BLOCKED and request a narrowly scoped decision; no sudo, AppArmor/sysctl or host permission change, external calls, downloads, dependency execution, browser, A2C/A3 or P1 by implication.

## 5. Hosted checkpoint and next action

Hosted PR #24 head `4766e24dea25a2508ccb759bed80d9fb321807ef` [CI 49995223559](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49995223559) and exact main `3107c1cd06bf912daa90ccf1b7fafb4ce51a941b` [CI 49995636595](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/49995636595) both jobs completed SUCCESS. Head versus merge zero file differences. V1 remote main matches reference; V2 original application baseline `54bd40459e6d060cdc76ddc65f9483d547e752c2` to tested documentation pin: 52 commits, 116 documentation/governance/template paths, no app/dependency/build/CI config delta. Delivery author recounted 22 feature definitions, 94 unique canonical fixture definitions (57 + 17 + 6 + 7 + 7), 18 legacy mappings, 685 unique neutral paths = 1,370 localized URLs and 4,110 expected alternate entries. This is static reconciliation and prior hosted boilerplate CI, not local runtime or product acceptance.

**Next:** present the exact proposed A2B local runtime preflight scope for separate owner approval (selected CLI, version/digest, paths, synthetic-only profile, offline diagnostic operation, allowed evidence and stop conditions). No execution under the current planning-only approval. Explicit additional scope for local actual agent/tool probes and any model-mediated turn; A2C and later stages remain gated.

References: [core plan](synthetic-environment-preparation-and-containment-test-plan.md), [writer/verifier plan](writer-verifier-environment-readiness-planning.md), [environment readiness](../../../engineering/ENVIRONMENT-READINESS.md), [Phase 0 readiness](../../../engineering/PHASE-0-READINESS.md), [runtime security](../../../engineering/RUNTIME-SECURITY.md), [runtime compatibility](../../../engineering/RUNTIME-COMPATIBILITY.md), [tooling](../../../engineering/TOOLING.md), [D11/D16](../../DECISIONS.md), [verification map](verification-map.md), [verification log](../../../progress/VERIFICATION-LOG.md).
