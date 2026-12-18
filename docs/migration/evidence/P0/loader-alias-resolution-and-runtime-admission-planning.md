# Loader Alias Resolution & Exact Source-Version Runtime Admission Planning

2026-12-18 ICT. Task base `3359e5e0b04fdf8e7f8e1fa5c2657807b25ba93b` (PR #35 merged). Immutable V1 reference `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`; original V2 application baseline `54bd40459e6d060cdc76ddc65f9483d547e752c2`. Owner approved this documentation PR, self-review, exact-head CI and conditional merge, plus read-only security disposition and runtime admission research. Hosted author/self-review, owner-host terminal evidence only; not independent owner-host certification.

## 1. Bounded owner evidence

Owner terminal at 17:25 ICT reported runner SHA256 `d6da009167cf6d066ba80e451ccbae33993c84da334eff0f4b01a41c4dbc2472` verified, exact clean V1/V2 synchronization and V1 root/.git/.codegraph RO metadata at entry/exit, prior gap inventory SHA256 `c31a3ba6df20955d553266557709849c2f6d20b316bd2e7503a162e07a44f79b`. Rehashed 143 sealed regular members; seven prior links remain historical only. All 51 root regular files, 46 exact binary owners (39 distinct source/version pairs), six prior selected matches and 45 LOCAL_ONLY files (42 binary owners / 36 distinct source/version pairs) rechecked.

| Loader component | Owner-reported static evidence |
| --- | --- |
| /lib64 | Symlink to usr/lib64. |
| /usr/lib64 | Directory. |
| /lib64/ld-linux-x86-64.so.2 | Leaf link to ../lib/x86_64-linux-gnu/ld-linux-x86-64.so.2; libc6 diversion with truename /lib64/ld-linux-x86-64.so.2.usr-is-merged. |
| /usr/lib64/ld-linux-x86-64.so.2 | Same exact leaf target; libc6:amd64 owner; no diversion. |
| /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 | Canonical regular file, libc6:amd64, SHA256 `8ca1a184ad6a9326fa2a9aca9b21e78ee73b74eaf2970ee92131e17b1ba531df`. |

Retained libc6 2.43-2ubuntu2.8 amd64 archive SHA256 `1e4e2e2194a5fb6261d733097117a9df7437211d14bbe05c573c1047ce2b549e`; member canonical digest and exact usr/lib64 package leaf link match. The prior root alias gap has a bounded static explanation; the /lib64 prefix is host usr-merge metadata, not a package archive leaf proof. No loader execution, generated-alias policy certification or actual dynamic dependency selection.

| Metadata result | Count / disposition |
| --- | --- |
| Exact authenticated cached package rows | 42/42 unique binary owners, 36 distinct source/version pairs; no conflicting archive identities reported |
| Signed releases / verified index streams | 4 / 13; all accepted releases NO_VALID_UNTIL |
| Rows actually contributing candidate records | resolute, resolute-security, resolute-updates; not backports |
| Exclusions | One unverified InRelease identity/signature; three backports Packages indexes outside ceiling (main, restricted, multiverse) |
| Potential archive bytes | 9,772,878 (metadata-only, not authorization to acquire) |

Hosted reconciliation counted the 42 printed PLAN rows, 42 unique names/checksums, 36 source/version pairs, sum 9,772,878 bytes, and the three contributing pocket/index identities. Owner reported in-memory metadata plan SHA256 `61a21bd87364d7062b1cf4ec50d1ab1226430a19d4b465a161ef5996b243b5ff`; digest not independently recomputed from private inputs. Signed cached records are not freshness, installed-byte provenance or security certification. No new package acquisition or persistent owner run. This is static scope PASS; actual closure PARTIAL.

## 2. Bounded public security review

Public Canonical CVE/USN searches on 2026-12-18 ICT, using exact source names, release and candidate versions; not a complete CVE corpus. Some filtered search pages/direct advisory opens were unavailable; search results were used only for provisional leads or where they explicitly exposed the official release row. An exact fix point is evidence for named advisory only, not that all vulnerabilities are resolved or binary-specific applicability proven. UNKNOWN is not a negative result; security admission stays blocked until authoritative release/version applicability is reconciled with selected effective device/module/config graph. Source scope is all 39 root-union pairs, including the 36 local-only pairs (some overlap with prior archives). No dependency installation, scanner execution or security changes.

| Source | Exact source version | Candidate binary owner(s) | Bounded advisory disposition |
| --- | --- | --- | --- |
| bubblewrap | `0.11.1-1ubuntu0.3` | `bubblewrap` | BLOCKED — [CVE-2026-87766](https://ubuntu.com/security/CVE-2026-87766) / [USN-8779-2](https://ubuntu.com/security/notices/USN-8779-2); exact installed revision reverted earlier fix. |
| cyrus-sasl2 | `2.1.28+dfsg1-9ubuntu3.1` | `libsasl2-2:amd64` | Named USN exact source fixed point — [USN-9275-1](https://ubuntu.com/security/notices/USN-9275-1) lists libsasl2-modules, not a libsasl2-2-specific attestation. |
| device-tree-compiler | `1.7.2-2ubuntu1` | `libfdt1:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| elfutils | `0.194-4` | `libelf1t64:amd64` | Named CVE not affected — [CVE-2025-1376](https://ubuntu.com/security/CVE-2025-1376) for Resolute only. |
| fuse3 | `3.18.2-1` | `libfuse3-4:amd64` | Named CVE not affected per official search result — [CVE-2026-33150](https://ubuntu.com/security/CVE-2026-33150); full-page retrieval unavailable; recheck. |
| gcc-16 | `16-20260322-1ubuntu1.1` | `libatomic1:amd64` | Named USN exact source fixed point — [USN-9787-1](https://ubuntu.com/security/notices/USN-9787-1); not a binary-specific libatomic security attestation. |
| glib2.0 | `2.88.0-1ubuntu0.1` | `libglib2.0-0t64:amd64` | Named USN exact fixed point — [USN-8794-1](https://ubuntu.com/security/notices/USN-8794-1). |
| glibc | `2.43-2ubuntu2.8` | `libc6:amd64` | Named USN exact fixed point — [USN-9730-1](https://ubuntu.com/security/notices/USN-9730-1), libc6 exact revision. |
| gmp | `2:6.3.0+dfsg-5ubuntu2` | `libgmp10:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| gnutls28 | `3.8.12-2ubuntu1.1` | `libgnutls30t64:amd64` | Named USN exact fixed point — [USN-8284-1](https://ubuntu.com/security/notices/USN-8284-1). |
| kmod | `34.2-2ubuntu2` | `libkmod2:amd64` | UNKNOWN — USN-8226-1 concerns other releases, no complete Resolute disposition. |
| libaio | `0.3.113-8build1` | `libaio1t64:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libbpf | `1.6.3-1ubuntu1` | `libbpf1:amd64` | UNKNOWN — [USN-9808-1](https://ubuntu.com/security/notices/USN-9808-1) covers other releases, does not establish Resolute status. |
| libcap2 | `1:2.75-10ubuntu2` | `libcap2:amd64` | Named CVE not affected — [CVE-2026-4878](https://ubuntu.com/security/CVE-2026-4878) for Resolute only. |
| libffi | `3.5.2-4` | `libffi8:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libidn2 | `2.3.8-4build1` | `libidn2-0:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libjpeg-turbo | `2.1.5-4ubuntu4` | `libjpeg-turbo8:amd64` | UNKNOWN — CVE-2026-75466 surfaced; exact Resolute status not obtained. |
| libnl3 | `3.12.0-2` | `libnl-3-200:amd64`, `libnl-route-3-200:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libpng1.6 | `1.6.57-1ubuntu0.1` | `libpng16-16t64:amd64` | UNKNOWN — candidate [USN-8899-1](https://ubuntu.com/security/notices/USN-8899-1), exact version suggested by search, full official page unavailable; not counted as confirmed. |
| libseccomp | `2.6.0-2ubuntu5` | `libseccomp2:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libselinux | `3.9-4build1` | `libselinux1:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libslirp | `4.9.1-1ubuntu1.1` | `libslirp0:amd64` | Named USN exact fixed point — [USN-8550-1](https://ubuntu.com/security/notices/USN-8550-1), not the distinct slirp package. |
| libtasn1-6 | `4.21.0-2` | `libtasn1-6:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libunistring | `1.3-2build1` | `libunistring5:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| liburing | `2.14-1` | `liburing2:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| libzstd | `1.5.7+dfsg-3ubuntu0.1` | `libzstd1:amd64` | Named USN exact fixed point — [USN-9627-1](https://ubuntu.com/security/notices/USN-9627-1). |
| ndctl | `81-1ubuntu1` | `libdaxctl1:amd64`, `libndctl6:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| nettle | `3.10.2-1` | `libhogweed6t64:amd64`, `libnettle8t64:amd64` | UNKNOWN — [USN-9498-1](https://ubuntu.com/security/notices/USN-9498-1) found, incomplete release applicability. |
| numactl | `2.0.19-1build1` | `libnuma1:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| openssl | `3.5.5-1ubuntu3.8` | `libssl3t64:amd64` | Named USN exact fixed point — [USN-9466-1](https://ubuntu.com/security/notices/USN-9466-1), libssl3t64 exact revision. |
| p11-kit | `0.26.2-2` | `libp11-kit0:amd64` | UNKNOWN — [USN-8687-1](https://ubuntu.com/security/notices/USN-8687-1) and CVE-2026-18938 surfaced; exact Resolute status not established. |
| pcre2 | `10.46-1ubuntu0.1` | `libpcre2-8-0:amd64` | Named USN exact fixed point — [USN-8974-1](https://ubuntu.com/security/notices/USN-8974-1), libpcre2-8-0 exact revision. |
| pixman | `0.46.4-1` | `libpixman-1-0:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| pmdk | `1.13.1-1.1ubuntu4` | `libpmem1:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| qemu | `1:10.2.1+ds-1ubuntu3.4` | `qemu-system-x86`, `qemu-utils` | BLOCKED for admission pending security disposition — [CVE-2026-48915](https://ubuntu.com/security/CVE-2026-48915), [CVE-2026-15251](https://ubuntu.com/security/CVE-2026-15251), [CVE-2026-142127](https://ubuntu.com/security/CVE-2026-142127) list Resolute Needs evaluation (2026-12-16); search also surfaced [CVE-2026-50626](https://ubuntu.com/security/CVE-2026-50626) Needs evaluation and [CVE-2026-6426](https://ubuntu.com/security/CVE-2026-6426) Vulnerable, full-page retrieval unsuccessful for these two. No selected graph or verified fix/applicability evidence. |
| rdma-core | `61.0-2ubuntu3` | `libibverbs1:amd64`, `librdmacm1t64:amd64` | UNKNOWN — bounded public search did not establish exact applicable status. |
| systemd | `259.9-0ubuntu0.1` | `libudev1:amd64` | UNKNOWN — [USN-8626-1](https://ubuntu.com/security/notices/USN-8626-1) names older source fixed version 259.5-0ubuntu3.4; installed source 259.9-0ubuntu0.1 not fully adjudicated; distinguish libudev binary from systemd services. |
| util-linux | `2.41.3-3ubuntu2.4` | `libblkid1:amd64`, `libmount1:amd64`, `libuuid1:amd64` | Named USN exact source fixed point — [USN-9444-1](https://ubuntu.com/security/notices/USN-9444-1); check library-specific applicability separately. |
| zlib | `1:1.3.dfsg+really1.3.1-1ubuntu3.2` | `zlib1g:amd64` | Named CVE exact fixed point — [CVE-2026-85091](https://ubuntu.com/security/CVE-2026-85091) explicitly lists Resolute fixed in exact revision. |

For firmware outside the regular ELF root union: edk2 `2025.11-3ubuntu7.4` (ovmf-generic) has a prior [USN-8865-1](https://ubuntu.com/security/notices/USN-8865-1) fixed source point .3, and [Ubuntu .4 changelog](https://lists.ubuntu.com/archives/resolute-changes/2026-November/031293.html) describes packaging changes; this does not close current firmware security or decide boot mode. SeaBIOS `1.17.0-1ubuntu1` remains UNKNOWN. Actual boot firmware pair and running kernel/KVM exact source package, ABI, security status and loaded module identity need fresh read-only owner metadata; do not assume previous kernel samples are current. Other optional modules and any guest image/runtime have not been security-adjudicated.

## 3. Candidate admission decision (planning only)

| Path | Disposition | Condition before reconsideration |
| --- | --- | --- |
| Installed system Bubblewrap | BLOCKED | Trusted release with verified fix for CVE-2026-87766 and fresh provenance, stock host policy and containment evidence; do not downgrade or relax policy. |
| Direct installed QEMU/KVM | BLOCKED for execution; feasibility PARTIAL | Exact QEMU CVE disposition (including newly triaged cases), selected minimal machine/device/firmware/module graph, kernel/KVM and required source versions, current security and full required installed-byte provenance, enforceable host aggregate limits and guest-native isolation plan. No device opening or VM yet. |
| Different bundled or remediated runtime | UNKNOWN; not selected | Exact publisher artifact, source/version, digest, authoritative fix evidence and compatibility/containment assessment first; no inherited security or prior evidence. |
| Different isolated verifier/environment | Conceptual only | Owner-approved design and independently proven V1 RO, scoped V2, aggregate and guest control; no private-source admission or inherited authorization. |

Do not spend effort acquiring all 42 archives before deciding which trusted runtime and exact required graph can pass admission. The 42 rows are not an allowlist; optional modules and actual runtime/hwcaps/device selection remain UNKNOWN. Reconcile official CVE/USN corpus by source/version and Ubuntu release, including needed/triage/ignored/Not affected/fixed thresholds and dated provenance; record unavailable or unresolved cases explicitly, verify any narrower applicability rather than assuming disabled features. Future public collection of advisory metadata and bounded owner installed kernel/firmware metadata may continue read-only under the approved research scope; any package acquisition, runtime change, security remediation, selected configuration or execution requires separate authorization.

## 4. Continued scope and traceability

No package download/install, sudo, QEMU/loader/ldd, KVM open/ioctl, VM creation/boot, daemon/namespace/probes, guest image, security/permission/configuration change, private source admission, A2C/A3 or P1. Retain historical A2A, A2B diagnostics and bootstrap failures; no new whole-parent or cross-environment credit. CP-01–CP-15, TB-01–TB-08, SPD-07, MR-02/03/05/06, ENV-R01–R09, ISR-01/02, D11/D16 retained. All 22 features, 94 canonical risks/fixtures, 18 legacy mappings, 685 neutral paths / 1,370 localized URLs / 4,110 expected hreflang entries unchanged; all 94 application fixtures NOT RUN. All existing OPEN/PARTIAL decisions unchanged. D11 PARTIAL; D16 unchanged; G00 BLOCKED; P0 IN PROGRESS; P1 NO-GO.

Public research is a bounded review, not independent verification or a runtime security certificate. No new owner-host commands run by hosted author.
