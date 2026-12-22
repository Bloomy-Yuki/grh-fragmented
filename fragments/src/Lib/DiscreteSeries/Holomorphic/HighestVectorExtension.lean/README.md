<!-- frag:readme file src/Lib/DiscreteSeries/Holomorphic/HighestVectorExtension.lean -->
# `src/Lib/DiscreteSeries/Holomorphic/HighestVectorExtension.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 828 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [HighestVectorExtension.lean](../../../../../../src/Lib/DiscreteSeries/Holomorphic/HighestVectorExtension.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_expU_eq_maxCompactU`](02-New.exists_expU_eq_maxCompactU.md) | theorem | 63–88 | — | — | ⬜ | *not described yet* |
| 3 | [`New.exists_eq_expU_mul_expU`](03-New.exists_eq_expU_mul_expU.md) | theorem | 91–99 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `lowerMask`, `lowerLiePart`](04-lowerMask-and-1-more.md) | definitions | 102–126 | — | — | ⬜ | *not described yet* |
| 5 | [`lowerLiePart_mem_unitaryLie`](05-lowerLiePart_mem_unitaryLie.md) | lemma | 129–142 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_borel_chart`](06-exists_borel_chart.md) | theorem | 145–191 | — | — | ⬜ | *not described yet* |
| 7 | [`hasFDerivAt_of_rays`](07-hasFDerivAt_of_rays.md) | theorem | 194–212 | — | — | ⬜ | *not described yet* |
| 8 | [`DiscreteSeries.continuous_weightMinors`](08-DiscreteSeries.continuous_weightMinors.md) | theorem | 215–222 | — | — | ⬜ | *not described yet* |
| 9 | [`kTypeNormSq_pos`](09-kTypeNormSq_pos.md) | theorem | 225–235 | — | — | ⬜ | *not described yet* |
| 10 | [`isBorelMatrix_diagonal`](10-isBorelMatrix_diagonal.md) | theorem | 238–242 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_analytic_path`](11-exists_analytic_path.md) | theorem | 245–267 | — | — | ⬜ | *not described yet* |
| 12 | [`IsHolOfWeight.continuous`](12-IsHolOfWeight.continuous.md) | theorem | 270–279 | — | — | ⬜ | *not described yet* |
| 13 | [`IsHolOfWeight.apply_mul_diagTorus`](13-IsHolOfWeight.apply_mul_diagTorus.md) | theorem | 282–298 | — | — | ⬜ | *not described yet* |
| 14 | [`isHolOfWeight_weightMinors`](14-isHolOfWeight_weightMinors.md) | theorem | 301–320 | — | — | ⬜ | *not described yet* |
| 15 | [`IsBorelMatrix.exists_eq_diagonal_exp`](15-IsBorelMatrix.exists_eq_diagonal_exp.md) | theorem | 323–343 | — | — | ⬜ | *not described yet* |
| 16 | [`HCParam.IsKHighest.apply_triangular`](16-HCParam.IsKHighest.apply_triangular.md) | theorem | 346–364 | — | — | ⬜ | *not described yet* |
| 17 | [`HCParam.IsKHighest.coef_mul_triangular`](17-HCParam.IsKHighest.coef_mul_triangular.md) | theorem | 367–395 | — | — | ⬜ | *not described yet* |
| 18 | [`HCParam.IsKHighest.diagChar_smul_coeffMap_eq`](18-HCParam.IsKHighest.diagChar_smul_coeffMap_eq.md) | theorem | 398–413 | — | — | ⬜ | *not described yet* |
| 19 | [`exp_lowerLiePart_zero_mem_blockDiagAlg`](19-exp_lowerLiePart_zero_mem_blockDiagAlg.md) | lemma | 416–425 | — | — | ⬜ | *not described yet* |
| 20 | [`HCParam.IsKHighest.apply_lowerLiePart_zero`](20-HCParam.IsKHighest.apply_lowerLiePart_zero.md) | lemma | 428–443 | — | — | ⬜ | *not described yet* |
| 21 | [`lowerMask_lowerLiePart_zero`](21-lowerMask_lowerLiePart_zero.md) | lemma | 446–453 | — | — | ⬜ | *not described yet* |
| 22 | [`HCParam.IsKHighest.differentiableAt_coeffMap_expU`](22-HCParam.IsKHighest.differentiableAt_coeffMap_expU.md) | theorem | 456–479 | — | — | ⬜ | *not described yet* |
| 23 | [`HCParam.IsKHighest.isHolOfWeight_coeffMap`](23-HCParam.IsKHighest.isHolOfWeight_coeffMap.md) | theorem | 482–555 | — | — | ⬜ | *not described yet* |
| 24 | [`IsCircleFactorization`](24-IsCircleFactorization.md) | structure | 558–576 | — | — | ⬜ | *not described yet* |
| 25 | [`diagonal_mul_one_add_lowerMask`](25-diagonal_mul_one_add_lowerMask.md) | lemma | 579–595 | — | — | ⬜ | *not described yet* |
| 26 | [`isBorelMatrix_one_add_lowerMask`](26-isBorelMatrix_one_add_lowerMask.md) | lemma | 598–607 | — | — | ⬜ | *not described yet* |
| 27 | [`eventually_exists_isCircleFactorization`](27-eventually_exists_isCircleFactorization.md) | lemma | 610–664 | — | — | ⬜ | *not described yet* |
| 28 | [`circle_mean_of_isCircleFactorization`](28-circle_mean_of_isCircleFactorization.md) | theorem | 667–721 | — | — | ⬜ | *not described yet* |
| 29 | [`IsHolOfWeight.circle_mean_weightMinors`](29-IsHolOfWeight.circle_mean_weightMinors.md) | theorem | 724–788 | — | — | ⬜ | *not described yet* |
| 30 | [`IsHolOfWeight.integral_mul_conj_weightMinors`](30-IsHolOfWeight.integral_mul_conj_weightMinors.md) | theorem | 791–828 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/MeanValueAndTaylor.lean`](../../../General/Analysis/MeanValueAndTaylor.lean/README.md) · [`src/Lib/General/LinearAlgebra/PolarDecomposition.lean`](../../../General/LinearAlgebra/PolarDecomposition.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/FlenstedJensen/FlagDensities.lean`](../../FlenstedJensen/FlagDensities.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/HighestVectorsAndFiltration.lean`](../../Rigidity/HighestVectorsAndFiltration.lean/README.md)
<!-- /frag:index -->
