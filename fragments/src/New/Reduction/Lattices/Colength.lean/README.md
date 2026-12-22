<!-- frag:readme file src/New/Reduction/Lattices/Colength.lean -->
# `src/New/Reduction/Lattices/Colength.lean`

<!-- frag:description -->
Defines "colength" by matrices instead of quotients: $N$ has colength dividing $z$ in $M$ if every finite family in $M$ is moved into $N$ by a square matrix whose determinant divides $z$ (`ColengthDvd`). The file shows how this behaves under maps, sums and compositions.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 288 · **Fragments:** 15 · **Reviewed:** 0/15 · **Source:** [Colength.lean](../../../../../../src/New/Reduction/Lattices/Colength.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–29 | 9/10 | low | ⬜ | Header: a substitute notion "the colength of N in M divides z" and its behaviour under maps, chains and products. |
| 2 | [`ColengthDvd`](02-ColengthDvd.md) | def | 32–39 | 9/10 | medium | ⬜ | Definition: the colength of N in M divides z if every finite family of M maps into N by a matrix with det dividing z. |
| 3 | [Short theorems: `ColengthDvd.of_le`, `ColengthDvd.of_dvd`](03-ColengthDvd.of_le-and-1-more.md) | theorems | 42–48 | 9/10 | low | ⬜ | If M ⊆ N then the colength bound holds for every z, and a bound can be weakened to any multiple. |
| 4 | [`ColengthDvd.trans`](04-ColengthDvd.trans.md) | lemma | 51–65 | 9/10 | low | ⬜ | Colength bounds multiply along chains: M→N with z and N→P with a give M→P with z·a. |
| 5 | [`ColengthDvd.comap`](05-ColengthDvd.comap.md) | lemma | 68–76 | 9/10 | low | ⬜ | Colength bounds pull back along a linear map. |
| 6 | [`ColengthDvd.map`](06-ColengthDvd.map.md) | lemma | 79–95 | 9/10 | low | ⬜ | Colength bounds push forward along a linear map f when M' ⊆ f(M) + N' and f(N) ⊆ N'. |
| 7 | [`ColengthDvd.comp`](07-ColengthDvd.comp.md) | lemma | 98–108 | 9/10 | low | ⬜ | If f keeps M, bounds for f being onto and for N compose: M is carried into f(N)+a·M with det dividing z·z'. |
| 8 | [`IsOntoUpToColength`](08-IsOntoUpToColength.md) | def | 111–117 | 9/10 | medium | ⬜ | Definition: y keeps M and is onto M modulo pⁿ up to a colength dividing p^l with l ≤ c. |
| 9 | [`IsOntoUpToColength.prod`](09-IsOntoUpToColength.prod.md) | lemma | 120–137 | 8/10 | low | ⬜ | Under products of endomorphisms, the bounds on the colength exponents add. |
| 10 | [`colengthDvd_inf_comap_span`](10-colengthDvd_inf_comap_span.md) | lemma | 140–168 | 8/10 | low | ⬜ | Over a valuation domain, the vectors of M on which a linear form is divisible by a have colength dividing a. |
| 11 | [`ColengthDvd.of_det_dvd`](11-ColengthDvd.of_det_dvd.md) | lemma | 171–202 | 8/10 | medium | ⬜ | Over a valuation domain, a submodule of O^ι containing the image of A has colength dividing any multiple of det A. |
| 12 | [`colengthDvd_top_smul_top`](12-colengthDvd_top_smul_top.md) | lemma | 205–212 | 9/10 | low | ⬜ | Over a valuation domain, a·O^ι has colength dividing a^#ι in O^ι. |
| 13 | [`colengthDvd_sup_span`](13-colengthDvd_sup_span.md) | lemma | 215–229 | 9/10 | low | ⬜ | Over a valuation domain, the colength of N + z·V in N + span s divides z^#s. |
| 14 | [`ColengthDvd.relLength_le`](14-ColengthDvd.relLength_le.md) | lemma | 232–272 | 8/10 | medium | ⬜ | Over a DVR, if the colength of N in finitely generated M divides z, then length(M/(M∩N)) ≤ length(O/z). |
| 15 | [`IsOntoUpToColength.exists_relLength_le`](15-IsOntoUpToColength.exists_relLength_le.md) | lemma | 275–288 | 9/10 | medium | ⬜ | Over a DVR, onto-up-to-colength c gives length(M/(yM+pⁿM)) ≤ l·length(O/p) for some l ≤ c. |

**Uses files:** [`src/Lib/General/Algebra/FittingIdealsAndLengths.lean`](../../../../Lib/General/Algebra/FittingIdealsAndLengths.lean/README.md)

**Used by files:** [`src/New/Reduction/Lattices/TwistedLattice.lean`](../TwistedLattice.lean/README.md) · [`src/New/UpperBound/Divisibility/ColengthAtLevel.lean`](../../../UpperBound/Divisibility/ColengthAtLevel.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean`](../../../UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean/README.md)
<!-- /frag:index -->
