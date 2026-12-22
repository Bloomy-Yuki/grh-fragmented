<!-- frag:readme file src/New/Spanning/MainTerm/SiegelTopBound.lean -->
# `src/New/Spanning/MainTerm/SiegelTopBound.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1012 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [SiegelTopBound.lean](../../../../../../src/New/Spanning/MainTerm/SiegelTopBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`adelicFrequency`](02-adelicFrequency.md) | def | 67–73 | — | — | ⬜ | *not described yet* |
| 3 | [`localFrequency`](03-localFrequency.md) | def | 76–81 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `continuous_adelicFrequency`, `continuous_localFrequency`, `adelicFrequency_add`, `localFrequency_adelicFrequency_add`](04-continuous_adelicFrequency-and-3-more.md) | theorems | 84–101 | — | — | ⬜ | *not described yet* |
| 5 | [`sub_adelicFrequency_mul_adeleOfLocal`](05-sub_adelicFrequency_mul_adeleOfLocal.md) | lemma | 104–113 | — | — | ⬜ | *not described yet* |
| 6 | [`ψf_adelicFrequency_mul`](06-f_adelicFrequency_mul.md) | lemma | 116–135 | — | — | ⬜ | *not described yet* |
| 7 | [`ψf_quadric_eq_mul`](07-f_quadric_eq_mul.md) | lemma | 138–182 | — | — | ⬜ | *not described yet* |
| 8 | [`normDensity_indicator_eq_mul`](08-normDensity_indicator_eq_mul.md) | lemma | 185–239 | — | — | ⬜ | *not described yet* |
| 9 | [`piNAt`](09-piNAt.md) | abbrev | 242–244 | — | — | ⬜ | *not described yet* |
| 10 | [`piNAt_mul_star`](10-piNAt_mul_star.md) | lemma | 247–250 | — | — | ⬜ | *not described yet* |
| 11 | [`IsFillingData.exists_scaledSiegelConst_eq_and_massRatio_le`](11-IsFillingData.exists_scaledSiegelConst_eq_and_massRatio_le.md) | lemma | 253–323 | — | — | ⬜ | *not described yet* |
| 12 | [`siegel_constant_eq`](12-siegel_constant_eq.md) | lemma | 326–366 | — | — | ⬜ | *not described yet* |
| 13 | [`hasCompactSupport_testFunction`](13-hasCompactSupport_testFunction.md) | lemma | 369–397 | — | — | ⬜ | *not described yet* |
| 14 | [`IsFillingData.testFunction_mulVec`](14-IsFillingData.testFunction_mulVec.md) | lemma | 400–434 | — | — | ⬜ | *not described yet* |
| 15 | [`IsFillingData.enorm_normDensity_le_mul_lintegral_normFiberMeasure`](15-IsFillingData.enorm_normDensity_le_mul_lintegral_normFiberMe.md) | lemma | 437–476 | — | — | ⬜ | *not described yet* |
| 16 | [`skewUnit_inv_mul_lastEntrySphereIndex_piNAt`](16-skewUnit_inv_mul_lastEntrySphereIndex_piNAt.md) | lemma | 479–494 | — | — | ⬜ | *not described yet* |
| 17 | [`IsFillingData.classes_eq_and_eq_of_inv_mul_mem_congruenceSubgroup`](17-IsFillingData.classes_eq_and_eq_of_inv_mul_mem_congruenceSub.md) | lemma | 497–537 | — | — | ⬜ | *not described yet* |
| 18 | [`IsFillingData.exists_step_sum_fiberPairing`](18-IsFillingData.exists_step_sum_fiberPairing.md) | lemma | 540–568 | — | — | ⬜ | *not described yet* |
| 19 | [`IsFillingData.sum_sq_norm_sum_cosetAmplitude_le_headSumNormSq`](19-IsFillingData.sum_sq_norm_sum_cosetAmplitude_le_headSumNormS.md) | lemma | 571–650 | — | — | ⬜ | *not described yet* |
| 20 | [`IsFillingData.mul_sum_norm_sum_cosetAmplitude_sq_le_fiberPairing`](20-IsFillingData.mul_sum_norm_sum_cosetAmplitude_sq_le_fiberPai.md) | lemma | 653–735 | — | — | ⬜ | *not described yet* |
| 21 | [`orbitPoint_toPlaces_translateByClassReps`](21-orbitPoint_toPlaces_translateByClassReps.md) | lemma | 738–756 | — | — | ⬜ | *not described yet* |
| 22 | [`IsFillingData.siegel_sum_le_lintegral_sphere`](22-IsFillingData.siegel_sum_le_lintegral_sphere.md) | theorem | 759–852 | — | — | ⬜ | *not described yet* |
| 23 | [`x₀Part_mem_integralOff`](23-x0Part_mem_integralOff.md) | lemma | 855–868 | — | — | ⬜ | *not described yet* |
| 24 | [`IsFillingData.sum_mul_norm_sum_cosetAmplitude_sq_le_lastEntryDensity`](24-IsFillingData.sum_mul_norm_sum_cosetAmplitude_sq_le_lastEntr.md) | theorem | 871–1012 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/OneVector/SiegelClassSum.lean`](../../../../Lib/SiegelWeil/OneVector/SiegelClassSum.lean/README.md) · [`src/New/Spanning/Frames/TopFloor.lean`](../../Frames/TopFloor.lean/README.md) · [`src/New/Spanning/MainTerm/GlobalToLocal.lean`](../GlobalToLocal.lean/README.md) · [`src/New/Spanning/Unfolding/ReducedGroups.lean`](../../Unfolding/ReducedGroups.lean/README.md)

**Used by files:** [`src/New/Spanning/MainTerm/FiniteSieveSystem.lean`](../FiniteSieveSystem.lean/README.md)
<!-- /frag:index -->
