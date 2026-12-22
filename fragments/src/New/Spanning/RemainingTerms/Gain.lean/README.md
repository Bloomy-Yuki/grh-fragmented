<!-- frag:readme file src/New/Spanning/RemainingTerms/Gain.lean -->
# `src/New/Spanning/RemainingTerms/Gain.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 976 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [Gain.lean](../../../../../../src/New/Spanning/RemainingTerms/Gain.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `commonLink_comm`, `linkCorank_comm`](02-commonLink_comm-and-1-more.md) | theorems | 50–59 | — | — | ⬜ | *not described yet* |
| 3 | [`linkCorank_eq_zero_iff`](03-linkCorank_eq_zero_iff.md) | lemma | 62–73 | — | — | ⬜ | *not described yet* |
| 4 | [`le_finrank_commonLink_add`](04-le_finrank_commonLink_add.md) | lemma | 76–87 | — | — | ⬜ | *not described yet* |
| 5 | [`termDisc_eq_zero_iff_of_link_eq`](05-termDisc_eq_zero_iff_of_link_eq.md) | lemma | 90–104 | — | — | ⬜ | *not described yet* |
| 6 | [`abs_norm_det_smul`](06-abs_norm_det_smul.md) | lemma | 107–120 | — | — | ⬜ | *not described yet* |
| 7 | [`positiveGram_posDef`](07-positiveGram_posDef.md) | lemma | 123–126 | — | — | ⬜ | *not described yet* |
| 8 | [`abs_norm_det_gram_sub_le`](08-abs_norm_det_gram_sub_le.md) | lemma | 129–171 | — | — | ⬜ | *not described yet* |
| 9 | [`sourceCols`](09-sourceCols.md) | def | 174–178 | — | — | ⬜ | *not described yet* |
| 10 | [`conjTranspose_mul_mul_apply_eq_dotProduct`](10-conjTranspose_mul_mul_apply_eq_dotProduct.md) | lemma | 181–188 | — | — | ⬜ | *not described yet* |
| 11 | [`gram_linkMetric_eq_gram_sourceCols`](11-gram_linkMetric_eq_gram_sourceCols.md) | lemma | 191–200 | — | — | ⬜ | *not described yet* |
| 12 | [`gram_linkForm_eq_gram_sourceCols_sub`](12-gram_linkForm_eq_gram_sourceCols_sub.md) | lemma | 203–223 | — | — | ⬜ | *not described yet* |
| 13 | [`one_le_mul_linkDiscSq`](13-one_le_mul_linkDiscSq.md) | lemma | 226–287 | — | — | ⬜ | *not described yet* |
| 14 | [`det_conjTranspose_mul_linkForm_mul_ne_zero`](14-det_conjTranspose_mul_linkForm_mul_ne_zero.md) | lemma | 290–318 | — | — | ⬜ | *not described yet* |
| 15 | [`gram_finAdeleMatrix_mul`](15-gram_finAdeleMatrix_mul.md) | lemma | 321–330 | — | — | ⬜ | *not described yet* |
| 16 | [`LinkSplitting.one_le_mul_linkDiscSq`](16-LinkSplitting.one_le_mul_linkDiscSq.md) | lemma | 333–369 | — | — | ⬜ | *not described yet* |
| 17 | [`levelGauge_pos`](17-levelGauge_pos.md) | lemma | 372–381 | — | — | ⬜ | *not described yet* |
| 18 | [`torsionIndex_mul_discriminant_commonPart_le`](18-torsionIndex_mul_discriminant_commonPart_le.md) | lemma | 384–464 | — | — | ⬜ | *not described yet* |
| 19 | [`frameImage_conjTranspose_mulVec`](19-frameImage_conjTranspose_mulVec.md) | lemma | 467–488 | — | — | ⬜ | *not described yet* |
| 20 | [`mulVec_sub_mem_colSpan_isotropicFramePair`](20-mulVec_sub_mem_colSpan_isotropicFramePair.md) | lemma | 491–543 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_sub_one_mul_eq_isotropicFramePair_mul_add`](21-exists_sub_one_mul_eq_isotropicFramePair_mul_add.md) | lemma | 546–591 | — | — | ⬜ | *not described yet* |
| 22 | [`translateByClassReps_mul_classCoord`](22-translateByClassReps_mul_classCoord.md) | lemma | 594–602 | — | — | ⬜ | *not described yet* |
| 23 | [`sub_one_mulVec_mem_colSpan_isotropicFramePair`](23-sub_one_mulVec_mem_colSpan_isotropicFramePair.md) | lemma | 605–658 | — | — | ⬜ | *not described yet* |
| 24 | [`map_commonPart_le`](24-map_commonPart_le.md) | lemma | 661–740 | — | — | ⬜ | *not described yet* |
| 25 | [`pairLattice_eq_commonPart_inf`](25-pairLattice_eq_commonPart_inf.md) | lemma | 743–745 | — | — | ⬜ | *not described yet* |
| 26 | [`submoduleIndex_pairLattice_dvd_torsionIndex`](26-submoduleIndex_pairLattice_dvd_torsionIndex.md) | lemma | 748–791 | — | — | ⬜ | *not described yet* |
| 27 | [`isLatticeOfRank_and_pairDiscriminant_le`](27-isLatticeOfRank_and_pairDiscriminant_le.md) | lemma | 794–824 | — | — | ⬜ | *not described yet* |
| 28 | [`isLatticeOfRank_pairLattice`](28-isLatticeOfRank_pairLattice.md) | lemma | 827–834 | — | — | ⬜ | *not described yet* |
| 29 | [`one_le_pairDiscriminant`](29-one_le_pairDiscriminant.md) | lemma | 837–852 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `pairLattice_comm`, `pairDiscriminant_comm`](30-pairLattice_comm-and-1-more.md) | theorems | 855–860 | — | — | ⬜ | *not described yet* |
| 31 | [`pairDiscriminant_sq_le`](31-pairDiscriminant_sq_le.md) | theorem | 863–909 | — | — | ⬜ | *not described yet* |
| 32 | [`IsNear.levelGauge_le`](32-IsNear.levelGauge_le.md) | lemma | 912–976 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/Cut.lean`](../Cut.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Count.lean`](../Count.lean/README.md)
<!-- /frag:index -->
