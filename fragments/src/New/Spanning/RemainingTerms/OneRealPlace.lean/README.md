<!-- frag:readme file src/New/Spanning/RemainingTerms/OneRealPlace.lean -->
# `src/New/Spanning/RemainingTerms/OneRealPlace.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1113 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [OneRealPlace.lean](../../../../../../src/New/Spanning/RemainingTerms/OneRealPlace.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `frameVolume`, `RealPlace.frameX₀Part`](02-frameVolume-and-1-more.md) | definitions | 49–57 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `RealPlace.J₁_mulVec_eq_self`, `RealPlace.form_frameCols_mulVec`](03-RealPlace.J1_mulVec_eq_self-and-1-more.md) | theorems | 60–75 | — | — | ⬜ | *not described yet* |
| 4 | [`frameVolume_pos`](04-frameVolume_pos.md) | lemma | 78–99 | — | — | ⬜ | *not described yet* |
| 5 | [`frameVolume_mul_left`](05-frameVolume_mul_left.md) | lemma | 102–114 | — | — | ⬜ | *not described yet* |
| 6 | [`continuous_frameVolume`](06-continuous_frameVolume.md) | lemma | 117–118 | — | — | ⬜ | *not described yet* |
| 7 | [`volumeRatio`](07-volumeRatio.md) | def | 121–124 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `volumeRatio_pos`, `volumeRatio_inv`, `volumeRatio_mul_left`, `measurable_volumeRatio`](08-volumeRatio_pos-and-3-more.md) | theorems | 127–145 | — | — | ⬜ | *not described yet* |
| 9 | [`RealPlace.posSemidef_neg_gram_mul_frameCols`](09-RealPlace.posSemidef_neg_gram_mul_frameCols.md) | lemma | 148–160 | — | — | ⬜ | *not described yet* |
| 10 | [`RealPlace.gram_definiteCols_mul_eq`](10-RealPlace.gram_definiteCols_mul_eq.md) | lemma | 163–175 | — | — | ⬜ | *not described yet* |
| 11 | [`RealPlace.frameLeftInverse`](11-RealPlace.frameLeftInverse.md) | def | 178–182 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `RealPlace.frameLeftInverse_mul_frameCols`, `RealPlace.volumeRatio_eq_norm_det`, `RealPlace.frameCols_J₁_gram`, `RealPlace.realFrameGram_eq`](12-RealPlace.frameLeftInverse_mul_frameCols-and-3-more.md) | theorems | 185–209 | — | — | ⬜ | *not described yet* |
| 13 | [`RealPlace.conjTranspose_realFrameGram_mulVec`](13-RealPlace.conjTranspose_realFrameGram_mulVec.md) | lemma | 212–236 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `RealPlace.J₁_mul_coe`, `RealPlace.J₁_mul_one_sub_J₁_mul`, `RealPlace.J₁_mul_inv_conjTranspose`](14-RealPlace.J1_mul_coe-and-2-more.md) | theorems | 239–257 | — | — | ⬜ | *not described yet* |
| 15 | [`RealPlace.J₁_mul_frameLeftInverse_conjTranspose`](15-RealPlace.J1_mul_frameLeftInverse_conjTranspose.md) | lemma | 260–268 | — | — | ⬜ | *not described yet* |
| 16 | [`RealPlace.exists_eq_one_sub_J₁_mul`](16-RealPlace.exists_eq_one_sub_J1_mul.md) | lemma | 271–286 | — | — | ⬜ | *not described yet* |
| 17 | [`RealPlace.eq_mul_of_J₁_mul_eq_neg`](17-RealPlace.eq_mul_of_J1_mul_eq_neg.md) | lemma | 289–315 | — | — | ⬜ | *not described yet* |
| 18 | [`RealPlace.norm_det_eq_norm_det_mul_inclMatrix`](18-RealPlace.norm_det_eq_norm_det_mul_inclMatrix.md) | lemma | 318–353 | — | — | ⬜ | *not described yet* |
| 19 | [`RealPlace.subframeIndex`](19-RealPlace.subframeIndex.md) | def | 356–362 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `RealPlace.subframeIndex_castSucc`, `RealPlace.subframeIndex_last`, `RealPlace.subframeIndex_injective`, `RealPlace.subframeIndex_self`, `RealPlace.le_and_ne_top_of_notMem_range`](20-RealPlace.subframeIndex_castSucc-and-4-more.md) | theorems | 365–390 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `RealPlace.subframeCols`, `RealPlace.subframeBlock`](21-RealPlace.subframeCols-and-1-more.md) | definitions | 393–401 | — | — | ⬜ | *not described yet* |
| 22 | [`RealPlace.IsNegativeBasis`](22-RealPlace.IsNegativeBasis.md) | structure | 404–416 | — | — | ⬜ | *not described yet* |
| 23 | [`RealPlace.IsNegativeBasis.volumeRatio_eq`](23-RealPlace.IsNegativeBasis.volumeRatio_eq.md) | theorem | 419–472 | — | — | ⬜ | *not described yet* |
| 24 | [`RealPlace.dualProducts`](24-RealPlace.dualProducts.md) | def | 475–478 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `RealPlace.inclMatrix_mul_dualProducts`, `RealPlace.frameCols_mul_mul_subframeCols`](25-RealPlace.inclMatrix_mul_dualProducts-and-1-more.md) | theorems | 481–496 | — | — | ⬜ | *not described yet* |
| 26 | [`RealPlace.IsTriangularBasis`](26-RealPlace.IsTriangularBasis.md) | structure | 499–518 | — | — | ⬜ | *not described yet* |
| 27 | [`RealPlace.exists_isTriangularBasis`](27-RealPlace.exists_isTriangularBasis.md) | lemma | 521–560 | — | — | ⬜ | *not described yet* |
| 28 | [`conjTranspose_subframeCols_mul_J₁_mul_eq`](28-conjTranspose_subframeCols_mul_J1_mul_eq.md) | lemma | 563–577 | — | — | ⬜ | *not described yet* |
| 29 | [`isNegativeBasis`](29-isNegativeBasis.md) | lemma | 580–597 | — | — | ⬜ | *not described yet* |
| 30 | [`norm_dotProduct_J₁_mul_col_le_norm`](30-norm_dotProduct_J1_mul_col_le_norm.md) | lemma | 600–621 | — | — | ⬜ | *not described yet* |
| 31 | [`apply_eq_frameVector_dotProduct`](31-apply_eq_frameVector_dotProduct.md) | lemma | 624–639 | — | — | ⬜ | *not described yet* |
| 32 | [`norm_det_le`](32-norm_det_le.md) | lemma | 642–651 | — | — | ⬜ | *not described yet* |
| 33 | [`norm_det_eq_mul_norm_last`](33-norm_det_eq_mul_norm_last.md) | lemma | 654–663 | — | — | ⬜ | *not described yet* |
| 34 | [Short definitions: `RealPlace.imageBasis`, `RealPlace.differenceX₀`](34-RealPlace.imageBasis-and-1-more.md) | definitions | 666–678 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `conjTranspose_frameCols_mul_J₁_mul_sub_eq_zero`, `gram_differenceX₀`](35-conjTranspose_frameCols_mul_J1_mul_sub_eq_zero-and-1-more.md) | theorems | 681–700 | — | — | ⬜ | *not described yet* |
| 36 | [`norm_det_mul_le_volumeRatio`](36-norm_det_mul_le_volumeRatio.md) | lemma | 703–753 | — | — | ⬜ | *not described yet* |
| 37 | [`RealPlace.differenceX₀_eq_add`](37-RealPlace.differenceX0_eq_add.md) | lemma | 756–776 | — | — | ⬜ | *not described yet* |
| 38 | [`RealPlace.exists_common_vector_of_normOnePairOccursFrom`](38-RealPlace.exists_common_vector_of_normOnePairOccursFrom.md) | lemma | 779–832 | — | — | ⬜ | *not described yet* |
| 39 | [`RealPlace.norm_det_subframeBlock`](39-RealPlace.norm_det_subframeBlock.md) | lemma | 835–866 | — | — | ⬜ | *not described yet* |
| 40 | [`norm_last_le`](40-norm_last_le.md) | lemma | 869–906 | — | — | ⬜ | *not described yet* |
| 41 | [`norm_last_sq_eq_one_add_dotProduct_differenceX₀`](41-norm_last_sq_eq_one_add_dotProduct_differenceX0.md) | lemma | 909–966 | — | — | ⬜ | *not described yet* |
| 42 | [`norm_last_sq_le`](42-norm_last_sq_le.md) | lemma | 969–997 | — | — | ⬜ | *not described yet* |
| 43 | [`RealPlace.exists_majorant_volumeRatio_inv_pow`](43-RealPlace.exists_majorant_volumeRatio_inv_pow.md) | theorem | 1000–1089 | — | — | ⬜ | *not described yet* |
| 44 | [`RealPlace.frameX₀Part_unipotentOf_inv_mul`](44-RealPlace.frameX0Part_unipotentOf_inv_mul.md) | lemma | 1092–1113 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/BorderedDeterminant.lean`](../BorderedDeterminant.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/SchurTest.lean`](../SchurTest.lean/README.md)
<!-- /frag:index -->
