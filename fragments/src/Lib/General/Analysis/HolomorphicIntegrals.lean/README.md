<!-- frag:readme file src/Lib/General/Analysis/HolomorphicIntegrals.lean -->
# `src/Lib/General/Analysis/HolomorphicIntegrals.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 742 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [HolomorphicIntegrals.lean](../../../../../../src/Lib/General/Analysis/HolomorphicIntegrals.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [`New.strongIntegral`](02-New.strongIntegral.md) | def | 53–58 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `New.rep_apply_apply`, `HasDerivAt.map_clm`, `New.strongIntegral_apply_of_exists`](03-New.rep_apply_apply-and-2-more.md) | theorems | 61–79 | — | — | ⬜ | *not described yet* |
| 4 | [`New.exists_continuousLinearMap_apply_eq_integral`](04-New.exists_continuousLinearMap_apply_eq_integral.md) | lemma | 82–109 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `New.strongIntegral_apply`, `strongIntegral_eval`](05-New.strongIntegral_apply-and-1-more.md) | theorems | 112–144 | — | — | ⬜ | *not described yet* |
| 6 | [`DiscreteSeries.IsAnalyticFamily`](06-DiscreteSeries.IsAnalyticFamily.md) | def | 147–150 | — | — | ⬜ | *not described yet* |
| 7 | [`DiscreteSeries.IsAnalyticFamily.analyticAt_integral`](07-DiscreteSeries.IsAnalyticFamily.analyticAt_integral.md) | lemma | 153–164 | — | — | ⬜ | *not described yet* |
| 8 | [`integral_cauchyKernel_circleMap`](08-integral_cauchyKernel_circleMap.md) | lemma | 167–184 | — | — | ⬜ | *not described yet* |
| 9 | [`ringInverse_apply_of_isUnit`](09-ringInverse_apply_of_isUnit.md) | lemma | 187–191 | — | — | ⬜ | *not described yet* |
| 10 | [`isAnalyticFamily_of_continuousAt_of_differentiableAt`](10-isAnalyticFamily_of_continuousAt_of_differentiableAt.md) | lemma | 194–267 | — | — | ⬜ | *not described yet* |
| 11 | [`isAnalyticFamily_of_differentiable`](11-isAnalyticFamily_of_differentiable.md) | lemma | 270–279 | — | — | ⬜ | *not described yet* |
| 12 | [`DiscreteSeries.IsAnalyticFamily.of_analyticAt`](12-DiscreteSeries.IsAnalyticFamily.of_analyticAt.md) | lemma | 282–297 | — | — | ⬜ | *not described yet* |
| 13 | [`analyticAt_of_eventually_differentiableAt`](13-analyticAt_of_eventually_differentiableAt.md) | lemma | 300–317 | — | — | ⬜ | *not described yet* |
| 14 | [`hasFDerivAt_mvPolynomial_eval`](14-hasFDerivAt_mvPolynomial_eval.md) | lemma | 320–334 | — | — | ⬜ | *not described yet* |
| 15 | [`New.eq_fderiv_of_double`](15-New.eq_fderiv_of_double.md) | lemma | 337–364 | — | — | ⬜ | *not described yet* |
| 16 | [`New.norm_sub_le_of_holomorphic_bdd`](16-New.norm_sub_le_of_holomorphic_bdd.md) | lemma | 367–378 | — | — | ⬜ | *not described yet* |
| 17 | [`New.aestronglyMeasurable_clm_of_apply`](17-New.aestronglyMeasurable_clm_of_apply.md) | lemma | 381–395 | — | — | ⬜ | *not described yet* |
| 18 | [`New.eventually_differentiableAt_integral`](18-New.eventually_differentiableAt_integral.md) | lemma | 398–430 | — | — | ⬜ | *not described yet* |
| 19 | [`New.analyticOnNhd_integral_mul_rpow`](19-New.analyticOnNhd_integral_mul_rpow.md) | lemma | 433–480 | — | — | ⬜ | *not described yet* |
| 20 | [`instance {E : Type*} [NormedAddCommGroup E] [NormedSpace ℂ…`](20-instance-E-Type-NormedAddCommGroup-E-NormedSpace-C.md) | instance | 483–491 | — | — | ⬜ | *not described yet* |
| 21 | [`New.eq_zero_of_submersion`](21-New.eq_zero_of_submersion.md) | lemma | 494–506 | — | — | ⬜ | *not described yet* |
| 22 | [`New.lintegral_norm_add_rpow`](22-New.lintegral_norm_add_rpow.md) | lemma | 509–536 | — | — | ⬜ | *not described yet* |
| 23 | [`New.norm_det_star_mul_self_add_vecMulVec`](23-New.norm_det_star_mul_self_add_vecMulVec.md) | lemma | 539–554 | — | — | ⬜ | *not described yet* |
| 24 | [`New.lintegral_one_add_sum_norm_sq_inv_pow`](24-New.lintegral_one_add_sum_norm_sq_inv_pow.md) | lemma | 557–564 | — | — | ⬜ | *not described yet* |
| 25 | [`New.lintegral_norm_det_add_vecMulVec_inv_pow_le`](25-New.lintegral_norm_det_add_vecMulVec_inv_pow_le.md) | lemma | 567–606 | — | — | ⬜ | *not described yet* |
| 26 | [`New.hua_integral_le`](26-New.hua_integral_le.md) | lemma | 609–657 | — | — | ⬜ | *not described yet* |
| 27 | [`New.pi_pow_div_factorial_le_one`](27-New.pi_pow_div_factorial_le_one.md) | lemma | 660–671 | — | — | ⬜ | *not described yet* |
| 28 | [`New.lintegral_comp_mul_add`](28-New.lintegral_comp_mul_add.md) | lemma | 674–703 | — | — | ⬜ | *not described yet* |
| 29 | [`New.measurable_det_add_conjTranspose_mul`](29-New.measurable_det_add_conjTranspose_mul.md) | lemma | 706–710 | — | — | ⬜ | *not described yet* |
| 30 | [`New.lintegral_norm_det_add_inv_pow_le`](30-New.lintegral_norm_det_add_inv_pow_le.md) | lemma | 713–742 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/GaussianIntegral.lean`](../GaussianIntegral.lean/README.md) · [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../../Groups/CongruenceSubgroups.lean/README.md) · [`src/Lib/General/Measure/HaarNormalisation.lean`](../../Measure/HaarNormalisation.lean/README.md) · [`src/Lib/General/Topology.lean`](../../Topology.lean/README.md)

**Used by files:** [`src/Lib/ClassField/HeckeL/ContinuationAtOne.lean`](../../../ClassField/HeckeL/ContinuationAtOne.lean/README.md) · [`src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean`](../../../DiscreteSeries/FlenstedJensen/RightDerivatives.lean/README.md) · [`src/Lib/General/Geometry/SmoothnessCriterion.lean`](../../Geometry/SmoothnessCriterion.lean/README.md) · [`src/Lib/General/LinearAlgebra/MinorProducts.lean`](../../LinearAlgebra/MinorProducts.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/DimensionFormula.lean`](../../../Shimura/ComplexTheta/DimensionFormula.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AppellHumbert.lean`](../../../Shimura/Uniformisation/AppellHumbert.lean/README.md) · [`src/Lib/Shimura/Uniformisation/LieExponential.lean`](../../../Shimura/Uniformisation/LieExponential.lean/README.md) · [`src/Lib/Weil/Construction/HeisenbergModel.lean`](../../../Weil/Construction/HeisenbergModel.lean/README.md) · [`src/New/Spanning/Bessel/GramSection.lean`](../../../../New/Spanning/Bessel/GramSection.lean/README.md)
<!-- /frag:index -->
