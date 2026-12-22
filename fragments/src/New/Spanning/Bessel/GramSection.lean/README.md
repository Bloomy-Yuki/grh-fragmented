<!-- frag:readme file src/New/Spanning/Bessel/GramSection.lean -->
# `src/New/Spanning/Bessel/GramSection.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 759 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [GramSection.lean](../../../../../../src/New/Spanning/Bessel/GramSection.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `invCorner`, `_root_.New.Shape.openCell`, `oneSubNormSqInvCorner`](02-invCorner-and-2-more.md) | definitions | 56–68 | — | — | ⬜ | *not described yet* |
| 3 | [`IsBoundedInCell`](03-IsBoundedInCell.md) | structure | 71–81 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `diagLast`, `sectionCoeff`, `sectionFrame`, `sectionMatrix`](04-diagLast-and-3-more.md) | definitions | 84–117 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `mem_openCell`, `invCorner_conjTranspose`, `conjTranspose_mem_openCell_iff`](05-mem_openCell-and-2-more.md) | theorems | 120–130 | — | — | ⬜ | *not described yet* |
| 6 | [`gramDiscReal_eq_norm_det_sq_mul`](06-gramDiscReal_eq_norm_det_sq_mul.md) | lemma | 133–142 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `mem_openCell_iff`, `continuous_gramDiscReal`, `isOpen_openCell`, `oneSubNormSqInvCorner_pos`, `sqrt_eq_sqrt_oneSubNormSqInvCorner`, `one_sub_invCorner_mul_mem_slitPlane`, `differentiable_diagLast_apply`](07-mem_openCell_iff-and-6-more.md) | theorems | 145–196 | — | — | ⬜ | *not described yet* |
| 8 | [`differentiableAt_sectionMatrix_uncurry`](08-differentiableAt_sectionMatrix_uncurry.md) | lemma | 199–215 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `differentiableAt_sectionMatrix`, `norm_complex_sqrt_eq_sqrt_norm`, `norm_diagLast_le`](09-differentiableAt_sectionMatrix-and-2-more.md) | theorems | 218–235 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_sectionCoeff_le`](10-norm_sectionCoeff_le.md) | lemma | 238–257 | — | — | ⬜ | *not described yet* |
| 11 | [`norm_sqrt_one_sub_invCorner_mul_le`](11-norm_sqrt_one_sub_invCorner_mul_le.md) | lemma | 260–266 | — | — | ⬜ | *not described yet* |
| 12 | [`norm_inv_sqrt_one_sub_invCorner_mul_le`](12-norm_inv_sqrt_one_sub_invCorner_mul_le.md) | lemma | 269–278 | — | — | ⬜ | *not described yet* |
| 13 | [`norm_sectionMatrix_le_pow`](13-norm_sectionMatrix_le_pow.md) | lemma | 281–313 | — | — | ⬜ | *not described yet* |
| 14 | [`IsBoundedInCell.norm_sectionMatrix_le_pow`](14-IsBoundedInCell.norm_sectionMatrix_le_pow.md) | lemma | 316–323 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_fderiv_sectionMatrix_le`](15-norm_fderiv_sectionMatrix_le.md) | lemma | 326–353 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_sectionMatrix_le_and_norm_fderiv_le`](16-norm_sectionMatrix_le_and_norm_fderiv_le.md) | lemma | 356–366 | — | — | ⬜ | *not described yet* |
| 17 | [`IsBoundedInCell.isUnit_det_and_norm_inv_le`](17-IsBoundedInCell.isUnit_det_and_norm_inv_le.md) | lemma | 369–399 | — | — | ⬜ | *not described yet* |
| 18 | [`IsBoundedInCell.inv_sq_le_oneSubNormSqInvCorner`](18-IsBoundedInCell.inv_sq_le_oneSubNormSqInvCorner.md) | lemma | 402–408 | — | — | ⬜ | *not described yet* |
| 19 | [`IsBoundedInCell.mul_oneSubNormSqInvCorner_le`](19-IsBoundedInCell.mul_oneSubNormSqInvCorner_le.md) | lemma | 411–430 | — | — | ⬜ | *not described yet* |
| 20 | [`IsBoundedInCell.of_mem_ball`](20-IsBoundedInCell.of_mem_ball.md) | lemma | 433–452 | — | — | ⬜ | *not described yet* |
| 21 | [`IsBoundedInCell.gramDiscReal_div_two_le`](21-IsBoundedInCell.gramDiscReal_div_two_le.md) | lemma | 455–493 | — | — | ⬜ | *not described yet* |
| 22 | [`IsBoundedInCell.norm_sectionMatrix_le`](22-IsBoundedInCell.norm_sectionMatrix_le.md) | theorem | 496–514 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `sectionMatrix_mul_frameCols`, `conjTranspose_inclMatrix_mul_mul_inclMatrix`, `frameCols_gram_frameCols`, `frameCols_gram_dualFrameCols`](23-sectionMatrix_mul_frameCols-and-3-more.md) | theorems | 517–554 | — | — | ⬜ | *not described yet* |
| 24 | [`frameCols_gram_sectionMatrix`](24-frameCols_gram_sectionMatrix.md) | theorem | 557–572 | — | — | ⬜ | *not described yet* |
| 25 | [`conjTranspose_actOnCols_mul_mul`](25-conjTranspose_actOnCols_mul_mul.md) | theorem | 575–583 | — | — | ⬜ | *not described yet* |
| 26 | [`sectionMatrix_isometry`](26-sectionMatrix_isometry.md) | theorem | 586–633 | — | — | ⬜ | *not described yet* |
| 27 | [`gramSection`](27-gramSection.md) | def | 636–643 | — | — | ⬜ | *not described yet* |
| 28 | [`measurable_gramSection`](28-measurable_gramSection.md) | theorem | 646–660 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `coe_gramSection`, `gramSection_eventuallyEq`, `realFrameGram_eq_conjTranspose_mul`, `realFrameGram_gramSection`](29-coe_gramSection-and-3-more.md) | theorems | 663–692 | — | — | ⬜ | *not described yet* |
| 30 | [`conjTranspose_framePair_mul_mul`](30-conjTranspose_framePair_mul_mul.md) | lemma | 695–715 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_eq_mul_gramSection_mul`](31-exists_eq_mul_gramSection_mul.md) | lemma | 718–759 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../../../Lib/General/Analysis/HolomorphicIntegrals.lean/README.md) · [`src/New/Spanning/Bessel/Basic.lean`](../Basic.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/MeanValue.lean`](../MeanValue.lean/README.md)
<!-- /frag:index -->
