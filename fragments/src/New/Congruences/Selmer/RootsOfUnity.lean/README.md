<!-- frag:readme file src/New/Congruences/Selmer/RootsOfUnity.lean -->
# `src/New/Congruences/Selmer/RootsOfUnity.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 555 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [RootsOfUnity.lean](../../../../../../src/New/Congruences/Selmer/RootsOfUnity.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–41 | — | — | ⬜ | *not described yet* |
| 2 | [`rootRadius`](02-rootRadius.md) | def | 44–49 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `totient_pow_pos`, `coe_rootRadius`, `ellVal_sub_one_eq_rootRadius`, `strictMono_totient_pow_succ`, `rootRadius_injOn`](03-totient_pow_pos-and-4-more.md) | theorems | 52–82 | — | — | ⬜ | *not described yet* |
| 4 | [`eventually_rootRadius_le`](04-eventually_rootRadius_le.md) | lemma | 85–92 | — | — | ⬜ | *not described yet* |
| 5 | [`radiusExponents`](05-radiusExponents.md) | def | 95–97 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_radiusExponents`](06-mem_radiusExponents.md) | lemma | 100–103 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_lt_mul_sum_radiusExponents`](07-exists_lt_mul_sum_radiusExponents.md) | lemma | 106–124 | — | — | ⬜ | *not described yet* |
| 8 | [`rootsOfValuation`](08-rootsOfValuation.md) | def | 127–134 | — | — | ⬜ | *not described yet* |
| 9 | [`ellVal_of_mem_rootsOfValuation`](09-ellVal_of_mem_rootsOfValuation.md) | lemma | 137–141 | — | — | ⬜ | *not described yet* |
| 10 | [`card_rootsOfValuation_mul`](10-card_rootsOfValuation_mul.md) | lemma | 144–154 | — | — | ⬜ | *not described yet* |
| 11 | [`ellVal_eval_add_card_mul`](11-ellVal_eval_add_card_mul.md) | lemma | 157–180 | — | — | ⬜ | *not described yet* |
| 12 | [`sum_rootRadius_filter_le_min`](12-sum_rootRadius_filter_le_min.md) | lemma | 183–201 | — | — | ⬜ | *not described yet* |
| 13 | [`sum_card_rootsOfValuation_mul_le`](13-sum_card_rootsOfValuation_mul_le.md) | lemma | 204–221 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_card_rootsOfValuation_mul_le`](14-exists_card_rootsOfValuation_mul_le.md) | lemma | 224–240 | — | — | ⬜ | *not described yet* |
| 15 | [`sum_min_ellVal_sub_le`](15-sum_min_ellVal_sub_le.md) | lemma | 243–273 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_isPrimitiveRoot_pow`](16-exists_isPrimitiveRoot_pow.md) | lemma | 276–283 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_sum_min_ellVal_sub_le`](17-exists_sum_min_ellVal_sub_le.md) | lemma | 286–313 | — | — | ⬜ | *not described yet* |
| 18 | [`isUnit_one_add_of_ellVal_pos`](18-isUnit_one_add_of_ellVal_pos.md) | lemma | 316–321 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_rootOfUnity_eval_le_gaussVal_add`](19-exists_rootOfUnity_eval_le_gaussVal_add.md) | theorem | 324–360 | — | — | ⬜ | *not described yet* |
| 20 | [`le_add_of_sum_le_sum_add`](20-le_add_of_sum_le_sum_add.md) | lemma | 363–381 | — | — | ⬜ | *not described yet* |
| 21 | [`freeCoordinate`](21-freeCoordinate.md) | def | 384–388 | — | — | ⬜ | *not described yet* |
| 22 | [`eval_freeCoordinate`](22-eval_freeCoordinate.md) | lemma | 391–404 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_ellVal_eval_update_le_add`](23-exists_ellVal_eval_update_le_add.md) | lemma | 407–456 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_ellVal_eval_piecewise_le_add`](24-exists_ellVal_eval_piecewise_le_add.md) | lemma | 459–507 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_rootsOfUnity_ellVal_eval_le_add`](25-exists_rootsOfUnity_ellVal_eval_le_add.md) | theorem | 510–555 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/NumberTheory/GaussValuation.lean`](../../../../Lib/General/NumberTheory/GaussValuation.lean/README.md)

**Used by files:** [`src/New/Congruences/Selmer/GeneralTheorem.lean`](../GeneralTheorem.lean/README.md)
<!-- /frag:index -->
