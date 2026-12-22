<!-- frag:readme file src/New/Spanning/Unfolding/Terms.lean -->
# `src/New/Spanning/Unfolding/Terms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 697 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [Terms.lean](../../../../../../src/New/Spanning/Unfolding/Terms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `Filling.zRowBlockDiagonal`, `commonLink`, `PairOccursAt`, `NormOnePairOccursFrom`, `ratGram`, `linkForm`, `classCoord`, `classCoordX₀`, `pairCountScale`](02-Filling.zRowBlockDiagonal-and-8-more.md) | definitions | 59–120 | — | — | ⬜ | *not described yet* |
| 3 | [`HasCellRank`](03-HasCellRank.md) | structure | 123–133 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `termDiscNorm`, `IsNear`](04-termDiscNorm-and-1-more.md) | definitions | 136–145 | — | — | ⬜ | *not described yet* |
| 5 | [`CharsAgree`](05-CharsAgree.md) | def | 148–158 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `frameImage_mul`, `frameImage_mul_of_mem_besselU0`](06-frameImage_mul-and-1-more.md) | theorems | 161–180 | — | — | ⬜ | *not described yet* |
| 7 | [`frameImage_inv_mul_eq_iff`](07-frameImage_inv_mul_eq_iff.md) | lemma | 183–191 | — | — | ⬜ | *not described yet* |
| 8 | [`form_frameImage_mulVec`](08-form_frameImage_mulVec.md) | lemma | 194–199 | — | — | ⬜ | *not described yet* |
| 9 | [`star_mul_last_eq_of_frameImage_eq`](09-star_mul_last_eq_of_frameImage_eq.md) | lemma | 202–218 | — | — | ⬜ | *not described yet* |
| 10 | [`frameProducts_mulVec_of_frameImage_eq`](10-frameProducts_mulVec_of_frameImage_eq.md) | lemma | 221–230 | — | — | ⬜ | *not described yet* |
| 11 | [`eq_zero_of_ratMiddle_form_eq_zero`](11-eq_zero_of_ratMiddle_form_eq_zero.md) | lemma | 233–242 | — | — | ⬜ | *not described yet* |
| 12 | [`frameImage_mulVec_eStar_eq_zero`](12-frameImage_mulVec_eStar_eq_zero.md) | lemma | 245–254 | — | — | ⬜ | *not described yet* |
| 13 | [`neg_mul_frameImage_mulVec_z_eq`](13-neg_mul_frameImage_mulVec_z_eq.md) | lemma | 257–266 | — | — | ⬜ | *not described yet* |
| 14 | [`mul_sum_norm_sq_frameImage_mulVec_eq`](14-mul_sum_norm_sq_frameImage_mulVec_eq.md) | lemma | 269–290 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_frameImage_one_mulVec_eq_of_nonpos`](15-exists_frameImage_one_mulVec_eq_of_nonpos.md) | lemma | 293–304 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_sq_middle_part_eq`](16-norm_sq_middle_part_eq.md) | lemma | 307–325 | — | — | ⬜ | *not described yet* |
| 17 | [`map_termDisc_eq_norm`](17-map_termDisc_eq_norm.md) | lemma | 328–348 | — | — | ⬜ | *not described yet* |
| 18 | [`hasCellRank_last`](18-hasCellRank_last.md) | lemma | 351–367 | — | — | ⬜ | *not described yet* |
| 19 | [`termDisc_pos_or_eq_zero`](19-termDisc_pos_or_eq_zero.md) | theorem | 370–378 | — | — | ⬜ | *not described yet* |
| 20 | [`gramDiscReal_realFrameGram_ratToInf`](20-gramDiscReal_realFrameGram_ratToInf.md) | lemma | 381–405 | — | — | ⬜ | *not described yet* |
| 21 | [`ratToInf_mem_besselU0`](21-ratToInf_mem_besselU0.md) | lemma | 408–414 | — | — | ⬜ | *not described yet* |
| 22 | [`frameImage_ratToInf_mulVec`](22-frameImage_ratToInf_mulVec.md) | lemma | 417–432 | — | — | ⬜ | *not described yet* |
| 23 | [`_root_.New.NormOnePairOccursFrom.ratToInf`](23-_root_.New.NormOnePairOccursFrom.ratToInf.md) | lemma | 435–458 | — | — | ⬜ | *not described yet* |
| 24 | [`termsOver.isIntMatrix_translateByClassReps`](24-termsOver.isIntMatrix_translateByClassReps.md) | lemma | 461–467 | — | — | ⬜ | *not described yet* |
| 25 | [`classCoord_conj_splitGram`](25-classCoord_conj_splitGram.md) | lemma | 470–480 | — | — | ⬜ | *not described yet* |
| 26 | [`frameImage_translateByClassReps`](26-frameImage_translateByClassReps.md) | lemma | 483–491 | — | — | ⬜ | *not described yet* |
| 27 | [`frameGram_translateByClassReps`](27-frameGram_translateByClassReps.md) | lemma | 494–508 | — | — | ⬜ | *not described yet* |
| 28 | [`IsNear.mul_of_mem_besselU0`](28-IsNear.mul_of_mem_besselU0.md) | lemma | 511–521 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_besselS_of_frameImage_eq_one`](29-mem_besselS_of_frameImage_eq_one.md) | lemma | 524–527 | — | — | ⬜ | *not described yet* |
| 30 | [`pow_le_tailScale`](30-pow_le_tailScale.md) | lemma | 530–542 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `tailScale_pow_four`, `tailScale_pow_mul_identitySecondMoment_le`, `two_le_M`, `two_le_b`, `b_pos`, `two_le_tailScale`, `one_le_tailScale`, `identitySecondMoment_nonneg`, `mainSecondMoment_nonneg`, `pairCountScale_pos`](31-tailScale_pow_four-and-9-more.md) | theorems | 545–589 | — | — | ⬜ | *not described yet* |
| 32 | [`mul_sq_le_cube`](32-mul_sq_le_cube.md) | lemma | 592–596 | — | — | ⬜ | *not described yet* |
| 33 | [`IsNear.norm_frameProducts_le`](33-IsNear.norm_frameProducts_le.md) | lemma | 599–622 | — | — | ⬜ | *not described yet* |
| 34 | [`IsNear.norm_map_leadingMinor_sq_le`](34-IsNear.norm_map_leadingMinor_sq_le.md) | lemma | 625–645 | — | — | ⬜ | *not described yet* |
| 35 | [`termsOver.inv_mul_mem_reducedImage`](35-termsOver.inv_mul_mem_reducedImage.md) | lemma | 648–660 | — | — | ⬜ | *not described yet* |
| 36 | [`termsOver.eq_and_mem_classUnipotent₀`](36-termsOver.eq_and_mem_classUnipotent0.md) | lemma | 663–682 | — | — | ⬜ | *not described yet* |
| 37 | [`isIntegral_frameProducts`](37-isIntegral_frameProducts.md) | lemma | 685–697 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/Box.lean`](../../RemainingTerms/Box.lean/README.md) · [`src/New/Spanning/RemainingTerms/SiegelLemma.lean`](../../RemainingTerms/SiegelLemma.lean/README.md) · [`src/New/Spanning/Unfolding/BesselLevelStructure.lean`](../BesselLevelStructure.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/OrbitSize.lean`](../../RemainingTerms/OrbitSize.lean/README.md) · [`src/New/Spanning/Unfolding/Link.lean`](../Link.lean/README.md)
<!-- /frag:index -->
