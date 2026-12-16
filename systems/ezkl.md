---
name: EZKL
field: ZKML / verifiable inference
category: verifiable-inference
foundation: foundations/zkml.md
last_updated: 2026-12-07
confidence: grounded (proving-system lineage); inferred (some matrix cells)
website: "https://github.com/zkonduit/ezkl"
---

## What it does

EZKL (zkonduit/ezkl) compiles ONNX-format ML models (exported from
PyTorch, TensorFlow, sklearn, etc.) into a zero-knowledge circuit, so
that a model inference can be proven correct without revealing the
model weights and/or inputs, and verified cheaply, including on-chain
in the EVM, in a browser, or on-device.

## Architecture summary

- Takes an ONNX graph + sample input, compiles a corresponding proving
  circuit, generates a proof of correct execution, and a matching
  verifier (including Solidity verifier contracts for EVM chains).
- Backend proving system: **Halo2**. EZKL's own README states: "In the
  backend we use the collaboratively-developed
  [Halo2](https://github.com/privacy-scaling-explorations/halo2) as a
  proof system." ([github.com/zkonduit/ezkl](https://github.com/zkonduit/ezkl))
- EZKL uses a modified variant of Halo2 that swaps in **KZG polynomial
  commitments** (rather than the discrete-log/IPA commitment Halo2
  originally shipped with) specifically to get smaller proofs and
  cheaper on-chain verification. This is a deliberate deviation from
  vanilla Halo2, not an assumption. As of release `v23.0.6`
  (2026-12-07), the source confirms it: `Cargo.toml` pulls
  `halo2_proofs` from zkonduit's own fork (zkonduit/halo2) and curves
  from PSE's `halo2curves`, and the prover and verifier are typed
  `KZGCommitmentScheme<Bn256>`, which is KZG over the BN254 pairing
  curve (`Bn256` is halo2curves' name for it).
- **Public repo deprecated (2026-12-07).** The README at `v23.0.6`
  opens with: "Important notice: In light of the [deprecation of
  BN254](https://blog.ethereum.org/2026/12/06/bn254-security-warning),
  we are deprecating the public version of ezkl contained in this repo.
  Do not use it for any security-critical applications." The linked
  Ethereum Foundation post (2026-12-06) is the advisory that BN254
  should be treated as insecure; it could not be fetched in this pass,
  so its contents are known here only from press coverage (see Known
  limitations).

## Built on (foundational lineage)

**Two-hop grounding, not a direct citation**: EZKL's own docs don't
cite an academic paper directly. The chain is:

1. EZKL's README/docs explicitly name **Halo2**
   ([privacy-scaling-explorations/halo2](https://github.com/privacy-scaling-explorations/halo2))
   as the proof system it uses.
2. Halo2's own design book explicitly states: *"The arithmetization
   used by Halo 2 comes from [PLONK](https://eprint.iacr.org/2019/953),
   or more precisely its extension UltraPLONK that supports custom
   gates and lookup arguments."*
   ([zcash.github.io/halo2/concepts/arithmetization.html](https://zcash.github.io/halo2/concepts/arithmetization.html))

So: EZKL → (names) Halo2 → (cites) PLONK paper. See
`/foundations/zkml.md` for the paper itself. Halo2 does **not**, per
its own arithmetization page, discuss the original "Halo" recursive-
proof-composition paper (Bowe/Grigg/Hopwood 2019); that lineage looked
plausible going in but didn't hold up under direct source-checking, so
it's dropped rather than asserted.

## Property matrix

| Property | Value | Source |
|---|---|---|
| Proving system | Halo2 (modified) | EZKL README, grounded |
| Arithmetization | PLONKish (UltraPLONK: custom gates + lookup arguments) | Halo2 design book, grounded |
| Commitment scheme | KZG over BN254 (`KZGCommitmentScheme<Bn256>` in EZKL's fork of halo2), not vanilla Halo2's IPA | ezkl source at `v23.0.6` (`Cargo.toml`, `src/bindings/python.rs`), grounded |
| Trust model | Requires a KZG structured reference string (SRS/ptau); EZKL can auto-download or generate one | docs.ezkl.xyz/getting-started/setup, grounded |
| SRS size | Hundreds of MB to several GB depending on circuit size | General sourcing, inferred |
| On-chain verification | Yes, generates Solidity verifier contracts, EVM-compatible | EZKL project description, grounded |
| Maturity | Public repo deprecated by its maintainers on 2026-12-07: the README says not to use it for any security-critical applications, citing the Ethereum Foundation's BN254 deprecation. Before that, an active, widely used reference implementation; audit status was never checked | ezkl README at `v23.0.6`, grounded |

## Comparison axes

| Axis | Class | Detail | Source |
|---|---|---|---|
| Correctness | PROOF | Halo2 zero-knowledge proof of the inference; verifiers run in the EVM, a browser, or on-device | EZKL README, grounded |
| Trust rests on | MATH + SETUP | Cryptographic soundness plus a KZG structured reference string (SRS/ptau) from a setup ceremony | docs.ezkl.xyz/getting-started/setup, grounded |
| Confidentiality | CRYPTOGRAPHIC | Zero-knowledge: inference proven correct without revealing model weights and/or inputs | EZKL project description, grounded |
| Lineage | EXTERNAL PAPER | Two hops: EZKL names Halo2; Halo2's design book cites PLONK | EZKL README + Halo2 design book, grounded |
| Maturity | INACTIVE | Maintainers deprecated the public repo on 2026-12-07 and say not to use it for security-critical applications, citing BN254; the team still offers unspecified "options" on request | ezkl README at `v23.0.6`, grounded; INACTIVE (wound down) as the class for a deprecated public version is inferred |
| On-chain | EXISTING CHAINS | No chain of its own; generates Solidity verifier contracts for EVM chains | EZKL project description, grounded |

## Known limitations

- SRS/setup size scales with circuit complexity and can become a real
  deployment cost for larger models.
- Relies on a trusted-setup ceremony for KZG (weaker trust assumption
  than a fully transparent setup); this is a direct consequence of
  choosing KZG over Halo2's original commitment scheme.
- **BN254 is no longer treated as secure.** EZKL's proofs and Solidity
  verifiers rest on KZG over BN254 (grounded, above). On 2026-12-06 the
  Ethereum Foundation published an advisory, linked from EZKL's README,
  that BN254 should be treated as insecure; the maintainers responded
  by deprecating the public repo. The advisory itself was not readable
  from this run's network, so its reasoning is taken from press
  coverage only: reports attribute to Vitalik Buterin an estimate of
  about 78 bits of effective security, short of the 128 bits the curve
  was meant to give. Treat that figure as secondary-sourced. What
  replaces the public version is not documented; the README only says
  to contact the team about "options".
- A co-resident cache side channel can leak a private model's
  architecture during proving. ZKCache (arXiv 2611.39602, 29 Nov 2026)
  measured cache contention from an unprivileged process sharing the CPU
  with EZKL 23.0.5 (native CPU proving) and recovered operator types
  (98.8-99.4%), convolution hyperparameters (94.1-95.6%) and, in most
  trials, the exact topology of VGG16 and ResNet-18. It does not recover
  weights or inputs, and it does not break Halo2 soundness or the zero
  knowledge of the proof itself; it matters only where the architecture
  is meant to stay secret, such as a hosted proving service. The authors
  say they disclosed it to the EZKL team, who acknowledged it, and that
  mitigation is being coordinated. Single preprint, not reproduced here;
  no EZKL fix had shipped as of v23.0.5 (checked 2026-12-05). Whether
  v23.0.6 addresses it was not checked.
- This entry did not independently verify audit status, current proof
  latency numbers, or maximum practical model size; flag these as
  open follow-ups rather than treating the matrix as complete.
