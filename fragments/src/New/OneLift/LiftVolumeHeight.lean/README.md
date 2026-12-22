<!-- frag:readme file src/New/OneLift/LiftVolumeHeight.lean -->
# `src/New/OneLift/LiftVolumeHeight.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 828 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [LiftVolumeHeight.lean](../../../../../src/New/OneLift/LiftVolumeHeight.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`normDet_sq_mul_det_compression`](02-normDet_sq_mul_det_compression.md) | lemma | 51–72 | — | — | ⬜ | *not described yet* |
| 3 | [`norm_map_det_le_pow`](03-norm_map_det_le_pow.md) | lemma | 75–90 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `_root_.New.LevelPlaces.LevelForm.normSqAt_smul`, `_root_.New.LevelPlaces.LevelForm.normSqAt_nonneg`](04-_root_.New.LevelPlaces.LevelForm.normSqAt_smul-and-1-more.md) | theorems | 93–110 | — | — | ⬜ | *not described yet* |
| 5 | [`_root_.New.LevelPlaces.LevelForm.normSqAt_pos`](05-_root_.New.LevelPlaces.LevelForm.normSqAt_pos.md) | lemma | 113–128 | — | — | ⬜ | *not described yet* |
| 6 | [`_root_.New.DescentPair.exists_smul_mem_integralForms_maximal`](06-_root_.New.DescentPair.exists_smul_mem_integralForms_maximal.md) | lemma | 131–174 | — | — | ⬜ | *not described yet* |
| 7 | [`IsComparisonOperator`](07-IsComparisonOperator.md) | structure | 177–207 | — | — | ⬜ | *not described yet* |
| 8 | [`comparisonOp`](08-comparisonOp.md) | def | 210–216 | — | — | ⬜ | *not described yet* |
| 9 | [`heckeValueProd_div_eq`](09-heckeValueProd_div_eq.md) | lemma | 219–228 | — | — | ⬜ | *not described yet* |
| 10 | [`adjoint_glue_goodLift`](10-adjoint_glue_goodLift.md) | lemma | 231–238 | — | — | ⬜ | *not described yet* |
| 11 | [`inner_goodLift_comparisonOp`](11-inner_goodLift_comparisonOp.md) | lemma | 241–265 | — | — | ⬜ | *not described yet* |
| 12 | [`isOrthogonalToFalseLifts_comparisonOp`](12-isOrthogonalToFalseLifts_comparisonOp.md) | lemma | 268–285 | — | — | ⬜ | *not described yet* |
| 13 | [`TightFrameIndex`](13-TightFrameIndex.md) | abbrev | 288–298 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_frame_weightRep_eq_intCast`](14-exists_frame_weightRep_eq_intCast.md) | lemma | 301–362 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_tight_frame_formTuples`](15-exists_tight_frame_formTuples.md) | lemma | 365–409 | — | — | ⬜ | *not described yet* |
| 16 | [`comparisonOp_eq_sum`](16-comparisonOp_eq_sum.md) | lemma | 412–425 | — | — | ⬜ | *not described yet* |
| 17 | [`comparisonOp_mem_integralForms`](17-comparisonOp_mem_integralForms.md) | lemma | 428–461 | — | — | ⬜ | *not described yet* |
| 18 | [`card_prod_mul_card_tightFrameIndex_mul_sq_le`](18-card_prod_mul_card_tightFrameIndex_mul_sq_le.md) | lemma | 464–507 | — | — | ⬜ | *not described yet* |
| 19 | [`normSqAt_comparisonOp_le`](19-normSqAt_comparisonOp_le.md) | lemma | 510–574 | — | — | ⬜ | *not described yet* |
| 20 | [`isComparisonOperator_comparisonOp`](20-isComparisonOperator_comparisonOp.md) | theorem | 577–611 | — | — | ⬜ | *not described yet* |
| 21 | [`finrank_range_goodLift`](21-finrank_range_goodLift.md) | lemma | 614–618 | — | — | ⬜ | *not described yet* |
| 22 | [`range_goodLift_le_range_inf_ker`](22-range_goodLift_le_range_inf_ker.md) | lemma | 621–631 | — | — | ⬜ | *not described yet* |
| 23 | [`normSqAt_starProjection_range_goodLift_le`](23-normSqAt_starProjection_range_goodLift_le.md) | lemma | 634–643 | — | — | ⬜ | *not described yet* |
| 24 | [`liftCompression`](24-liftCompression.md) | def | 646–652 | — | — | ⬜ | *not described yet* |
| 25 | [`IsComparisonOperator.exists_normDet_sq_mul_det_eq`](25-IsComparisonOperator.exists_normDet_sq_mul_det_eq.md) | lemma | 655–682 | — | — | ⬜ | *not described yet* |
| 26 | [`IsComparisonOperator.norm_padic_det_liftCompression_le`](26-IsComparisonOperator.norm_padic_det_liftCompression_le.md) | lemma | 685–729 | — | — | ⬜ | *not described yet* |
| 27 | [`IsComparisonOperator.norm_map_det_liftCompression_le`](27-IsComparisonOperator.norm_map_det_liftCompression_le.md) | lemma | 732–758 | — | — | ⬜ | *not described yet* |
| 28 | [`mFoldTwist_one_pow`](28-mFoldTwist_one_pow.md) | lemma | 761–765 | — | — | ⬜ | *not described yet* |
| 29 | [`heightLe_liftDeterminant_ratio`](29-heightLe_liftDeterminant_ratio.md) | lemma | 768–828 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/OneLift/ComparisonOperator/GluingMaps.lean`](../ComparisonOperator/GluingMaps.lean/README.md) · [`src/New/OneLift/HeckeValues/TwistedValueHeights.lean`](../HeckeValues/TwistedValueHeights.lean/README.md)

**Used by files:** [`src/New/Determinant/Twist/LongForms.lean`](../../Determinant/Twist/LongForms.lean/README.md)
<!-- /frag:index -->
