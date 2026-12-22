<!-- frag:readme file src/Lib/DiscreteSeries/Theta/BlockRule.lean -->
# `src/Lib/DiscreteSeries/Theta/BlockRule.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 492 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [BlockRule.lean](../../../../../../src/Lib/DiscreteSeries/Theta/BlockRule.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–39 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `doubledBlock`, `centredBlock`, `shiftedEntry`](02-doubledBlock-and-2-more.md) | definitions | 42–55 | — | — | ⬜ | *not described yet* |
| 3 | [`IsBlockRule`](03-IsBlockRule.md) | structure | 58–82 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `mem_doubledBlock`, `mem_centredBlock`, `card_doubledBlock`, `card_centredBlock`](04-mem_doubledBlock-and-3-more.md) | theorems | 85–106 | — | — | ⬜ | *not described yet* |
| 5 | [`image_neg_centredBlock`](05-image_neg_centredBlock.md) | lemma | 109–119 | — | — | ⬜ | *not described yet* |
| 6 | [`lt_sign_mul_iff`](06-lt_sign_mul_iff.md) | lemma | 122–129 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_matched_of_entries_eq`](07-exists_matched_of_entries_eq.md) | lemma | 132–167 | — | — | ⬜ | *not described yet* |
| 8 | [`entries_eq_of_exists_matched`](08-entries_eq_of_exists_matched.md) | lemma | 170–197 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `shiftedEntry_injective`, `even_shiftedEntry_add_sub_one`](09-shiftedEntry_injective-and-1-more.md) | theorems | 200–214 | — | — | ⬜ | *not described yet* |
| 10 | [`centredParam_swap_std`](10-centredParam_swap_std.md) | lemma | 217–223 | — | — | ⬜ | *not described yet* |
| 11 | [`isMatchedPair_std_iff`](11-isMatchedPair_std_iff.md) | lemma | 226–234 | — | — | ⬜ | *not described yet* |
| 12 | [`isMatch_std_iff`](12-isMatch_std_iff.md) | lemma | 237–262 | — | — | ⬜ | *not described yet* |
| 13 | [`IsMatch.std_symm`](13-IsMatch.std_symm.md) | lemma | 265–275 | — | — | ⬜ | *not described yet* |
| 14 | [`IsBlockRule.symm`](14-IsBlockRule.symm.md) | theorem | 278–287 | — | — | ⬜ | *not described yet* |
| 15 | [`IsMatch.exists_row_of_le`](15-IsMatch.exists_row_of_le.md) | lemma | 290–298 | — | — | ⬜ | *not described yet* |
| 16 | [`isBlockRule_iff_isMatch_of_le`](16-isBlockRule_iff_isMatch_of_le.md) | lemma | 301–328 | — | — | ⬜ | *not described yet* |
| 17 | [`isBlockRule_iff_isMatch`](17-isBlockRule_iff_isMatch.md) | theorem | 331–339 | — | — | ⬜ | *not described yet* |
| 18 | [`IsBlockRule.neg`](18-IsBlockRule.neg.md) | theorem | 342–369 | — | — | ⬜ | *not described yet* |
| 19 | [`IsBlockRule.neg_signs`](19-IsBlockRule.neg_signs.md) | theorem | 372–380 | — | — | ⬜ | *not described yet* |
| 20 | [`IsBlockRule.shift`](20-IsBlockRule.shift.md) | theorem | 383–400 | — | — | ⬜ | *not described yet* |
| 21 | [`IsBlockRule.shiftedEntry_ne_zero`](21-IsBlockRule.shiftedEntry_ne_zero.md) | lemma | 403–410 | — | — | ⬜ | *not described yet* |
| 22 | [`isBlockRule_iff_of_offsets`](22-isBlockRule_iff_of_offsets.md) | theorem | 413–445 | — | — | ⬜ | *not described yet* |
| 23 | [`isBlockRule_iff_of_character`](23-isBlockRule_iff_of_character.md) | theorem | 448–465 | — | — | ⬜ | *not described yet* |
| 24 | [`isBlockRule_iff_of_character_conj`](24-isBlockRule_iff_of_character_conj.md) | theorem | 468–492 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Theta/FockDualPair.lean`](../FockDualPair.lean/README.md)

**Used by files:** [`src/Lib/Weil/Lift.lean`](../../../Weil/Lift.lean/README.md) · [`src/New/UpperBound/Objects/InsertBlock.lean`](../../../../New/UpperBound/Objects/InsertBlock.lean/README.md)
<!-- /frag:index -->
