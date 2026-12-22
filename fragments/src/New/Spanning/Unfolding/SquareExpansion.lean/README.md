<!-- frag:readme file src/New/Spanning/Unfolding/SquareExpansion.lean -->
# `src/New/Spanning/Unfolding/SquareExpansion.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 758 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [SquareExpansion.lean](../../../../../../src/New/Spanning/Unfolding/SquareExpansion.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–34 | — | — | ⬜ | *not described yet* |
| 2 | [`scalarIsometry`](02-scalarIsometry.md) | def | 37–44 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `scalarIsometry_one`, `val_scalarIsometry_inv_mul`](03-scalarIsometry_one-and-1-more.md) | theorems | 47–57 | — | — | ⬜ | *not described yet* |
| 4 | [`leadingMinor_frameGram_eq_zero`](04-leadingMinor_frameGram_eq_zero.md) | lemma | 60–74 | — | — | ⬜ | *not described yet* |
| 5 | [`sqrt_add_le_sqrt_add_sqrt`](05-sqrt_add_le_sqrt_add_sqrt.md) | lemma | 77–79 | — | — | ⬜ | *not described yet* |
| 6 | [`le_apply_one_of_inner_eq`](06-le_apply_one_of_inner_eq.md) | lemma | 82–91 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `sum_subgroup_filter`, `mulVec_apply_eq_of_eq_zero_of_lt`](07-sum_subgroup_filter-and-1-more.md) | theorems | 94–109 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_besselS_of_pairOccursAt`](08-mem_besselS_of_pairOccursAt.md) | lemma | 112–133 | — | — | ⬜ | *not described yet* |
| 9 | [`PairOccursAt.apply_besselFrame_zero`](09-PairOccursAt.apply_besselFrame_zero.md) | lemma | 136–143 | — | — | ⬜ | *not described yet* |
| 10 | [`scalarIsometry_inv_mul_mem_besselS`](10-scalarIsometry_inv_mul_mem_besselS.md) | lemma | 146–156 | — | — | ⬜ | *not described yet* |
| 11 | [`translateByClassReps_mem_besselS`](11-translateByClassReps_mem_besselS.md) | lemma | 159–175 | — | — | ⬜ | *not described yet* |
| 12 | [`apply_besselFrame_zero_mem_Ô`](12-apply_besselFrame_zero_mem_O.md) | lemma | 178–195 | — | — | ⬜ | *not described yet* |
| 13 | [`val_reduction_of_eq_smul_one`](13-val_reduction_of_eq_smul_one.md) | lemma | 198–206 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_scalar_mul_besselS`](14-exists_scalar_mul_besselS.md) | lemma | 209–254 | — | — | ⬜ | *not described yet* |
| 15 | [`apply_besselFrame_zero_of_mem_besselS`](15-apply_besselFrame_zero_of_mem_besselS.md) | lemma | 257–261 | — | — | ⬜ | *not described yet* |
| 16 | [`apply_besselFrame_zero_of_mem_reducedImage`](16-apply_besselFrame_zero_of_mem_reducedImage.md) | lemma | 264–272 | — | — | ⬜ | *not described yet* |
| 17 | [`meetsAt_of_eq_of_mem_reducedImage`](17-meetsAt_of_eq_of_mem_reducedImage.md) | lemma | 275–292 | — | — | ⬜ | *not described yet* |
| 18 | [`InScalarCoset.not_isOpenElement`](18-InScalarCoset.not_isOpenElement.md) | lemma | 295–308 | — | — | ⬜ | *not described yet* |
| 19 | [`inScalarCoset_one`](19-inScalarCoset_one.md) | lemma | 311–312 | — | — | ⬜ | *not described yet* |
| 20 | [`amplitudeSum_besselS_eq_zero`](20-amplitudeSum_besselS_eq_zero.md) | lemma | 315–327 | — | — | ⬜ | *not described yet* |
| 21 | [`isStable_compl_besselS`](21-isStable_compl_besselS.md) | lemma | 330–334 | — | — | ⬜ | *not described yet* |
| 22 | [`eq_one_of_reduceAt_scalar_eq_one`](22-eq_one_of_reduceAt_scalar_eq_one.md) | lemma | 337–354 | — | — | ⬜ | *not described yet* |
| 23 | [`forty_le_k_mul_numInfPlaces`](23-forty_le_k_mul_numInfPlaces.md) | lemma | 357–360 | — | — | ⬜ | *not described yet* |
| 24 | [`AvoidsScalarCosets`](24-AvoidsScalarCosets.md) | def | 363–367 | — | — | ⬜ | *not described yet* |
| 25 | [`AvoidsScalarCosets.not_normOnePairOccursFrom_zero`](25-AvoidsScalarCosets.not_normOnePairOccursFrom_zero.md) | lemma | 370–381 | — | — | ⬜ | *not described yet* |
| 26 | [`normOnePairOccursFrom_zero_of_mem_besselS`](26-normOnePairOccursFrom_zero_of_mem_besselS.md) | lemma | 384–412 | — | — | ⬜ | *not described yet* |
| 27 | [`besselFn_mul_of_eq_embedH`](27-besselFn_mul_of_eq_embedH.md) | lemma | 415–437 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_unitary_besselFn_mul`](28-exists_unitary_besselFn_mul.md) | lemma | 440–464 | — | — | ⬜ | *not described yet* |
| 29 | [`amplitudeSum_besselS_apply`](29-amplitudeSum_besselS_apply.md) | lemma | 467–501 | — | — | ⬜ | *not described yet* |
| 30 | [`amplitudeSum_besselS_inv`](30-amplitudeSum_besselS_inv.md) | lemma | 504–529 | — | — | ⬜ | *not described yet* |
| 31 | [`amplitudeSum_mul_inv_apply`](31-amplitudeSum_mul_inv_apply.md) | lemma | 532–559 | — | — | ⬜ | *not described yet* |
| 32 | [`AvoidsScalarCosets.amplitudeSum_compl_besselS_eq`](32-AvoidsScalarCosets.amplitudeSum_compl_besselS_eq.md) | lemma | 562–598 | — | — | ⬜ | *not described yet* |
| 33 | [`sqrt_secondMoment_compl_besselS_le`](33-sqrt_secondMoment_compl_besselS_le.md) | theorem | 601–645 | — | — | ⬜ | *not described yet* |
| 34 | [`prod_levelPrime_le_meetNorm_of_eq`](34-prod_levelPrime_le_meetNorm_of_eq.md) | lemma | 648–661 | — | — | ⬜ | *not described yet* |
| 35 | [`avoidsScalarCosets_setOf_exists_apply_eq`](35-avoidsScalarCosets_setOf_exists_apply_eq.md) | lemma | 664–678 | — | — | ⬜ | *not described yet* |
| 36 | [`M_div_b_le_levelPrime_sq`](36-M_div_b_le_levelPrime_sq.md) | lemma | 681–691 | — | — | ⬜ | *not described yet* |
| 37 | [`secondMoment_compl_besselS_le`](37-secondMoment_compl_besselS_le.md) | theorem | 694–758 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/Sum.lean`](../../RemainingTerms/Sum.lean/README.md)

**Used by files:** [`src/New/Spanning/Unfolding/MomentBounds.lean`](../MomentBounds.lean/README.md)
<!-- /frag:index -->
