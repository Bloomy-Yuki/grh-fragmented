<!-- frag:readme file src/New/Spanning/MainTerm/GlobalToLocal.lean -->
# `src/New/Spanning/MainTerm/GlobalToLocal.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 996 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [GlobalToLocal.lean](../../../../../../src/New/Spanning/MainTerm/GlobalToLocal.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–79 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `translateByClassReps_inv_mul_mul`, `translateByClassReps_mem_floorGroup`](02-translateByClassReps_inv_mul_mul-and-1-more.md) | theorems | 82–98 | — | — | ⬜ | *not described yet* |
| 3 | [`orbitPoint_top_translateByClassReps_inv`](03-orbitPoint_top_translateByClassReps_inv.md) | lemma | 101–130 | — | — | ⬜ | *not described yet* |
| 4 | [`mul_star_dotProduct_eq_last_frameProducts`](04-mul_star_dotProduct_eq_last_frameProducts.md) | lemma | 133–156 | — | — | ⬜ | *not described yet* |
| 5 | [`translateByClassReps_weylElem_mul`](05-translateByClassReps_weylElem_mul.md) | lemma | 159–174 | — | — | ⬜ | *not described yet* |
| 6 | [`leadingMinor_mem_boundedNonzeroIntegers`](06-leadingMinor_mem_boundedNonzeroIntegers.md) | lemma | 177–211 | — | — | ⬜ | *not described yet* |
| 7 | [`entry_mem_entrySet`](07-entry_mem_entrySet.md) | lemma | 214–240 | — | — | ⬜ | *not described yet* |
| 8 | [`isStarStable_integralOff`](08-isStarStable_integralOff.md) | instance | 243–248 | — | — | ⬜ | *not described yet* |
| 9 | [`isIntegralOff_of_mem_termsOver`](09-isIntegralOff_of_mem_termsOver.md) | lemma | 251–274 | — | — | ⬜ | *not described yet* |
| 10 | [`isIntegralOff_weylElem_mul`](10-isIntegralOff_weylElem_mul.md) | lemma | 277–287 | — | — | ⬜ | *not described yet* |
| 11 | [`NamesLink`](11-NamesLink.md) | structure | 290–310 | — | — | ⬜ | *not described yet* |
| 12 | [`sq_lt_norm_sq_last_frameProducts`](12-sq_lt_norm_sq_last_frameProducts.md) | lemma | 313–333 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `injective_bigCellTerm`, `weylElem_padTuple`](13-injective_bigCellTerm-and-1-more.md) | theorems | 336–351 | — | — | ⬜ | *not described yet* |
| 14 | [`head_and_last_mem_entrySet`](14-head_and_last_mem_entrySet.md) | lemma | 354–370 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_termsOfLink_bigCell`](15-mem_termsOfLink_bigCell.md) | lemma | 373–395 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_amplitudeSum_eq_sum_cosetAmplitude`](16-exists_amplitudeSum_eq_sum_cosetAmplitude.md) | lemma | 398–479 | — | — | ⬜ | *not described yet* |
| 17 | [`vectorOfLastEntry_evalPlaces`](17-vectorOfLastEntry_evalPlaces.md) | theorem | 482–494 | — | — | ⬜ | *not described yet* |
| 18 | [`toPlaces_translateByClassReps_weylElem_mul`](18-toPlaces_translateByClassReps_weylElem_mul.md) | lemma | 497–512 | — | — | ⬜ | *not described yet* |
| 19 | [`_root_.New.Floors.IntegralPlace.modulus_evalPlaces_rpow_half`](19-_root_.New.Floors.IntegralPlace.modulus_evalPlaces_rpow_half.md) | theorem | 515–539 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `IsFillingData.mem_principalLevel_iff`, `IsFillingData.reduction_eq_iff`](20-IsFillingData.mem_principalLevel_iff-and-1-more.md) | theorems | 542–562 | — | — | ⬜ | *not described yet* |
| 21 | [`IsFillingData.psi_simpleRootSum_eq_unipotentChar`](21-IsFillingData.psi_simpleRootSum_eq_unipotentChar.md) | theorem | 565–578 | — | — | ⬜ | *not described yet* |
| 22 | [`IsFillingData.modulus_levelUnit`](22-IsFillingData.modulus_levelUnit.md) | theorem | 581–592 | — | — | ⬜ | *not described yet* |
| 23 | [`IsFillingData.unipotentOrder_mul_unipotentMass_eq_one`](23-IsFillingData.unipotentOrder_mul_unipotentMass_eq_one.md) | theorem | 595–615 | — | — | ⬜ | *not described yet* |
| 24 | [`IsFillingData.card_reducedImage_mul_measure_congruenceSubgroup_eq`](24-IsFillingData.card_reducedImage_mul_measure_congruenceSubgro.md) | theorem | 618–667 | — | — | ⬜ | *not described yet* |
| 25 | [`hasSum_besselOrbitalIntegral_cosetAmplitude`](25-hasSum_besselOrbitalIntegral_cosetAmplitude.md) | lemma | 670–748 | — | — | ⬜ | *not described yet* |
| 26 | [`IsFillingData.mem_termsOver_iff`](26-IsFillingData.mem_termsOver_iff.md) | lemma | 751–773 | — | — | ⬜ | *not described yet* |
| 27 | [`IsFillingData.exists_injective_mem_besselU_and_isIntegralOff`](27-IsFillingData.exists_injective_mem_besselU_and_isIntegralOff.md) | lemma | 776–825 | — | — | ⬜ | *not described yet* |
| 28 | [`IsFillingData.extendedBesselChar_toPlaces_translateByClassReps`](28-IsFillingData.extendedBesselChar_toPlaces_translateByClassRe.md) | lemma | 828–847 | — | — | ⬜ | *not described yet* |
| 29 | [`besselOrbitalIntegral_ratToInf_besselU_mul`](29-besselOrbitalIntegral_ratToInf_besselU_mul.md) | lemma | 850–882 | — | — | ⬜ | *not described yet* |
| 30 | [`IsFillingData.cosetAmplitude_eq_kloostermanSum_smul`](30-IsFillingData.cosetAmplitude_eq_kloostermanSum_smul.md) | theorem | 885–959 | — | — | ⬜ | *not described yet* |
| 31 | [`IsFillingData.scaledOrbitalIntegral_smul_eq_cosetAmplitude`](31-IsFillingData.scaledOrbitalIntegral_smul_eq_cosetAmplitude.md) | theorem | 962–996 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Frames/TopCorrelation.lean`](../../Frames/TopCorrelation.lean/README.md) · [`src/New/Spanning/MainTerm/FillingLevel.lean`](../FillingLevel.lean/README.md) · [`src/New/Spanning/MainTerm/KloostermanSum.lean`](../KloostermanSum.lean/README.md) · [`src/New/Spanning/Unfolding/AmplitudeSums.lean`](../../Unfolding/AmplitudeSums.lean/README.md)

**Used by files:** [`src/New/Spanning/MainTerm/SiegelTopBound.lean`](../SiegelTopBound.lean/README.md)
<!-- /frag:index -->
