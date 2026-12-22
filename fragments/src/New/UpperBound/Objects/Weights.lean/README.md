<!-- frag:readme file src/New/UpperBound/Objects/Weights.lean -->
# `src/New/UpperBound/Objects/Weights.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 735 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [Weights.lean](../../../../../../src/New/UpperBound/Objects/Weights.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`columnCount`](02-columnCount.md) | def | 51–61 | — | — | ⬜ | *not described yet* |
| 3 | [`columnCount_le`](03-columnCount_le.md) | lemma | 64–70 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `lastEntry`, `keptColumns`, `columnsY`, `twiceBlockEntry`](04-lastEntry-and-3-more.md) | definitions | 73–109 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_twiceBlockEntry`](05-sum_twiceBlockEntry.md) | lemma | 112–119 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `n_zero`, `n_succ`, `k_le_n`, `n_pos`, `n_even`, `liftWeight_add`, `liftWeight_succ`, `halfGap_le_liftWeight`](06-n_zero-and-7-more.md) | theorems | 122–153 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `firstRowExcess`, `paramX`](07-firstRowExcess-and-1-more.md) | definitions | 156–170 | — | — | ⬜ | *not described yet* |
| 8 | [`paramX_block`](08-paramX_block.md) | lemma | 173–184 | — | — | ⬜ | *not described yet* |
| 9 | [`weightX`](09-weightX.md) | def | 187–190 | — | — | ⬜ | *not described yet* |
| 10 | [`two_mul_weightX`](10-two_mul_weightX.md) | lemma | 193–202 | — | — | ⬜ | *not described yet* |
| 11 | [`liftDiagram`](11-liftDiagram.md) | def | 205–210 | — | — | ⬜ | *not described yet* |
| 12 | [`weightX_succ`](12-weightX_succ.md) | lemma | 213–233 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `liftDiagram_zero`, `liftDiagram_succ`, `columnCount_one`, `one_lt_k`, `cast_columnCount_k`](13-liftDiagram_zero-and-4-more.md) | theorems | 236–269 | — | — | ⬜ | *not described yet* |
| 14 | [`cast_columnCount_n_succ`](14-cast_columnCount_n_succ.md) | lemma | 272–280 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `columnCount_eq_zero_of_lt_k`, `not_dvd_sub_k`, `columnCount_eq_zero_of_mem_Ioo`, `cast_sum_columnCount_Ioo_k`](15-columnCount_eq_zero_of_lt_k-and-3-more.md) | theorems | 283–310 | — | — | ⬜ | *not described yet* |
| 16 | [`sum_columnCount_Ioo_succ`](16-sum_columnCount_Ioo_succ.md) | lemma | 313–321 | — | — | ⬜ | *not described yet* |
| 17 | [`liftDiagram_eq_sum_columnCount`](17-liftDiagram_eq_sum_columnCount.md) | lemma | 324–347 | — | — | ⬜ | *not described yet* |
| 18 | [`liftDiagram_le`](18-liftDiagram_le.md) | lemma | 350–378 | — | — | ⬜ | *not described yet* |
| 19 | [`weightX_eq`](19-weightX_eq.md) | lemma | 381–396 | — | — | ⬜ | *not described yet* |
| 20 | [`lastEntry_eq`](20-lastEntry_eq.md) | lemma | 399–417 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `two_mul_targetParameter_of_lt`, `targetParameter_k_sub_one_add`](21-two_mul_targetParameter_of_lt-and-1-more.md) | theorems | 420–438 | — | — | ⬜ | *not described yet* |
| 22 | [`sortedParamY`](22-sortedParamY.md) | def | 441–453 | — | — | ⬜ | *not described yet* |
| 23 | [`sortedParamY_n_sub_one`](23-sortedParamY_n_sub_one.md) | lemma | 456–469 | — | — | ⬜ | *not described yet* |
| 24 | [`sortedParamY_block`](24-sortedParamY_block.md) | lemma | 472–487 | — | — | ⬜ | *not described yet* |
| 25 | [`weightY`](25-weightY.md) | def | 490–494 | — | — | ⬜ | *not described yet* |
| 26 | [`sortedParamY_sub_paramX`](26-sortedParamY_sub_paramX.md) | lemma | 497–521 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `twiceBlockEntry_n_sub_one`, `weightY_eq_weightX_add`, `two_mul_weightY`, `keptColumns_le_columnCount`, `keptColumns_eq_zero_of_lt_k`](27-twiceBlockEntry_n_sub_one-and-4-more.md) | theorems | 524–564 | — | — | ⬜ | *not described yet* |
| 28 | [`keptColumns_n_sub_one`](28-keptColumns_n_sub_one.md) | lemma | 567–579 | — | — | ⬜ | *not described yet* |
| 29 | [`sum_columnsY_add_keptColumns`](29-sum_columnsY_add_keptColumns.md) | lemma | 582–592 | — | — | ⬜ | *not described yet* |
| 30 | [`weightY_eq`](30-weightY_eq.md) | lemma | 595–605 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `keptColumns_le_halfGap`, `columnCount_sub_keptColumns_le_halfGap`, `columnsY_le`](31-keptColumns_le_halfGap-and-2-more.md) | theorems | 608–623 | — | — | ⬜ | *not described yet* |
| 32 | [`branchExponent`](32-branchExponent.md) | def | 626–630 | — | — | ⬜ | *not described yet* |
| 33 | [`sum_paramX`](33-sum_paramX.md) | lemma | 633–653 | — | — | ⬜ | *not described yet* |
| 34 | [`sum_sortedParamY`](34-sum_sortedParamY.md) | lemma | 656–684 | — | — | ⬜ | *not described yet* |
| 35 | [`branchExponent_eq`](35-branchExponent_eq.md) | lemma | 687–698 | — | — | ⬜ | *not described yet* |
| 36 | [`branchExponent_eq_sum_columns`](36-branchExponent_eq_sum_columns.md) | lemma | 701–720 | — | — | ⬜ | *not described yet* |
| 37 | [`sum_branchExponent`](37-sum_branchExponent.md) | lemma | 723–735 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Reduction/Data/LevelAndTwists.lean`](../../../Reduction/Data/LevelAndTwists.lean/README.md)

**Used by files:** [`src/New/UpperBound/Objects/Columns.lean`](../Columns.lean/README.md)
<!-- /frag:index -->
