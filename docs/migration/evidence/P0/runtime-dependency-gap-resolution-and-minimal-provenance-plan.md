# Runtime Dependency Gap Resolution & Minimal Runtime Provenance Plan

2026-12-18 ICT. Task base `3a251e095dd7dc4e223d327cb0757713d2dcefee` (PR #34 merged). V1 immutable reference `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`; original V2 application baseline `54bd40459e6d060cdc76ddc65f9483d547e752c2`. Hosted docs author/self-review only; no independent owner-host certification.

## 1. Bounded owner evidence

Owner terminal reported pinned runner SHA256 `65f012f3df20c3dc54b6666036501177ed7e3bc2bd1e7d5dfd235dd03694d222`, exact sync, clean pins/V1 RO at entry and exit, 143 sealed regular files rehashed (7 previous links only), and four prior gap-parent digests matched. Sealed 8/8 archive summary SHA256 `818438bc1892a15bd73dd6e5b175b705c073c9a55d217c9c184cc7b499850b73`. In-memory gap inventory SHA256 `c31a3ba6df20955d553266557709849c2f6d20b316bd2e7503a162e07a44f79b`; no persistent new run. The terminal counts and provided per-file/package rows were reconciled, not independently reproduced on owner host.

| Static candidate set | Total | Prior selected | LOCAL_ONLY |
| --- | ---: | ---: | ---: |
| qemu-system-x86_64 | 48 | 4 | 44 |
| qemu-img | 22 | 4 | 18 |
| System Bubblewrap | 6 | 3 | 3 |
| Deduplicated root union | 51 | 6 | 45 |

52 additional targeted-only files, 103 total; 329 directed static candidate edges without seed edges. Compared with the previous 200 candidate inventory, root union is 74.5% smaller; previous 744 edges included optional module seeds, so raw edge counts are not equivalent. Seven module package lists and 36 .so candidates: none root-reachable, zero unresolved module paths; dynamic requirement UNKNOWN, not evidence they are unnecessary. Root union contains 46 owners (39 distinct source/version pairs); 45 local-only files map to 42 exact binary package owners (36 distinct source/version pairs). These are provisional package-verification candidates, not a purchase/download list or applied allowlist.

## 2. Prior gaps and remaining loader question

| Prior case | Static disposition |
| --- | --- |
| libpulse.so.0.24.3 | Direct RUNPATH /usr/lib/x86_64-linux-gnu/pulseaudio yields libpulsecommon-17.0.so; no reported case issue. |
| librados.so.2.0.0 | Direct RUNPATH /usr/lib/x86_64-linux-gnu/ceph yields libceph-common.so.2; no reported case issue. |
| librbd.so.1.20.0 | Its own direct RUNPATH reaches the same libceph-common.so.2; separate edge, same canonical file. |
| SDL | Canonical regular-file owner libsdl2-classic:amd64; lexical libSDL2-2.0.so.0 alias owner libsdl2-2.0-0:amd64; no diversion observed. |

All four parents are outside root reachability. Seven original gap rows have bounded static explanations, not actual loader or new archive certification. One different root gap remains: ALIAS_DIVERSION_UNRESOLVED for /lib64/ld-linux-x86-64.so.2 resolving to /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2, canonical owner libc6:amd64, SHA256 `8ca1a184ad6a9326fa2a9aca9b21e78ee73b74eaf2970ee92131e17b1ba531df`. Prior owner metadata reported libc6 usr-merge diversion; neither that nor canonical digest proves alias contract. Read exact symlink spelling/ownership and [dpkg-divert](https://manpages.ubuntu.com/manpages/resolute/man1/dpkg-divert.1.html) list/listpackage/truename; compare retained authenticated libc6 package (SHA256 `1e4e2e2194a5fb6261d733097117a9df7437211d14bbe05c573c1047ce2b549e`) selected regular bytes and archive link targets without extraction or maintainer scripts. Distinguish package payload from distro-generated aliases. Missing evidence stays PARTIAL; any LOCAL/unexpected diversion, changed target/digest or unsupported owner blocks admission. Do not run dynamic loader, ldd, QEMU or repair links.

## 3. Security admission — BLOCKED

Canonical's [CVE-2026-87766](https://ubuntu.com/security/CVE-2026-87766) (updated 2026-12-09; CVSS 8.8 High, Ubuntu priority Medium) lists Ubuntu 26.04 Resolute as Vulnerable. The installed system `bubblewrap` 0.11.1-1ubuntu0.3 is the exact package version in [USN-8779-2](https://ubuntu.com/security/notices/USN-8779-2), which reverted the earlier security fix because of regressions. Authentic package bytes and prior bounded samples do not remove this open security risk. System Bubblewrap admission for subsequent containment execution is BLOCKED. Preserve historical A2A evidence without transferring credit. No inference about a different bundled binary, no downgrade, policy relaxation, package acquisition or alternative execution; separate owner-approved evaluation of a trusted remediated path and fresh containment evidence required.

For the proposed direct VM candidate, still inventory exact source/version risk for QEMU, glibc, all required libraries, firmware and kernel/KVM. Cached APT equality and publisher signatures alone do not attest current security/update disposition. The official Ubuntu CVE status is dated and can change; recheck exact version and any later remediation before a new authorization. Do not modify unrelated running workloads or the host.

## 4. Minimal provenance plan

Recheck exact 51 canonical regular-file hashes, 46 installed binary owners, architecture and source version against the supplied terminal rows, recheck prior selected matches and clean pins/V1 RO. For 42 local-only package owners, map exact binary package/version/architecture to a record in a cached Packages index authenticated through pinned Ubuntu archive keyring, accepted signer, signed Release SHA256 and size and exact row Filename/SHA256/Size ([APT authentication](https://manpages.ubuntu.com/manpages/resolute/man8/apt-secure.8.html)). Record missing/ambiguous or stale/unverified metadata; no network or new archives. Signed index without Valid-Until is not freshness proof; do not infer installed bytes authenticity from package row. Retain selected archive coverage separately, avoid repeating successful evidence unless identity changes. Future acquisition and member comparisons require distinct owner scope, and should be reconsidered only after security path disposition and selected guest/machine/device/firmware/module graph; do not acquire 42 archives automatically. Actual loader/hwcaps, dynamic modules/plugins, firmware, NSS/config/device graph, runtime security, aggregate host limits and guest-native containment remain untested. No assumed root selection from candidate union.

## 5. Scope and next action

Continue owner-approved read-only Loader Alias Resolution & Minimal Runtime Provenance Planning: verify lexical loader aliases, exact dpkg diversion owner/truename, sealed libc6 archive payload and canonical digest; recheck 51 root candidate hashes and 46 package pins, map the 42 local-only packages (36 source/version pairs) to exact authenticated cached Ubuntu index records where available. No new package download/installation, sudo, QEMU/loader/ldd, KVM open/ioctl, VM, daemon/namespace/probes, guest image, security/permission/configuration changes, private source admission, A2C/A3 or P1. No automatic package acquisition or execution even if metadata matches. Actual dynamic closure, security and containment remain unverified; current system Bubblewrap candidate BLOCKED; G00 BLOCKED, P0 IN PROGRESS, P1 NO-GO.

CP-01–CP-15, TB-01–TB-08, SPD-07, MR-02/03/05/06, ENV-R01–R09, ISR-01/02 remain traceable. No decision closure, D11 PARTIAL/D16 unchanged; all 22 features, 94 canonical risks/fixtures, 18 legacy mappings, 685 neutral paths / 1,370 localized URLs / 4,110 expected hreflang entries retained. All 94 application fixtures NOT RUN; no cross-environment or whole-parent credit.
