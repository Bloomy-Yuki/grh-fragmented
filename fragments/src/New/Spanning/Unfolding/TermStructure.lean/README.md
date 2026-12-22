<!-- frag:readme file src/New/Spanning/Unfolding/TermStructure.lean -->
# `src/New/Spanning/Unfolding/TermStructure.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1001 · **Fragments:** 58 · **Reviewed:** 0/58 · **Source:** [TermStructure.lean](../../../../../../src/New/Spanning/Unfolding/TermStructure.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–44 | — | — | ⬜ | *not described yet* |
| 2 | [`mem_colSpan_submatrix`](02-mem_colSpan_submatrix.md) | lemma | 47–61 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `frameSum`, `framePerp`, `inclPositive`, `linkedX₀`, `framePerpToX₀`](03-frameSum-and-4-more.md) | definitions | 64–96 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `framePerpToX₀_apply`, `mem_commonIsotropic_iff`, `commonIsotropic_le_isotropicSpan_one`, `commonIsotropic_le_isotropicSpan_coe`](04-framePerpToX0_apply-and-3-more.md) | theorems | 99–113 | — | — | ⬜ | *not described yet* |
| 5 | [`mem_range_inclPositive`](05-mem_range_inclPositive.md) | lemma | 116–124 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `mem_linkedX₀`, `colSpan_framePair`](06-mem_linkedX0-and-1-more.md) | theorems | 127–137 | — | — | ⬜ | *not described yet* |
| 7 | [`mem_framePerp_iff_orthogonal`](07-mem_framePerp_iff_orthogonal.md) | lemma | 140–154 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `form_frameImage_one`, `form_frameImage_coe`](08-form_frameImage_one-and-1-more.md) | theorems | 157–174 | — | — | ⬜ | *not described yet* |
| 9 | [`orthogonal_frame_iff`](09-orthogonal_frame_iff.md) | lemma | 177–190 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_framePerp`](10-mem_framePerp.md) | lemma | 193–208 | — | — | ⬜ | *not described yet* |
| 11 | [`linkIsometry_comp_indexX₀`](11-linkIsometry_comp_indexX0.md) | lemma | 211–219 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_mem_isotropicPerp_comp_eq`](12-exists_mem_isotropicPerp_comp_eq.md) | lemma | 222–237 | — | — | ⬜ | *not described yet* |
| 13 | [`range_framePerpToX₀`](13-range_framePerpToX0.md) | theorem | 240–252 | — | — | ⬜ | *not described yet* |
| 14 | [`form_framePerpToX₀`](14-form_framePerpToX0.md) | theorem | 255–264 | — | — | ⬜ | *not described yet* |
| 15 | [`commonIsotropic_le_framePerp`](15-commonIsotropic_le_framePerp.md) | lemma | 267–272 | — | — | ⬜ | *not described yet* |
| 16 | [`ker_framePerpToX₀`](16-ker_framePerpToX0.md) | theorem | 275–290 | — | — | ⬜ | *not described yet* |
| 17 | [`form_self_eq_zero_iff_mem_commonIsotropic`](17-form_self_eq_zero_iff_mem_commonIsotropic.md) | lemma | 293–306 | — | — | ⬜ | *not described yet* |
| 18 | [`isotropicSpan_le_colSpan_frameImage`](18-isotropicSpan_le_colSpan_frameImage.md) | lemma | 309–315 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `commonIsotropic_le_colSpan_frameImage_one`, `commonIsotropic_le_colSpan_frameImage_coe`, `frameSum_inf_framePerp`, `mem_ker_zRowBlockDiagonal`](19-commonIsotropic_le_colSpan_frameImage_one-and-3-more.md) | theorems | 318–344 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_commonLink`](20-mem_commonLink.md) | theorem | 347–372 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `commonLink_self`, `commonLink_le_linkedX₀_inf`](21-commonLink_self-and-1-more.md) | theorems | 375–386 | — | — | ⬜ | *not described yet* |
| 22 | [`finrank_commonLink`](22-finrank_commonLink.md) | lemma | 389–399 | — | — | ⬜ | *not described yet* |
| 23 | [`finrank_linkedX₀_add_finrank_inf_le`](23-finrank_linkedX0_add_finrank_inf_le.md) | lemma | 402–419 | — | — | ⬜ | *not described yet* |
| 24 | [`inv_mulVec_z_eq_of_pairOccursAt`](24-inv_mulVec_z_eq_of_pairOccursAt.md) | lemma | 422–436 | — | — | ⬜ | *not described yet* |
| 25 | [`HasCellRank.le_of_termDisc_eq_zero`](25-HasCellRank.le_of_termDisc_eq_zero.md) | lemma | 439–443 | — | — | ⬜ | *not described yet* |
| 26 | [`HasCellRank.linkedX₀_eq_top`](26-HasCellRank.linkedX0_eq_top.md) | lemma | 446–458 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `CharsAgree.linkedX₀_eq_top`, `disjoint_colSpan_frameImage`, `commonIsotropic_eq_bot`, `finrank_colSpan_frameImage`](27-CharsAgree.linkedX0_eq_top-and-3-more.md) | theorems | 461–489 | — | — | ⬜ | *not described yet* |
| 28 | [`finrank_frameSum_add_finrank_framePerp`](28-finrank_frameSum_add_finrank_framePerp.md) | lemma | 492–501 | — | — | ⬜ | *not described yet* |
| 29 | [`finrank_linkedX₀_add_finrank_commonIsotropic`](29-finrank_linkedX0_add_finrank_commonIsotropic.md) | lemma | 504–509 | — | — | ⬜ | *not described yet* |
| 30 | [`finrank_frameSum_of_termDisc_ne_zero`](30-finrank_frameSum_of_termDisc_ne_zero.md) | lemma | 512–520 | — | — | ⬜ | *not described yet* |
| 31 | [`finrank_linkedX₀_add_one`](31-finrank_linkedX0_add_one.md) | theorem | 523–536 | — | — | ⬜ | *not described yet* |
| 32 | [`HasCellRank.finrank_linkedX₀_add_sub`](32-HasCellRank.finrank_linkedX0_add_sub.md) | lemma | 539–548 | — | — | ⬜ | *not described yet* |
| 33 | [`flagSpan`](33-flagSpan.md) | def | 551–557 | — | — | ⬜ | *not described yet* |
| 34 | [`mem_flagSpan`](34-mem_flagSpan.md) | lemma | 560–567 | — | — | ⬜ | *not described yet* |
| 35 | [`mem_isotropicSpan`](35-mem_isotropicSpan.md) | lemma | 570–577 | — | — | ⬜ | *not described yet* |
| 36 | [`finrank_flagSpan_coe`](36-finrank_flagSpan_coe.md) | lemma | 580–593 | — | — | ⬜ | *not described yet* |
| 37 | [`frameImage_mulVec_mem_commonIsotropic`](37-frameImage_mulVec_mem_commonIsotropic.md) | lemma | 596–607 | — | — | ⬜ | *not described yet* |
| 38 | [`flagSpan_sup_eq_isotropicSpan`](38-flagSpan_sup_eq_isotropicSpan.md) | lemma | 610–629 | — | — | ⬜ | *not described yet* |
| 39 | [`_root_.New.NormOnePairOccursFrom.flagSpan_coe_sup_commonIsotropic`](39-_root_.New.NormOnePairOccursFrom.flagSpan_coe_sup_commonIsot.md) | lemma | 632–644 | — | — | ⬜ | *not described yet* |
| 40 | [`_root_.New.NormOnePairOccursFrom.flagSpan_one_sup_commonIsotropic`](40-_root_.New.NormOnePairOccursFrom.flagSpan_one_sup_commonIsot.md) | lemma | 647–662 | — | — | ⬜ | *not described yet* |
| 41 | [`leadingMinor_eq_zero_of_mulVec_eq_zero`](41-leadingMinor_eq_zero_of_mulVec_eq_zero.md) | lemma | 665–677 | — | — | ⬜ | *not described yet* |
| 42 | [`HasCellRank.isLeast_normOnePairOccursFrom`](42-HasCellRank.isLeast_normOnePairOccursFrom.md) | lemma | 680–706 | — | — | ⬜ | *not described yet* |
| 43 | [`CharsAgree.disjoint_flagSpan_one`](43-CharsAgree.disjoint_flagSpan_one.md) | lemma | 709–728 | — | — | ⬜ | *not described yet* |
| 44 | [`CharsAgree.disjoint_flagSpan_coe`](44-CharsAgree.disjoint_flagSpan_coe.md) | lemma | 731–749 | — | — | ⬜ | *not described yet* |
| 45 | [Short theorems: `HasCellRank.flagSpan_one_sup_commonIsotropic`, `HasCellRank.flagSpan_coe_sup_commonIsotropic`, `CharsAgree.disjoint_flagSpan_one_commonIsotropic`, `CharsAgree.disjoint_flagSpan_coe_commonIsotropic`](45-HasCellRank.flagSpan_one_sup_commonIsotropic-and-3-more.md) | theorems | 752–787 | — | — | ⬜ | *not described yet* |
| 46 | [`CharsAgree.add_finrank_commonIsotropic_eq`](46-CharsAgree.add_finrank_commonIsotropic_eq.md) | theorem | 790–803 | — | — | ⬜ | *not described yet* |
| 47 | [`CharsAgree.hasCellRank_of_add_finrank_eq`](47-CharsAgree.hasCellRank_of_add_finrank_eq.md) | theorem | 806–816 | — | — | ⬜ | *not described yet* |
| 48 | [Short theorems: `mulVec_mem_isotropicSpan_one`, `mulVec_mem_isotropicSpan_one_iff`](48-mulVec_mem_isotropicSpan_one-and-1-more.md) | theorems | 819–834 | — | — | ⬜ | *not described yet* |
| 49 | [`commonIsotropic_besselU_mul`](49-commonIsotropic_besselU_mul.md) | theorem | 837–853 | — | — | ⬜ | *not described yet* |
| 50 | [`finrank_commonIsotropic_besselU_mul`](50-finrank_commonIsotropic_besselU_mul.md) | theorem | 856–862 | — | — | ⬜ | *not described yet* |
| 51 | [`unipotentChar_ratToFin_mul`](51-unipotentChar_ratToFin_mul.md) | lemma | 865–875 | — | — | ⬜ | *not described yet* |
| 52 | [`unipotentChar_ratToFin_conj`](52-unipotentChar_ratToFin_conj.md) | lemma | 878–885 | — | — | ⬜ | *not described yet* |
| 53 | [`charsAgree_mul_mul_iff_of_mem_besselU`](53-charsAgree_mul_mul_iff_of_mem_besselU.md) | theorem | 888–904 | — | — | ⬜ | *not described yet* |
| 54 | [`isotropicSpan_eq_iff_finrank`](54-isotropicSpan_eq_iff_finrank.md) | lemma | 907–922 | — | — | ⬜ | *not described yet* |
| 55 | [`remainingTerms`](55-remainingTerms.md) | def | 925–930 | — | — | ⬜ | *not described yet* |
| 56 | [Short theorems: `mem_remainingTerms_iff`, `isStable_remainingTerms`, `flagSpan_zero`](56-mem_remainingTerms_iff-and-2-more.md) | theorems | 933–955 | — | — | ⬜ | *not described yet* |
| 57 | [`_root_.New.NormOnePairOccursFrom.notMem_remainingTerms`](57-_root_.New.NormOnePairOccursFrom.notMem_remainingTerms.md) | lemma | 958–982 | — | — | ⬜ | *not described yet* |
| 58 | [`CharsAgree.normOnePairOccursFrom_zero`](58-CharsAgree.normOnePairOccursFrom_zero.md) | lemma | 985–1001 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Unfolding/Climbing.lean`](../Climbing.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Denominators.lean`](../../RemainingTerms/Denominators.lean/README.md) · [`src/New/Spanning/RemainingTerms/LinkVectors.lean`](../../RemainingTerms/LinkVectors.lean/README.md) · [`src/New/Spanning/RemainingTerms/Size.lean`](../../RemainingTerms/Size.lean/README.md)
<!-- /frag:index -->
