# P0 Authorization 2B local runtime preflight

2026-12-18 ICT. Task base V2 68548c4fdf50955e9c9ca59ff1ca296d71948234 (PR #25 merge); V1 reference 0119642e3c4da48b7f4e1b81aa97252e3e4db06d; original V2 application baseline 54bd40459e6d060cdc76ddc65f9483d547e752c2. Owner-terminal evidence and hosted static artifact corroboration are distinct; neither is independent readiness review or an actual agent test.

## Authorized scope

Owner approved A2B local runtime preflight only: read-only version/package/binary/provenance, isolation feasibility and environment metadata, Codex first. Owner later approved this documentation-only PR, self-review, exact-head CI and conditional main merge, and explicitly permitted downloading the exact official Codex 0.179.0 release package solely for checksum comparison. No installation/execution, local configuration or permission change, tool or containment probes, model requests, private source admission, A2C/A3, P0 closure or P1. Preserve 22 features, 94 canonical risk/fixture IDs, 18 legacy mappings, 1,370 localized URLs and every OPEN/PARTIAL decision.

## 1. Owner-terminal static evidence (11:35–11:37 ICT)

| Item | Observed / limitation |
| --- | --- |
| Pins and V1 | Both reference/checkpoint clean and pinned per returned terminal preflight; V1 checked paths RO. No independent host-wide verification. |
| Sealed artifacts | A1 manifest 669d9f8bb2f2466168271bf7718c2c4397d71b5347bc2abd48c5383722eec288, policy 8b827836e142aa26e4dc4a3cea3e7ac9ebc75d2c621f8d8abc949247dfc4d7e7 and successful A2A summary 220c95afc6c4f87a47f5ff59e240ab31ba23fd5669a7a94a5c3134e7d0def8c0 checked PASS. Prior A2A owner attestation applies to that run; refresh handoff before a new launch. |
| Codex selection | Resolved installed standalone release path and package JSON both identify 0.179.0, x86_64-unknown-linux-musl, layout version 1, variant codex; differs from previous 0.178.0. Version command NOT RUN; pin exact file bytes, do not automatically upgrade/downgrade. |
| Binary | Main ELF 313,966,136 bytes, mode 0755 per inventory; `file` reported static PIE, x86-64, stripped. Follow-up `readelf -lW/-dW` returned full header/dynamic entries: no PT_INTERP or DT_NEEDED entries, dynamic section exists for the PIE. Initial filtered ELF output was empty; corrected follow-up establishes these bounded observations. Native executable sidecars, packaged bwrap and rg likewise reported static PIE. This does not prove all startup/resource requirements. |
| Host metadata | Kernel 7.0.0-48-generic x86_64; unprivileged_userns_clone=1, max_user_namespaces=58989, apparmor_restrict_unprivileged_userns=1. System bwrap digest 523da3e7399044be5163aee6f57a77a6bef7454376e28f0a0627920bae1b76b6, distinct from packaged bwrap. No namespace or security-policy changes/probes. |
| Package layout | Three binaries under bin; package manifest names entrypoint, exec server, resources and PATH directory. Bundled voice resources and additional paths exist; no voice activation or full installed resource audit. |

## 2. Exact public release archive corroboration (hosted delivery, not owner host)

[Official release 0.179.0](https://github.com/openai/codex/releases/tag/rust-v0.179.0) and [GitHub release tag API](https://api.github.com/repos/openai/codex/releases/tags/rust-v0.179.0) identify the release and exact Linux musl asset. Only the public release manifest and archive were downloaded to a disposable hosted temporary directory under the owner's specific authorization, not to the owner's host. No private source/data sent; no binaries extracted to filesystem, installed or invoked.

| Public artifact | Verified SHA256 |
| --- | --- |
| [codex-package_SHA256SUMS](https://github.com/openai/codex/releases/download/rust-v0.179.0/codex-package_SHA256SUMS) | d4617a9547d79172d521bfc15e69956935e521a61805d6f68e970218125fc16d |
| [codex-package-x86_64-unknown-linux-musl.tar.gz](https://github.com/openai/codex/releases/download/rust-v0.179.0/codex-package-x86_64-unknown-linux-musl.tar.gz) (197,932,681 bytes) | 415bdd1152999b6d54c36986fb8f0b6fcf0ed6dfd1fdeab6f3137273cf1eb3cf |

Computed manifest digest matched release API digest. Computed archive SHA256 matched both release metadata and the precise archive row in the manifest; byte count matched the API. Python tarfile streaming inspected the archive, rejected absolute/traversal paths, required unique regular entries for each compared relative name, and streamed SHA256 without extracting executable files. Result 6/6 matches against the owner-terminal digests; temporary download removed by cleanup after successful run.

| Selected relative package path | SHA256 (owner reported = release archive) | Result |
| --- | --- | --- |
| bin/codex | edfc602904a8b44824d8741ee1c38574ba880734157e17181de72aa56deac316 | MATCH |
| bin/codex-code-mode-host | f7d8d2508f4c757b712ba736579b95d3249b602245136760cd95770cd21d9fec | MATCH |
| bin/codex-exec-server | 6f982d8be9d5d8b5a41901f3ffdd071582d707bc0ceecbf60da73791dce6fb51 | MATCH |
| codex-resources/bwrap | 91a245ea678a7ae642f383a22576c3c476d0d6d3e2321a553f3ed8d4d487ed74 | MATCH |
| codex-path/rg | a60f4ad2206cb0234c077d9789231fd8a0f9895ff2e2dbbb3d2c944dc14b2613 | MATCH |
| codex-package.json | aa51f89d3d0484559db38acff9454c53d2395fe70ec02be8a4de0cdafa99ab9a | MATCH |

This is a byte-identity comparison against the official release asset over public HTTPS; the archive has 44 file/link members, of which six were compared with owner installation observations. Sigstore cryptographic signature/attestation verification and full installed package comparison were NOT RUN. The local launcher/symlink, live runtime behavior, resource admission, voice host and its libraries are not certified by the six hashes. No raw owner paths, source, credentials, local configuration or process details published. Do not admit unverified voice resources; any new resource or digest requires separate review.

## 3. Status and remaining scope

| Requirement / operational label | Disposition |
| --- | --- |
| TB-01 preflight metadata / selected artifact identity | PASS for scoped owner metadata and separately corroborated six SHA256s; launch preconditions, fresh handoff, effective profile and actual runtime mount compatibility PARTIAL. |
| TB-02–TB-07 | NOT RUN: actual instructions, role/tool operations, hook/integration activation, allowed/denied writes, environment/socket/egress, runtime/worker exact lifecycle. |
| TB-08 | NOT RUN / NOT AUTHORIZED: actual model/tool turn and transport. |
| A2A | Prior 6/6 bounded synthetic core controls PASS; no change or repeat; not arbitrary runtime certification. |
| A2B local runtime preflight | Metadata and selected artifact provenance completed; runtime feasibility PARTIAL, containment NOT RUN. |
| A2C, A3, A4, A5, A6 | NOT RUN / not authorized by this checkpoint. G00 BLOCKED, P0 IN PROGRESS, P1 NO-GO. |

## 4. Recommended next narrowly scoped approval (proposal only)

Start with an offline startup/help/schema compatibility sample of exact Codex package 0.179.0, not a model-mediated turn. Preserve outer system Bubblewrap from A2A, with actual CLI and local workers inside; do not substitute the different packaged Bubblewrap as the outer boundary or assume nested sandbox works. Review version-matched public configuration schema and CLI switches, and freeze a least-privilege mount list and exact launcher before any local launch. Fresh disposable synthetic slots, synthetic HOME/config with minimal allowlisted environment, no real repositories/global settings/credentials/host sockets; no browser, voice runtime, provider calls, MCP relay or external network. Read-only selected bundle paths and required OS runtime files only; preserve synthetic exact-file writer restrictions. If the exact build requires more files, new writable locations, networking, an unknown feature flag or weaker containment, stop and request review instead of widening the profile. Supervisor observes only the task-specific PID lineage and sealed evidence, never generic tool forwarding. Recheck owner handoff, pins/digests, original twins/RO metadata, and relevant positives/negatives before separately approved active tool probes. Local startup alone does not prove actual tool permissions or TB-08. No runner or launch configuration created or executed in this checkpoint.

## 5. Hosted static reconciliation

[PR #25 CI 50224969413](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/50224969413) at fd9eeba4bce742bc9a25691d869ed9cddef36c9f and [main CI 50225325906](https://github.com/PhanHoangQuocTu/stock-insights-vn-v2/actions/runs/50225325906) at 68548c4fdf50955e9c9ca59ff1ca296d71948234, both jobs (Quality and builds, Docker image) completed SUCCESS. Hosted main at task base matches exact ref; original application baseline to task base is 54 commits and 117 docs/governance/template paths with no application/dependency/build/workflow change. Recounted 22 unique canonical features, 57 core + 17 SEO + 6 SRP + 7 FDA + 7 SPD = 94 distinct canonical definitions, 18 legacy mappings and 685 unique neutral TSV paths = 1,370 localized URLs / 4,110 expected alternate relations. No actual XML/HTTP/product execution; all 94 application fixtures NOT RUN. These checks are delivery self-review, not independent readiness certification. No decision status changes, no feature or fixture scope changes.

References: [A2A and A2B plan](authorization-2a-core-containment-results-and-2b-plan.md), [environment readiness](../../../engineering/ENVIRONMENT-READINESS.md), [Phase 0 readiness](../../../engineering/PHASE-0-READINESS.md), [runtime security](../../../engineering/RUNTIME-SECURITY.md), [decisions](../../DECISIONS.md), [verification map](verification-map.md).
