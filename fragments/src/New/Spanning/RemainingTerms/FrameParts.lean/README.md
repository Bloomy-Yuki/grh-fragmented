<!-- frag:readme file src/New/Spanning/RemainingTerms/FrameParts.lean -->
# `src/New/Spanning/RemainingTerms/FrameParts.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 744 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [FrameParts.lean](../../../../../../src/New/Spanning/RemainingTerms/FrameParts.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `finAdeleMatrix_mul`, `finAdeleMatrix_add`](02-finAdeleMatrix_mul-and-1-more.md) | theorems | 45–54 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_mul_eq_of_finAdeleMatrix_mul_eq`](03-exists_mul_eq_of_finAdeleMatrix_mul_eq.md) | lemma | 57–98 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `exists_isIntMatrix_mul_eq_of_col_mem`, `colLattice_smul`, `injective_restrictScalars_mulVecLin`](04-exists_isIntMatrix_mul_eq_of_col_mem-and-2-more.md) | theorems | 101–121 | — | — | ⬜ | *not described yet* |
| 5 | [`isIntMatrix_mul_finAdeleMatrix_inv_smul`](05-isIntMatrix_mul_finAdeleMatrix_inv_smul.md) | lemma | 124–140 | — | — | ⬜ | *not described yet* |
| 6 | [`submoduleIndex_colLattice_mul`](06-submoduleIndex_colLattice_mul.md) | lemma | 143–159 | — | — | ⬜ | *not described yet* |
| 7 | [`submoduleIndex_colLattice_gram_transpose`](07-submoduleIndex_colLattice_gram_transpose.md) | lemma | 162–184 | — | — | ⬜ | *not described yet* |
| 8 | [`coe_mem_saturatedLattice`](08-coe_mem_saturatedLattice.md) | lemma | 187–215 | — | — | ⬜ | *not described yet* |
| 9 | [`submoduleIndex_smul_saturatedLattice`](09-submoduleIndex_smul_saturatedLattice.md) | lemma | 218–242 | — | — | ⬜ | *not described yet* |
| 10 | [`framePartX₀`](10-framePartX0.md) | def | 245–249 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `frameProducts_castSucc_apply`, `frameProducts_top_apply`](11-frameProducts_castSucc_apply-and-1-more.md) | theorems | 252–265 | — | — | ⬜ | *not described yet* |
| 12 | [`apply_inr_besselFrame_eq`](12-apply_inr_besselFrame_eq.md) | lemma | 268–277 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_framePartX₀_mul_eq_sub_smul`](13-exists_framePartX0_mul_eq_sub_smul.md) | lemma | 280–315 | — | — | ⬜ | *not described yet* |
| 14 | [`frameMiddle_translateByClassReps`](14-frameMiddle_translateByClassReps.md) | lemma | 318–327 | — | — | ⬜ | *not described yet* |
| 15 | [`frameMiddle_translateByClassReps_mul_classCoordX₀`](15-frameMiddle_translateByClassReps_mul_classCoordX0.md) | lemma | 330–355 | — | — | ⬜ | *not described yet* |
| 16 | [`col_framePartX₀_sub_mem`](16-col_framePartX0_sub_mem.md) | lemma | 358–378 | — | — | ⬜ | *not described yet* |
| 17 | [`IsLift`](17-IsLift.md) | structure | 381–392 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_isLift`](18-exists_isLift.md) | lemma | 395–426 | — | — | ⬜ | *not described yet* |
| 19 | [`submoduleIndex_gram_eq_discriminant_sq`](19-submoduleIndex_gram_eq_discriminant_sq.md) | lemma | 429–442 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_conjTranspose_mul_eq_of_row_mem`](20-exists_conjTranspose_mul_eq_of_row_mem.md) | lemma | 445–484 | — | — | ⬜ | *not described yet* |
| 21 | [`IsLift.exists_conjTranspose_framePartX₀_mul_eq_neg`](21-IsLift.exists_conjTranspose_framePartX0_mul_eq_neg.md) | lemma | 487–521 | — | — | ⬜ | *not described yet* |
| 22 | [`complementLattice`](22-complementLattice.md) | def | 524–530 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `coe_mem_complementLattice`, `submoduleIndex_smul_complementLattice`](23-coe_mem_complementLattice-and-1-more.md) | theorems | 533–550 | — | — | ⬜ | *not described yet* |
| 24 | [`HasCellRank.sum_norm_sq_sub_mul_inv_lt_one`](24-HasCellRank.sum_norm_sq_sub_mul_inv_lt_one.md) | lemma | 553–591 | — | — | ⬜ | *not described yet* |
| 25 | [`HasCellRank.exists_framePartX₀_sub_eq`](25-HasCellRank.exists_framePartX0_sub_eq.md) | lemma | 594–639 | — | — | ⬜ | *not described yet* |
| 26 | [`HasCellRank.exists_framePartX₀_mul_eq_of_sub_mem`](26-HasCellRank.exists_framePartX0_mul_eq_of_sub_mem.md) | lemma | 642–665 | — | — | ⬜ | *not described yet* |
| 27 | [`genIndex_algebraMap_le_pow_of_norm_sq_le`](27-genIndex_algebraMap_le_pow_of_norm_sq_le.md) | lemma | 668–679 | — | — | ⬜ | *not described yet* |
| 28 | [`IsNear.genIndex_M_mul_leadingMinor_le`](28-IsNear.genIndex_M_mul_leadingMinor_le.md) | lemma | 682–703 | — | — | ⬜ | *not described yet* |
| 29 | [`frameModulus_mem_integralAdeles_of_isIntegral`](29-frameModulus_mem_integralAdeles_of_isIntegral.md) | lemma | 706–716 | — | — | ⬜ | *not described yet* |
| 30 | [`IsNear.genIndex_frameModulus_le`](30-IsNear.genIndex_frameModulus_le.md) | lemma | 719–744 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/Data.lean`](../Data.lean/README.md) · [`src/New/Spanning/RemainingTerms/FrameCount.lean`](../FrameCount.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/FramesOverLattice.lean`](../FramesOverLattice.lean/README.md) · [`src/New/Spanning/RemainingTerms/SchurOrbit.lean`](../SchurOrbit.lean/README.md)
<!-- /frag:index -->
