<!-- frag:readme file src/Lib/DiscreteSeries/Holomorphic/MaximalCompactMinors.lean -->
# `src/Lib/DiscreteSeries/Holomorphic/MaximalCompactMinors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 345 · **Fragments:** 18 · **Reviewed:** 0/18 · **Source:** [MaximalCompactMinors.lean](../../../../../../src/Lib/DiscreteSeries/Holomorphic/MaximalCompactMinors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `DiscreteSeries.mem_blockDiagAlg_iff_commute`, `DiscreteSeries.diagonal_mem_blockDiagAlg`](02-DiscreteSeries.mem_blockDiagAlg_iff_commute-and-1-more.md) | theorems | 45–51 | — | — | ⬜ | *not described yet* |
| 3 | [`blockDiagPart_eq`](03-blockDiagPart_eq.md) | theorem | 54–65 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `mem_blockDiagAlg`, `mem_blockDiagAlg_one`, `blockDiagPart_mem`, `U.inv_coe_eq_mul_conjTranspose_mul`, `maxCompactU.coe_inv`](04-mem_blockDiagAlg-and-4-more.md) | theorems | 68–98 | — | — | ⬜ | *not described yet* |
| 5 | [`conjTranspose_mul_self_eq_one_iff_commute`](05-conjTranspose_mul_self_eq_one_iff_commute.md) | theorem | 101–114 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_maxCompactU`](06-mem_maxCompactU.md) | theorem | 117–122 | — | — | ⬜ | *not described yet* |
| 7 | [`fderiv_eq_on_blockDiagAlg`](07-fderiv_eq_on_blockDiagAlg.md) | theorem | 125–154 | — | — | ⬜ | *not described yet* |
| 8 | [`diagTorusK`](08-diagTorusK.md) | abbrev | 157–160 | — | — | ⬜ | *not described yet* |
| 9 | [`continuous_diagTorus`](09-continuous_diagTorus.md) | theorem | 163–166 | — | — | ⬜ | *not described yet* |
| 10 | [`instance : IsProbabilityMeasure (haarK ε)`](10-instance-IsProbabilityMeasure-haarK.md) | instance | 169–170 | — | — | ⬜ | *not described yet* |
| 11 | [`blockDiagPart_of_mem`](11-blockDiagPart_of_mem.md) | theorem | 173–183 | — | — | ⬜ | *not described yet* |
| 12 | [`blockDiagPart_mul_left`](12-blockDiagPart_mul_left.md) | theorem | 186–194 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `blockDiagPart_mul_right`, `blockDiagPart_mul`](13-blockDiagPart_mul_right-and-1-more.md) | theorems | 197–213 | — | — | ⬜ | *not described yet* |
| 14 | [`blockDiagAlg.inv_mem`](14-blockDiagAlg.inv_mem.md) | theorem | 216–222 | — | — | ⬜ | *not described yet* |
| 15 | [`IsHolOfWeight.sum`](15-IsHolOfWeight.sum.md) | theorem | 225–258 | — | — | ⬜ | *not described yet* |
| 16 | [`IsHolOfWeight.mul`](16-IsHolOfWeight.mul.md) | theorem | 261–281 | — | — | ⬜ | *not described yet* |
| 17 | [`IsKDominant.weightMinors_mul_borel`](17-IsKDominant.weightMinors_mul_borel.md) | theorem | 285–320 | — | — | ⬜ | *not described yet* |
| 18 | [`IsKDominant.weightMinors_oppBorel_mul`](18-IsKDominant.weightMinors_oppBorel_mul.md) | lemma | 323–345 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean`](../../FlenstedJensen/RightDerivatives.lean/README.md) · [`src/Lib/General/LinearAlgebra/MinorProducts.lean`](../../../General/LinearAlgebra/MinorProducts.lean/README.md)

**Used by files:** [`src/Lib/General/LinearAlgebra/PolarDecomposition.lean`](../../../General/LinearAlgebra/PolarDecomposition.lean/README.md) · [`src/Lib/Weil/MixedModel/ZeroTerm.lean`](../../../Weil/MixedModel/ZeroTerm.lean/README.md)
<!-- /frag:index -->
