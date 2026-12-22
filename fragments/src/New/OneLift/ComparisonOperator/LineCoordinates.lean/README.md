<!-- frag:readme file src/New/OneLift/ComparisonOperator/LineCoordinates.lean -->
# `src/New/OneLift/ComparisonOperator/LineCoordinates.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 817 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [LineCoordinates.lean](../../../../../../src/New/OneLift/ComparisonOperator/LineCoordinates.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`New.HasWeightNormSqLe`](02-New.HasWeightNormSqLe.md) | def | 57–60 | — | — | ⬜ | *not described yet* |
| 3 | [`New.HasWeightNormSqLe.nonneg`](03-New.HasWeightNormSqLe.nonneg.md) | lemma | 63–67 | — | — | ⬜ | *not described yet* |
| 4 | [`New.HasWeightNormSqLe.one`](04-New.HasWeightNormSqLe.one.md) | lemma | 70–76 | — | — | ⬜ | *not described yet* |
| 5 | [`New.HasWeightNormSqLe.mul`](05-New.HasWeightNormSqLe.mul.md) | lemma | 79–96 | — | — | ⬜ | *not described yet* |
| 6 | [`New.HasWeightNormSqLe.prod`](06-New.HasWeightNormSqLe.prod.md) | lemma | 99–106 | — | — | ⬜ | *not described yet* |
| 7 | [`New.HasWeightNormSqLeIf`](07-New.HasWeightNormSqLeIf.md) | def | 109–113 | — | — | ⬜ | *not described yet* |
| 8 | [`New.hasWeightNormSqLeIf_iff`](08-New.hasWeightNormSqLeIf_iff.md) | lemma | 116–122 | — | — | ⬜ | *not described yet* |
| 9 | [`New.HasWeightNormSqLeIf.prod`](09-New.HasWeightNormSqLeIf.prod.md) | lemma | 125–134 | — | — | ⬜ | *not described yet* |
| 10 | [`New.eval_weylKernel_single_eq_det`](10-New.eval_weylKernel_single_eq_det.md) | lemma | 137–146 | — | — | ⬜ | *not described yet* |
| 11 | [`New.exists_toPoly_single_eq`](11-New.exists_toPoly_single_eq.md) | lemma | 149–196 | — | — | ⬜ | *not described yet* |
| 12 | [`New.exists_toPoly_eq_det_and_weylNormSq_le`](12-New.exists_toPoly_eq_det_and_weylNormSq_le.md) | lemma | 199–241 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `RowChoice.classRep`, `RowChoice.rows`, `ChoiceIndex.matrix`, `ChoiceIndex.rowChoice`, `AddedIndex`, `regroupEquiv`, `posEquiv`](13-RowChoice.classRep-and-6-more.md) | definitions | 244–298 | — | — | ⬜ | *not described yet* |
| 14 | [`constantRows`](14-constantRows.md) | def | 301–313 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `stackedDetProdCoords`, `forgetTwist`](15-stackedDetProdCoords-and-1-more.md) | definitions | 316–333 | — | — | ⬜ | *not described yet* |
| 16 | [`addedDatum`](16-addedDatum.md) | def | 336–348 | — | — | ⬜ | *not described yet* |
| 17 | [`leftSideSeries`](17-leftSideSeries.md) | def | 351–373 | — | — | ⬜ | *not described yet* |
| 18 | [`card_detIndex_eq_sum`](18-card_detIndex_eq_sum.md) | lemma | 376–412 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `card_detIndex_le`, `card_detIndex`](19-card_detIndex_le-and-1-more.md) | theorems | 415–433 | — | — | ⬜ | *not described yet* |
| 20 | [`prod_sum_norm_sq_le_M_pow`](20-prod_sum_norm_sq_le_M_pow.md) | lemma | 436–462 | — | — | ⬜ | *not described yet* |
| 21 | [`IsSmallSpecialization`](21-IsSmallSpecialization.md) | structure | 465–472 | — | — | ⬜ | *not described yet* |
| 22 | [`hasWeightNormSqLeIf_stackedDet`](22-hasWeightNormSqLeIf_stackedDet.md) | lemma | 475–548 | — | — | ⬜ | *not described yet* |
| 23 | [`hasWeightNormSqLeIf_stackedDetProd`](23-hasWeightNormSqLeIf_stackedDetProd.md) | lemma | 551–585 | — | — | ⬜ | *not described yet* |
| 24 | [`comp_eval_stackedDetProdCoords_eq_of_toPoly_eq`](24-comp_eval_stackedDetProdCoords_eq_of_toPoly_eq.md) | lemma | 588–603 | — | — | ⬜ | *not described yet* |
| 25 | [`toPoly_comp_eval_stackedDetProdCoords`](25-toPoly_comp_eval_stackedDetProdCoords.md) | lemma | 606–616 | — | — | ⬜ | *not described yet* |
| 26 | [`weylNormSq_comp_eval_stackedDetProdCoords_le`](26-weylNormSq_comp_eval_stackedDetProdCoords_le.md) | lemma | 619–632 | — | — | ⬜ | *not described yet* |
| 27 | [`weylNormSq_stackedDetProdCoords_le`](27-weylNormSq_stackedDetProdCoords_le.md) | lemma | 635–650 | — | — | ⬜ | *not described yet* |
| 28 | [`toPoly_stackedDetProdCoords`](28-toPoly_stackedDetProdCoords.md) | lemma | 653–672 | — | — | ⬜ | *not described yet* |
| 29 | [`aeval_smul_X_stackedDetProdCoords`](29-aeval_smul_X_stackedDetProdCoords.md) | lemma | 675–708 | — | — | ⬜ | *not described yet* |
| 30 | [`inFirstCols_stackedDetProd_mem_range`](30-inFirstCols_stackedDetProd_mem_range.md) | lemma | 711–733 | — | — | ⬜ | *not described yet* |
| 31 | [`IsHomogeneousOverEntries`](31-IsHomogeneousOverEntries.md) | structure | 736–745 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_isHomogeneousOverEntries_smul_stackedDetProdCoords`](32-exists_isHomogeneousOverEntries_smul_stackedDetProdCoords.md) | lemma | 748–817 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/OneLift/ComparisonOperator/DeterminantProducts.lean`](../DeterminantProducts.lean/README.md) · [`src/New/OneLift/ComparisonOperator/GluedLattices.lean`](../GluedLattices.lean/README.md)

**Used by files:** [`src/New/OneLift/ComparisonOperator/FirstFactors.lean`](../FirstFactors.lean/README.md)
<!-- /frag:index -->
