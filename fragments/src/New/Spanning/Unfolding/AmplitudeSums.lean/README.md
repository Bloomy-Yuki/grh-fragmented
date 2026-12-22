<!-- frag:readme file src/New/Spanning/Unfolding/AmplitudeSums.lean -->
# `src/New/Spanning/Unfolding/AmplitudeSums.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1012 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [AmplitudeSums.lean](../../../../../../src/New/Spanning/Unfolding/AmplitudeSums.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`isStable_besselS`](02-isStable_besselS.md) | lemma | 70–75 | — | — | ⬜ | *not described yet* |
| 3 | [`sigmaFinite_orbitMeasure`](03-sigmaFinite_orbitMeasure.md) | instance | 78–84 | — | — | ⬜ | *not described yet* |
| 4 | [`measurePreserving_pi_orbitMeasure`](04-measurePreserving_pi_orbitMeasure.md) | lemma | 87–98 | — | — | ⬜ | *not described yet* |
| 5 | [`tsum_integral_apply`](05-tsum_integral_apply.md) | lemma | 101–117 | — | — | ⬜ | *not described yet* |
| 6 | [`instance : Fintype S.ResidueGL`](06-instance-Fintype-S.ResidueGL.md) | instance | 120–122 | — | — | ⬜ | *not described yet* |
| 7 | [`besselFn_mul_of_mem_classUnipotent`](07-besselFn_mul_of_mem_classUnipotent.md) | lemma | 125–135 | — | — | ⬜ | *not described yet* |
| 8 | [`besselKernel_besselU_mul`](08-besselKernel_besselU_mul.md) | lemma | 138–160 | — | — | ⬜ | *not described yet* |
| 9 | [`lintegral_classCutoff_mul_prod`](09-lintegral_classCutoff_mul_prod.md) | lemma | 163–186 | — | — | ⬜ | *not described yet* |
| 10 | [`tsum_mul_inv_pow_le_of_layers`](10-tsum_mul_inv_pow_le_of_layers.md) | lemma | 189–215 | — | — | ⬜ | *not described yet* |
| 11 | [`scaledBesselLengthProd`](11-scaledBesselLengthProd.md) | def | 218–223 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `one_le_scaledBesselLengthProd`, `scaledBesselLength_le_scaledBesselLengthProd`](12-one_le_scaledBesselLengthProd-and-1-more.md) | theorems | 226–237 | — | — | ⬜ | *not described yet* |
| 13 | [`tsum_classCutoff_mul_inv_pow_le`](13-tsum_classCutoff_mul_inv_pow_le.md) | lemma | 240–294 | — | — | ⬜ | *not described yet* |
| 14 | [`le_scaledBesselLengthProd_mul`](14-le_scaledBesselLengthProd_mul.md) | lemma | 297–326 | — | — | ⬜ | *not described yet* |
| 15 | [`pow_mul_pow_mul_prod_enorm_le`](15-pow_mul_pow_mul_prod_enorm_le.md) | lemma | 329–357 | — | — | ⬜ | *not described yet* |
| 16 | [`pow_mul_prod_enorm_le_majorant`](16-pow_mul_prod_enorm_le_majorant.md) | lemma | 360–373 | — | — | ⬜ | *not described yet* |
| 17 | [`pow_mul_prod_enorm_le_bound`](17-pow_mul_prod_enorm_le_bound.md) | lemma | 376–395 | — | — | ⬜ | *not described yet* |
| 18 | [`enorm_besselKernel_sub_cut_le`](18-enorm_besselKernel_sub_cut_le.md) | lemma | 398–439 | — | — | ⬜ | *not described yet* |
| 19 | [`cut_exponent_le`](19-cut_exponent_le.md) | lemma | 442–456 | — | — | ⬜ | *not described yet* |
| 20 | [`tsum_classCutoff_mul_const_mul_inv_pow_le`](20-tsum_classCutoff_mul_const_mul_inv_pow_le.md) | lemma | 459–472 | — | — | ⬜ | *not described yet* |
| 21 | [`tsum_lintegral_classCutoff_mul_majorant_le`](21-tsum_lintegral_classCutoff_mul_majorant_le.md) | lemma | 475–518 | — | — | ⬜ | *not described yet* |
| 22 | [`inv_pow_mul_unipotentCovolume_mul_card_le`](22-inv_pow_mul_unipotentCovolume_mul_card_le.md) | lemma | 521–554 | — | — | ⬜ | *not described yet* |
| 23 | [`le_scaledBesselLengthProd_pow_mul`](23-le_scaledBesselLengthProd_pow_mul.md) | lemma | 557–569 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_tsum_classCutoff_mul_prod_enorm_le`](24-exists_tsum_classCutoff_mul_prod_enorm_le.md) | theorem | 572–609 | — | — | ⬜ | *not described yet* |
| 25 | [`tsum_amplitudeMajorant_lt_top`](25-tsum_amplitudeMajorant_lt_top.md) | theorem | 612–639 | — | — | ⬜ | *not described yet* |
| 26 | [`tsum_lintegral_enorm_besselKernel_sub_cut_le`](26-tsum_lintegral_enorm_besselKernel_sub_cut_le.md) | theorem | 642–671 | — | — | ⬜ | *not described yet* |
| 27 | [`summable_amplitude`](27-summable_amplitude.md) | lemma | 674–679 | — | — | ⬜ | *not described yet* |
| 28 | [`mem_termsOver_iff_mul_mul_inv_mem`](28-mem_termsOver_iff_mul_mul_inv_mem.md) | lemma | 682–691 | — | — | ⬜ | *not described yet* |
| 29 | [`tsum_classCutoff_ratToInf_mul_eq_one`](29-tsum_classCutoff_ratToInf_mul_eq_one.md) | lemma | 694–713 | — | — | ⬜ | *not described yet* |
| 30 | [`integral_classCutoff_eq_unipotentCovolume`](30-integral_classCutoff_eq_unipotentCovolume.md) | lemma | 716–725 | — | — | ⬜ | *not described yet* |
| 31 | [`mul_mul_inv_mem_inter_termsOver`](31-mul_mul_inv_mem_inter_termsOver.md) | lemma | 728–740 | — | — | ⬜ | *not described yet* |
| 32 | [`lintegral_mul_eq_of_isCutoff`](32-lintegral_mul_eq_of_isCutoff.md) | lemma | 743–757 | — | — | ⬜ | *not described yet* |
| 33 | [`hasSum_amplitudeSum_of_cutoff`](33-hasSum_amplitudeSum_of_cutoff.md) | lemma | 760–851 | — | — | ⬜ | *not described yet* |
| 34 | [`amplitudeSum_mul_mul_inv`](34-amplitudeSum_mul_mul_inv.md) | lemma | 854–893 | — | — | ⬜ | *not described yet* |
| 35 | [`amplitudeSum_besselU_mul`](35-amplitudeSum_besselU_mul.md) | lemma | 896–919 | — | — | ⬜ | *not described yet* |
| 36 | [`amplitudeSum_eq_zero_of_not_agrees`](36-amplitudeSum_eq_zero_of_not_agrees.md) | lemma | 922–935 | — | — | ⬜ | *not described yet* |
| 37 | [`amplitudeSum_besselS_one_eq_ite`](37-amplitudeSum_besselS_one_eq_ite.md) | lemma | 938–1012 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Bessel/Orthonormality.lean`](../../Bessel/Orthonormality.lean/README.md) · [`src/New/Spanning/Unfolding/CutoffIntegral.lean`](../CutoffIntegral.lean/README.md)

**Used by files:** [`src/New/Spanning/MainTerm/GlobalToLocal.lean`](../../MainTerm/GlobalToLocal.lean/README.md) · [`src/New/Spanning/RemainingTerms/SchurTest.lean`](../../RemainingTerms/SchurTest.lean/README.md) · [`src/New/Spanning/Unfolding/Climbing.lean`](../Climbing.lean/README.md) · [`src/New/Spanning/Unfolding/PoincareSeries.lean`](../PoincareSeries.lean/README.md)
<!-- /frag:index -->
