# QEMU/KVM artifact provenance review and containment readiness planning

Date: 2026-12-18 (owner terminal 16:03–16:07 ICT). P0 doc-only checkpoint, no completed archive acquisition or containment proof. Hosted writer/self-review, not independent host or product sign-off.

## Owner-reported follow-up and reconciliation

Owner synchronized V2 main to `946be0c463c3b7e8e375a1f4c9f7617cd57d0e60` by clean fast-forward, V1 pinned `0119642e3c4da48b7f4e1b81aa97252e3e4db06d`, both clean at synchronization. Prior [artifact/containment inventory](qemu-kvm-artifact-provenance-and-host-containment-metadata.md) is retained. No fresh host-wide process/RO mount or A1/A2A digest check implied by the follow-up. No QEMU/KVM, guest, model, containment probe, installation, permission or security change occurred in the reported steps. Hosted author did not access V1 or the owner host.

- Canonical /usr/lib/x86_64-linux-gnu/ld-linux-x86-64.so.2 is owned by libc6:amd64 (2.43-2ubuntu2.8, source glibc); /lib64 alias has a libc6 usr-merge diversion to /lib64/ld-linux-x86-64.so.2.usr-is-merged. Prior loader digest is retained; this resolves ownership metadata, not signed provenance or actual loader execution.
- ovmf 2025.11-3ubuntu7.4 (all, source edk2) is installed and its file list contains documentation only. Dependencies ovmf-amdsev, ovmf-generic, ovmf-inteltdx, ubuntu-virt explain previous zero OVMF matches; all three firmware variants reported installed at same version; HWE variants not installed. Generic firmware is the candidate for ordinary x86_64 evaluation; no firmware, Secure Boot, trust store or guest boot choice approved. Do not select snakeoil test assets; no private key content inspected.
- QEMU common/data/x86/utils installed version 1:10.2.1+ds-1ubuntu3.4 (amd64 except data all); seabios 1.17.0-1ubuntu1 all; bubblewrap 0.11.1-1ubuntu0.3 amd64; AppArmor 5.0.2-0ubuntu1~26.04.1, systemd 259.9-0ubuntu0.1, ubuntu-keyring 2023.11.28.1build1. Firmware metadata and package owners are local claims only.

### Selected reported installed firmware SHA256

| File | SHA256 |
| --- | --- |
| /usr/share/OVMF/OVMF_CODE_4M.fd | 0d362a7daf354c9b16cf6b257f6853a3e4e10b274de414060652b33d4e8f3730 |
| /usr/share/OVMF/OVMF_CODE_4M.secboot.fd | 3deeba6c1367d6c449ad20c37ead16d751cb98072193289d022f2dda5c0e248d |
| /usr/share/OVMF/OVMF_VARS_4M.fd | 5d2ac383371b408398accee7ec27c8c09ea5b74a0de0ceea6513388b15be5d1e |
| /usr/share/OVMF/OVMF_VARS_4M.ms.fd | d2e3a79d28c1c93286048a3e876570882dab4538d6a842ab2e0e53265cbcc983 |
| /usr/share/OVMF/OVMF_VARS_4M.snakeoil.fd | a6b8fface5ce0b5e945717036b0044a5bf4cd89b5ce7468fbd7c971dd0bd20e9 |
| /usr/share/ovmf/OVMF.fd | f38fb01792e502f7d9a19e878eb1b388b549011bade19e76b1b1cc48537c945d |
| /usr/share/qemu/firmware/40-edk2-x86_64-secure-enrolled.json | 34e6d591cacd307a68c70091b7301eca5becabc449d117e878e92dfbf2de47c5 |
| /usr/share/qemu/firmware/50-edk2-x86_64-secure.json | 7fcfc82aba09d6613000e45af1774aa2f7f8fba20dd989543b1037bbedfc0044 |
| /usr/share/qemu/firmware/60-edk2-x86_64.json | 2e25c2d5f69a5eea485762b83621eb5d8df282703ed4f262194dd24516585cd8 |
| /usr/share/seabios/bios-256k.bin | e26615f9ad430328f49ca105e570b2dc4490a08a34ea73d27cae8b809a30ee06 |
| /usr/share/seabios/bios-microvm.bin | 4e664ddc43f91a30825cc4314e58a32dfac926558081209e3f6618842f2ef080 |
| /usr/share/seabios/bios.bin | b54fed696aee70cd4df5237d2b41e9e66282451cf0e10cfdd6f0152bb23d99b0 |

Additional owner inventory: OVMF_CODE_4M.ms.fd and OVMF_CODE_4M.snakeoil.fd bytes match the secboot digest; /usr/share/qemu/OVMF.fd matches /usr/share/ovmf/OVMF.fd. This does not prove symlink type or compatible CODE/VARS pairing. The five distinct 4M CODE/VARS assets and three firmware descriptor identities above are recorded; no descriptor semantics or guest policy tested. Prior kvmvapic.bin hash repeated unchanged; SEA BIOS/ROM and QEMU data ancillary files observed. No raw key material retained; test assets excluded from pilot.

## Exact approved archive allowlist (owner apt-cache metadata only)

