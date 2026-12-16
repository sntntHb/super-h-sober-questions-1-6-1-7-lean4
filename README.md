# FORM-21081 (Part 2): Categorical Incompleteness of $\mathbf{SH}$-$\mathbf{Sob}$ and Property $M$ for $H^D, H^R$

[![Verify Lean 4](https://github.com/sntntHb/super-h-sober-questions-1-6-1-7-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/super-h-sober-questions-1-6-1-7-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264748.svg)](https://doi.org/10.5281/zenodo.25264748)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234964-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4964)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This directory contains a self-contained, zero-import pure Lean 4 (`v4.36.0`) formalization addressing previously unresolved open questions from:

> M. Jin, H. Miao, and Q. Li, "On some open problems concerning strong $d$-spaces and super $\mathrm{H}$-sober spaces", arXiv:2109.11299 (2021).

## Summary of Results

1. **Question 1.6 (Completely Disproved — `question_1_6_disproved`):**
   - *Question:* For an $R$-subset system $`H : \mathbf{Top}_0 \to \mathbf{Set}`$, is the category $\mathbf{SH}$-$\mathbf{Sob}$ of super $H$-sober spaces complete?
   - *Resolution:* **No.** Taking $H = \mathrm{BoundedIrr}$ (bounded-above irreducible subsets), both $`\mathbb{N}_{\mathrm{Alex}}`$ (`NatAlex`, natural numbers with the Alexandroff topology) and the Sierpiński space $\mathbb{S}$ (`Sierp`) are super $H$-sober, while their topological product $`\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S}`$ is not super $H$-sober (witnessed by the strictly ascending chain $`M_n = \uparrow(n, 0) \cup \uparrow(0, 1)`$ bounded above by $`U_{\mathrm{top}} = \uparrow(0, 1)`$ in $`P_S(\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S})`$).
   - By our **Alexandroff Rigidity Theorem** (`alexandroff_rigidity_product`), any categorical binary product of two Alexandroff spaces in $\mathbf{SH}$-$\mathbf{Sob}$ must be homeomorphic to their topological product (proved using the universal property against $\mathbf{1}$ and $\mathbb{S}$, both of which are super $H$-sober for every $R$-subset system $H$). Hence $`(\mathbb{N}_{\mathrm{Alex}}, \mathbb{S})`$ has **no categorical binary product** in $\mathbf{SH}$-$\mathbf{Sob}$, so $\mathbf{SH}$-$\mathbf{Sob}$ is not complete.

2. **Question 1.7 ($H^D$ and $H^R$ Parts Proved — `HD_hasPropertyM`, `HR_hasPropertyM`):**
   - *Question:* If an $R$-subset system $H$ has property $M$, do the induced $R$-subset systems $H^d$, $H^R$, and $H^D$ have property $M$?
   - *Resolution:* Using a top-adjunction construction $`Y_\top`$ (`TopAdj Y`), a disjoint-union pullback lemma (`topAdj_pullback_mem`), and a continuous extension map (`cutExtMap`), we prove from first principles that if $H$ has property $M$, then:
     - $`Y_\top`$ is super $H$-sober whenever $Y$ is super $H$-sober (`superHSober_topAdj`),
     - **$H^D$ has property $M$** (`HD_hasPropertyM`), and
     - **$H^R$ has property $M$** (`HR_hasPropertyM`).
   - The $H^d$ part of Question 1.7 remains open and is not claimed here.

## Files

- `lean-toolchain`: Pins `leanprover/lean4:v4.36.0`.
- `StrongDSpacesPart2.lean`: Pure Lean 4 (`Init`-only) formalization of all definitions and theorems.
- `verify_all.py`: Portable stdlib-only verification script (finite-truncation checks, static audit, Lean 4 compilation, and axiom check).
- `REPORT.md`: Detailed mathematical and verification report.

## Verification

```bash
python verify_all.py
```
