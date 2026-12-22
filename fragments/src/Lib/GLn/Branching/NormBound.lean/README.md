<!-- frag:readme file src/Lib/GLn/Branching/NormBound.lean -->
# `src/Lib/GLn/Branching/NormBound.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 760 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [NormBound.lean](../../../../../../src/Lib/GLn/Branching/NormBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`newRowOrder`](02-newRowOrder.md) | def | 65–75 | — | — | ⬜ | *not described yet* |
| 3 | [`branchVector`](03-branchVector.md) | def | 78–82 | — | — | ⬜ | *not described yet* |
| 4 | [`rowSubst_branchVector`](04-rowSubst_branchVector.md) | lemma | 85–108 | — | — | ⬜ | *not described yet* |
| 5 | [`weylKernel_permArray_eq_prod_minor`](05-weylKernel_permArray_eq_prod_minor.md) | lemma | 111–130 | — | — | ⬜ | *not described yet* |
| 6 | [`rowSubst_permMatrix_minor`](06-rowSubst_permMatrix_minor.md) | lemma | 133–142 | — | — | ⬜ | *not described yet* |
| 7 | [`frontPermutation`](07-frontPermutation.md) | def | 145–148 | — | — | ⬜ | *not described yet* |
| 8 | [`frontPermutation_val`](08-frontPermutation_val.md) | lemma | 151–161 | — | — | ⬜ | *not described yet* |
| 9 | [`finRotate_val`](09-finRotate_val.md) | lemma | 164–168 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `frontRenaming`, `extremalRows`](10-frontRenaming-and-1-more.md) | definitions | 171–182 | — | — | ⬜ | *not described yet* |
| 11 | [`weylKernel_mul_weylKernel_eq_prod_minor`](11-weylKernel_mul_weylKernel_eq_prod_minor.md) | lemma | 185–211 | — | — | ⬜ | *not described yet* |
| 12 | [`extremalFilling`](12-extremalFilling.md) | def | 214–221 | — | — | ⬜ | *not described yet* |
| 13 | [`leadingWedge_extremalFilling`](13-leadingWedge_extremalFilling.md) | lemma | 224–245 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_minor_extremalRows_eq_smul`](14-exists_minor_extremalRows_eq_smul.md) | lemma | 248–283 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_smul_rowSubst_extremalFilling`](15-exists_smul_rowSubst_extremalFilling.md) | lemma | 286–316 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_smul_weylKernel_mul_eq_toPoly`](16-exists_smul_weylKernel_mul_eq_toPoly.md) | lemma | 319–380 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `leadingMinorAlong`, `branchRows`](17-leadingMinorAlong-and-1-more.md) | definitions | 383–416 | — | — | ⬜ | *not described yet* |
| 18 | [`branchVector_eq_prod_tableauPoly`](18-branchVector_eq_prod_tableauPoly.md) | lemma | 419–424 | — | — | ⬜ | *not described yet* |
| 19 | [`extendedTensor`](19-extendedTensor.md) | def | 427–435 | — | — | ⬜ | *not described yet* |
| 20 | [`newRowOrder_symm_of_val_eq_succAbove`](20-newRowOrder_symm_of_val_eq_succAbove.md) | lemma | 438–449 | — | — | ⬜ | *not described yet* |
| 21 | [`leadingMinorAlong_newRowOrder_zero`](21-leadingMinorAlong_newRowOrder_zero.md) | lemma | 452–467 | — | — | ⬜ | *not described yet* |
| 22 | [`leadingMinorAlong_newRowOrder_top`](22-leadingMinorAlong_newRowOrder_top.md) | lemma | 470–481 | — | — | ⬜ | *not described yet* |
| 23 | [`prod_det_blockScalar_branchRows`](23-prod_det_blockScalar_branchRows.md) | lemma | 484–536 | — | — | ⬜ | *not described yet* |
| 24 | [`extendedTensor_dotProduct`](24-extendedTensor_dotProduct.md) | lemma | 539–567 | — | — | ⬜ | *not described yet* |
| 25 | [`weylEval_dotProduct_weylGram_mulVec_weylEval`](25-weylEval_dotProduct_weylGram_mulVec_weylEval.md) | lemma | 570–581 | — | — | ⬜ | *not described yet* |
| 26 | [`det_mul_dotProduct_mulVec_eq_extendedTensor`](26-det_mul_dotProduct_mulVec_eq_extendedTensor.md) | lemma | 584–631 | — | — | ⬜ | *not described yet* |
| 27 | [`span_weylEval_eq_top`](27-span_weylEval_eq_top.md) | lemma | 634–648 | — | — | ⬜ | *not described yet* |
| 28 | [`star_extendedTensor`](28-star_extendedTensor.md) | lemma | 651–661 | — | — | ⬜ | *not described yet* |
| 29 | [`re_dotProduct_mulVec_le_of_forall_dotProduct_eq`](29-re_dotProduct_mulVec_le_of_forall_dotProduct_eq.md) | lemma | 664–692 | — | — | ⬜ | *not described yet* |
| 30 | [`weylNormSq_mulVec_le_of_equivariant`](30-weylNormSq_mulVec_le_of_equivariant.md) | lemma | 695–760 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/LeadingRows.lean`](../../SchurModule/LeadingRows.lean/README.md)

**Used by files:** [`src/Lib/GLn/Branching/IntegralMap.lean`](../IntegralMap.lean/README.md)
<!-- /frag:index -->
