<!-- frag:readme file src/New/Spanning/RemainingTerms/LinkVectors.lean -->
# `src/New/Spanning/RemainingTerms/LinkVectors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 509 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [LinkVectors.lean](../../../../../../src/New/Spanning/RemainingTerms/LinkVectors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `linkVectors`, `lastFramePair`](02-linkVectors-and-1-more.md) | definitions | 49–59 | — | — | ⬜ | *not described yet* |
| 3 | [`linkVectors_mulVec`](03-linkVectors_mulVec.md) | lemma | 62–79 | — | — | ⬜ | *not described yet* |
| 4 | [`linkVectors_mulVec_eq_zero_iff`](04-linkVectors_mulVec_eq_zero_iff.md) | theorem | 82–95 | — | — | ⬜ | *not described yet* |
| 5 | [`frameImage_conjTranspose_mulVec_eq_zero_iff`](05-frameImage_conjTranspose_mulVec_eq_zero_iff.md) | lemma | 98–119 | — | — | ⬜ | *not described yet* |
| 6 | [`linkIsometry_perpToPositive_apply`](06-linkIsometry_perpToPositive_apply.md) | lemma | 122–130 | — | — | ⬜ | *not described yet* |
| 7 | [`linkVectors_mulVec_perpToPositive`](07-linkVectors_mulVec_perpToPositive.md) | lemma | 133–151 | — | — | ⬜ | *not described yet* |
| 8 | [`isIntMatrix_lastFramePair_mul`](08-isIntMatrix_lastFramePair_mul.md) | lemma | 154–162 | — | — | ⬜ | *not described yet* |
| 9 | [`linkVectors_mulVec_perpToPositive_mem`](09-linkVectors_mulVec_perpToPositive_mem.md) | theorem | 165–190 | — | — | ⬜ | *not described yet* |
| 10 | [`elim_mem_preimageLattice_classCoord_iff`](10-elim_mem_preimageLattice_classCoord_iff.md) | lemma | 193–201 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_lift_mem_linkedX₀_iff_exists_orthogonal`](11-exists_lift_mem_linkedX0_iff_exists_orthogonal.md) | theorem | 204–250 | — | — | ⬜ | *not described yet* |
| 12 | [`HasCellRank.exists_linkIsometry_symm_eq_smul`](12-HasCellRank.exists_linkIsometry_symm_eq_smul.md) | theorem | 253–276 | — | — | ⬜ | *not described yet* |
| 13 | [`HasCellRank.termDisc_eq_mul_linkIsometry_symm`](13-HasCellRank.termDisc_eq_mul_linkIsometry_symm.md) | lemma | 279–320 | — | — | ⬜ | *not described yet* |
| 14 | [`gram_linkVectors`](14-gram_linkVectors.md) | lemma | 323–341 | — | — | ⬜ | *not described yet* |
| 15 | [`HasCellRank.det_gram_linkVectors_mul`](15-HasCellRank.det_gram_linkVectors_mul.md) | lemma | 344–352 | — | — | ⬜ | *not described yet* |
| 16 | [`HasCellRank.norm_det_gram_linkVectors`](16-HasCellRank.norm_det_gram_linkVectors.md) | lemma | 355–370 | — | — | ⬜ | *not described yet* |
| 17 | [`linearIndependent_linkVectors`](17-linearIndependent_linkVectors.md) | theorem | 373–385 | — | — | ⬜ | *not described yet* |
| 18 | [`prod_norm_det_gram_linkVectors`](18-prod_norm_det_gram_linkVectors.md) | theorem | 388–412 | — | — | ⬜ | *not described yet* |
| 19 | [`linearIndependent_linkVectors_and_prod_norm_det`](19-linearIndependent_linkVectors_and_prod_norm_det.md) | theorem | 415–426 | — | — | ⬜ | *not described yet* |
| 20 | [`zFormIndex`](20-zFormIndex.md) | def | 429–434 | — | — | ⬜ | *not described yet* |
| 21 | [`zFormIndex_injective`](21-zFormIndex_injective.md) | lemma | 437–437 | — | — | ⬜ | *not described yet* |
| 22 | [`linkVectorPairs`](22-linkVectorPairs.md) | def | 440–444 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `col_linkVectorPairs_mem`, `linkSource_col_linkVectorPairs`](23-col_linkVectorPairs_mem-and-1-more.md) | theorems | 447–453 | — | — | ⬜ | *not described yet* |
| 24 | [`conjTranspose_linkVectorPairs_mul_mulVec_apply`](24-conjTranspose_linkVectorPairs_mul_mulVec_apply.md) | lemma | 456–471 | — | — | ⬜ | *not described yet* |
| 25 | [`col_mem_of_colSpan_le`](25-col_mem_of_colSpan_le.md) | lemma | 474–477 | — | — | ⬜ | *not described yet* |
| 26 | [`linkVectorPairs_mul_linkMetric_mul`](26-linkVectorPairs_mul_linkMetric_mul.md) | lemma | 480–493 | — | — | ⬜ | *not described yet* |
| 27 | [`gram_linkVectorPairs`](27-gram_linkVectorPairs.md) | lemma | 496–509 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/Data.lean`](../Data.lean/README.md) · [`src/New/Spanning/Unfolding/TermStructure.lean`](../../Unfolding/TermStructure.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Cut.lean`](../Cut.lean/README.md)
<!-- /frag:index -->
