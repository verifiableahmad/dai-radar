---
name: Lagrange Labs (DeepProve)
field: ZKML / verifiable inference
category: verifiable-inference
foundation: foundations/zkml-sumcheck.md
last_updated: 2026-12-16
confidence: grounded (core technique lineage, commitment scheme); inferred (setup-trust reading, production SRS, some performance framing)
website: "https://www.lagrange.dev"
---

## What it does

DeepProve is Lagrange Labs' zkML system: it generates zero-knowledge
proofs that a specific LLM produced a specific output sequence from a
specific input, without re-running the model or trusting the party that
did. Unlike earlier zkML work limited to single tokens or isolated
components, DeepProve targets full end-to-end LLM inference: it
certifies that the whole output sequence is correct rather than
encoding the entire inference computation in-circuit, which is what
lets it avoid the quadratic circuit blowup or expensive RAM modeling
that sank earlier approaches.

Lagrange Labs is a separate project from, but shares the "ZK
coprocessor" branding with, Lagrange's other product line: a
decentralized ZK Prover Network / ZK Coprocessor for proving SQL
queries over on-chain data, which (per Lagrange's own docs) uses
Plonky2. **DeepProve is not that system**; it's a distinct proving
construction built specifically for ML inference. Don't conflate the
two when reading Lagrange's broader materials.

## Architecture summary

- Core building blocks, per DeepProve's own paper abstract: the
  **sum-check protocol** and **lookup arguments**, used to verify
  individual LLM operators (multi-head attention, layer normalization,
  grouped-query attention, rotary positional embeddings) without
  encoding the full computation as one monolithic circuit.
- Native format support: ONNX, safetensors, and GGUF, so models
  exported from PyTorch, TensorFlow, JAX, or Hugging Face run through
  DeepProve unchanged (no custom model-authoring step required).
- Positioned explicitly against two named prior systems: **zkGPT**
  (USENIX'25, single-token proofs) and **zkLLM** (CCS'24, proved only
  the Softmax component); DeepProve's claimed contribution is doing
  both end-to-end and faster.

## Built on (foundational lineage)

**Two-hop grounding**, same pattern as this repo's EZKL entry:

1. DeepProve's own paper, *"DeepProve: Verifiable End-to-End Large
   Language Model Inference"* (IACR ePrint
   [2026/1112](https://eprint.iacr.org/2026/1112), accepted CCS 2026;
   authors include Yupeng Zhang and Charalampos Papamanthou, both
   established authors in prior sum-check-based SNARK literature),
   explicitly names the **sum-check protocol** as a core building
   block in its own abstract.
2. The sum-check protocol's original paper: Lund, Fortnow, Karloff,
   Nisan, *"Algebraic methods for interactive proof systems,"* Journal
   of the ACM 39(4), 1992. This is the standard, widely-cited origin
   of the technique (confirmed via multiple independent sources,
   including the paper's own author describing it on social media as
   his most-cited work specifically because of its zkSNARK reuse).

**Not confirmed from a direct source in this pass:** whether DeepProve's
paper cites the 1992 paper by name in its bibliography, versus citing
an intermediate sum-check-based SNARK (GKR, Libra, Virgo, Spartan,
HyperPlonk, or Lasso/Jolt, all of which build on the same 1992
technique); the abstract fetch used for this entry didn't expose the
full reference list. Treat the specific DeepProve→1992-paper link as
the standard lineage for "a sum-check-based proving system," not as a
confirmed direct citation in DeepProve's own bibliography.

See `foundations/zkml-sumcheck.md`; this is a **separate lineage**
from `foundations/zkml.md` (PLONK/Halo2, used by EZKL). Both files
share the field "ZKML / verifiable inference" but root in genuinely
different proving techniques (PLONKish arithmetization vs.
sum-check-based verification), so they're kept as distinct foundation
entries rather than merged.

## Property matrix

| Property | Value | Source |
|---|---|---|
| Proving technique | Sum-check protocol + lookup arguments (not PLONKish arithmetization) | DeepProve paper abstract, grounded |
| Model format support | ONNX, safetensors, GGUF | DeepProve paper abstract / lagrange.dev, grounded |
| Claimed proving speedup | 20–60× faster than prior SOTA (paper abstract framing); a separate press release states "60×faster / 671× faster verification"; the two framings weren't reconciled in this pass, may refer to different baselines/benchmarks | DeepProve paper abstract; Lagrange press release; **flagged discrepancy, not resolved** |
| Example throughput | GPT-2: 174 tokens/min; Gemma 3: 86 tokens/min; verification in 1–3.7 seconds | DeepProve paper abstract, grounded |
| Production track record | 12M+ cryptographic proofs generated, 3M+ AI inferences verified end-to-end, as of the open-source release (June 2026) | Lagrange press release, grounded |
| Trust model (trusted setup or transparent) | Trusted setup, not transparent: the public code commits with **HyperKZG**, a KZG-based scheme, over **BN254 by default**; since the curve refactor that landed on `master` with #361 on 2026-12-14 (commits 0724c42, 09d2588, 51aa518; no release tag), `--curve bls12-381` runs the whole proof and HyperKZG over BLS12-381 instead, and parameter and proof files record their curve. Since #358 (merged to `master` on 2026-12-07, commit 0997976, no release tag), it can load the SRS from a public powers-of-tau ceremony: `--srs-ceremony` takes a snarkjs `.ptau` transcript over BN254, such as PSE's Perpetual Powers of Tau files, or, for BLS12-381, an uncompressed Zcash `powersoftau` challenge (the README documents Zcash's 2018 Powers of Tau and Filecoin's Perpetual Powers of Tau), with an optional `--srs-ceremony-digest` that ties the file to the published ceremony; the transcript name and digest are recorded in the parameters and reported by `verify`. Without that flag the code still generates its own SRS, now with a trapdoor drawn from OS entropy and discarded, so a verifier still has to trust whoever generated the parameters, as the zkml README says. Whether Lagrange's hosted prover uses a ceremony SRS was not verified. The repo's older docs page (`docs/src/commitments.md`, from 2025) still names Basefold, a transparent scheme; the README and the code are newer and both say HyperKZG | deep-prove README and source at commit 9d1a53e, dp-crypto `arkyper` source, grounded; ceremony loading from deep-prove `zkml/README.md` and `zkml/src/srs/ceremony.rs` at commit 0997976, grounded; curve choice from `zkml/README.md` and `zkml/src/curve.rs` at commit f79de43, grounded; "needs a trusted setup" follows from KZG and is inferred; first flagged by arXiv 2611.17042 (Table III) |
| Maturity | Open-sourced June 2026; github.com/Lagrange-Labs/deep-prove; live dashboard at deep-prove.lagrange.dev | Lagrange press release / blog, grounded |

## Comparison axes

| Axis | Class | Detail | Source |
|---|---|---|---|
| Correctness | PROOF | Sum-check + lookup-argument proofs of end-to-end LLM inference; verification in 1-3.7 s | DeepProve paper abstract, grounded |
| Trust rests on | MATH + SETUP | Cryptographic soundness plus a KZG structured reference string (HyperKZG; BN254 by default, BLS12-381 optional since 2026-12-14, unreleased); generated locally by default, or loaded from a public powers-of-tau ceremony since #358 (unreleased) | deep-prove README and source, grounded; classification inferred, see Property matrix |
| Confidentiality | NOT COVERED | The file describes proving correctness, not what DeepProve keeps hidden | Not addressed in this file's sources |
| Lineage | EXTERNAL PAPER | DeepProve names the sum-check protocol (Lund, Fortnow, Karloff, Nisan 1992); a direct bibliography citation is unconfirmed | DeepProve paper abstract; 1992 link is the standard lineage, inferred |
| Maturity | LIVE | Open-sourced June 2026; 12M+ proofs and 3M+ inferences verified, per Lagrange | Lagrange press release, grounded |
| On-chain | NOT COVERED |  | Not addressed in this file's sources |

## Known limitations

- Throughput (174 tokens/min for GPT-2, a small model by current
  standards) is far below normal plaintext LLM serving throughput;
  the "faster than prior zkML work" framing is a comparison against
  other zero-knowledge approaches, not against unproven inference.
  Worth keeping in mind when judging practicality.
- The proving-speedup framing differs between DeepProve's own paper
  abstract (20–60×) and Lagrange's press release (60× / 671×), not
  reconciled in this pass; don't cite a single number without checking
  which baseline it refers to.
- The trust model was an open follow-up until 2026-11-13. It is now
  resolved from the repo itself: DeepProve commits with HyperKZG
  (KZG-based, so it needs a structured reference string), not with a
  transparent scheme. Two caveats remain. In the open-source code the
  SRS is generated locally by `test_setup` from an RNG, so whoever
  generates the proving context could know the trapdoor. Whether
  Lagrange's hosted prover network uses a ceremony SRS instead is not
  documented in the sources read. The repo's own docs page on
  commitments still says Basefold (transparent). It predates the
  README and the code, which both say HyperKZG, but don't cite the docs
  page for the setup question.
- Update 2026-12-07: the first caveat is now optional, not inherent.
  #358 (merged to `master`, not in any release; the repo has no tags)
  lets the prover load the SRS from a public BN254 powers-of-tau
  ceremony instead of generating one. Locally generated parameters
  remain the default, and their trapdoor is now drawn from OS entropy
  and discarded rather than seeded; the README still says a verifier
  must trust whoever generated them. The hosted-prover question is
  unchanged.
- **BN254 is no longer treated as secure.** DeepProve's commitments are
  HyperKZG over BN254 (grounded, above), and the new ceremony path
  also loads a BN254 transcript. On 2026-12-06 the Ethereum Foundation
  published an advisory that BN254 should be treated as insecure; EZKL
  deprecated its public repo over it the next day (see
  systems/ezkl.md). The advisory could not be read from this run's
  network, so its details come from press coverage only. Nothing in the
  deep-prove repo as of commit 0997976 mentions the advisory or a
  change of curve (Lagrange's own site was not checked); how far the advisory weakens
  DeepProve's proofs in practice is not established here.
- Update 2026-12-16: the curve is now a runtime choice, but BN254 is
  still the default. Commits that landed on `master` with #361 on
  2026-12-14 (no release tag) make the prover generic over the curve and
  add BLS12-381 behind `--curve bls12-381`, with ceremony loading from
  Zcash-format BLS12-381 transcripts. The zkml README describes BN254 as
  "the faster of the two, but the improved number-field-sieve attacks
  bring it down to about 100 bits of security" and BLS12-381 as "about
  120–128 bits of security, for roughly 7% more proving time"; these are
  Lagrange's own figures, not checked here, and they differ from the
  ~78-bit figure press coverage attributes to the advisory. The repo
  still does not mention the advisory itself. One commit's title says
  "switch to BLS12", but at commit f79de43 the code and README both
  default to BN254, so a proof made without the flag is still over
  BN254. Which curve Lagrange's hosted prover uses was not checked.
