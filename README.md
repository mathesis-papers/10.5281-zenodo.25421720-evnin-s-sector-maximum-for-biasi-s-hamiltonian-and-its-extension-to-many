# Evnin's sector maximum for Biasi's Hamiltonian and its extension to many-body interactions

**Authors:** Haobo Ma, Wenlin Zhang

Extending De Clerck and Evnin’s result for σ = 1, we prove by counting particle pairs Evnin’s “working guess” (arXiv:2607.25445v3, §2.3, pp. 8–9, footnote 1 and (33)) that the largest eigenvalue in each nonempty sector of particle number N and momentum M is (N−1)(N+2σM)/2 for every real σ ≥ 1. The eigenvalue is simple. For interactions of order d with positive product weights, a test on d+1 particles characterizes when the same factorial vector maximizes the energy in every sector.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25421721](https://doi.org/10.5281/zenodo.25421721)
- Concept DOI: [https://doi.org/10.5281/zenodo.25421720](https://doi.org/10.5281/zenodo.25421720)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [evnin-2026-quantum-sector-maximum](https://mathesis-omega-research.apps.chrono-ai.fun/papers/evnin-2026-quantum-sector-maximum?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Evnin's sector maximum for Biasi's Hamiltonian and its extension to many-body interactions. Mathesis, version 1. https://doi.org/10.5281/zenodo.25421721

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ceedb7be10f7e4b35b7c69f6a4a8798b45efdbd7/D5/S3/Quantum/FockSpace/EvninQuantumSector.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ceedb7be10f7e4b35b7c69f6a4a8798b45efdbd7/D5/S3/Quantum/FockSpace/EvninQuantumSector.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ceedb7be10f7e4b35b7c69f6a4a8798b45efdbd7/D5/S3/Quantum/FockSpace/EvninQuantumSector.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ceedb7be10f7e4b35b7c69f6a4a8798b45efdbd7/D5/S3/Quantum/FockSpace/EvninQuantumSector.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/ceedb7be10f7e4b35b7c69f6a4a8798b45efdbd7/D5/S3/Quantum/FockSpace/EvninQuantumSector.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
