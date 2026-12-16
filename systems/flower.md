---
name: Flower
field: Federated learning / confidential aggregation
category: private-compute
foundation: foundations/secure-aggregation.md
last_updated: 2026-12-16
confidence: grounded (docs name SecAgg/SecAgg+); license and paper citation not confirmed
website: "https://flower.ai"
---

# Flower

## What it does

An open federated learning framework ("a friendly federated learning
framework") for moving existing ML workloads into a federated setting.
Maintained by Flower Labs GmbH. Docs at v1.42.x.

## Architecture summary

- Components: SuperLink, SuperNodes, ServerApp, ClientApp. Deployment
  options: managed SuperLink, Docker, Helm, Slurm, SuperGrid.
- Privacy features documented: differential privacy (strategies, local-DP
  mod, privacy accountants), **SecAgg / SecAgg+** mods and a
  SecAggPlusWorkflow, TLS, SuperNode authentication, audit logging.

## Built on (foundational lineage)

The docs name SecAgg and SecAgg+ directly, so the link to
`foundations/secure-aggregation.md` (Bonawitz et al., 2017) is grounded
for the SecAgg mod; SecAgg+ is a later refinement of it by other authors,
not covered by that paper. The Flower framework paper itself was not
cited on the page reviewed.

## Property matrix

| Property | Current value | Source |
|---|---|---|
| Secure aggregation | SecAgg, SecAgg+; since framework 1.46.0 the SecAgg+ client mod refuses a reconstruction threshold below 2 and an unmask request that lists a node as both active and dead | Flower docs; adap/flower #8644 (`secaggplus_mod.py`), grounded |
| Differential privacy | Strategies + local-DP mod + accountants | Flower docs |

## Comparison axes

| Axis | Class | Detail | Source |
|---|---|---|---|
| Correctness | NOT COVERED |  | Not addressed in this file's sources |
| Trust rests on | NOT COVERED |  | Not addressed in this file's sources |
| Confidentiality | CRYPTOGRAPHIC | Raw data stays on clients; SecAgg/SecAgg+ hide individual updates (the server still sees the aggregate); DP options | Flower docs, grounded |
| Lineage | EXTERNAL PAPER | Docs name SecAgg (Bonawitz et al., 2017, Google); SecAgg+ is a later refinement by other authors | Flower docs, grounded |
| Maturity | LIVE | Open framework maintained by Flower Labs; docs at v1.42.x | Flower docs, grounded |
| On-chain | NO CHAIN |  | Inferred from absence in the cited sources |

## Known limitations

- License and limitations were not stated on the page reviewed.
- Compared to `/systems/google-confidential-federated-learning.md`, no TEE
  layer was documented: the server still sees the aggregate.
- Before framework 1.46.0 (tagged 2026-12-08), the SecAgg+ client mod
  did not check two server-supplied inputs. Per the code comments added
  in #8644: a node listed as both active and dead in an unmask request
  "would get both its rd_seed share and its sk1 share released, which
  lets the server remove all of its masks and recover its individual
  update", and a reconstruction threshold below 2 would let "a single
  share" reveal the secret it was split from. Clients now reject both.
  The fix only protects clients that run 1.46.0 or later. Whether
  Flower published an advisory for older versions was not checked.
