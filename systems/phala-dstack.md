---
name: Phala (dstack)
field: Confidential computing (TEE) for AI inference
category: private-compute
foundation: foundations/tee-remote-attestation.md
last_updated: 2026-12-03
confidence: grounded (architecture, per dstack repo); inferred (foundation lineage)
website: "https://phala.com"
---

# Phala (dstack)

## What it does

Phala describes itself as a decentralized cloud for confidential
computing: apps run in TEEs and the code and hardware can be verified by
remote attestation. Products: Phala Cloud (deploy TEE apps), dstack
(open-source runtime), and GPU TEE for confidential AI.

## Architecture summary

- **dstack** runs Docker Compose workloads in confidential VMs. Components:
  a **Guest Agent** (generates TDX attestation quotes, provisions per-app
  keys, encrypts storage), a **KMS** in its own TEE that verifies quotes
  before releasing keys under policies defined in on-chain smart contracts,
  a **Gateway** (TLS termination, RA-TLS internally), and a **VMM** on
  bare-metal TDX hosts.
- Platforms: bare-metal Intel TDX, bare-metal AMD SEV-SNP, GCP
  Confidential VMs, AWS Nitro, and NVIDIA H100 / Blackwell confidential
  GPUs. The v0.6.7 release (2026-12-01) lists bare-metal SEV-SNP as
  "Available" and its CHANGELOG says "AMD SEV-SNP on bare metal is no
  longer experimental", GPU workloads included; SEV-SNP in public clouds
  stays unsupported. Earlier releases called SEV-SNP experimental.
- Key release options added in v0.6.7, both opt-in: the KMS `auth-eth`
  server can delegate app authorization to an external service
  (`APP_AUTH_URL`), after the on-chain `DstackKms` contract has checked
  the policy it owns (operation scope, root epoch, OS image); and a
  `tdx-seal` key provider derives a CVM's disk key from TDX hardware
  sealing (`TDG.MR.KEY.GET`), so it can recover without a KMS. The same
  release has the guest authenticate the KMS before sending a launch
  ticket, and measures the app key epoch (dstack v0.6.7 CHANGELOG).
- Governance: dstack is a Linux Foundation Confidential Computing
  Consortium project; the repo includes a zkSecurity audit.

## Built on (foundational lineage)

No paper is cited in Phala's docs or the dstack repo. Lineage to
`foundations/tee-remote-attestation.md` is **inferred** from the shared
TEE-attestation mechanism only.

## Property matrix

| Property | Current value | Source |
|---|---|---|
| Isolation | Intel TDX or bare-metal AMD SEV-SNP CVMs (+ NVIDIA CC GPUs) | dstack README (v0.6.7) |
| Key release | KMS in TEE, policy on-chain (default); opt-in since v0.6.7: off-chain delegated app authorization after the on-chain policy check, or a TDX-sealing key provider with no KMS | dstack README; v0.6.7 CHANGELOG |
| Audit | zkSecurity (PDF in repo) | dstack README |
| Production users | OpenRouter, NEAR AI (as claimed by the repo) | dstack README |
| Overhead | ~2-5% CPU for TDX (general claim, not benchmarked on the page) | dstack FAQ |

## Comparison axes

| Axis | Class | Detail | Source |
|---|---|---|---|
| Correctness | ATTESTATION | Guest agent issues TDX quotes (SEV-SNP reports on SNP hosts); a KMS in its own TEE verifies them before releasing keys | dstack README (v0.6.7), grounded |
| Trust rests on | HARDWARE VENDOR | Hardware vendors' attestation; side channels on TDX/SEV are out of scope | dstack README, grounded |
| Confidentiality | HARDWARE ENCLAVE | Workloads in confidential VMs (Intel TDX or bare-metal AMD SEV-SNP) with NVIDIA confidential GPUs | dstack README (v0.6.7), grounded |
| Lineage | NONE FOUND | No paper cited; the link to Intel SGX Explained is inferred from the shared TEE-attestation mechanism | dstack README, inferred link |
| Maturity | LIVE | Phala Cloud product; production users OpenRouter and NEAR AI (self-reported); zkSecurity audit in repo | dstack README, grounded |
| On-chain | OPEN QUESTION | Key-release policies live in on-chain contracts; which chain, and the network-level story, weren't verified | dstack README; network side unverified, inferred |

## Known limitations

- Trust roots in hardware vendors' attestation; side-channel attacks on
  TDX/SEV are out of scope of dstack's guarantees.
- Phala's docs index gave no token, chain, or limitations details; the
  network-level (non-dstack) story was not verified in this pass.
- Production users listed are self-reported by the repo.
- On SEV-SNP, dstack has no runtime measurement register, so there is
  no per-boot record: a `gpu-attestation` event carried beside an SNP
  report is not bound to it, and a verifier that needs GPU protection
  must check the measured GPU policy instead
  (docs/security/security-model.md at v0.6.7, grounded).
- In v0.6.7, `secure_time` is on unless an app sets it to `false`; on
  SEV-SNP the VMM then launches the guest with Secure TSC, which the
  release notes say needs QEMU 11.2 or later ("not released yet" as of
  the release), host kernel 6.18 or later and a CPU that supports it.
  Apps with `secure_time: false` launch as before (v0.6.7 CHANGELOG,
  grounded).
