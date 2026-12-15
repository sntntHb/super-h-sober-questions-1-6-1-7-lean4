# FORM-21081 (Part 2): Technical Report

## Target Paper and Scope

- **Target Paper:** M. Jin, H. Miao, and Q. Li, "On some open problems concerning strong $d$-spaces and super $\mathrm{H}$-sober spaces", arXiv:2109.11299 (2021).
- **Exclusions Respected:** Proposition 4.7 and Question 1.5 (previously resolved), and Questions 1.3, 1.4, and 1.8 (previously resolved) are excluded.
- **Literature Audit (2021–2026):**
  - The journal publication of Sections 4–5 of arXiv:2109.11299 (M. Jin and Q. Li, *"The answers to some questions on H-sober spaces"*, *Filomat* 38(30), 2024, pp. 10809–10817) repeats the erroneous proof of Proposition 4.7 (claiming $f(K) = \uparrow(K \cap A)$ is well-defined on all of $`P_S(X)`$, ignoring the case $K \cap A = \emptyset \notin K(X)$).
  - Because the claimed positive answers to Questions 1.6 and 1.7 in arXiv:2109.11299 and *Filomat* 2024 relied solely on the false Proposition 4.7, both Question 1.6 and Question 1.7 remained genuinely open through December 2026.
  - Note: Question 1.9 (with the hypothesis that $H$ has property $M$) has a valid proof in arXiv:2109.11299 Section 4, and Questions 1.1, 1.2, and 1.10 have valid proofs in Sections 3 and 5.

## Mathematical Results

### 1. Complete Negative Resolution of Question 1.6

**Theorem (`StrongDSpacesPart2.question_1_6_disproved`):**
There exists an $R$-subset system $H$ and two super $H$-sober spaces $`X_1, X_2`$ such that no binary product of $`X_1`$ and $`X_2`$ exists in the category $\mathbf{SH}$-$\mathbf{Sob}$. Consequently, $\mathbf{SH}$-$\mathbf{Sob}$ is not complete in general.

**Proof Outline:**
1. Define the $R$-subset system $\mathrm{BoundedIrr}$ by
   $$H(X) = \{A \in \mathrm{Irr}(X) \mid \exists u \in X,\ \forall a \in A,\ a \leq_X u\}.$$
   Singletons are bounded above by themselves, and continuous maps preserve both irreducibility and specialization upper bounds.
2. Let $`X_1 = \mathbb{N}_{\mathrm{Alex}}`$ (natural numbers with upper sets open) and $`X_2 = \mathbb{S}`$ (Sierpiński space $\{0 < 1\}$ with $\{1\}$ open).
   - Every $`K \in K(\mathbb{N}_{\mathrm{Alex}})`$ is of the form $\uparrow m$ for $m = \min K$, so $`P_S(\mathbb{N}_{\mathrm{Alex}}) \cong \mathbb{N}_{\mathrm{Alex}}`$. Any bounded-above nonempty subset of $\mathbb{N}$ has a maximum, giving a generic point; thus $`\mathbb{N}_{\mathrm{Alex}}`$ is super $H$-sober (`natAlex_superHSober`).
   - Both $\mathbf{1}$ (`UnitSpace`) and $\mathbb{S}$ (`Sierp`) are super $H$-sober for every $R$-subset system $H$ (`unit_superHSober`, `sierp_superHSober`).
3. In $`P_S(\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S})`$, consider the family $`B = \{M_n \mid n \in \mathbb{N}\}`$ where
   $$M_n = \uparrow(n, \mathrm{false}) \cup \uparrow(0, \mathrm{true}) \in K(\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S}), \qquad U_{\mathrm{top}} = \uparrow(0, \mathrm{true}) \in K(\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S}).$$
   Then $`M_0 \supsetneq M_1 \supsetneq \dots \supsetneq U_{\mathrm{top}}`$, so $B$ is a chain (hence irreducible) bounded above by $`U_{\mathrm{top}}`$ in $`P_S(\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S})`$, giving $`B \in H(P_S(\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S}))`$. However, because $`\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S}`$ is Alexandroff, any generic point $L$ of $B$ must satisfy $`M_n \subseteq L \subseteq M_{n+1}`$ for some $n$, contradicting $`(n, \mathrm{false}) \in M_n \setminus M_{n+1}`$. Thus $`\mathbb{N}_{\mathrm{Alex}} \times \mathbb{S}`$ is not super $H$-sober (`natAlex_prod_sierp_not_superHSober`).
