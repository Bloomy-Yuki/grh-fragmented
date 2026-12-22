<!-- frag:readme file src/New/Spanning/Unfolding/Link.lean -->
# `src/New/Spanning/Unfolding/Link.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1040 · **Fragments:** 54 · **Reviewed:** 0/54 · **Source:** [Link.lean](../../../../../../src/New/Spanning/Unfolding/Link.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`splitGram_mulVec`](02-splitGram_mulVec.md) | lemma | 72–78 | — | — | ⬜ | *not described yet* |
| 3 | [`linkMatrix_mulVec`](03-linkMatrix_mulVec.md) | lemma | 81–86 | — | — | ⬜ | *not described yet* |
| 4 | [`orthogonal_isotropicFramePair_iff`](04-orthogonal_isotropicFramePair_iff.md) | lemma | 89–105 | — | — | ⬜ | *not described yet* |
| 5 | [`mem_link`](05-mem_link.md) | lemma | 108–129 | — | — | ⬜ | *not described yet* |
| 6 | [`NormOnePairOccursFrom.inv`](06-NormOnePairOccursFrom.inv.md) | lemma | 132–147 | — | — | ⬜ | *not described yet* |
| 7 | [`Filling.exists_frameImage_eq_of_pairOccursAt`](07-Filling.exists_frameImage_eq_of_pairOccursAt.md) | lemma | 150–176 | — | — | ⬜ | *not described yet* |
| 8 | [`Filling.exists_frameImage_eq_of_normOnePairOccursFrom`](08-Filling.exists_frameImage_eq_of_normOnePairOccursFrom.md) | lemma | 179–188 | — | — | ⬜ | *not described yet* |
| 9 | [`NormOnePairOccursFrom.besselU_mul`](09-NormOnePairOccursFrom.besselU_mul.md) | lemma | 191–221 | — | — | ⬜ | *not described yet* |
| 10 | [`mulVec_apply_inr_of_mem_besselU`](10-mulVec_apply_inr_of_mem_besselU.md) | lemma | 224–229 | — | — | ⬜ | *not described yet* |
| 11 | [`Filling.link_inv_mul_mul_of_mem_besselU`](11-Filling.link_inv_mul_mul_of_mem_besselU.md) | lemma | 232–252 | — | — | ⬜ | *not described yet* |
| 12 | [`Filling.frameDisc_frameGram_inv_mul_mul_of_mem_besselU`](12-Filling.frameDisc_frameGram_inv_mul_mul_of_mem_besselU.md) | lemma | 255–264 | — | — | ⬜ | *not described yet* |
| 13 | [`Filling.isStable_hasCellRank`](13-Filling.isStable_hasCellRank.md) | lemma | 267–287 | — | — | ⬜ | *not described yet* |
| 14 | [`Filling.frameDisc_weylElem_mul`](14-Filling.frameDisc_weylElem_mul.md) | theorem | 290–314 | — | — | ⬜ | *not described yet* |
| 15 | [`Filling.mem_link_weylElem_mul_iff`](15-Filling.mem_link_weylElem_mul_iff.md) | lemma | 317–328 | — | — | ⬜ | *not described yet* |
| 16 | [`Filling.link_weylElem_mul_eq_iff`](16-Filling.link_weylElem_mul_eq_iff.md) | theorem | 331–356 | — | — | ⬜ | *not described yet* |
| 17 | [`rank_conjTranspose_eq`](17-rank_conjTranspose_eq.md) | lemma | 359–391 | — | — | ⬜ | *not described yet* |
| 18 | [`colSpan_fromCols`](18-colSpan_fromCols.md) | lemma | 394–400 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `isotropicSpan`, `commonIsotropic`, `isotropicPerp`, `positiveGram`, `linkSource`, `linkTarget`](19-isotropicSpan-and-5-more.md) | definitions | 403–438 | — | — | ⬜ | *not described yet* |
| 20 | [`eq_of_linkSource_eq_of_linkTarget_eq`](20-eq_of_linkSource_eq_of_linkTarget_eq.md) | lemma | 441–449 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `dotProduct_positiveGram_mulVec_eq_sum_add`, `dotProduct_ratMiddle_mulVec_eq_sum_sub`](21-dotProduct_positiveGram_mulVec_eq_sum_add-and-1-more.md) | theorems | 452–466 | — | — | ⬜ | *not described yet* |
| 22 | [`eq_zero_of_positiveGram_form_eq_zero`](22-eq_zero_of_positiveGram_form_eq_zero.md) | lemma | 469–480 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `mem_isotropicPerp`, `link_eq_map`, `mem_link_iff_exists_mem_isotropicPerp`, `linkMatrix_mulVec_mem_link`, `linkSource_linkMatrix_mulVec`, `linkTarget_linkMatrix_mulVec`, `ratGram_form_of_eStar_eq_zero`](23-mem_isotropicPerp-and-6-more.md) | theorems | 483–537 | — | — | ⬜ | *not described yet* |
| 24 | [`form_linkSource_eq_form_linkTarget`](24-form_linkSource_eq_form_linkTarget.md) | lemma | 540–561 | — | — | ⬜ | *not described yet* |
| 25 | [`eq_zero_of_linkSource_or_linkTarget_eq_zero`](25-eq_zero_of_linkSource_or_linkTarget_eq_zero.md) | lemma | 564–577 | — | — | ⬜ | *not described yet* |
| 26 | [`mem_isotropicSpan_one`](26-mem_isotropicSpan_one.md) | lemma | 580–590 | — | — | ⬜ | *not described yet* |
| 27 | [`isotropicSpan_eq_map`](27-isotropicSpan_eq_map.md) | lemma | 593–600 | — | — | ⬜ | *not described yet* |
| 28 | [`mem_isotropicSpan_coe`](28-mem_isotropicSpan_coe.md) | lemma | 603–609 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_commonIsotropic`](29-mem_commonIsotropic.md) | lemma | 612–620 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `finrank_isotropicSpan_coe`, `colSpan_isotropicFramePair`, `rank_isotropicFramePair_add_finrank_commonIsotropic`](30-finrank_isotropicSpan_coe-and-2-more.md) | theorems | 623–647 | — | — | ⬜ | *not described yet* |
| 31 | [`rank_add_finrank_isotropicPerp`](31-rank_add_finrank_isotropicPerp.md) | lemma | 650–659 | — | — | ⬜ | *not described yet* |
| 32 | [`finrank_link_add_finrank_commonIsotropic`](32-finrank_link_add_finrank_commonIsotropic.md) | lemma | 662–672 | — | — | ⬜ | *not described yet* |
| 33 | [`finrank_link`](33-finrank_link.md) | lemma | 675–687 | — | — | ⬜ | *not described yet* |
| 34 | [`bijective_domRestrict_link`](34-bijective_domRestrict_link.md) | lemma | 690–698 | — | — | ⬜ | *not described yet* |
| 35 | [Short definitions: `linkSourceEquiv`, `linkTargetEquiv`](35-linkSourceEquiv-and-1-more.md) | definitions | 701–712 | — | — | ⬜ | *not described yet* |
| 36 | [Short theorems: `linkSourceEquiv_apply`, `linkTargetEquiv_apply`](36-linkSourceEquiv_apply-and-1-more.md) | theorems | 715–720 | — | — | ⬜ | *not described yet* |
| 37 | [`linkIsometry`](37-linkIsometry.md) | def | 723–727 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `linkIsometry_linkSource`, `exists_mem_link_linkSource_eq`](38-linkIsometry_linkSource-and-1-more.md) | theorems | 730–742 | — | — | ⬜ | *not described yet* |
| 39 | [`dotProduct_positiveGram_mulVec_linkIsometry`](39-dotProduct_positiveGram_mulVec_linkIsometry.md) | theorem | 745–753 | — | — | ⬜ | *not described yet* |
| 40 | [`perpToPositive`](40-perpToPositive.md) | def | 756–759 | — | — | ⬜ | *not described yet* |
| 41 | [Short theorems: `perpToPositive_apply`, `commonIsotropic_le_isotropicPerp`](41-perpToPositive_apply-and-1-more.md) | theorems | 762–770 | — | — | ⬜ | *not described yet* |
| 42 | [`ker_perpToPositive`](42-ker_perpToPositive.md) | lemma | 773–789 | — | — | ⬜ | *not described yet* |
| 43 | [Short theorems: `perpToPositive_surjective`, `ker_perpToPositive_and_surjective`](43-perpToPositive_surjective-and-1-more.md) | theorems | 792–809 | — | — | ⬜ | *not described yet* |
| 44 | [`mem_link_iff_linkIsometry`](44-mem_link_iff_linkIsometry.md) | lemma | 812–820 | — | — | ⬜ | *not described yet* |
| 45 | [Short theorems: `linkIsometry_eq_iff`, `linkIsometry_inv_mul_mul_of_mem_besselU`](45-linkIsometry_eq_iff-and-1-more.md) | theorems | 823–837 | — | — | ⬜ | *not described yet* |
| 46 | [`dotProduct_linkForm_mulVec_eq_sub`](46-dotProduct_linkForm_mulVec_eq_sub.md) | lemma | 840–855 | — | — | ⬜ | *not described yet* |
| 47 | [`_root_.New.mem_link_iff_orthogonal`](47-_root_.New.mem_link_iff_orthogonal.md) | lemma | 858–880 | — | — | ⬜ | *not described yet* |
| 48 | [`linkIsometry_frameImage_mulVec`](48-linkIsometry_frameImage_mulVec.md) | theorem | 883–905 | — | — | ⬜ | *not described yet* |
| 49 | [`mul_dotProduct_comp_indexX₀_eq_sub`](49-mul_dotProduct_comp_indexX0_eq_sub.md) | theorem | 908–930 | — | — | ⬜ | *not described yet* |
| 50 | [`exists_frameImage_eq_iff`](50-exists_frameImage_eq_iff.md) | lemma | 933–948 | — | — | ⬜ | *not described yet* |
| 51 | [`exists_frameImage_eq_of_frameProducts_mulVec_eq_zero`](51-exists_frameImage_eq_of_frameProducts_mulVec_eq_zero.md) | lemma | 951–962 | — | — | ⬜ | *not described yet* |
| 52 | [`termDisc_eq_zero_iff_exists`](52-termDisc_eq_zero_iff_exists.md) | lemma | 965–1008 | — | — | ⬜ | *not described yet* |
| 53 | [`frameImage_mulVec_eq_zero_iff`](53-frameImage_mulVec_eq_zero_iff.md) | lemma | 1011–1019 | — | — | ⬜ | *not described yet* |
| 54 | [`termDisc_eq_zero_iff`](54-termDisc_eq_zero_iff.md) | theorem | 1022–1040 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bruhat/BigCell.lean`](../../../../Lib/DiscreteSeries/Bruhat/BigCell.lean/README.md) · [`src/New/Spanning/Unfolding/Terms.lean`](../Terms.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/OpenCellBound.lean`](../../Bessel/OpenCellBound.lean/README.md) · [`src/New/Spanning/RemainingTerms/BorderedDeterminant.lean`](../../RemainingTerms/BorderedDeterminant.lean/README.md)
<!-- /frag:index -->
