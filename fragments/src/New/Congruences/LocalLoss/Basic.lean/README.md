<!-- frag:readme file src/New/Congruences/LocalLoss/Basic.lean -->
# `src/New/Congruences/LocalLoss/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 704 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [Basic.lean](../../../../../../src/New/Congruences/LocalLoss/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `cmSign`, `complexEmbeddingOf`](02-cmSign-and-1-more.md) | definitions | 73–83 | — | — | ⬜ | *not described yet* |
| 3 | [`IsMainSummandWeights`](03-IsMainSummandWeights.md) | structure | 86–104 | — | — | ⬜ | *not described yet* |
| 4 | [`lt_natAbs_of_abs_add_liftWeight_le`](04-lt_natAbs_of_abs_add_liftWeight_le.md) | lemma | 107–118 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `crystallineLoss`, `defectBound`](05-crystallineLoss-and-1-more.md) | definitions | 121–136 | — | — | ⬜ | *not described yet* |
| 6 | [`fixes_emb_of_fixes_rootsOfUnity`](06-fixes_emb_of_fixes_rootsOfUnity.md) | lemma | 139–175 | — | — | ⬜ | *not described yet* |
| 7 | [`map_sqrtNegDInE_eq_cmSign_mul`](07-map_sqrtNegDInE_eq_cmSign_mul.md) | lemma | 178–182 | — | — | ⬜ | *not described yet* |
| 8 | [`map_zeta_eq_zpow_cmSign`](08-map_zeta_eq_zpow_cmSign.md) | lemma | 185–198 | — | — | ⬜ | *not described yet* |
| 9 | [`placeClass_eq_cmSign_mul_pow`](09-placeClass_eq_cmSign_mul_pow.md) | lemma | 201–258 | — | — | ⬜ | *not described yet* |
| 10 | [`notMem_bPlaces_of_short_arc`](10-notMem_bPlaces_of_short_arc.md) | lemma | 261–294 | — | — | ⬜ | *not described yet* |
| 11 | [`cmSign_eq_of_mem_bPlaces`](11-cmSign_eq_of_mem_bPlaces.md) | lemma | 297–360 | — | — | ⬜ | *not described yet* |
| 12 | [`ribetCocyclesIn`](12-ribetCocyclesIn.md) | def | 363–390 | — | — | ⬜ | *not described yet* |
| 13 | [`ribetCocycles`](13-ribetCocycles.md) | abbrev | 393–396 | — | — | ⬜ | *not described yet* |
| 14 | [`mem_ribetCocycles`](14-mem_ribetCocycles.md) | lemma | 399–405 | — | — | ⬜ | *not described yet* |
| 15 | [`ribetCocycles.exists_graph_subrepresentation`](15-ribetCocycles.exists_graph_subrepresentation.md) | lemma | 408–463 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `SummandCoordIndex`, `instance {r : Type} [inst : Fintype r] {t : ℕ} : ∀ i : Opti…`, `instance {r : Type} [inst : DecidableEq r] {t : ℕ} : ∀ i :…`, `summandRep`](16-SummandCoordIndex-and-3-more.md) | definitions | 466–497 | — | — | ⬜ | *not described yet* |
| 17 | [`localChart`](17-localChart.md) | instance | 500–527 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `coefficientEmbedding`, `crysCocyclesAt`, `crysRelations`, `crystallineColength`](18-coefficientEmbedding-and-3-more.md) | definitions | 530–561 | — | — | ⬜ | *not described yet* |
| 19 | [`obeying_crysRelations`](19-obeying_crysRelations.md) | lemma | 564–578 | — | — | ⬜ | *not described yet* |
| 20 | [`coefficientEmbedding_surjective`](20-coefficientEmbedding_surjective.md) | lemma | 581–609 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `tateTwist_smul`, `IsCompletionGroup.complexEmbeddingOf_eq_iff`](21-tateTwist_smul-and-1-more.md) | theorems | 612–632 | — | — | ⬜ | *not described yet* |
| 22 | [`IsCompletionGroup.index_eq_card_range`](22-IsCompletionGroup.index_eq_card_range.md) | lemma | 635–645 | — | — | ⬜ | *not described yet* |
| 23 | [`eq_of_complexEmbeddingOf_localChart_eq`](23-eq_of_complexEmbeddingOf_localChart_eq.md) | lemma | 648–673 | — | — | ⬜ | *not described yet* |
| 24 | [`sum_complexEmbeddingOf_le`](24-sum_complexEmbeddingOf_le.md) | lemma | 676–704 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Main/LocalConditions.lean`](../../../../Lib/GaloisRep/Main/LocalConditions.lean/README.md) · [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../../../Lib/General/NumberTheory/PadicLimitsValuation.lean/README.md) · [`src/New/Reduction/Data/AdmissibleData.lean`](../../../Reduction/Data/AdmissibleData.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/FittingBlock.lean`](../../FirstOrder/FittingBlock.lean/README.md) · [`src/New/Congruences/GaloisRepresentations/SelmerHypotheses.lean`](../../GaloisRepresentations/SelmerHypotheses.lean/README.md) · [`src/New/Congruences/LocalLoss/CrystallineCocycles.lean`](../CrystallineCocycles.lean/README.md)
<!-- /frag:index -->