4. **Alexandroff Rigidity (`alexandroff_rigidity_product`):** Suppose $`(L, p_1, p_2)`$ is a categorical binary product of two Alexandroff spaces $`X_1, X_2`$ in $\mathbf{SH}$-$\mathbf{Sob}$. Testing the universal property against $\mathbf{1} \in \mathbf{SH}$-$\mathbf{Sob}$ proves $`\langle p_1, p_2 \rangle : L \to X_1 \times X_2`$ is a continuous bijection. Testing against $\mathbb{S} \in \mathbf{SH}$-$\mathbf{Sob}$ proves the inverse map preserves open sets because $`X_1 \times X_2`$ is Alexandroff. Hence $`L \cong X_1 \times X_2`$, forcing $`X_1 \times X_2 \in \mathbf{SH}`$-$\mathbf{Sob}$, a contradiction.

### 2. Positive Resolution of the $H^D$ and $H^R$ Parts of Question 1.7

**Theorems (`StrongDSpacesPart2.HD_hasPropertyM`, `StrongDSpacesPart2.HR_hasPropertyM`):**
If an $R$-subset system $H$ satisfies property $M$, then both $H^D$ (super $H$-sober determined subsets) and $H^R$ ($H$-Rudin subsets) satisfy property $M$.

**Proof Outline:**
1. For any $`T_0`$ space $Y$, let $`Y_\top = \mathrm{Option}\ Y`$ (`TopAdj Y`) be the top-adjunction (with `none` open and above every `some y`), and let $`Y \sqcup \{*\}`$ (`TopDisj Y`) be the disjoint union with an isolated point `none`.
2. **Pullback Lemma (`topAdj_pullback_mem`):** If $H$ has property $M$ and $`\mathcal{L} \in H(P_S(Y_\top))`$ has every $K \in \mathcal{L}$ intersecting $Y$, then pushing $\mathcal{L}$ along the continuous identity-on-sets map $`P_S(Y_\top) \to P_S(Y \sqcup \{\})`$, applying property $M$ with the closed set $Y \subseteq Y \sqcup \{\}$, and mapping via $`P_S(p) : P_S(Y \sqcup \{*\}) \to P_S(Y)`$ yields $`\{K \cap Y \mid K \in \mathcal{L}\} \in H(P_S(Y))`$.
3. **Top-Adjunction Preservation (`superHSober_topAdj`):** If $H$ has property $M$ and $Y$ is super $H$-sober, then $`Y_\top`$ is super $H$-sober.
4. For any closed $A \subseteq X$ and continuous $`g : P_S(X) \to Y`$, the map $`h : P_S(X) \to Y_\top`$ sending $`K \mapsto \mathrm{some}(g(\uparrow_X(K \cap A)))`$ for $K \in \diamondsuit A$ and $K \mapsto \mathrm{none}$ otherwise is continuous (`continuous_cutExtMap`).
   - Applying this to $`\mathcal{K} \in H^D(P_S(X))`$ with $`Y_\top`$ super $H$-sober proves $H^D$ has property $M$ (`HD_hasPropertyM`).
   - Applying this with $`Y = P_S(X)`$, $g = \mathrm{id}$, functoriality of $H^R$ (proved from first principles using property $M$ of $H$), and `topAdj_pullback_mem` proves $H^R$ has property $M$ (`HR_hasPropertyM`).
5. **Remaining Part of Question 1.7:** Whether $H^d$ satisfies property $M$ whenever $H$ does remains open (we observed that closed subspaces need not reflect $H^d$-sets even when $H$ has property $M$, e.g. for $`H = \mathbf{T}_1^d`$ on $`(\mathbb{N}_{\mathrm{cof}})_\top`$, so the $`Y_\top`$ argument does not directly apply to $H^d$).

## Formalization & Verification Audit

- **Lean Version:** `leanprover/lean4:v4.36.0` (pure `Init`, zero external imports).
- **File:** `StrongDSpacesPart2.lean` (2179 lines).
- **Axioms Verified via `#print axioms`:**
  - `StrongDSpacesPart2.question_1_6_disproved`: `[propext, Classical.choice, Quot.sound]`
  - `StrongDSpacesPart2.HD_hasPropertyM`: `[propext, Classical.choice, Quot.sound]`
  - `StrongDSpacesPart2.HR_hasPropertyM`: `[propext, Classical.choice, Quot.sound]`
- **Independent Verification:** `python verify_all.py` passes all finite-truncation checks, static checks, and Lean 4 compilation with zero warnings and zero errors.
