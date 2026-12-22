<!-- frag:readme file src/New/UpperBound/Objects/InsertBlock.lean -->
# `src/New/UpperBound/Objects/InsertBlock.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 372 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [InsertBlock.lean](../../../../../../src/New/UpperBound/Objects/InsertBlock.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–36 | — | — | ⬜ | *not described yet* |
| 2 | [`CentreSystem`](02-CentreSystem.md) | structure | 39–51 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `block`, `entries`, `rank`, `lowering`, `CountsFor`, `instance (c : ι) (y : ℤ) : Decidable (X.CountsFor c y)`, `sign`](03-block-and-6-more.md) | definitions | 54–89 | — | — | ⬜ | *not described yet* |
| 4 | [`IsSeparated`](04-IsSeparated.md) | structure | 92–103 | — | — | ⬜ | *not described yet* |
| 5 | [`IsParam`](05-IsParam.md) | structure | 106–117 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsSeparated.subset`, `entries_insert`, `rank_insert`](06-IsSeparated.subset-and-2-more.md) | theorems | 120–137 | — | — | ⬜ | *not described yet* |
| 7 | [`sign_eq_ite_sign_insert`](07-sign_eq_ite_sign_insert.md) | lemma | 140–149 | — | — | ⬜ | *not described yet* |
| 8 | [`IsSeparated.add_length_le_abs_sub_two_mul_centre`](08-IsSeparated.add_length_le_abs_sub_two_mul_centre.md) | lemma | 152–161 | — | — | ⬜ | *not described yet* |
| 9 | [`IsSeparated.disjoint_entries_block`](09-IsSeparated.disjoint_entries_block.md) | lemma | 164–174 | — | — | ⬜ | *not described yet* |
| 10 | [`IsSeparated.card_entries`](10-IsSeparated.card_entries.md) | lemma | 177–186 | — | — | ⬜ | *not described yet* |
| 11 | [`IsSeparated.odd_add_card_of_mem_entries`](11-IsSeparated.odd_add_card_of_mem_entries.md) | lemma | 189–201 | — | — | ⬜ | *not described yet* |
| 12 | [`IsSeparated.rank_mod_two`](12-IsSeparated.rank_mod_two.md) | lemma | 204–216 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `IsParam.add_lowering_mem`, `IsParam.neg_signs`](13-IsParam.add_lowering_mem-and-1-more.md) | theorems | 219–233 | — | — | ⬜ | *not described yet* |
| 14 | [`IsParam.exists_not_countsFor_iff_of_sign_ne`](14-IsParam.exists_not_countsFor_iff_of_sign_ne.md) | lemma | 236–244 | — | — | ⬜ | *not described yet* |
| 15 | [`IsParam.hasGap`](15-IsParam.hasGap.md) | theorem | 247–273 | — | — | ⬜ | *not described yet* |
| 16 | [`IsSeparated.lowering_eq_rank_emod_two`](16-IsSeparated.lowering_eq_rank_emod_two.md) | lemma | 276–286 | — | — | ⬜ | *not described yet* |
| 17 | [`IsParam.card_le_card_insert`](17-IsParam.card_le_card_insert.md) | lemma | 289–293 | — | — | ⬜ | *not described yet* |
| 18 | [`IsParam.image_eq_union_and_sign_ne_iff`](18-IsParam.image_eq_union_and_sign_ne_iff.md) | lemma | 296–317 | — | — | ⬜ | *not described yet* |
| 19 | [`IsParam.isBlockRule_insert_of_down`](19-IsParam.isBlockRule_insert_of_down.md) | theorem | 320–337 | — | — | ⬜ | *not described yet* |
| 20 | [`IsParam.isBlockRule_neg_insert_of_up`](20-IsParam.isBlockRule_neg_insert_of_up.md) | theorem | 340–372 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Theta/BlockRule.lean`](../../../../Lib/DiscreteSeries/Theta/BlockRule.lean/README.md)

**Used by files:** [`src/New/UpperBound/Objects/Parameters.lean`](../Parameters.lean/README.md)
<!-- /frag:index -->
