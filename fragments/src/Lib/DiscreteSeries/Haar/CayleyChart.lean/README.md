<!-- frag:readme file src/Lib/DiscreteSeries/Haar/CayleyChart.lean -->
# `src/Lib/DiscreteSeries/Haar/CayleyChart.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 862 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [CayleyChart.lean](../../../../../../src/Lib/DiscreteSeries/Haar/CayleyChart.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`det_mulLeft_mulRight_real`](02-det_mulLeft_mulRight_real.md) | theorem | 59–74 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `exists_U_coe_eq`, `isClosedEmbedding_U`, `continuous_U_iff_matrix`](03-exists_U_coe_eq-and-2-more.md) | theorems | 77–92 | — | — | ⬜ | *not described yet* |
| 4 | [`skewCoords_skewOfReal`](04-skewCoords_skewOfReal.md) | theorem | 95–109 | — | — | ⬜ | *not described yet* |
| 5 | [`conjTranspose_skewOfReal`](05-conjTranspose_skewOfReal.md) | theorem | 112–120 | — | — | ⬜ | *not described yet* |
| 6 | [`skewOfReal_skewCoords`](06-skewOfReal_skewCoords.md) | lemma | 123–141 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `DifferentiableAtU`, `logDerivU`](07-DifferentiableAtU-and-1-more.md) | definitions | 144–166 | — | — | ⬜ | *not described yet* |
| 8 | [`conjTranspose_logDerivU`](08-conjTranspose_logDerivU.md) | theorem | 169–186 | — | — | ⬜ | *not described yet* |
| 9 | [`abs_det_skew_congruence`](09-abs_det_skew_congruence.md) | theorem | 189–227 | — | — | ⬜ | *not described yet* |
| 10 | [`Haar.det_eq_mul_of_fst_eq_of_snd_eq`](10-Haar.det_eq_mul_of_fst_eq_of_snd_eq.md) | theorem | 230–244 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `instance : (volume (α`, `instance {m : Type} [Fintype m] : HasGaussianIntegral (V`, `circleScalar`](11-instance-volume-and-2-more.md) | definitions | 247–271 | — | — | ⬜ | *not described yet* |
| 12 | [`lintegral_gaussian_eq_one`](12-lintegral_gaussian_eq_one.md) | theorem | 274–285 | — | — | ⬜ | *not described yet* |
| 13 | [`HasGaussianIntegral.measurePreserving`](13-HasGaussianIntegral.measurePreserving.md) | theorem | 288–298 | — | — | ⬜ | *not described yet* |
| 14 | [`HasGaussianIntegral.exists_measurePreserving_equiv`](14-HasGaussianIntegral.exists_measurePreserving_equiv.md) | theorem | 301–318 | — | — | ⬜ | *not described yet* |
| 15 | [`cayleyDenom`](15-cayleyDenom.md) | def | 321–343 | — | — | ⬜ | *not described yet* |
| 16 | [`gram_two_smul_inv_cayleyDenom_sub_one`](16-gram_two_smul_inv_cayleyDenom_sub_one.md) | theorem | 346–372 | — | — | ⬜ | *not described yet* |
| 17 | [`cayleyChart`](17-cayleyChart.md) | def | 375–383 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `cayleyDensity`, `sphereDensity`, `volU`, `haarU`, `measureSpaceU`](18-cayleyDensity-and-4-more.md) | definitions | 386–415 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `volU_pos`, `det_cayleyDenom_one_ne_zero`, `measurable_cayleyChart`, `continuous_cayleyDenom`, `measurableSet_det_cayleyDenom_ne_zero`](19-volU_pos-and-4-more.md) | theorems | 418–453 | — | — | ⬜ | *not described yet* |
| 20 | [`logDerivU_cayleyChart`](20-logDerivU_cayleyChart.md) | theorem | 456–485 | — | — | ⬜ | *not described yet* |
| 21 | [`cayleyChartInv`](21-cayleyChartInv.md) | def | 488–491 | — | — | ⬜ | *not described yet* |
| 22 | [`cayleyChart_injOn`](22-cayleyChart_injOn.md) | theorem | 494–503 | — | — | ⬜ | *not described yet* |
| 23 | [`cayleyChart_cayleyChartInv`](23-cayleyChart_cayleyChartInv.md) | theorem | 506–530 | — | — | ⬜ | *not described yet* |
| 24 | [`measurableEmbedding_cayleyChart`](24-measurableEmbedding_cayleyChart.md) | theorem | 533–540 | — | — | ⬜ | *not described yet* |
| 25 | [`lintegral_eq_cayleyChart`](25-lintegral_eq_cayleyChart.md) | theorem | 543–559 | — | — | ⬜ | *not described yet* |
| 26 | [`cayleyChart_jacobian`](26-cayleyChart_jacobian.md) | theorem | 562–630 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `differentiableAtU_cayleyChart`, `abs_det_skewCoords_comp_logDerivU_cayleyChart`, `abs_det_logDerivU_cayleyChart`](27-differentiableAtU_cayleyChart-and-2-more.md) | theorems | 633–656 | — | — | ⬜ | *not described yet* |
| 28 | [`differentiableAt_cayleyChartInv_mul`](28-differentiableAt_cayleyChartInv_mul.md) | theorem | 659–668 | — | — | ⬜ | *not described yet* |
| 29 | [`ae_isUnit_circleScalar_mul_add_one`](29-ae_isUnit_circleScalar_mul_add_one.md) | theorem | 671–683 | — | — | ⬜ | *not described yet* |
| 30 | [`Haar.lintegral_chart_rotate_le`](30-Haar.lintegral_chart_rotate_le.md) | theorem | 686–760 | — | — | ⬜ | *not described yet* |
| 31 | [`lintegral_comp_le_haarU`](31-lintegral_comp_le_haarU.md) | theorem | 763–806 | — | — | ⬜ | *not described yet* |
| 32 | [`measurePreserving_haarU`](32-measurePreserving_haarU.md) | theorem | 809–830 | — | — | ⬜ | *not described yet* |
| 33 | [`instance : (volume (α`](33-instance-volume.md) | instance | 833–862 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/HermitianMatrices.lean`](../../../General/LinearAlgebra/HermitianMatrices.lean/README.md) · [`src/Lib/General/Measure/HaarNormalisation.lean`](../../../General/Measure/HaarNormalisation.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/FibreIntegral.lean`](../../../Adelic/TraceFormula/FibreIntegral.lean/README.md) · [`src/Lib/DiscreteSeries/Bessel/Basic.lean`](../../Bessel/Basic.lean/README.md) · [`src/Lib/DiscreteSeries/FlenstedJensen/Defs.lean`](../../FlenstedJensen/Defs.lean/README.md) · [`src/Lib/DiscreteSeries/Haar/GramCoordinates.lean`](../GramCoordinates.lean/README.md)
<!-- /frag:index -->
