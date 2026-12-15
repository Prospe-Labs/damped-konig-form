# Loss of global optimality under local stability: the damped König form

**Prospe Labs — preliminary version, 14 December 2026. Status: proofs read by independent automated readers;
academic review pending. Written and verified by AI agents; see the section "Verification" of the note.**

The note is [damped-konig-form.pdf](damped-konig-form.pdf) (26 pages); the source is
[damped-konig-form.tex](damped-konig-form.tex).

Archived on Zenodo: this version, [10.5281/zenodo.25231386](https://doi.org/10.5281/zenodo.25231386); all versions,
[10.5281/zenodo.25231385](https://doi.org/10.5281/zenodo.25231385).

## What it is about

For 0 < ρ ≤ 1 let S_ρ = Σ_k (−1)^k ρ^{2k} P_{2k+1}, where P_j is the projection onto the j-th Gaussian Hermite
chaos; S_1 is König's bilinear form. Let V(ρ) be the supremum of ⟨a, S_ρ b⟩ over ±1-valued functions a, b on
Gaussian space, in every dimension. If half-spaces were optimal for S_1, Krivine's bound would be the exact value
of the real Grothendieck constant; they are not. The note asks where, along the family S_ρ, the half-space stops
being optimal, and how.

## Results

1. The half-space is the global maximiser for ρ ≤ 2/3 and a strict local maximiser, up to a common rotation, for
   every ρ < 1.
2. In dimension two an explicit pair of rotated half-planes beats the half-space for every ρ in [0.9515, 1].
3. In every fixed dimension n ≥ 2, at the first ρ where the half-space stops being optimal, two optimal pairs at
   positive distance coexist: the transition is discontinuous.
4. A degree-mixing law valid for every bounded Hermite multiplier preserves the half-space value and cannot
   increase the optimum.
5. sup_ρ 1/V(ρ) < 1.771: no form of this family yields a lower bound for the Grothendieck constant above 1.771.

## What it does not do

It does not improve any bound on the Grothendieck constant: at ρ = 2/3 the half-space gives 1.6751. It does not
locate the critical point of the family nor identify the optimiser after the transition.

## Related note (15 December 2026)

[graded-model/](graded-model/) holds a second, separate note: in a graded Gaussian model with one coordinate of
grade one and a block of independent coordinates of grade three, the axial half-space is the unique maximiser of
the form Σ_m (−1)^m (2m+1) v^m Π_{2m+1} at v = 2757/10000, against two free players. It gives no bound on the
Grothendieck constant. It is not part of the Zenodo record above.

## Licence

Copyright © 2026 Prospe Labs. The text and the source of the note are released under the Creative Commons
Attribution 4.0 International licence (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/ ; the full text
is in [LICENSE](LICENSE). Please cite as: Prospe Labs, "Loss of global
optimality under local stability: the damped König form", preliminary version, 14 December 2026, Zenodo,
https://doi.org/10.5281/zenodo.25231386 .
