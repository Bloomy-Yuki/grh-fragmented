<!-- frag:readme file src/New/Reduction/Lattices/Heights.lean -->
# `src/New/Reduction/Lattices/Heights.lean`

<!-- frag:description -->
Defines the height of a family $(y_\iota)$ of complex numbers with one member for each prime $l$ and isomorphism $\iota:\mathbb{C}\simeq\overline{\mathbb{Q}}_l$ (`HeightLe`), and proves that heights add in products. The key fact is a form of the product formula: the constant family $1$ cannot have negative height. This is what turns upper bounds into a contradiction or an inequality later on.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 256 · **Fragments:** 13 · **Reviewed:** 0/13 · **Source:** [Heights.lean](../../../../../../src/New/Reduction/Lattices/Heights.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–29 | 9/10 | low | ⬜ | Header: heights of families indexed by a prime l and an isomorphism of ℂ with the closure of ℚ_l. |
| 2 | [`PrimePadicIso`](02-PrimePadicIso.md) | structure | 32–37 | 10/10 | medium | ⬜ | Structure: a prime l together with a field isomorphism from ℂ to the algebraic closure of ℚ_l. |
| 3 | [`HeightLe`](03-HeightLe.md) | def | 40–52 | 9/10 | medium | ⬜ | Definition of "height at most c" for a family y_ι: a multiplier H bounded at all conjugates and l-adically controlled. |
| 4 | [`log_product_formula`](04-log_product_formula.md) | lemma | 55–74 | 9/10 | low | ⬜ | Product formula for ℚ in logarithms: log\|q\| plus the sum of log\|q\|_p over primes p below a large bound is 0. |
| 5 | [`mono`](05-mono.md) | lemma | 77–90 | 9/10 | low | ⬜ | Monotonicity of heights: the bound may be raised and the family replaced by an l-adically smaller one. |
| 6 | [`rpow_mul`](06-rpow_mul.md) | lemma | 93–109 | 9/10 | low | ⬜ | Multiplying y_ι by a rational power of an integer prime to l does not increase the height. |
| 7 | [`of_mul_le`](07-of_mul_le.md) | lemma | 112–129 | 9/10 | low | ⬜ | A criterion for height: exponential l-adic bounds exp(e_l) of any sign with α + Σe_l ≤ c give height at most c. |
| 8 | [Short theorems: `of_le`, `inv_const`](08-of_le-and-1-more.md) | theorems | 132–149 | 9/10 | low | ⬜ | Two special cases: l-adic bounds exp(e_l) with Σe_l ≤ c, and inverses of constants with conjugates at most exp(c). |
| 9 | [`mul`](09-mul.md) | lemma | 152–169 | 9/10 | low | ⬜ | Heights add under pointwise products of families. |
| 10 | [Short theorems: `prod`, `pow`](10-prod-and-1-more.md) | theorems | 172–187 | 9/10 | low | ⬜ | Heights add in finite products, and the height of an n-th power is at most n times the height. |
| 11 | [`norm_algebraMap_norm_gen_le`](11-norm_algebraMap_norm_gen_le.md) | lemma | 190–206 | 9/10 | low | ⬜ | If all images of an algebraic H under isomorphisms ℂ ≃ F have norm ≤ e^b, then its field norm has size ≤ e^(nb) in F. |
| 12 | [`nonneg_of_one`](12-nonneg_of_one.md) | lemma | 209–242 | 9/10 | medium | ⬜ | Product formula for heights: if the constant family 1 has height at most c, then c ≥ 0. |
| 13 | [`neg_le_of_norm_map_le`](13-neg_le_of_norm_map_le.md) | lemma | 245–256 | 9/10 | medium | ⬜ | If z ≠ 0 has constant-family height ≤ c and all conjugates ≤ exp c′, then −c ≤ c′. |

**Uses files:** [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../../../Lib/General/NumberTheory/PadicLimitsValuation.lean/README.md)

**Used by files:** [`src/New/Determinant/Twist/FitTwists.lean`](../../../Determinant/Twist/FitTwists.lean/README.md) · [`src/New/Reduction/Lattices/TwistedLattice.lean`](../TwistedLattice.lean/README.md)
<!-- /frag:index -->
