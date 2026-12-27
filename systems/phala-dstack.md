---
name: Phala (dstack)
field: Confidential computing (TEE) for AI inference
category: private-compute
foundation: foundations/tee-remote-attestation.md
last_updated: 2026-12-27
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
  Genoa, Turin; listed as "Available" since release `v0.6.7`, 2026-12-01,
  which states SEV-SNP "is no longer experimental"; SEV-SNP in public
  clouds is unsupported), GCP Confidential VMs, AWS Nitro, and NVIDIA
  H100 / Blackwell confidential GPUs. Since `v0.6.9` (2026-12-27), an
  HGX H200 Protected PCIe (PPCIe) launch of 8 GPUs and 4 NVSwitches also
  boots under the default GPU policy: CC is off on each GPU, and the
  guest accepts the launch only if signed GPU and NVSwitch claims show
  PPCIe mode, locked NVSwitches and one complete fabric (CHANGELOG
  `0.6.9`; docs/security/security-model.md).
- Key providers (since `v0.6.7`): the default is the KMS. Two opt-in
  paths were added: the KMS `auth-eth` server can forward app
  authorization to an external service (`APP_AUTH_URL`) after the
  KMS-owned policy is checked on chain, and a `tdx-seal` provider derives
  a CVM's keys from TDX hardware sealing (`TDG.MR.KEY.GET`) with no KMS,
  meant for CVMs that must recover on their own, such as a KMS CVM.
- Governance: dstack is a Linux Foundation Confidential Computing
  Consortium project; the repo includes a zkSecurity audit.

## Built on (foundational lineage)

No paper is cited in Phala's docs or the dstack repo. Lineage to
`foundations/tee-remote-attestation.md` is **inferred** from the shared
TEE-attestation mechanism only.

## Property matrix

| Property | Current value | Source |
|---|---|---|
| Isolation | Intel TDX or AMD SEV-SNP CVMs on bare metal (+ NVIDIA CC GPUs; HGX H200 Protected PCIe with CC off, gated on signed PPCIe-mode and NVSwitch-lock claims, since `v0.6.9`) | dstack README and CHANGELOG, `v0.6.7`; CHANGELOG `0.6.9`, docs/security/security-model.md |
| Key release | KMS in TEE, policy on-chain (default); opt-in delegation of app authorization to an external service, with the KMS-owned policy still checked on chain; opt-in `tdx-seal` keys from TDX hardware sealing, no KMS; since `v0.6.9` the `sev-snp` and `tdx-seal` providers seal to the TCB read from the guest's own report on every boot | dstack README; `v0.6.7` CHANGELOG, auth-eth README, docs/tdx-seal-key-provider.md; CHANGELOG `0.6.9` |
| Audit | zkSecurity (PDF in repo) | dstack README |
| Production users | OpenRouter, NEAR AI (as claimed by the repo) | dstack README |
| Overhead | ~2-5% CPU for TDX (general claim, not benchmarked on the page) | dstack FAQ |

## Comparison axes

| Axis | Class | Detail | Source |
|---|---|---|---|
| Correctness | ATTESTATION | Guest agent issues TDX quotes; a KMS in its own TEE verifies them before releasing keys | dstack README, grounded |
| Trust rests on | HARDWARE VENDOR | Hardware vendors' attestation; side channels on TDX/SEV are out of scope | dstack README, grounded |
| Confidentiality | HARDWARE ENCLAVE | Workloads in confidential VMs (Intel TDX or AMD SEV-SNP on bare metal) with NVIDIA confidential GPUs | dstack README `v0.6.7`, grounded |
| Lineage | NONE FOUND | No paper cited; the link to Intel SGX Explained is inferred from the shared TEE-attestation mechanism | dstack README, inferred link |
| Maturity | LIVE | Phala Cloud product; production users OpenRouter and NEAR AI (self-reported); zkSecurity audit in repo | dstack README, grounded |
| On-chain | OPEN QUESTION | Key-release policies live in on-chain contracts; which chain, and the network-level story, weren't verified | dstack README; network side unverified, inferred |

## Known limitations

- Trust roots in hardware vendors' attestation; side-channel attacks on
  TDX/SEV are out of scope of dstack's guarantees.
- Phala's docs index gave no token, chain, or limitations details; the
  network-level (non-dstack) story was not verified in this pass.
- Production users listed are self-reported by the repo.
- On AMD SEV-SNP, dstack's own security model says the stack has no
  runtime measurement register, so SNP lacks TDX's per-boot record:
  launch and GPU-attestation events carried beside an SNP report are not
  bound to it, and a verifier must check the measured policy instead
  (docs/security/security-model.md, `v0.6.7`). SEV-SNP in public clouds
  is not supported.
- With `APP_AUTH_URL` set, app authorization (registration, compose
  hash, app epoch) is decided by the delegate service rather than the
  chain; the auth-eth README says to configure only a delegate trusted
  for that decision. The mode is opt-in.
- Two host-side issues were fixed in `v0.6.9` (2026-12-27); the
  CHANGELOG cites GHSA-r4xv-86gh-2vwg and GHSA-568f-mpq9-27v7, and the
  advisories themselves were not read. In guest OS 0.6.4 to 0.6.8 the
  `sev-snp` and `tdx-seal` key providers derived their sealing seed for
  TCB SVNs stored in host-controlled `.instance_info`, so a host could
  make a new disk look initialized and have it sealed to an older TCB.
  Before `v0.6.9` a host could also redirect a guest to another app under
  the same KMS, which then received its `RegisterCvm` request and agent
  token; the guest now checks the gateway app ID during the TLS
  handshake. The sealing fix has a cost: a microcode, TDX module or SNP
  firmware update that raises the TCB now changes the key, so state such
  as KMS roots has to be migrated off these CVMs before such an update,
  and CVMs on guest OS 0.6.4 to 0.6.8 have to be migrated before the VMM
  is upgraded (CHANGELOG `0.6.9`, Upgrade notes and Security).
