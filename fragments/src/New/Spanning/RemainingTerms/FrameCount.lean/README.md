<!-- frag:readme file src/New/Spanning/RemainingTerms/FrameCount.lean -->
# `src/New/Spanning/RemainingTerms/FrameCount.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 786 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [FrameCount.lean](../../../../../../src/New/Spanning/RemainingTerms/FrameCount.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`HasCellRank.mulVec_eStar_eq_zero_and_sum_indexX₀_le`](02-HasCellRank.mulVec_eStar_eq_zero_and_sum_indexX0_le.md) | lemma | 58–92 | — | — | ⬜ | *not described yet* |
| 3 | [`col_eq_zero_of_norm_lt_one`](03-col_eq_zero_of_norm_lt_one.md) | lemma | 95–120 | — | — | ⬜ | *not described yet* |
| 4 | [`IsNearTermAt.eq_of_frameImage_eq`](04-IsNearTermAt.eq_of_frameImage_eq.md) | lemma | 123–157 | — | — | ⬜ | *not described yet* |
| 5 | [`norm_adjugate_le`](05-norm_adjugate_le.md) | lemma | 160–185 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_adjugate_le_pow`](06-norm_adjugate_le_pow.md) | lemma | 188–199 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_coeff_le_norm_sum_frameVector`](07-norm_coeff_le_norm_sum_frameVector.md) | lemma | 202–250 | — | — | ⬜ | *not described yet* |
| 8 | [`sum_smul_frameVector_eq`](08-sum_smul_frameVector_eq.md) | lemma | 253–275 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_basisScale_besselFrame_le`](09-norm_basisScale_besselFrame_le.md) | lemma | 278–293 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_sum_div_basisScale_smul_frameVector_le`](10-norm_sum_div_basisScale_smul_frameVector_le.md) | lemma | 296–321 | — | — | ⬜ | *not described yet* |
| 11 | [`IsNear.norm_adjugate_paddedLeading_le`](11-IsNear.norm_adjugate_paddedLeading_le.md) | lemma | 324–343 | — | — | ⬜ | *not described yet* |
| 12 | [`sharedVectors`](12-sharedVectors.md) | def | 346–356 | — | — | ⬜ | *not described yet* |
| 13 | [`HasCellRank.exists_frameImage_one_mulVec_eq`](13-HasCellRank.exists_frameImage_one_mulVec_eq.md) | lemma | 359–377 | — | — | ⬜ | *not described yet* |
| 14 | [`frameProducts_mul_of_mem_besselU0`](14-frameProducts_mul_of_mem_besselU0.md) | lemma | 380–389 | — | — | ⬜ | *not described yet* |
| 15 | [`HasCellRank.sharedVectors_mul_of_mem_besselU0`](15-HasCellRank.sharedVectors_mul_of_mem_besselU0.md) | lemma | 392–413 | — | — | ⬜ | *not described yet* |
| 16 | [`HasCellRank.norm_sharedVectors_le`](16-HasCellRank.norm_sharedVectors_le.md) | lemma | 416–474 | — | — | ⬜ | *not described yet* |
| 17 | [`skewSolution`](17-skewSolution.md) | def | 477–501 | — | — | ⬜ | *not described yet* |
| 18 | [`conjTranspose_skewSolution`](18-conjTranspose_skewSolution.md) | lemma | 504–513 | — | — | ⬜ | *not described yet* |
| 19 | [`skewSolution_mul`](19-skewSolution_mul.md) | lemma | 516–524 | — | — | ⬜ | *not described yet* |
| 20 | [`isIntMatrix_skewSolution`](20-isIntMatrix_skewSolution.md) | lemma | 527–538 | — | — | ⬜ | *not described yet* |
| 21 | [`frameModulus`](21-frameModulus.md) | def | 541–547 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `isStarStable_comap_Ô`, `frameModulus_ne_zero`, `isIntMatrix_paddedLeading`](22-isStarStable_comap_O-and-2-more.md) | theorems | 550–572 | — | — | ⬜ | *not described yet* |
| 23 | [`mul_paddedLeading_eq_submatrix_mul_isotropicRows`](23-mul_paddedLeading_eq_submatrix_mul_isotropicRows.md) | lemma | 575–587 | — | — | ⬜ | *not described yet* |
| 24 | [`mul_adjugate_mul_isotropicRows`](24-mul_adjugate_mul_isotropicRows.md) | lemma | 590–601 | — | — | ⬜ | *not described yet* |
| 25 | [`mulVec_adjugate_top_eq_zero`](25-mulVec_adjugate_top_eq_zero.md) | lemma | 604–635 | — | — | ⬜ | *not described yet* |
| 26 | [`inclMatrix_conjTranspose_mul_frameImage`](26-inclMatrix_conjTranspose_mul_frameImage.md) | lemma | 638–644 | — | — | ⬜ | *not described yet* |
| 27 | [`conjTranspose_mul_isotropicRows_eq_neg`](27-conjTranspose_mul_isotropicRows_eq_neg.md) | lemma | 647–673 | — | — | ⬜ | *not described yet* |
| 28 | [`frameImage_sub_mul_adjugate_apply_eq_zero`](28-frameImage_sub_mul_adjugate_apply_eq_zero.md) | lemma | 676–690 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_frameImage_mul_eq_add_fromRows`](29-exists_frameImage_mul_eq_add_fromRows.md) | lemma | 693–717 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_mem_classUnipotent₀_frameImage_mul_eq`](30-exists_mem_classUnipotent0_frameImage_mul_eq.md) | lemma | 720–786 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/Basic.lean`](../../../../Lib/GLn/SchurModule/Basic.lean/README.md) · [`src/New/Spanning/Unfolding/ReducedPoints.lean`](../../Unfolding/ReducedPoints.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/ColumnLattice.lean`](../ColumnLattice.lean/README.md) · [`src/New/Spanning/RemainingTerms/FrameParts.lean`](../FrameParts.lean/README.md)
<!-- /frag:index -->
