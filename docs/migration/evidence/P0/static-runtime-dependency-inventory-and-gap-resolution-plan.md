# Static Runtime Dependency Inventory and Minimal Runtime Closure

2026-12-18 ICT. Task base `6799c82c386dcd560bcde2df0a8a93ab452e8d49` (PR #33 merged); V1 immutable pin `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`; original V2 application baseline `54bd40459e6d060cdc76ddc65f9483d547e752c2`. Hosted documentation author/self-review only, no independent host certification.

## 1. Owner-reported read-only inventory

Owner terminal at 16:26 ICT reported exact pinned runner SHA256 `1d4d27b68d206238acae9bc278c90d541bb488d96548f73c9bed686fb04685e7` matched, fast-forward to exact V2 main checkpoint, clean V1/V2 pins and V1 root/.git/direct .codegraph RO metadata at entry and exit. Prior sealed 8/8 summary SHA256 `818438bc1892a15bd73dd6e5b175b705c073c9a55d217c9c184cc7b499850b73`, exact eight installed pins and 143 selected regular files rehashed successfully. Seven earlier link matches are prior evidence only: summary lists link names, not targets; no fresh exact link-target verification.

| Inventory metric | Observed |
| --- | ---: |
| Installed QEMU module package lists inspected | 7 |
| Package-listed .so candidates (not activated) | 36 |
| Distinct ELF regular-file candidates | 200 |
| Static candidate edges (includes seed edges) | 744 |
| Candidate files covered by prior selected provenance | 19 |
| Local-only file hashes | 181 |
| Distinct reported gap rows | 7 |
| Package metadata rows | 160 |
| Distinct source package/version pairs | 127 |
| Installed version equals local APT candidate | 160/160 |

In-memory inventory digest `166030915168161f01ac651142dedf120c6bd4ffc8f8cfc4918f0106522f7e20`. No new persistent run written; hosted reviewer can reconcile terminal counts but cannot reconstruct or authenticate the original in-memory graph from the digest alone. Graph includes both root and optional module seeds, unioned candidate edges, not the actual QEMU process load set. 160/160 equality is cached-index metadata, not an assessment of applicable Ubuntu Security Notices, freshness or vulnerability disposition. Prior selected archive evidence remains valid only as reported under [its exact scope](qemu-kvm-official-artifact-provenance-and-runtime-closure-plan.md).

Host kernel 7.0.0-48-generic; none of four checked override variable names present; /etc/ld.so.preload path absent at sample. Cgroup v2 domain with CPU/memory/pids controller availability, empty leaf subtree_control, ordinary ancestor CPU/memory/swap ceilings max where visible; finite pids limits 17696 and 38933 are not a dedicated QEMU quota. Available RAM 5,872,448 kB (about 5.60 GiB), disk 127.65 GiB; snapshot only. No demonstrated delegation, dedicated aggregate limits, host containment or guest compatibility.

## 2. Seven gaps: three paired search-path cases and one ownership case

| Observed file | Gap rows | Static follow-up |
| --- | ---: | --- |
| libpulse.so.0.24.3 | 2 | libpulsecommon-17.0.so missing from cache, RUNPATH present. Read exact dynamic tag text and bounded literal/$ORIGIN direct candidate path, then confirm canonical regular file, x86-64 ELF SONAME, exact installed owner and local digest. |
| librados.so.2.0.0 | 2 | libceph-common.so.2 missing from cache, RUNPATH present. Same process; do not assume same directory or provider as librbd. |
| librbd.so.1.20.0 | 2 | libceph-common.so.2 missing from cache, RUNPATH present. Resolve its own direct candidate paths separately; if both reach the same file, deduplicate by canonical path while retaining both edges. |
| sdl2-classic/libSDL2-2.0.so.0.3200.10 | 1 | Ownership union contained libsdl2-2.0-0:amd64 and libsdl2-classic:amd64; inspect exact lexical aliases versus canonical regular-file membership and installed versions, plus diversion/alternatives metadata where applicable. No guess based on path name, no link modification. |

No missing library is established by cache absence alone. [ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html) distinguishes RPATH, RUNPATH, environment, cache and default paths, including dynamic tokens; RUNPATH applies to direct dependencies rather than arbitrary descendants. Read-only search expansion must preserve the requesting object's directory, distinguish lexical aliases and resolved path, bound path expansion, inspect only exact dependency names in safe standard system locations and mark inherited RPATH, unsupported dynamic tokens, architecture/hwcaps ambiguity, nonstandard/missing candidates or exceptional flags as unresolved. Candidate union is conservative, not a simulation or actual selection; no loader, ldd, dlopen or binary execution. [Ubuntu dpkg-query(1)](https://manpages.ubuntu.com/manpages/resolute/man1/dpkg-query.1.html) documents file membership and diversion output, which excludes alternatives and maintainer-created files. Distinguish exact path membership from alias ownership; require evidence, not an automatic unique-owner override. An unresolved canonical owner or changed artifact blocks admission.

## 3. Root closure minimization (plan, not an executable allowlist)

Separate declared static ELF graphs for qemu-system-x86_64, qemu-img (separate image helper only if later authorized), and system Bubblewrap (outer containment candidate); verify candidate-only provenance independently. For each seed, recursively traverse interpreter/DT_NEEDED candidates including bounded direct RUNPATH candidates and cache/default candidate locations. Compute reachability including per-root and union quantities, and record unresolved/ambiguous edges; do not prune a mandatory DT_NEEDED edge merely because it relates to a GUI/audio/network subsystem. Separately classify all 36 prior package-listed optional module candidates as root-reachable or not root-reachable and report targeted gap parents whether root-reachable or not. Do not treat a module as unnecessary for all future machine/device profiles on static evidence alone. Only analyze targeted gap-parent dependency subgraphs beyond the root union to avoid rehashing every optional module without reason. If a gap enters a root graph, it remains blocking until resolved within scope. Compare canonical owner/file digests to prior records where known; all new hashes remain LOCAL_ONLY unless already covered by authenticated selected archive evidence.

Future minimal direct QEMU host runtime requires an explicitly selected machine/device/firmware/boot/data graph before actual runtime admission. Exclude unrequired optional UI/audio/SPICE/OpenGL/remote block modules, host display sockets, host home and network resources by default at the design level; no actual exclusion, profile change or required-module decision now. Version-matched upstream module-loading caveats from the prior report still apply: dynamic loading, build configuration, firmware, NSS, plugins, locale/configuration and runtime behavior remain separate. [QEMU security architecture](https://www.qemu.org/docs/master/system/security.html) calls for least-privilege host resources and aggregate limits; neither static ELF graph nor seccomp proves filesystem/egress isolation. Do not acquire 181 further artifacts indiscriminately. Later authority must cover actual required closure provenance and exact release-specific security disposition (including kernel/KVM), selected artifacts, resource limits, host/guest containment and lifecycle. Owner approval required before any download, configuration, execution, or probe.

## 4. Scope and disposition

Owner approved this documentation PR/self-review/exact-head CI/conditional merge, and only read-only Runtime Dependency Gap Resolution & Minimal Runtime Closure. No additional packages/download/install, no sudo, QEMU/loader execution, KVM open/ioctl, VM, daemon/namespace or containment probes, security/permission/configuration changes, guest image acquisition, private source, A2C/A3 or P1. Read-only metadata only; no new persistent owner evidence files required. D11 PARTIAL, D16 unchanged and all OPEN/PARTIAL decisions retained. CP-01–CP-15, TB-01–TB-08, SPD-07, MR-02/03/05/06, ENV-R01–R09 and ISR-01/02 retained. Static inventory PASS scoped, seven gap rows unresolved at this checkpoint, minimal runtime closure and security/containment PARTIAL; actual host/guest and all 94 fixtures NOT RUN. All 22 feature IDs, 94 canonical risks/fixtures, 18 legacy mappings, 685 neutral paths / 1,370 localized URLs / 4,110 expected hreflang entries unchanged. G00 BLOCKED; P0 IN PROGRESS; P1 NO-GO.
