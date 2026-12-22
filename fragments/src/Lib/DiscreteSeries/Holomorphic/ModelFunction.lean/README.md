<!-- frag:readme file src/Lib/DiscreteSeries/Holomorphic/ModelFunction.lean -->
# `src/Lib/DiscreteSeries/Holomorphic/ModelFunction.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 742 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [ModelFunction.lean](../../../../../../src/Lib/DiscreteSeries/Holomorphic/ModelFunction.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`holMinors_ite_sign`](02-holMinors_ite_sign.md) | theorem | 60–90 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `holMinorsPi_one`, `holMinorsPi_eq_div`](03-holMinorsPi_one-and-1-more.md) | theorems | 93–104 | — | — | ⬜ | *not described yet* |
| 4 | [`holMinorsPi_diagTorus_mul`](04-holMinorsPi_diagTorus_mul.md) | theorem | 106–126 | — | — | ⬜ | *not described yet* |
| 5 | [`IsPosFirstOrder.isKDominant_shift`](05-IsPosFirstOrder.isKDominant_shift.md) | theorem | 129–149 | — | — | ⬜ | *not described yet* |
| 6 | [`isHolOfWeight_holMinorsPi`](06-isHolOfWeight_holMinorsPi.md) | theorem | 152–194 | — | — | ⬜ | *not described yet* |
| 7 | [`IsHolOfWeight.circle_mean_holMinorsPi`](07-IsHolOfWeight.circle_mean_holMinorsPi.md) | theorem | 197–245 | — | — | ⬜ | *not described yet* |
| 8 | [`IsHolOfWeight.integral_mul_conj_holMinorsPi`](08-IsHolOfWeight.integral_mul_conj_holMinorsPi.md) | theorem | 248–277 | — | — | ⬜ | *not described yet* |
| 9 | [`IsHolOfWeight.eq_holMinorsPi_mul`](09-IsHolOfWeight.eq_holMinorsPi_mul.md) | theorem | 280–306 | — | — | ⬜ | *not described yet* |
| 10 | [`IsInCornerBlock`](10-IsInCornerBlock.md) | def | 309–329 | — | — | ⬜ | *not described yet* |
| 11 | [`IsInCornerBlock.mul_mul`](11-IsInCornerBlock.mul_mul.md) | theorem | 332–343 | — | — | ⬜ | *not described yet* |
| 12 | [`IsInCornerBlock.conj_sub_one`](12-IsInCornerBlock.conj_sub_one.md) | theorem | 346–354 | — | — | ⬜ | *not described yet* |
| 13 | [`IsInCornerBlock.isBorelMatrix_and_diagChar_eq_one`](13-IsInCornerBlock.isBorelMatrix_and_diagChar_eq_one.md) | theorem | 357–372 | — | — | ⬜ | *not described yet* |
| 14 | [`IsBorelMatrix.of_mem_blockDiagAlg`](14-IsBorelMatrix.of_mem_blockDiagAlg.md) | theorem | 375–384 | — | — | ⬜ | *not described yet* |
| 15 | [`eventually_exists_eq_lower_mul_borel`](15-eventually_exists_eq_lower_mul_borel.md) | theorem | 387–424 | — | — | ⬜ | *not described yet* |
| 16 | [`eventually_exists_eq_corner_mul_mul_corner`](16-eventually_exists_eq_corner_mul_mul_corner.md) | theorem | 427–466 | — | — | ⬜ | *not described yet* |
| 17 | [`IsKDominant.weightMinors_mul_mul_of_isBorelMatrix`](17-IsKDominant.weightMinors_mul_mul_of_isBorelMatrix.md) | theorem | 469–479 | — | — | ⬜ | *not described yet* |
| 18 | [`holMinors_oppBorel_mul_mul_borel`](18-holMinors_oppBorel_mul_mul_borel.md) | theorem | 482–508 | — | — | ⬜ | *not described yet* |
| 19 | [`analyticAt_holMinors`](19-analyticAt_holMinors.md) | theorem | 511–520 | — | — | ⬜ | *not described yet* |
| 20 | [`USign.eq_of_analyticAt_of_eventually_eq`](20-USign.eq_of_analyticAt_of_eventually_eq.md) | theorem | 523–542 | — | — | ⬜ | *not described yet* |
| 21 | [`HCParam.HasGap.isKDominant_lowestKType_of_order`](21-HCParam.HasGap.isKDominant_lowestKType_of_order.md) | theorem | 545–556 | — | — | ⬜ | *not described yet* |
| 22 | [`flenstedJensen_corner_mul_mul_corner`](22-flenstedJensen_corner_mul_mul_corner.md) | theorem | 559–591 | — | — | ⬜ | *not described yet* |
| 23 | [`eventually_flenstedJensen_eq_holMinors_of_mem_blockDiagAlg`](23-eventually_flenstedJensen_eq_holMinors_of_mem_blockDiagAlg.md) | theorem | 594–630 | — | — | ⬜ | *not described yet* |
| 24 | [`dsCoeff_eq_holMinors_lowestKType`](24-dsCoeff_eq_holMinors_lowestKType.md) | theorem | 633–673 | — | — | ⬜ | *not described yet* |
| 25 | [`dsCoeff_eq_holMinors`](25-dsCoeff_eq_holMinors.md) | theorem | 676–742 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/SquareIntegrability.lean`](../../FlenstedJensen/SquareIntegrability.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Reproduction.lean`](../../../SiegelWeil/Reproduction.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean`](../../../../New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean/README.md)
<!-- /frag:index -->
