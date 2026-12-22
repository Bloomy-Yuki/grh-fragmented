<!-- frag:readme file src/New/Determinant/AuxiliaryForms/Turns.lean -->
# `src/New/Determinant/AuxiliaryForms/Turns.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1082 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [Turns.lean](../../../../../../src/New/Determinant/AuxiliaryForms/Turns.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`Corner`](02-Corner.md) | structure | 70–92 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `oldEdges`, `newEdges`, `char`](03-oldEdges-and-2-more.md) | definitions | 95–116 | — | — | ⬜ | *not described yet* |
| 4 | [`IsTurn`](04-IsTurn.md) | structure | 119–144 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `oldMatrix`, `oldColumn`, `newMatrix`, `newRow`, `oldTuple`, `newTuple`, `columnFourier`, `turned`, `sndGL`, `sumGL`](05-oldMatrix-and-9-more.md) | definitions | 147–209 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `oldColumn_oldTuple`, `newRow_newTuple`, `low_notMem`, `lowExt_notMem`, `high_notMem`, `highExt_notMem`, `oldTuple_apply_of_mem`, `newTuple_apply_of_mem`, `oldTuple_low`, `newTuple_fst`](06-oldColumn_oldTuple-and-9-more.md) | theorems | 212–262 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `oldMatrix_oldTuple`, `newMatrix_newTuple`](07-oldMatrix_oldTuple-and-1-more.md) | theorems | 265–274 | — | — | ⬜ | *not described yet* |
| 8 | [`sum_tuplesOn_oldEdges`](08-sum_tuplesOn_oldEdges.md) | lemma | 277–297 | — | — | ⬜ | *not described yet* |
| 9 | [`sum_tuplesOn_newEdges`](09-sum_tuplesOn_newEdges.md) | lemma | 300–317 | — | — | ⬜ | *not described yet* |
| 10 | [`columnFourier_congr`](10-columnFourier_congr.md) | lemma | 320–336 | — | — | ⬜ | *not described yet* |
| 11 | [`columnFourier_tupleAction`](11-columnFourier_tupleAction.md) | lemma | 339–383 | — | — | ⬜ | *not described yet* |
| 12 | [`hasLeftInv_of_columnFourier_ne_zero`](12-hasLeftInv_of_columnFourier_ne_zero.md) | lemma | 386–407 | — | — | ⬜ | *not described yet* |
| 13 | [`newRow_tupleAction`](13-newRow_tupleAction.md) | lemma | 410–417 | — | — | ⬜ | *not described yet* |
| 14 | [`newMatrix_tupleAction`](14-newMatrix_tupleAction.md) | lemma | 420–430 | — | — | ⬜ | *not described yet* |
| 15 | [`areMatched_columnFourier`](15-areMatched_columnFourier.md) | lemma | 433–449 | — | — | ⬜ | *not described yet* |
| 16 | [`turned_tupleAction`](16-turned_tupleAction.md) | lemma | 452–491 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_turned_eq`](17-exists_turned_eq.md) | lemma | 494–511 | — | — | ⬜ | *not described yet* |
| 18 | [`hasLeftInv_of_turned_ne_zero`](18-hasLeftInv_of_turned_ne_zero.md) | lemma | 514–543 | — | — | ⬜ | *not described yet* |
| 19 | [`isSumOfRootsOfUnity_turned`](19-isSumOfRootsOfUnity_turned.md) | lemma | 546–565 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_isPathDatum`](20-exists_isPathDatum.md) | theorem | 568–599 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_eq_of_squareLaw`](21-sum_eq_of_squareLaw.md) | lemma | 602–647 | — | — | ⬜ | *not described yet* |
| 22 | [`turnRatio`](22-turnRatio.md) | def | 650–663 | — | — | ⬜ | *not described yet* |
| 23 | [`squarePair`](23-squarePair.md) | def | 666–684 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `isRamified_squarePair`, `isRamifiedRatio_turnRatio`, `isRamifiedRatio_turnRatio_of_mem`, `card_gridIndex_square`, `charOfTamePart_gridModulus_mul`](24-isRamified_squarePair-and-4-more.md) | theorems | 687–718 | — | — | ⬜ | *not described yet* |
| 25 | [`edgeChar_columnEdge_mul_rowEdge`](25-edgeChar_columnEdge_mul_rowEdge.md) | lemma | 721–733 | — | — | ⬜ | *not described yet* |
| 26 | [`gridChar_mul_gridChar_eq_rankTwist`](26-gridChar_mul_gridChar_eq_rankTwist.md) | lemma | 736–757 | — | — | ⬜ | *not described yet* |
| 27 | [`card_gridIndex_square_le`](27-card_gridIndex_square_le.md) | lemma | 760–772 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_squareLaw_grid_hasAbsUpToNormPower`](28-exists_squareLaw_grid_hasAbsUpToNormPower.md) | lemma | 775–850 | — | — | ⬜ | *not described yet* |
| 29 | [`TransfersPeriods`](29-TransfersPeriods.md) | def | 853–878 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `TransfersPeriods.refl`, `TransfersPeriods.mono`](30-TransfersPeriods.refl-and-1-more.md) | theorems | 881–891 | — | — | ⬜ | *not described yet* |
| 31 | [`TransfersPeriods.trans`](31-TransfersPeriods.trans.md) | lemma | 894–903 | — | — | ⬜ | *not described yet* |
| 32 | [`innerCorner`](32-innerCorner.md) | abbrev | 906–917 | — | — | ⬜ | *not described yet* |
| 33 | [`isTurn_innerCorner`](33-isTurn_innerCorner.md) | lemma | 920–943 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `edges_eq_oldEdges_innerCorner`, `edges_update_eq_newEdges_innerCorner`](34-edges_eq_oldEdges_innerCorner-and-1-more.md) | theorems | 946–961 | — | — | ⬜ | *not described yet* |
| 35 | [`sum_formMap_eq_of_squareLaw`](35-sum_formMap_eq_of_squareLaw.md) | lemma | 964–1014 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_transfersPeriods_off_diagonal`](36-exists_transfersPeriods_off_diagonal.md) | lemma | 1017–1082 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/PathData.lean`](../PathData.lean/README.md) · [`src/New/Determinant/Chain/Moduli.lean`](../../Chain/Moduli.lean/README.md) · [`src/New/Determinant/Exchange/OneSquare.lean`](../../Exchange/OneSquare.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/DiagonalTurns.lean`](../DiagonalTurns.lean/README.md)
<!-- /frag:index -->
