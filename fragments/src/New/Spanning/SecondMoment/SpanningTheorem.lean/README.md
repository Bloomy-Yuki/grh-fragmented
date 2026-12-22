<!-- frag:readme file src/New/Spanning/SecondMoment/SpanningTheorem.lean -->
# `src/New/Spanning/SecondMoment/SpanningTheorem.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 401 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [SpanningTheorem.lean](../../../../../../src/New/Spanning/SecondMoment/SpanningTheorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`decreasingPosition_paramW`](02-decreasingPosition_paramW.md) | lemma | 61–67 | — | — | ⬜ | *not described yet* |
| 3 | [`finrank_principalForms_spaceW`](03-finrank_principalForms_spaceW.md) | lemma | 70–94 | — | — | ⬜ | *not described yet* |
| 4 | [`targetDim_le_card_mul_besselDegree_mul_mass`](04-targetDim_le_card_mul_besselDegree_mul_mass.md) | theorem | 97–116 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `goodPoincare`, `levelRepresentation`](05-goodPoincare-and-1-more.md) | definitions | 119–136 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `levelRepresentation_apply`, `inner_levelRepresentation`](06-levelRepresentation_apply-and-1-more.md) | theorems | 139–150 | — | — | ⬜ | *not described yet* |
| 7 | [`poincareScale`](07-poincareScale.md) | def | 153–156 | — | — | ⬜ | *not described yet* |
| 8 | [`poincareScale_pos`](08-poincareScale_pos.md) | lemma | 159–162 | — | — | ⬜ | *not described yet* |
| 9 | [`scaledPoincare`](09-scaledPoincare.md) | def | 165–170 | — | — | ⬜ | *not described yet* |
| 10 | [`hasAmplitudeBlocks_scaledPoincare`](10-hasAmplitudeBlocks_scaledPoincare.md) | theorem | 173–194 | — | — | ⬜ | *not described yet* |
| 11 | [`goodIdempotentAbove`](11-goodIdempotentAbove.md) | def | 197–204 | — | — | ⬜ | *not described yet* |
| 12 | [`isCentralProj_goodIdempotentAbove`](12-isCentralProj_goodIdempotentAbove.md) | lemma | 207–211 | — | — | ⬜ | *not described yet* |
| 13 | [`levelRepresentation_goodIdempotentAbove_eq`](13-levelRepresentation_goodIdempotentAbove_eq.md) | lemma | 214–236 | — | — | ⬜ | *not described yet* |
| 14 | [`re_coeff_one_sub_goodIdempotentAbove_le`](14-re_coeff_one_sub_goodIdempotentAbove_le.md) | lemma | 239–259 | — | — | ⬜ | *not described yet* |
| 15 | [`bad_types_rare`](15-bad_types_rare.md) | theorem | 262–273 | — | — | ⬜ | *not described yet* |
| 16 | [`isNearIsometry_e₀_comp_scaledPoincare`](16-isNearIsometry_e0_comp_scaledPoincare.md) | theorem | 276–288 | — | — | ⬜ | *not described yet* |
| 17 | [`sum_hilbertSchmidtNorm_scaledPoincare_sq_le`](17-sum_hilbertSchmidtNorm_scaledPoincare_sq_le.md) | theorem | 291–307 | — | — | ⬜ | *not described yet* |
| 18 | [`targetDim_mul_sum_hilbertSchmidtNorm_sq_le`](18-targetDim_mul_sum_hilbertSchmidtNorm_sq_le.md) | lemma | 310–331 | — | — | ⬜ | *not described yet* |
| 19 | [`finrank_targetForms_ne_zero`](19-finrank_targetForms_ne_zero.md) | lemma | 334–337 | — | — | ⬜ | *not described yet* |
| 20 | [`comap_scaledPoincare_eq_comap_goodPoincare`](20-comap_scaledPoincare_eq_comap_goodPoincare.md) | lemma | 340–361 | — | — | ⬜ | *not described yet* |
| 21 | [`isSpread_goodPoincare`](21-isSpread_goodPoincare.md) | theorem | 364–401 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/RegularParameters.lean`](../../../Determinant/AuxiliaryForms/RegularParameters.lean/README.md) · [`src/New/Spanning/MainTerm/BadTypes.lean`](../../MainTerm/BadTypes.lean/README.md) · [`src/New/Spanning/Multiplicities/EqualMultiplicities.lean`](../../Multiplicities/EqualMultiplicities.lean/README.md) · [`src/New/Spanning/Unfolding/Moments.lean`](../../Unfolding/Moments.lean/README.md) · [`src/New/Spanning/Unfolding/SeriesPeriod.lean`](../../Unfolding/SeriesPeriod.lean/README.md)

**Used by files:** [`src/New/Congruences/GaloisRepresentations/RowsFromEigensystems.lean`](../../../Congruences/GaloisRepresentations/RowsFromEigensystems.lean/README.md) · [`src/New/OneLift/ComparisonOperator/GluingMaps.lean`](../../../OneLift/ComparisonOperator/GluingMaps.lean/README.md) · [`src/New/Reduction/ShortAndEnough.lean`](../../../Reduction/ShortAndEnough.lean/README.md)
<!-- /frag:index -->
