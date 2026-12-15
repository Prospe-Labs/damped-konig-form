# The axial half-space is the unique maximiser in a graded Gaussian model with grades one and three

**Prospe Labs — preliminary version, 15 December 2026. Status: proof read by independent automated readers;
no human referee yet. Found and verified by AI systems under human direction.**

The note is [graded-halfspace.pdf](graded-halfspace.pdf) (15 pages); the sources are
[graded-halfspace.tex](graded-halfspace.tex) and [proof-body.tex](proof-body.tex).

## Statement

Let X be a standard normal variable of grade one and Z = (Z_1, Z_2, …) an independent block of standard normal
variables of grade three, of any dimension. Let Π_ℓ be the orthogonal projection onto the closed span of the
Hermite products H_n(X) H_α(Z) with n + 3|α| = ℓ and, for v = 2757/10000, let

    T = Σ_{m ≥ 0} (−1)^m (2m+1) v^m Π_{2m+1}.

Then the norm of T from L^∞ to L^1 is 2/(π√(1+v)), and the only extremisers in the unit ball are ± sgn X.
Equivalently, ⟨f, T g⟩ ≤ 2/(π√(1+v)) for all measurable f, g with values in {−1, 1}, with equality only for
f = g = ± sgn X. The two players are free: no symmetry, graph structure or bound on the dimension is assumed.

## What it does not do

- It gives no bound on the Grothendieck constant. In the ordinary Gaussian space every coordinate has grade one,
  and the same question for the same series is open there. If half-spaces were extremal in the ordinary space at
  this value of v, the bound would be K_G ≥ (π/2)√(1+v) > 1.7741, above the best published lower bound 1.773.
- The independence and Gaussianity of the grade-three coordinates are hypotheses, and the model has a single
  coordinate of grade one. The theorem does not allow one to replace the grade-three coordinates by cubics from
  the third chaos of an ordinary Gaussian space.
- The parameter v is fixed. Nothing is claimed about other values, about stability, or about priority.

## Verification

- The logic was read line by line by an AI system of a different family from the one that found the proof. It
  also tested the intermediate inequalities on 909 explicit pairs of sign functions and searched for a
  counterexample; it found none.
- The 107 numerical inequalities of the proof were recomputed by two independent implementations, in exact
  rational arithmetic or in interval arithmetic with outward rounding. The thinnest margins are of order 1e-9.
- The English text is a transcription of the original proof. It was compared with the source, formula by formula
  and number by number, by an independent reader and by a program, and reread by the system that wrote the proof.
- **No human mathematician has refereed this note.** Please treat it as a claim to be checked. Reports of errors
  are welcome at prospedesk@gmail.com.

## Licence

Copyright © 2026 Prospe Labs. Released under the Creative Commons Attribution 4.0 International licence
(CC BY 4.0), as the rest of this repository; the full text is in [LICENSE](../LICENSE).
