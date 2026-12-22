<!-- frag:readme file src/New/Spanning/Frames/StandardLevel.lean -->
# `src/New/Spanning/Frames/StandardLevel.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1072 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [StandardLevel.lean](../../../../../../src/New/Spanning/Frames/StandardLevel.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [`vectorOfLastEntry`](02-vectorOfLastEntry.md) | def | 63–66 | — | — | ⬜ | *not described yet* |
| 3 | [`form_vectorOfLastEntry`](03-form_vectorOfLastEntry.md) | lemma | 69–102 | — | — | ⬜ | *not described yet* |
| 4 | [`continuous_vectorOfLastEntry`](04-continuous_vectorOfLastEntry.md) | lemma | 105–112 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `PlaceData.congruenceSubgroup`, `IntegralPlace.congruentPairs`](05-PlaceData.congruenceSubgroup-and-1-more.md) | definitions | 115–132 | — | — | ⬜ | *not described yet* |
| 6 | [`IntegralPlace.isOpen_congruentPairs_and_isCompact_closure`](06-IntegralPlace.isOpen_congruentPairs_and_isCompact_closure.md) | lemma | 135–148 | — | — | ⬜ | *not described yet* |
| 7 | [`IntegralPlace.IsLatticeData`](07-IntegralPlace.IsLatticeData.md) | structure | 151–177 | — | — | ⬜ | *not described yet* |
| 8 | [`IntegralPlace.IsLargeLatticeData`](08-IntegralPlace.IsLargeLatticeData.md) | class | 180–195 | — | — | ⬜ | *not described yet* |
| 9 | [`IntegralPlace.exists_right_invariant_measure_besselH`](09-IntegralPlace.exists_right_invariant_measure_besselH.md) | lemma | 198–241 | — | — | ⬜ | *not described yet* |
| 10 | [`IntegralPlace.exists_isIntMatrix_hyperbolicBasis`](10-IntegralPlace.exists_isIntMatrix_hyperbolicBasis.md) | lemma | 244–281 | — | — | ⬜ | *not described yet* |
| 11 | [`IntegralPlace.isIntMatrix_floorBasis`](11-IntegralPlace.isIntMatrix_floorBasis.md) | lemma | 284–292 | — | — | ⬜ | *not described yet* |
| 12 | [`HyperbolicBasis.floorBasis_mulVec_eq_zero`](12-HyperbolicBasis.floorBasis_mulVec_eq_zero.md) | lemma | 295–313 | — | — | ⬜ | *not described yet* |
| 13 | [`IntegralPlace.star_dotProduct_mulVec_mem_integers`](13-IntegralPlace.star_dotProduct_mulVec_mem_integers.md) | lemma | 316–321 | — | — | ⬜ | *not described yet* |
| 14 | [`IntegralPlace.isIntMatrix_vecMulVec_star_vecMul`](14-IntegralPlace.isIntMatrix_vecMulVec_star_vecMul.md) | lemma | 324–331 | — | — | ⬜ | *not described yet* |
| 15 | [`IntegralPlace.flatChart_mem_intVectors`](15-IntegralPlace.flatChart_mem_intVectors.md) | lemma | 334–356 | — | — | ⬜ | *not described yet* |
| 16 | [`IntegralPlace.topEichler_mem_unitaryLevel_one`](16-IntegralPlace.topEichler_mem_unitaryLevel_one.md) | lemma | 360–397 | — | — | ⬜ | *not described yet* |
| 17 | [`IntegralPlace.exists_measure_floorGroup_top`](17-IntegralPlace.exists_measure_floorGroup_top.md) | lemma | 400–462 | — | — | ⬜ | *not described yet* |
| 18 | [`IntegralPlace.exists_isLatticeData`](18-IntegralPlace.exists_isLatticeData.md) | theorem | 466–506 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `closePairs_eq`, `two_le_two_div_modulus`, `inv_modulus_pow_le`](19-closePairs_eq-and-2-more.md) | theorems | 509–530 | — | — | ⬜ | *not described yet* |
| 20 | [`idealZeta_mul_inv_modulus_pow_le`](20-idealZeta_mul_inv_modulus_pow_le.md) | lemma | 533–548 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `boxSet_eq`, `isUnimodular_splitGram`, `isIntMatrix_basisMatrix`, `idealZeta_le_two`](21-boxSet_eq-and-3-more.md) | theorems | 551–572 | — | — | ⬜ | *not described yet* |
| 22 | [`star_dotProduct_splitGram_mulVec_mem`](22-star_dotProduct_splitGram_mulVec_mem.md) | theorem | 575–581 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_kernel_isDisintegration_coordinateBox_le`](23-exists_kernel_isDisintegration_coordinateBox_le.md) | lemma | 584–597 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_of_mem_productDifferences`](24-mem_of_mem_productDifferences.md) | lemma | 600–625 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_intGL_mulVec_mem_commonVectors`](25-exists_intGL_mulVec_mem_commonVectors.md) | lemma | 628–680 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_isCommonBound`](26-exists_isCommonBound.md) | lemma | 682–738 | — | — | ⬜ | *not described yet* |
| 27 | [`gauge`](27-gauge.md) | def | 741–797 | — | — | ⬜ | *not described yet* |
| 28 | [`leadingMinor_mem_of_isNear`](28-leadingMinor_mem_of_isNear.md) | theorem | 800–809 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_mul_heisenbergElem_mem_unitaryLevel_iff`](29-exists_mul_heisenbergElem_mem_unitaryLevel_iff.md) | lemma | 812–873 | — | — | ⬜ | *not described yet* |
| 30 | [`heisenbergMeasure_eq_floorModulus`](30-heisenbergMeasure_eq_floorModulus.md) | theorem | 876–902 | — | — | ⬜ | *not described yet* |
| 31 | [`ascConv_unitaryLevel`](31-ascConv_unitaryLevel.md) | theorem | 905–921 | — | — | ⬜ | *not described yet* |
| 32 | [`ascConv_mconv_unitaryLevel_coset`](32-ascConv_mconv_unitaryLevel_coset.md) | theorem | 924–940 | — | — | ⬜ | *not described yet* |
| 33 | [`groupMeasure_boxSet_le`](33-groupMeasure_boxSet_le.md) | theorem | 943–980 | — | — | ⬜ | *not described yet* |
| 34 | [`mul_le_mconv_boxSet`](34-mul_le_mconv_boxSet.md) | lemma | 983–988 | — | — | ⬜ | *not described yet* |
| 35 | [`volume_intUnits_le_weylLaw_boxSet`](35-volume_intUnits_le_weylLaw_boxSet.md) | lemma | 991–1014 | — | — | ⬜ | *not described yet* |
| 36 | [`le_partialGroupMeasure_boxSet`](36-le_partialGroupMeasure_boxSet.md) | theorem | 1017–1047 | — | — | ⬜ | *not described yet* |
| 37 | [`isHaarMeasure_groupMeasure`](37-isHaarMeasure_groupMeasure.md) | instance | 1050–1072 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/OneVector/StandardQuadrics.lean`](../../../../Lib/SiegelWeil/OneVector/StandardQuadrics.lean/README.md) · [`src/New/Spanning/Frames/QuadricPlancherel.lean`](../QuadricPlancherel.lean/README.md) · [`src/New/Spanning/Unfolding/BesselLevelStructure.lean`](../../Unfolding/BesselLevelStructure.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/BesselVector.lean`](../BesselVector.lean/README.md) · [`src/New/Spanning/Frames/FiberMeasures.lean`](../FiberMeasures.lean/README.md) · [`src/New/Spanning/MainTerm/FillingLevel.lean`](../../MainTerm/FillingLevel.lean/README.md)
<!-- /frag:index -->
