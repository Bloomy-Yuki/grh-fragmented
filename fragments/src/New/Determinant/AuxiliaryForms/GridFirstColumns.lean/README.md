<!-- frag:readme file src/New/Determinant/AuxiliaryForms/GridFirstColumns.lean -->
# `src/New/Determinant/AuxiliaryForms/GridFirstColumns.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 868 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [GridFirstColumns.lean](../../../../../../src/New/Determinant/AuxiliaryForms/GridFirstColumns.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`finMean_isUnit_indicator`](02-finMean_isUnit_indicator.md) | lemma | 61–68 | — | — | ⬜ | *not described yet* |
| 3 | [`disjoint_edges_column`](03-disjoint_edges_column.md) | lemma | 71–78 | — | — | ⬜ | *not described yet* |
| 4 | [`instance (D : Data P) (ϑ : D.MFoldTwist) : IsLocalHom (redu…`](04-instance-D-Data-P-D.MFoldTwist-IsLocalHom-redu.md) | instance | 81–87 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_triangleGLCard_eq_mul_levelIndex`](05-exists_triangleGLCard_eq_mul_levelIndex.md) | lemma | 90–122 | — | — | ⬜ | *not described yet* |
| 6 | [`diagonalPeriodForm_formRep`](06-diagonalPeriodForm_formRep.md) | lemma | 125–165 | — | — | ⬜ | *not described yet* |
| 7 | [`formRep_block_one_eq_self`](07-formRep_block_one_eq_self.md) | lemma | 168–186 | — | — | ⬜ | *not described yet* |
| 8 | [`gridKernel_zero_true_eq_star`](08-gridKernel_zero_true_eq_star.md) | lemma | 189–194 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_petersson_eq_diagonalPeriodForm`](09-exists_petersson_eq_diagonalPeriodForm.md) | lemma | 197–275 | — | — | ⬜ | *not described yet* |
| 10 | [`formRep_formMap_column_tupleAction`](10-formRep_formMap_column_tupleAction.md) | lemma | 278–319 | — | — | ⬜ | *not described yet* |
| 11 | [`diagonalPeriodForm_tupleAction`](11-diagonalPeriodForm_tupleAction.md) | lemma | 322–366 | — | — | ⬜ | *not described yet* |
| 12 | [`sum_tuplesOn_union`](12-sum_tuplesOn_union.md) | lemma | 369–398 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `edges_column`, `mem_edges_first`](13-edges_column-and-1-more.md) | theorems | 401–414 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `edgePointDatum`, `columnPointDatum`, `firstPointDatum`](14-edgePointDatum-and-2-more.md) | definitions | 417–437 | — | — | ⬜ | *not described yet* |
| 15 | [`columnPointDatum_congr`](15-columnPointDatum_congr.md) | lemma | 440–445 | — | — | ⬜ | *not described yet* |
| 16 | [`isSumOfRootsOfUnity_firstPointDatum`](16-isSumOfRootsOfUnity_firstPointDatum.md) | lemma | 448–456 | — | — | ⬜ | *not described yet* |
| 17 | [`hasLeftInv_of_edgePointDatum_ne_zero`](17-hasLeftInv_of_edgePointDatum_ne_zero.md) | lemma | 459–476 | — | — | ⬜ | *not described yet* |
| 18 | [`pointTransposedLift_eq_sum`](18-pointTransposedLift_eq_sum.md) | lemma | 479–494 | — | — | ⬜ | *not described yet* |
| 19 | [`transposedChain_eq_sum`](19-transposedChain_eq_sum.md) | lemma | 497–530 | — | — | ⬜ | *not described yet* |
| 20 | [`transposedChain_one_true_eq_transposedChain`](20-transposedChain_one_true_eq_transposedChain.md) | lemma | 533–540 | — | — | ⬜ | *not described yet* |
| 21 | [`pairing_transposedChain_eq_sum`](21-pairing_transposedChain_eq_sum.md) | lemma | 543–588 | — | — | ⬜ | *not described yet* |
| 22 | [`map_eq_one_and_edgeChar_eq_one_of_mem_nodeLevel`](22-map_eq_one_and_edgeChar_eq_one_of_mem_nodeLevel.md) | lemma | 591–621 | — | — | ⬜ | *not described yet* |
| 23 | [`firstPointDatum_invariant`](23-firstPointDatum_invariant.md) | lemma | 624–647 | — | — | ⬜ | *not described yet* |
| 24 | [Short definitions: `fintypeQuotientNodeLevel`, `LevelCosets`, `LevelCosets.out`, `LevelCosets.family`, `firstPathDatum`](24-fintypeQuotientNodeLevel-and-4-more.md) | definitions | 650–680 | — | — | ⬜ | *not described yet* |
| 25 | [`firstPathDatum_invariant`](25-firstPathDatum_invariant.md) | lemma | 683–717 | — | — | ⬜ | *not described yet* |
| 26 | [`card_levelCosets_le`](26-card_levelCosets_le.md) | lemma | 720–732 | — | — | ⬜ | *not described yet* |
| 27 | [`isPathDatum_firstPathDatum`](27-isPathDatum_firstPathDatum.md) | lemma | 735–767 | — | — | ⬜ | *not described yet* |
| 28 | [`sum_firstPathDatum_mul`](28-sum_firstPathDatum_mul.md) | lemma | 770–800 | — | — | ⬜ | *not described yet* |
| 29 | [`card_levelCosets_eq`](29-card_levelCosets_eq.md) | lemma | 803–815 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_diagonalPeriodForm_transposedChain_eq`](30-exists_diagonalPeriodForm_transposedChain_eq.md) | lemma | 818–842 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_isPathDatum_diagonalPeriodForm_eq`](31-exists_isPathDatum_diagonalPeriodForm_eq.md) | lemma | 845–868 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/PathData.lean`](../PathData.lean/README.md) · [`src/New/Determinant/Chain/Moduli.lean`](../../Chain/Moduli.lean/README.md) · [`src/New/OneLift/ComparisonOperator/GluedLattices.lean`](../../../OneLift/ComparisonOperator/GluedLattices.lean/README.md) · [`src/New/UpperBound/Seesaw/LevelIdeles.lean`](../../../UpperBound/Seesaw/LevelIdeles.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/FirstPath.lean`](../FirstPath.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/LastPath.lean`](../LastPath.lean/README.md)
<!-- /frag:index -->