| Binary package | Installed version | Arch | Pool path | Expected archive SHA256 (unverified metadata) |
| --- | --- | --- | --- | --- |
| qemu-system-x86 | 1:10.2.1+ds-1ubuntu3.4 | amd64 | pool/main/q/qemu/qemu-system-x86_10.2.1+ds-1ubuntu3.4_amd64.deb | fc3486586fcb1d4a1f008e56ab333634ba563c7d38795644e519345ab01d2241 |
| qemu-system-common | 1:10.2.1+ds-1ubuntu3.4 | amd64 | pool/main/q/qemu/qemu-system-common_10.2.1+ds-1ubuntu3.4_amd64.deb | dfb2c708199a6dad79b218b0f67f1d94512c6591b3a0ecbf7dac225a28badb47 |
| qemu-system-data | 1:10.2.1+ds-1ubuntu3.4 | all | pool/main/q/qemu/qemu-system-data_10.2.1+ds-1ubuntu3.4_all.deb | f2b8f7bbb54feeee9d5d86e822576837f680f2c9d17c355fabe61df4b2b07d8a |
| qemu-utils | 1:10.2.1+ds-1ubuntu3.4 | amd64 | pool/main/q/qemu/qemu-utils_10.2.1+ds-1ubuntu3.4_amd64.deb | 30dea1d29ff5dd174146c2077b79951e3b95449e705e848ed58186bd55ccbd3d |
| ovmf-generic | 2025.11-3ubuntu7.4 | all | pool/main/e/edk2/ovmf-generic_2025.11-3ubuntu7.4_all.deb | 209664fecfa07129d1b7d1efe34199bb61f09d9e9f1face28d23b1f511b576b4 |
| seabios | 1.17.0-1ubuntu1 | all | pool/main/s/seabios/seabios_1.17.0-1ubuntu1_all.deb | edb9faf3a6ab0ae2eb9eb8283a7d514c1942ab920aa6836bf4639ee8be32eec1 |
| bubblewrap | 0.11.1-1ubuntu0.3 | amd64 | pool/main/b/bubblewrap/bubblewrap_0.11.1-1ubuntu0.3_amd64.deb | d3a6c1b6b0e0474eaed6dbd055c0d601fd875af153976a0dc4aae75f4ea10868 |
| libc6 | 2.43-2ubuntu2.8 | amd64 | pool/main/g/glibc/libc6_2.43-2ubuntu2.8_amd64.deb | 1e4e2e2194a5fb6261d733097117a9df7437211d14bbe05c573c1047ce2b549e |

The local cache contained 10 InRelease files total and 56 .deb files total. Five filename-matched Resolute InRelease signatures were checked with installed Ubuntu keyring (SHA256 80a36b0a6de2f69f49d2df75ef473ccde121e9e190b9ea01d20a4f63778d5c31), four PASS, one UNVERIFIED; no pocket/signer attribution or signed Packages hash verification in that run. No relevant cached archive by bounded package-name prefix scan. All eight apt-cache show exact-version records had expected path, architecture and SHA256; unsigned local records alone cannot establish authenticated provenance. One unverified item is not assumed to be a bad Ubuntu signature or excluded without evidence. No package archive downloaded yet.

## Readiness and next bounded scope

Cgroup v2 current type domain; controllers cpu memory pids, subtree_control empty; actual delegation, enforceable finite process-tree limits and stock-policy host device/path/egress confinement remain unverified. RAM 6.3 GiB available (sample above proposed 5 GiB), total 14 GiB, swap 7.5 GiB used / 7.8 GiB free, disk 129 GiB available. Do not treat transient headroom as lasting capacity. Recheck headroom and enforce aggregate limit before any separately authorized run. Keep R1/R2 bootstrap BLOCKED; no bypass, no host AppArmor/capability change, no unconfined QEMU or TCG fallback.

Owner approved exact eight official Ubuntu archives only, documentation PR/self-review/exact-head CI/conditional merge and scoped artifact verification. Use [Ubuntu archive integrity verification](https://documentation.ubuntu.com/security/software-integrity/archive-verification/) and [Ubuntu published archive signing fingerprints](https://wiki.ubuntu.com/SecurityTeam/FAQ). Independently match accepted signer fingerprint (2018 F6ECB3762474EDA9D21B7022871920D1991BC93C; 2012 790BC7277767219C42C86F933B4FE6ACC0B21F32), check local keyring identity, verify signed Resolute Release payload, authenticate exact matching cached Packages bytes, then match exact eight package/version/architecture/pool path/SHA256 records. Do not trust an unverified index or silently replace a version. Historical metadata freshness and security/update disposition separate. If existing authenticated metadata or the exact official pool archive is unavailable, stop and report; no automatic new version, mirror, snapshot or policy changes. Scope permits only eight exact .deb downloads into a fresh owner-private directory, no apt update or package install. Use standard archive parsing without extraction to system paths or maintainer-script execution; compare SHA256 of selected regular archive members and corresponding installed files, verify identities/version unchanged, report missing/link/byte mismatch honestly. No full transitive/dlopen/module closure or package-wide security certification from selected matches. No firmware/guest image acquisition or VM execution approved.

Guest image provenance and preparation, stock host containment and actual KVM admission, fresh A1/A2A/A2B evidence and independent readiness require distinct later approvals. All 94 canonical application fixtures NOT RUN, 18 legacy mappings retained; existing CP/TB, SPD-07, MR/ENV/ISR traceability; no new canonical IDs. D11 PARTIAL, D16 and all OPEN/PARTIAL owner decisions unchanged. G00 BLOCKED, P0 IN PROGRESS, P1 NO-GO.
