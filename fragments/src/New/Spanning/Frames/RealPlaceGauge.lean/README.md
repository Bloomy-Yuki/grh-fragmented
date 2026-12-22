<!-- frag:readme file src/New/Spanning/Frames/RealPlaceGauge.lean -->
# `src/New/Spanning/Frames/RealPlaceGauge.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1429 · **Fragments:** 54 · **Reviewed:** 0/54 · **Source:** [RealPlaceGauge.lean](../../../../../../src/New/Spanning/Frames/RealPlaceGauge.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–78 | — | — | ⬜ | *not described yet* |
| 2 | [`dualColumnGaussian`](02-dualColumnGaussian.md) | abbrev | 81–88 | — | — | ⬜ | *not described yet* |
| 3 | [`heisenbergElem_mulVec_single_eStar`](03-heisenbergElem_mulVec_single_eStar.md) | lemma | 91–101 | — | — | ⬜ | *not described yet* |
| 4 | [`heisenbergElem_mulVec_single_eStar_of_lt`](04-heisenbergElem_mulVec_single_eStar_of_lt.md) | lemma | 104–111 | — | — | ⬜ | *not described yet* |
| 5 | [`dualColumnGaussian_succ_mul_heisenbergElem`](05-dualColumnGaussian_succ_mul_heisenbergElem.md) | lemma | 114–156 | — | — | ⬜ | *not described yet* |
| 6 | [`lintegral_heisenbergMeasure_complex`](06-lintegral_heisenbergMeasure_complex.md) | lemma | 159–169 | — | — | ⬜ | *not described yet* |
| 7 | [`lintegral_dualColumnGaussian_ascConv`](07-lintegral_dualColumnGaussian_ascConv.md) | lemma | 172–200 | — | — | ⬜ | *not described yet* |
| 8 | [`dualColumnGaussian_inv`](08-dualColumnGaussian_inv.md) | lemma | 203–222 | — | — | ⬜ | *not described yet* |
| 9 | [`lintegral_dualColumnGaussian_inv_besselHaar`](09-lintegral_dualColumnGaussian_inv_besselHaar.md) | lemma | 225–243 | — | — | ⬜ | *not described yet* |
| 10 | [`ascConv_heisenbergMeasure_eq_besselHaar`](10-ascConv_heisenbergMeasure_eq_besselHaar.md) | lemma | 246–284 | — | — | ⬜ | *not described yet* |
| 11 | [`RealPlaceSizes`](11-RealPlaceSizes.md) | structure | 287–321 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `norm_apply_le_one_of_sq_add_sq_lt_one`, `map_embedH_mconv_dirac`](12-norm_apply_le_one_of_sq_add_sq_lt_one-and-1-more.md) | theorems | 324–342 | — | — | ⬜ | *not described yet* |
| 13 | [`RealPlaceSizes.complexData`](13-RealPlaceSizes.complexData.md) | def | 345–382 | — | — | ⬜ | *not described yet* |
| 14 | [`RealPlaceSizes.haarRatio`](14-RealPlaceSizes.haarRatio.md) | def | 385–388 | — | — | ⬜ | *not described yet* |
| 15 | [`RealPlaceSizes.leGramFibre_mconv_floorMeasure`](15-RealPlaceSizes.leGramFibre_mconv_floorMeasure.md) | lemma | 391–416 | — | — | ⬜ | *not described yet* |
| 16 | [`apply_of_mem_floorUnipotent`](16-apply_of_mem_floorUnipotent.md) | lemma | 419–436 | — | — | ⬜ | *not described yet* |
| 17 | [`RealPlaceSizes.leGramFibre_partialGroupMeasure`](17-RealPlaceSizes.leGramFibre_partialGroupMeasure.md) | lemma | 439–481 | — | — | ⬜ | *not described yet* |
| 18 | [`RealPlaceSizes.inv_groupMeasure_le`](18-RealPlaceSizes.inv_groupMeasure_le.md) | lemma | 484–519 | — | — | ⬜ | *not described yet* |
| 19 | [`RealPlaceSizes.groupMeasure_eq_haarRatio_smul`](19-RealPlaceSizes.groupMeasure_eq_haarRatio_smul.md) | lemma | 522–526 | — | — | ⬜ | *not described yet* |
| 20 | [`RealPlaceSizes.haarRatio_le`](20-RealPlaceSizes.haarRatio_le.md) | lemma | 529–547 | — | — | ⬜ | *not described yet* |
| 21 | [`RealPlaceSizes.lintegral_quotientMeasureFrom_eq_haarRatio_mul`](21-RealPlaceSizes.lintegral_quotientMeasureFrom_eq_haarRatio_mu.md) | lemma | 550–583 | — | — | ⬜ | *not described yet* |
| 22 | [`RealPlaceSizes.haarRatio_ne_zero_and_groupMeasure_eq_smul`](22-RealPlaceSizes.haarRatio_ne_zero_and_groupMeasure_eq_smul.md) | lemma | 586–614 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : hF.complexData.groupMeasure.IsHaarMeasure`](23-instance-hF.complexData.groupMeasure.IsHaarMeasure.md) | instance | 617–619 | — | — | ⬜ | *not described yet* |
| 24 | [`volume_closedBall_pi_complex`](24-volume_closedBall_pi_complex.md) | lemma | 622–634 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_unitary_mul_submatrix_eq_zero`](25-exists_unitary_mul_submatrix_eq_zero.md) | lemma | 637–656 | — | — | ⬜ | *not described yet* |
| 26 | [`measurePreserving_normSq_prod_compl`](26-measurePreserving_normSq_prod_compl.md) | lemma | 659–679 | — | — | ⬜ | *not described yet* |
| 27 | [`norm_unitary_conjTranspose_mulVec_le`](27-norm_unitary_conjTranspose_mulVec_le.md) | lemma | 682–691 | — | — | ⬜ | *not described yet* |
| 28 | [`setLIntegral_inv_pow_sphereDensity_le`](28-setLIntegral_inv_pow_sphereDensity_le.md) | lemma | 694–721 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_orthonormal_ker_lintegral_le`](29-exists_orthonormal_ker_lintegral_le.md) | lemma | 724–804 | — | — | ⬜ | *not described yet* |
| 30 | [`RealPlaceSizes.four_le`](30-RealPlaceSizes.four_le.md) | lemma | 807–810 | — | — | ⬜ | *not described yet* |
| 31 | [`RealPlaceSizes.norm_sq_mulVec_of_fixed`](31-RealPlaceSizes.norm_sq_mulVec_of_fixed.md) | lemma | 813–833 | — | — | ⬜ | *not described yet* |
| 32 | [`RealPlaceSizes.norm_le_of_mem_productDifferences`](32-RealPlaceSizes.norm_le_of_mem_productDifferences.md) | lemma | 836–852 | — | — | ⬜ | *not described yet* |
| 33 | [`RealPlaceSizes.closedBall_subset_image_commonVectors`](33-RealPlaceSizes.closedBall_subset_image_commonVectors.md) | lemma | 855–901 | — | — | ⬜ | *not described yet* |
| 34 | [`volume_closedBall_eq_ofReal_pi_mul_sq`](34-volume_closedBall_eq_ofReal_pi_mul_sq.md) | lemma | 904–908 | — | — | ⬜ | *not described yet* |
| 35 | [`inv_volume_le_of_closedBall_subset`](35-inv_volume_le_of_closedBall_subset.md) | lemma | 911–922 | — | — | ⬜ | *not described yet* |
| 36 | [`volume_le_of_subset_closedBall`](36-volume_le_of_subset_closedBall.md) | lemma | 925–939 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `J₁_mulVec_eq_self_of_apply_eq`, `RealPlaceSizes.card_freeIndex_complexData`](37-J1_mulVec_eq_self_of_apply_eq-and-1-more.md) | theorems | 942–958 | — | — | ⬜ | *not described yet* |
| 38 | [`RealPlaceSizes.card_freeIndex_complexData_le`](38-RealPlaceSizes.card_freeIndex_complexData_le.md) | lemma | 961–970 | — | — | ⬜ | *not described yet* |
| 39 | [`RealPlaceSizes.exists_rank_le_and_fixed_of_mulVec_eq_zero`](39-RealPlaceSizes.exists_rank_le_and_fixed_of_mulVec_eq_zero.md) | lemma | 973–1009 | — | — | ⬜ | *not described yet* |
| 40 | [`RealPlaceSizes.exists_orthonormal_mul_eq_zero_and_fixed`](40-RealPlaceSizes.exists_orthonormal_mul_eq_zero_and_fixed.md) | theorem | 1012–1052 | — | — | ⬜ | *not described yet* |
| 41 | [`RealPlaceSizes.exists_isCommonBound`](41-RealPlaceSizes.exists_isCommonBound.md) | lemma | 1055–1119 | — | — | ⬜ | *not described yet* |
| 42 | [`norm_toLp_sq_le`](42-norm_toLp_sq_le.md) | lemma | 1122–1130 | — | — | ⬜ | *not described yet* |
| 43 | [`RealPlaceSizes.smul_mem_closePairs`](43-RealPlaceSizes.smul_mem_closePairs.md) | lemma | 1133–1155 | — | — | ⬜ | *not described yet* |
| 44 | [`RealPlaceSizes.gauge`](44-RealPlaceSizes.gauge.md) | def | 1158–1239 | — | — | ⬜ | *not described yet* |
| 45 | [Short theorems: `RealPlaceSizes.mem_gauge_ofSize_iff`, `RealPlaceSizes.norm_leadingMinor_le_of_isNear`](45-RealPlaceSizes.mem_gauge_ofSize_iff-and-1-more.md) | theorems | 1242–1259 | — | — | ⬜ | *not described yet* |
| 46 | [Short definitions: `lengthAt`, `inducedLength`, `realDepth`](46-lengthAt-and-2-more.md) | definitions | 1262–1279 | — | — | ⬜ | *not described yet* |
| 47 | [Short theorems: `lengthAt_nonneg`, `lengthAt_smul`, `inducedLength_nonneg`, `realDepth_nonneg`](47-lengthAt_nonneg-and-3-more.md) | theorems | 1282–1296 | — | — | ⬜ | *not described yet* |
| 48 | [`inducedLength_sq_lt_iff`](48-inducedLength_sq_lt_iff.md) | lemma | 1299–1307 | — | — | ⬜ | *not described yet* |
| 49 | [`realDepth_lt_iff`](49-realDepth_lt_iff.md) | lemma | 1310–1342 | — | — | ⬜ | *not described yet* |
| 50 | [`RealPlaceSizes.mem_stableProducts_iff`](50-RealPlaceSizes.mem_stableProducts_iff.md) | lemma | 1345–1355 | — | — | ⬜ | *not described yet* |
| 51 | [`RealPlaceSizes.stableProducts_eq`](51-RealPlaceSizes.stableProducts_eq.md) | lemma | 1358–1379 | — | — | ⬜ | *not described yet* |
| 52 | [`RealPlaceSizes.depth_eq`](52-RealPlaceSizes.depth_eq.md) | lemma | 1382–1398 | — | — | ⬜ | *not described yet* |
| 53 | [`RealPlaceSizes.lengthLeAt_of_lengthAt_le`](53-RealPlaceSizes.lengthLeAt_of_lengthAt_le.md) | lemma | 1401–1408 | — | — | ⬜ | *not described yet* |
| 54 | [`RealPlaceSizes.lengthAt_le_of_lengthLeAt`](54-RealPlaceSizes.lengthAt_le_of_lengthLeAt.md) | lemma | 1411–1429 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/Sigma/Basic.lean`](../../../../Lib/CM/Sigma/Basic.lean/README.md) · [`src/Lib/DiscreteSeries/Bessel/FrameFibre.lean`](../../../../Lib/DiscreteSeries/Bessel/FrameFibre.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/FloorFibre.lean`](../../../../Lib/DiscreteSeries/Bruhat/FloorFibre.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/SphereFibres.lean`](../../../../Lib/DiscreteSeries/Bruhat/SphereFibres.lean/README.md) · [`src/Lib/Weil/Construction/HeisenbergModel.lean`](../../../../Lib/Weil/Construction/HeisenbergModel.lean/README.md) · [`src/New/Spanning/Bessel/Basic.lean`](../../Bessel/Basic.lean/README.md) · [`src/New/Spanning/Frames/Correlations.lean`](../Correlations.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/RealShells.lean`](../RealShells.lean/README.md)
<!-- /frag:index -->
