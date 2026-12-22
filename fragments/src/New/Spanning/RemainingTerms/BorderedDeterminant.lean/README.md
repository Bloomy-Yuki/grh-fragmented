<!-- frag:readme file src/New/Spanning/RemainingTerms/BorderedDeterminant.lean -->
# `src/New/Spanning/RemainingTerms/BorderedDeterminant.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 850 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [BorderedDeterminant.lean](../../../../../../src/New/Spanning/RemainingTerms/BorderedDeterminant.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`liouville_gram`](02-liouville_gram.md) | lemma | 73–106 | — | — | ⬜ | *not described yet* |
| 3 | [`gram_linkMatrix_mul`](03-gram_linkMatrix_mul.md) | lemma | 109–142 | — | — | ⬜ | *not described yet* |
| 4 | [`gram_linkForm_eq_zero_of_le_link`](04-gram_linkForm_eq_zero_of_le_link.md) | lemma | 145–161 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `linkMetric`, `linkDiscSq`](05-linkMetric-and-1-more.md) | definitions | 164–179 | — | — | ⬜ | *not described yet* |
| 6 | [`framePair_last_eq_zRowBlockDiagonal_mul`](06-framePair_last_eq_zRowBlockDiagonal_mul.md) | lemma | 182–202 | — | — | ⬜ | *not described yet* |
| 7 | [`classCoord_eq_fromBlocks`](07-classCoord_eq_fromBlocks.md) | lemma | 205–211 | — | — | ⬜ | *not described yet* |
| 8 | [`HasIntegralLifts`](08-HasIntegralLifts.md) | def | 214–221 | — | — | ⬜ | *not described yet* |
| 9 | [`gram_classCoordX₀`](09-gram_classCoordX0.md) | lemma | 224–231 | — | — | ⬜ | *not described yet* |
| 10 | [`classCoord_gram`](10-classCoord_gram.md) | lemma | 234–242 | — | — | ⬜ | *not described yet* |
| 11 | [`linkMetric_eq_smul_fromBlocks`](11-linkMetric_eq_smul_fromBlocks.md) | lemma | 245–256 | — | — | ⬜ | *not described yet* |
| 12 | [`linkMetric_posDef`](12-linkMetric_posDef.md) | lemma | 259–264 | — | — | ⬜ | *not described yet* |
| 13 | [`dotProduct_linkMetric_mulVec`](13-dotProduct_linkMetric_mulVec.md) | lemma | 267–286 | — | — | ⬜ | *not described yet* |
| 14 | [`linkMetric_form_of_mem_link`](14-linkMetric_form_of_mem_link.md) | theorem | 289–296 | — | — | ⬜ | *not described yet* |
| 15 | [`det_gram_linkMetric_ne_zero`](15-det_gram_linkMetric_ne_zero.md) | lemma | 299–311 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `card_eq_finrank_colSpan`, `classCoord_mul_framePair`, `classCoord_mul_isotropicFramePair`](16-card_eq_finrank_colSpan-and-2-more.md) | theorems | 314–338 | — | — | ⬜ | *not described yet* |
| 17 | [`framePair_translateByClassReps_mul_classCoord`](17-framePair_translateByClassReps_mul_classCoord.md) | lemma | 341–361 | — | — | ⬜ | *not described yet* |
| 18 | [`isIntMatrix_framePair`](18-isIntMatrix_framePair.md) | lemma | 364–371 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `IndexBelow`, `isotropicRows`, `paddedLeading`](19-IndexBelow-and-2-more.md) | definitions | 374–406 | — | — | ⬜ | *not described yet* |
| 20 | [`det_paddedLeading`](20-det_paddedLeading.md) | lemma | 409–422 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `frameMiddle`, `latticeDisc`, `isotropicRowsIndex`, `torsionIndex`, `minorNorm`, `subframeIndices`, `subframeMinor`, `minorGauge`, `maxGauge`, `IsNearRepresentative`](21-frameMiddle-and-9-more.md) | definitions | 425–499 | — | — | ⬜ | *not described yet* |
| 22 | [`IsNearTermAt`](22-IsNearTermAt.md) | def | 502–509 | — | — | ⬜ | *not described yet* |
| 23 | [`isotropicRowsIndex_top`](23-isotropicRowsIndex_top.md) | lemma | 512–519 | — | — | ⬜ | *not described yet* |
| 24 | [`HasCellRank.minorNorm_pos`](24-HasCellRank.minorNorm_pos.md) | lemma | 522–533 | — | — | ⬜ | *not described yet* |
| 25 | [`HasCellRank.inv`](25-HasCellRank.inv.md) | lemma | 536–548 | — | — | ⬜ | *not described yet* |
| 26 | [`HasCellRank.paddedLeading_mul_inv`](26-HasCellRank.paddedLeading_mul_inv.md) | lemma | 551–557 | — | — | ⬜ | *not described yet* |
| 27 | [`HasCellRank.exists_shared_frame_vector`](27-HasCellRank.exists_shared_frame_vector.md) | lemma | 560–595 | — | — | ⬜ | *not described yet* |
| 28 | [`HasCellRank.unique`](28-HasCellRank.unique.md) | lemma | 598–649 | — | — | ⬜ | *not described yet* |
| 29 | [`New.Filling.isotropicRows_conjTranspose_mul_eq`](29-New.Filling.isotropicRows_conjTranspose_mul_eq.md) | lemma | 652–693 | — | — | ⬜ | *not described yet* |
| 30 | [`New.det_updateRow_of_mulVec_eq_single`](30-New.det_updateRow_of_mulVec_eq_single.md) | lemma | 696–720 | — | — | ⬜ | *not described yet* |
| 31 | [`minorNorm_inv`](31-minorNorm_inv.md) | lemma | 723–730 | — | — | ⬜ | *not described yet* |
| 32 | [`HasCellRank.abs_norm_det_updateRow_paddedLeading`](32-HasCellRank.abs_norm_det_updateRow_paddedLeading.md) | lemma | 733–768 | — | — | ⬜ | *not described yet* |
| 33 | [`HasCellRank.abs_norm_subframeMinor`](33-HasCellRank.abs_norm_subframeMinor.md) | lemma | 771–792 | — | — | ⬜ | *not described yet* |
| 34 | [`HasCellRank.subframeMinor_ne_zero`](34-HasCellRank.subframeMinor_ne_zero.md) | theorem | 795–801 | — | — | ⬜ | *not described yet* |
| 35 | [`HasCellRank.minorGauge_eq`](35-HasCellRank.minorGauge_eq.md) | lemma | 804–823 | — | — | ⬜ | *not described yet* |
| 36 | [`HasCellRank.maxGauge_eq`](36-HasCellRank.maxGauge_eq.md) | lemma | 826–850 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Unfolding/Link.lean`](../../Unfolding/Link.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Data.lean`](../Data.lean/README.md) · [`src/New/Spanning/RemainingTerms/OneRealPlace.lean`](../OneRealPlace.lean/README.md) · [`src/New/Spanning/RemainingTerms/OrthogonalLifts.lean`](../OrthogonalLifts.lean/README.md) · [`src/New/Spanning/Unfolding/ReducedPoints.lean`](../../Unfolding/ReducedPoints.lean/README.md)
<!-- /frag:index -->
