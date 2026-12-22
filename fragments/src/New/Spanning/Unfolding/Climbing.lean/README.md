<!-- frag:readme file src/New/Spanning/Unfolding/Climbing.lean -->
# `src/New/Spanning/Unfolding/Climbing.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1381 · **Fragments:** 60 · **Reviewed:** 0/60 · **Source:** [Climbing.lean](../../../../../../src/New/Spanning/Unfolding/Climbing.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`reduction_apply_congr`](02-reduction_apply_congr.md) | lemma | 70–76 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_reduceAt_eq_and_reduceAt_star_eq`](03-exists_reduceAt_eq_and_reduceAt_star_eq.md) | lemma | 79–118 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_reduceAboveM_eq`](04-exists_reduceAboveM_eq.md) | lemma | 121–133 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `actionAt`, `FrameVector`, `vectorFixer`](05-actionAt-and-2-more.md) | definitions | 136–157 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `mem_vectorFixer`, `mem_vectorFixer_false`](06-mem_vectorFixer-and-1-more.md) | theorems | 160–173 | — | — | ⬜ | *not described yet* |
| 7 | [`mem_vectorFixer_true`](07-mem_vectorFixer_true.md) | lemma | 176–192 | — | — | ⬜ | *not described yet* |
| 8 | [`mulVec_frameImage_one_mulVec`](08-mulVec_frameImage_one_mulVec.md) | lemma | 195–201 | — | — | ⬜ | *not described yet* |
| 9 | [`reducedImage_besselH_le_vectorFixer`](09-reducedImage_besselH_le_vectorFixer.md) | lemma | 204–221 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `MeetsAt`, `meetNorm`](10-MeetsAt-and-1-more.md) | definitions | 224–235 | — | — | ⬜ | *not described yet* |
| 11 | [`meetsAt_of_mem_vectorFixer`](11-meetsAt_of_mem_vectorFixer.md) | lemma | 238–242 | — | — | ⬜ | *not described yet* |
| 12 | [`prod_le_meetNorm`](12-prod_le_meetNorm.md) | lemma | 245–251 | — | — | ⬜ | *not described yet* |
| 13 | [`one_le_meetNorm`](13-one_le_meetNorm.md) | lemma | 254–256 | — | — | ⬜ | *not described yet* |
| 14 | [`fixer`](14-fixer.md) | def | 259–264 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `mem_fixer`, `reducedImage_besselH_le_fixer`](15-mem_fixer-and-1-more.md) | theorems | 267–280 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_fixer_insert`](16-mem_fixer_insert.md) | lemma | 283–292 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `IsOpenElement`, `InScalarCoset`](17-IsOpenElement-and-1-more.md) | definitions | 295–311 | — | — | ⬜ | *not described yet* |
| 18 | [`isIntMatrix_scaleAt_mul_iff`](18-isIntMatrix_scaleAt_mul_iff.md) | lemma | 314–338 | — | — | ⬜ | *not described yet* |
| 19 | [`isIntMatrix_middleInclusionMatrix_mul_iff`](19-isIntMatrix_middleInclusionMatrix_mul_iff.md) | lemma | 341–371 | — | — | ⬜ | *not described yet* |
| 20 | [`isIntMatrix_middleInclusionMatrix_mul_of_scaleAt`](20-isIntMatrix_middleInclusionMatrix_mul_of_scaleAt.md) | lemma | 374–384 | — | — | ⬜ | *not described yet* |
| 21 | [`inclHFin_sub_one_eq`](21-inclHFin_sub_one_eq.md) | lemma | 387–405 | — | — | ⬜ | *not described yet* |
| 22 | [`forall_inclHFin_sub_one_iff`](22-forall_inclHFin_sub_one_iff.md) | lemma | 408–417 | — | — | ⬜ | *not described yet* |
| 23 | [`isIntMatrix_scaleAt_mul_sub_one_mul_scaleAt`](23-isIntMatrix_scaleAt_mul_sub_one_mul_scaleAt.md) | lemma | 420–449 | — | — | ⬜ | *not described yet* |
| 24 | [`isIntMatrix_scaleAt`](24-isIntMatrix_scaleAt.md) | lemma | 452–455 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_congruenceGL_iff_isIntMatrix_scaleAt`](25-mem_congruenceGL_iff_isIntMatrix_scaleAt.md) | lemma | 458–478 | — | — | ⬜ | *not described yet* |
| 26 | [`mem_latticeStabilizer_iff_isIntMatrix_sub_one`](26-mem_latticeStabilizer_iff_isIntMatrix_sub_one.md) | lemma | 481–487 | — | — | ⬜ | *not described yet* |
| 27 | [`inclHFin_mem_latticeStabilizer_iff`](27-inclHFin_mem_latticeStabilizer_iff.md) | lemma | 490–510 | — | — | ⬜ | *not described yet* |
| 28 | [`reduction_inclHFin_eq_one_iff`](28-reduction_inclHFin_eq_one_iff.md) | lemma | 513–541 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `classSum_sourceLevel_eq_sum`, `card_resField_eq_levelPrime`](29-classSum_sourceLevel_eq_sum-and-1-more.md) | theorems | 544–559 | — | — | ⬜ | *not described yet* |
| 30 | [`tsum_indicator_smul_eq_tsum_stabilizer`](30-tsum_indicator_smul_eq_tsum_stabilizer.md) | lemma | 562–584 | — | — | ⬜ | *not described yet* |
| 31 | [`integral_besselKernel_eq_zero_of_not_charsAgree`](31-integral_besselKernel_eq_zero_of_not_charsAgree.md) | lemma | 587–625 | — | — | ⬜ | *not described yet* |
| 32 | [`amplitudeSum_eq_zero_of_not_charsAgree`](32-amplitudeSum_eq_zero_of_not_charsAgree.md) | lemma | 628–682 | — | — | ⬜ | *not described yet* |
| 33 | [Short definitions: `PairOccursInColumnsAt`, `IsTopIndex`](33-PairOccursInColumnsAt-and-1-more.md) | definitions | 685–707 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_isTopIndex`](34-exists_isTopIndex.md) | lemma | 710–712 | — | — | ⬜ | *not described yet* |
| 35 | [`IsTopIndex.ne_zero_or_ne_zero`](35-IsTopIndex.ne_zero_or_ne_zero.md) | lemma | 715–727 | — | — | ⬜ | *not described yet* |
| 36 | [`isTopIndex_of_ne_zero`](36-isTopIndex_of_ne_zero.md) | lemma | 730–734 | — | — | ⬜ | *not described yet* |
| 37 | [`PairOccursInColumnsAt.of_le`](37-PairOccursInColumnsAt.of_le.md) | lemma | 737–749 | — | — | ⬜ | *not described yet* |
| 38 | [`pairOccursInColumnsAt_of_forall_mul_vecMul_eq`](38-pairOccursInColumnsAt_of_forall_mul_vecMul_eq.md) | lemma | 752–762 | — | — | ⬜ | *not described yet* |
| 39 | [`dotProduct_cons_zero_init`](39-dotProduct_cons_zero_init.md) | lemma | 765–776 | — | — | ⬜ | *not described yet* |
| 40 | [`pairOccursAt_succ`](40-pairOccursAt_succ.md) | lemma | 779–833 | — | — | ⬜ | *not described yet* |
| 41 | [`CharsAgree.pairOccursAt_mono`](41-CharsAgree.pairOccursAt_mono.md) | lemma | 836–842 | — | — | ⬜ | *not described yet* |
| 42 | [`CharsAgree.mul_star_eq_of_pairOccursAt`](42-CharsAgree.mul_star_eq_of_pairOccursAt.md) | lemma | 845–853 | — | — | ⬜ | *not described yet* |
| 43 | [Short theorems: `mul_star_eq_and_pairOccursAt_of_le`, `CharsAgree.mul_star_eq_of_isTopIndex`](43-mul_star_eq_and_pairOccursAt_of_le-and-1-more.md) | theorems | 856–872 | — | — | ⬜ | *not described yet* |
| 44 | [`CharsAgree.mul_star_ne_zero_of_isTopIndex`](44-CharsAgree.mul_star_ne_zero_of_isTopIndex.md) | lemma | 875–883 | — | — | ⬜ | *not described yet* |
| 45 | [`CharsAgree.exists_isTopIndex_apply_eq`](45-CharsAgree.exists_isTopIndex_apply_eq.md) | lemma | 886–903 | — | — | ⬜ | *not described yet* |
| 46 | [`mul_star_eq_and_ne_zero_and_exists_isTopIndex`](46-mul_star_eq_and_ne_zero_and_exists_isTopIndex.md) | lemma | 906–924 | — | — | ⬜ | *not described yet* |
| 47 | [Short theorems: `actionAt_reduction`, `actionAt_mul`, `eq_of_forall_actionAt_eq`, `reduceAboveM_star`](47-actionAt_reduction-and-3-more.md) | theorems | 927–971 | — | — | ⬜ | *not described yet* |
| 48 | [`exists_lift_reduceAboveM_eq`](48-exists_lift_reduceAboveM_eq.md) | lemma | 974–986 | — | — | ⬜ | *not described yet* |
| 49 | [`exists_eichler_mem_latticeStabilizer`](49-exists_eichler_mem_latticeStabilizer.md) | lemma | 989–1020 | — | — | ⬜ | *not described yet* |
| 50 | [`vecMul_frameImage_dotProduct_cons_init_eq_of_agrees`](50-vecMul_frameImage_dotProduct_cons_init_eq_of_agrees.md) | lemma | 1023–1093 | — | — | ⬜ | *not described yet* |
| 51 | [`pairOccursInColumnsAt_succ_of_agree`](51-pairOccursInColumnsAt_succ_of_agree.md) | lemma | 1096–1116 | — | — | ⬜ | *not described yet* |
| 52 | [`exists_pairOccursInColumnsAt_top_of_meetsAt`](52-exists_pairOccursInColumnsAt_top_of_meetsAt.md) | lemma | 1119–1137 | — | — | ⬜ | *not described yet* |
| 53 | [`meetNorm_le_genIndex_star`](53-meetNorm_le_genIndex_star.md) | lemma | 1140–1170 | — | — | ⬜ | *not described yet* |
| 54 | [`lastIndices`](54-lastIndices.md) | def | 1173–1177 | — | — | ⬜ | *not described yet* |
| 55 | [`reduceAboveM_det_eq_zero_of_meetsAt`](55-reduceAboveM_det_eq_zero_of_meetsAt.md) | lemma | 1180–1220 | — | — | ⬜ | *not described yet* |
| 56 | [`meetNorm_le_genIndex_det`](56-meetNorm_le_genIndex_det.md) | lemma | 1223–1262 | — | — | ⬜ | *not described yet* |
| 57 | [`le_genIndex_det_of_le_meetNorm`](57-le_genIndex_det_of_le_meetNorm.md) | lemma | 1265–1281 | — | — | ⬜ | *not described yet* |
| 58 | [`CharsAgree.exists_coords_ne_zero_of_common_vector`](58-CharsAgree.exists_coords_ne_zero_of_common_vector.md) | lemma | 1284–1314 | — | — | ⬜ | *not described yet* |
| 59 | [`CharsAgree.leadingMinor_ne_zero`](59-CharsAgree.leadingMinor_ne_zero.md) | lemma | 1317–1355 | — | — | ⬜ | *not described yet* |
| 60 | [`CharsAgree.exists_hasCellRank`](60-CharsAgree.exists_hasCellRank.md) | lemma | 1358–1381 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/QuotientMeasure/UnfoldingInStages.lean`](../../../../Lib/Adelic/QuotientMeasure/UnfoldingInStages.lean/README.md) · [`src/New/Spanning/Unfolding/AmplitudeSums.lean`](../AmplitudeSums.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/FillingData.lean`](../../Bessel/FillingData.lean/README.md) · [`src/New/Spanning/Frames/FixedLines.lean`](../../Frames/FixedLines.lean/README.md) · [`src/New/Spanning/RemainingTerms/LatticesOfCorank.lean`](../../RemainingTerms/LatticesOfCorank.lean/README.md) · [`src/New/Spanning/Unfolding/ReducedGroups.lean`](../ReducedGroups.lean/README.md) · [`src/New/Spanning/Unfolding/TermStructure.lean`](../TermStructure.lean/README.md) · [`src/New/UpperBound/Seesaw/GluedLevel.lean`](../../../UpperBound/Seesaw/GluedLevel.lean/README.md)
<!-- /frag:index -->
