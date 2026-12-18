# QEMU/KVM artifact provenance and host containment metadata

Date: 2026-12-18 (15:45 ICT, owner terminal). P0 documentation only; direct disposable VM remains a conditional candidate. Role: hosted documentation writer/self-reviewer, not independent product or host-security certifier.

## Scope and attribution

Owner authorized the read-only inventory and subsequently this docs PR, self-review, exact-head CI and conditional merge plus read-only provenance/containment planning. Owner terminal reported both clean pins and V1 read-only at V1 `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, V2 `4ce999a5d206f17763b57544ee74156458eda752`. The hosted writer verified public V2 main and PR #30 CI, did not access V1/private host files and did not execute the inventory. No new A1/A2A digest comparison or host-wide worker-stop evidence inferred from this run. No package downloads, installation, KVM open/ioctl, QEMU invocation, VM, daemon connection, probes, policy or permission changes; no private source or model call for runtime probing.

Previous [direct isolation plan](disposable-vm-feasibility-and-qemu-kvm-direct-isolation-plan.md) retains proposed KVM-only architecture, upstream version-pinned research, and prior package-version metadata (QEMU 1:10.2.1+ds-1ubuntu3.4, OVMF 2025.11-3ubuntu7.4, Bubblewrap 0.11.1-1ubuntu0.3). Current run did not independently recheck all installed versions or archive pockets.

## Reported local artifact identities

| System file | Reported package | Size bytes | SHA256 |
| --- | --- | --- | --- |
| /usr/bin/qemu-system-x86_64 | qemu-system-x86 | 31328048 | 0d87c85c1048193d224f8ae51b108fda7451ee7d702f3167e421eb357d8061ed |
| /usr/bin/qemu-img | qemu-utils | 2554392 | e6fab8ee7ea9d6850e7164a8fb2bf88d62ba83081513d83046991a2e6b2b3d54 |
| /usr/bin/bwrap | bubblewrap | 80424 | 523da3e7399044be5163aee6f57a77a6bef7454376e28f0a0627920bae1b76b6 |
| /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 | UNKNOWN: diversion text reported instead of package owner | 254864 | 8ca1a184ad6a9326fa2a9aca9b21e78ee73b74eaf2970ee92131e17b1ba531df |
| /usr/share/qemu/kvmvapic.bin | qemu-system-data | 9216 | 2ea3e879f31b371c98bb7f89860d67029013dac4f7af04ec213501ef37b9c1b6 |

The three binaries were root-owned, mode 0755, resolved to the listed paths, matched PATH and had successful static ELF inspection with no RPATH/RUNPATH reported. Loader alias /lib64/ld-linux-x86-64.so.2 resolved to the listed loader. Owner query reported diversion by libc6 from/to, not an unambiguous installed-package identity. The firmware file was root-owned mode 0644. OVMF selected candidates = 0; qemu-system-data selected candidates = 1. This is a filter result, not proof of missing firmware. Enumerate actual package-owned files before choosing explicit compatible CODE/VARS or other firmware.

Reported DT_NEEDED counts 25 (QEMU), 10 (qemu-img), 3 (bwrap); 27 unique names, each one ldconfig cache candidate. All reported resolved library candidates root-owned. No loader execution, no ldd or runtime dependency resolution; transitive/dlopen/module/firmware closure, alternate paths and trustworthiness remain UNKNOWN. Local hash recording does not authenticate Ubuntu publisher or prove installed file equality against signed package archives.

| Direct SONAME | Reported package | Local resolved file SHA256 |
| --- | --- | --- |
| libaio.so.1t64 | libaio1t64:amd64 | 79627273d79e70700cfbb290ab9e855e8643764f3f519145d2c62329f84e32b7 |
| libbpf.so.1 | libbpf1:amd64 | fe891e11e8c485fc01592e4894d35bd37b046f2fadb47141787ae842ea8656ef |
| libc.so.6 | libc6:amd64 | 84039e504775f21108120293af37094656c586ae974c9b9b13aae26463e4a476 |
| libcap.so.2 | libcap2:amd64 | c5b463a8136dabb152bad8b04e89bf67bd2049ef49777ed0b96bdbc6cb5b9565 |
| libfdt.so.1 | libfdt1:amd64 | f9cd7d2d8222f016951dc3dca7c67326a6411fb9f28766f41951591988a11444 |
| libfuse3.so.4 | libfuse3-4:amd64 | 2ab67cc34f294e2e9958889bb224ff72f507816c860726c89469ce488a3a610b |
| libgio-2.0.so.0 | libglib2.0-0t64:amd64 | 015bde05a0741bbc56b5af15f87eac3eb6e25767c69d8a499686a533b69a35d4 |
| libglib-2.0.so.0 | libglib2.0-0t64:amd64 | 3cc1aeae827f436a296ec488b80e6c45c150dccfb4525e7db275cc08772d322f |
| libgmodule-2.0.so.0 | libglib2.0-0t64:amd64 | aa2f41237a20b7b28e99ef9706d2b0bad3097e313f51272cfd14dadff8b195cb |
| libgnutls.so.30 | libgnutls30t64:amd64 | ebcc6a4dfae904dc956feb61cef5c36917cf36c19c5718d3c2be7e377ac65d27 |
| libgobject-2.0.so.0 | libglib2.0-0t64:amd64 | 8137127af8315f304e7099591a37a5a922801aaa39e10dc03daaf3c725066975 |
| libibverbs.so.1 | libibverbs1:amd64 | 72d6fd2b231d51880896fa7496076126e158b96fee869cfe82971120f2f71e3d |
| libjpeg.so.8 | libjpeg-turbo8:amd64 | 90a1eebead4d7c1abc46cf9c66c5392c60fc2c16f038af20fc7efbd0d8dd427f |
| libm.so.6 | libc6:amd64 | 5b6e6e88a31ee02d3b4587bdfe7a116a4cb21b941b1b3af09d03ff59b2212cb0 |
| libnuma.so.1 | libnuma1:amd64 | 658ab7f42c68efdced0d9d05cfdb860c5145b121df886f332ab5425164e0db38 |
| libpixman-1.so.0 | libpixman-1-0:amd64 | 8740b21b15423da495da1c89e83d0fb64ca871bd4da47341d0422d7afb3b25e3 |
| libpmem.so.1 | libpmem1:amd64 | 42404eb68147fa7c997ca804c42cc2f97c951018f063a5f73e9c111b0de52ec3 |
| libpng16.so.16 | libpng16-16t64:amd64 | 2a570998f08a406b4083b06888e528fa0c5d6cc3bef77b40026d661c91cbfb90 |
| librdmacm.so.1 | librdmacm1t64:amd64 | 2ad0454633a41af3813630f48ea9d025ae2ef97c03d647287d424a3915c42d0e |
| libsasl2.so.2 | libsasl2-2:amd64 | 0a7503359704bcca3fb5b194f15a22a4a773fa5488f5694e5afbda51fb6283af |
| libseccomp.so.2 | libseccomp2:amd64 | df995d80c824876afc38528b5e71d258e1844eb524cd9d34f9a7898562fd99e7 |
| libselinux.so.1 | libselinux1:amd64 | 7538ee77765a27966563c0d22437a3080dcdb346ff76cc16d71a3ce3379a716a |
| libslirp.so.0 | libslirp0:amd64 | 0b6387b6e42a354d5e2921eb5b6f20b739f68634639a0cdf3eefcff0e7755173 |
| libudev.so.1 | libudev1:amd64 | f1e45a4aff33dcd3bfd2f9903eb5858d9702c247653b6f4f6acdfaf19f62d157 |
| liburing.so.2 | liburing2:amd64 | 47264efdae5d0a5c57e4d619f27cf2babd8a854921755e114967dc0428140825 |
| libz.so.1 | zlib1g:amd64 | 27fa6c6cb94fb5b099ead61758a300dbc392d1dbf307fff6c16a9b8e57fdc9de |
| libzstd.so.1 | libzstd1:amd64 | c10ce8c1a4417fc10e1b7ac4fa1d6df16da13335f5d613d17a60253b106252a9 |

## Host containment and capacity

- AppArmor enabled; LSM lockdown, capability, landlock, yama, apparmor, bpf, ima, evm; both unprivileged-userns and unprivileged-unconfined restrictions 1. Five inspected conventional QEMU/libvirt profile/abstraction paths absent; loaded profiles UNKNOWN, no conclusion that no policy exists. Prior R2 CAP_SYS_ADMIN denial and bootstrap BLOCKED remain; no relaxation or bypass.
- cgroup v2 root controllers cpuset, cpu, io, memory, hugetlb, pids, rdma, misc, dmem. Current cgroup directory write-access metadata true, subtree_control empty; ancestor levels 1–4 cpu/memory/pids, root all listed controllers. No actual delegation, new cgroup, unit, setting, process move, or runtime containment exercised.
- Observed levels 0–4 memory.max and memory.swap.max max, cpu.max max 100000. pids.max levels 0–4: 17696, max, max, 38933, max; root resource fields UNKNOWN. Level 0 memory.current 779960320 bytes and pids.current 121; ancestor consumption is shared, not a VM limit. Existing PID limits are not dedicated VM caps.
- Host total memory 15195056 kB; available 4781780 kB (~4.56 GiB); swap total/free 15999996/9724652 kB (~5.98 GiB used); disk available 130.06 GiB; load 1.14/1.33/1.74 (rounded). Disk ample for proposed small pilot, no actual allocation. Available memory below proposed 5 GiB preflight (3 GiB aggregate budget plus 2 GiB reserve); resource status PARTIAL, no start. Recheck live headroom before any separately authorized execution, no automatic process termination or reclamation.

## Read-only provenance and containment readiness plan

1. Resolve exact installed package name/version/architecture/source for primary binaries, loader real path/diversion and direct candidates, and enumerate installed OVMF/qemu-system-data/SeaBIOS package-owned candidate paths without reading private config or running artifacts. Hash selected regular resolved system files. Record what is missing rather than assume a boot pair. Identify existing local apt list/keyring/archive metadata and any matching cached package bytes; no apt update/download, package execution or install. Local package database/cache is evidence, not independent trust.
2. [Ubuntu archive integrity verification](https://documentation.ubuntu.com/security/software-integrity/archive-verification/): for each exact binary version/architecture, establish trusted Ubuntu archive key and signed InRelease, exact pocket/component/snapshot, verify Packages file hash, exact package record and archive SHA256. Compare scoped regular file bytes and expected link destinations against authenticated archive members without execution or invoking maintainer scripts. Older revisions may require Ubuntu snapshot metadata. Use only existing files during this approval; obtain separate permission for any missing archive or signed metadata retrieval. Record distro security/update status separately; checksum equality alone is not security certification. No version/pocket claims until verified. Full transitive/runtime closure is a later exact admission requirement.
3. Resolve boot artifact separately: official signed guest image, firmware and compatible firmware variable template, stock guest policy and kernel. Verify image provenance under [Ubuntu image integrity verification](https://documentation.ubuntu.com/security/software-integrity/image-verification/) before any later acquisition/admission; no image selection, download or VM creation authorized. The read-only inventory may enumerate candidate package paths but not boot or inspect guest data through execution.
4. Assess stock host containment before admitting any device. Retain outer restricted non-root QEMU process and actual guest-native sandbox with no host share or network; KVM-only with no fallback; no grant of CAP_SYS_ADMIN. A2A did not certify QEMU-in-profile, KVM device admission or nested guest sandbox. Any candidate requiring weakened AppArmor, broad device/host mounts or unrestricted QEMU remains BLOCKED. No probe in current scope.
5. [systemd resource-control reference](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html) maps memory ceilings, CPU quotas and task limits to cgroup controls; version-specific support on host must still be established. Inspect existing cgroup type, controller metadata, permissions and systemd package metadata only. Directory write access is not delegation or an enforced limit. Prefer an existing authorized non-root resource-controller boundary for the whole future QEMU/harness process tree; require finite effective aggregate memory, swap, CPU, PID and disk/time budgets and descendant lifecycle verification before start, with stock host security unchanged. Proposed 2 vCPU, 2 GiB guest and 20 GiB virtual disk remain provisional; explicit 3 GiB aggregate cap + 2 GiB reserve proposed, no active unit or quota. No systemd-run, cgroup writes or daemon connection in this scope.
6. After planning gaps resolved, seek distinct approval for exact missing artifact acquisition, sealed synthetic environment preparation, then bounded VM containment experiments under reviewed profile, with fail-closed stop criteria. Reestablish fresh A1/A2A/A2B evidence in the new environment, guest-native sandbox and independent sequential review; no old PASS transfer or private source admission.

## Disposition

PASS only for reported static metadata collection. PARTIAL: signed artifact provenance, firmware selection, loader owner, runtime closure, AppArmor/host device containment, resource cap feasibility and headroom. NOT RUN: actual KVM access, QEMU or VM, tools, guest native enforcement, containment/lifecycle probes, A2C/A3 and all 94 application fixtures. R1/R2 BLOCKED 0/1 each; historical A2A 6/6 and A2B offline CLI 5/5 are separate. No new canonical fixture IDs; [verification map](verification-map.md) retains CP/TB and SPD-07, MR/ENV/ISR mapping and 18 legacy rows. D11 PARTIAL, D16 unchanged, all OPEN/PARTIAL owner decisions unchanged. G00 BLOCKED, P0 IN PROGRESS, P1 NO-GO.
