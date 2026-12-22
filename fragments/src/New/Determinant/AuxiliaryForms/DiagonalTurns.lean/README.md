<!-- frag:readme file src/New/Determinant/AuxiliaryForms/DiagonalTurns.lean -->
# `src/New/Determinant/AuxiliaryForms/DiagonalTurns.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 718 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [DiagonalTurns.lean](../../../../../../src/New/Determinant/AuxiliaryForms/DiagonalTurns.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`subdiagEquiv`](02-subdiagEquiv.md) | def | 51–53 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `gridSigns_subdiagEquiv`, `gridSpace_subdiagEquiv`](03-gridSigns_subdiagEquiv-and-1-more.md) | theorems | 56–65 | — | — | ⬜ | *not described yet* |
| 4 | [`subdiagMap`](04-subdiagMap.md) | def | 68–72 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `reindex_subdiagMap`, `height_subdiagMap`](05-reindex_subdiagMap-and-1-more.md) | theorems | 75–86 | — | — | ⬜ | *not described yet* |
| 6 | [`subdiagWeight`](06-subdiagWeight.md) | def | 89–101 | — | — | ⬜ | *not described yet* |
| 7 | [`columnLineKernel`](07-columnLineKernel.md) | def | 104–122 | — | — | ⬜ | *not described yet* |
| 8 | [`columnLineKernel_weightFn`](08-columnLineKernel_weightFn.md) | lemma | 125–137 | — | — | ⬜ | *not described yet* |
| 9 | [`rowLineKernel`](09-rowLineKernel.md) | def | 140–156 | — | — | ⬜ | *not described yet* |
| 10 | [`rowLineKernel_weightFn`](10-rowLineKernel_weightFn.md) | lemma | 159–171 | — | — | ⬜ | *not described yet* |
| 11 | [`diagonalCorner`](11-diagonalCorner.md) | abbrev | 174–189 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `downPath`, `rightPath`](12-downPath-and-1-more.md) | definitions | 192–199 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `edges_downPath`, `edges_rightPath`](13-edges_downPath-and-1-more.md) | theorems | 202–213 | — | — | ⬜ | *not described yet* |
| 14 | [`columnPeriod`](14-columnPeriod.md) | def | 216–233 | — | — | ⬜ | *not described yet* |
| 15 | [`rowPeriod`](15-rowPeriod.md) | def | 236–249 | — | — | ⬜ | *not described yet* |
| 16 | [`gridChar_subdiag`](16-gridChar_subdiag.md) | lemma | 252–256 | — | — | ⬜ | *not described yet* |
| 17 | [`modKernel_eq_columnLineKernel_mul`](17-modKernel_eq_columnLineKernel_mul.md) | lemma | 259–311 | — | — | ⬜ | *not described yet* |
| 18 | [`rowLineKernel_mul_modKernel`](18-rowLineKernel_mul_modKernel.md) | lemma | 314–365 | — | — | ⬜ | *not described yet* |
| 19 | [`isProportional_of_columnPeriod`](19-isProportional_of_columnPeriod.md) | lemma | 368–399 | — | — | ⬜ | *not described yet* |
| 20 | [`IsProportional.exists_rowPeriod_eq_mul`](20-IsProportional.exists_rowPeriod_eq_mul.md) | lemma | 402–423 | — | — | ⬜ | *not described yet* |
| 21 | [`modKernel_eq_sum_single`](21-modKernel_eq_sum_single.md) | lemma | 426–434 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_columnLineKernel_eq`](22-exists_columnLineKernel_eq.md) | lemma | 437–475 | — | — | ⬜ | *not described yet* |
| 23 | [`isTurn_diagonalCorner`](23-isTurn_diagonalCorner.md) | lemma | 478–509 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `char_diagonalCorner`, `card_column_le_vectorCountBound`](24-char_diagonalCorner-and-1-more.md) | theorems | 512–527 | — | — | ⬜ | *not described yet* |
| 25 | [`periodPairing_columnLineKernel_eq`](25-periodPairing_columnLineKernel_eq.md) | lemma | 530–562 | — | — | ⬜ | *not described yet* |
| 26 | [`columnPeriod_eq_mul_rowPeriod`](26-columnPeriod_eq_mul_rowPeriod.md) | lemma | 565–624 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_transfersPeriods_diagonal`](27-exists_transfersPeriods_diagonal.md) | lemma | 627–662 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_transfersPeriods_of_turn`](28-exists_transfersPeriods_of_turn.md) | theorem | 665–687 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_transfersPeriods_first_last`](29-exists_transfersPeriods_first_last.md) | theorem | 690–718 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/Turns.lean`](../Turns.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/SpanningForms.lean`](../SpanningForms.lean/README.md)
<!-- /frag:index -->
