---
name: Phala (dstack)
field: Confidential computing (TEE) for AI inference
category: private-compute
foundation: foundations/tee-remote-attestation.md
last_updated: 2026-12-05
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
- Platforms: bare-metal Intel TDX and bare-metal AMD SEV-SNP (Milan,
  Genoa, Turin), GCP Confidential VMs, AWS Nitro Enclaves, and NVIDIA
  H100 / Blackwell confidential GPUs. Release v0.6.7 (2026-12-01) lists
  bare-metal SEV-SNP as "Available" and its changelog says it "is no
  longer experimental", GPU workloads included; SEV-SNP in public clouds
  stays unsupported. Before v0.6.7 the README called SEV-SNP experimental
  and TDX the production path.
- Key-release options added in v0.6.7, both opt-in: the KMS `auth-eth`
  server can delegate app authorization to an external service
  (`APP_AUTH_URL`) after the on-chain `DstackKms` contract has checked
  the policy it owns (operation scope, root epoch, OS image); and a
  `tdx-seal` key provider derives the disk key from TDX hardware sealing
  (`TDG.MR.KEY.GET`), so a CVM on a TDX host can recover its disk without
  a KMS. The default path is still the KMS checking on-chain policy.
- Governance: dstack is a Linux Foundation Confidential Computing
  Consortium project; the repo includes a zkSecurity audit.

## Built on (foundational lineage)

No paper is cited in Phala's docs or the dstack repo. Lineage to
`foundations/tee-remote-attestation.md` is **inferred** from the shared
TEE-attestation mechanism only.

## Property matrix

| Property | Current value | Source |
|---|---|---|
| Isolation | Intel TDX or bare-metal AMD SEV-SNP CVMs (+ NVIDIA CC GPUs); SEV-SNP no longer experimental as of v0.6.7 | dstack README and CHANGELOG at v0.6.7 |
| Key release | KMS in TEE, policy on-chain (default); opt-in in v0.6.7: delegated app authorization with the KMS-owned policy still on-chain, and TDX hardware-sealed keys without a KMS (`tdx-seal`) | dstack README; CHANGELOG at v0.6.7 |
| Audit | zkSecurity (PDF in repo) | dstack README |
| Production users | OpenRouter, NEAR AI (as claimed by the repo) | dstack README |
| Overhead | ~2-5% CPU for TDX (general claim, not benchmarked on the page) | dstack FAQ |

## Comparison axes

| Axis | Class | Detail | Source |
|---|---|---|---|
| Correctness | ATTESTATION | Guest agent issues TDX quotes; a KMS in its own TEE verifies them before releasing keys | dstack README, grounded |
| Trust rests on | HARDWARE VENDOR | Hardware vendors' attestation; side channels on TDX/SEV are out of scope | dstack README, grounded |
| Confidentiality | HARDWARE ENCLAVE | Workloads in confidential VMs (Intel TDX, or AMD SEV-SNP on bare metal) with NVIDIA confidential GPUs | dstack README at v0.6.7, grounded |
| Lineage | NONE FOUND | No paper cited; the link to Intel SGX Explained is inferred from the shared TEE-attestation mechanism | dstack README, inferred link |
| Maturity | LIVE | Phala Cloud product; production users OpenRouter and NEAR AI (self-reported); zkSecurity audit in repo | dstack README, grounded |
| On-chain | OPEN QUESTION | Key-release policies live in on-chain contracts; which chain, and the network-level story, weren't verified | dstack README; network side unverified, inferred |

## Known limitations

- Trust roots in hardware vendors' attestation; side-channel attacks on
  TDX/SEV are out of scope of dstack's guarantees.
- Phala's docs index gave no token, chain, or limitations details; the
  network-level (non-dstack) story was not verified in this pass.
- Production users listed are self-reported by the repo.
- SEV-SNP has no runtime measurement register, so dstack binds the app
  key epoch into the launch configuration (MrConfigV3) instead, and the
  VMM must reach the KMS at every cold start; SEV-SNP in public clouds is
  unsupported (CHANGELOG 0.6.7).
