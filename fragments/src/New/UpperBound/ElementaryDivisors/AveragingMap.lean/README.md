<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/AveragingMap.lean -->
# `src/New/UpperBound/ElementaryDivisors/AveragingMap.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 662 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [AveragingMap.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/AveragingMap.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–78 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `map_eq_sum_coeff_mul`, `dvd_map_of_forall_monomial`](02-map_eq_sum_coeff_mul-and-1-more.md) | theorems | 81–95 | — | — | ⬜ | *not described yet* |
| 3 | [`tensorDual`](03-tensorDual.md) | def | 98–103 | — | — | ⬜ | *not described yet* |
| 4 | [`tensorDual_prod_rename`](04-tensorDual_prod_rename.md) | lemma | 106–117 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `tensorDual_monomial`, `tensorDual_eq_sum`](05-tensorDual_monomial-and-1-more.md) | theorems | 120–132 | — | — | ⬜ | *not described yet* |
| 6 | [`tensorDual_evalAtOne`](06-tensorDual_evalAtOne.md) | lemma | 135–144 | — | — | ⬜ | *not described yet* |
| 7 | [`tensorDualExcept`](07-tensorDualExcept.md) | def | 147–153 | — | — | ⬜ | *not described yet* |
| 8 | [`map_tensorDualExcept`](08-map_tensorDualExcept.md) | lemma | 156–166 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_of_not_dvd_coeff_tensorDualExcept`](09-exists_of_not_dvd_coeff_tensorDualExcept.md) | lemma | 169–191 | — | — | ⬜ | *not described yet* |
| 10 | [`tensorDualExcept_mem_restrictTotalDegree`](10-tensorDualExcept_mem_restrictTotalDegree.md) | lemma | 194–203 | — | — | ⬜ | *not described yet* |
| 11 | [`frobContraction`](11-frobContraction.md) | def | 206–219 | — | — | ⬜ | *not described yet* |
| 12 | [`frobContraction_evalAtOne`](12-frobContraction_evalAtOne.md) | lemma | 222–239 | — | — | ⬜ | *not described yet* |
| 13 | [`letterRep_mul_frobContraction`](13-letterRep_mul_frobContraction.md) | lemma | 242–298 | — | — | ⬜ | *not described yet* |
| 14 | [`contractOtherCopies`](14-contractOtherCopies.md) | def | 301–312 | — | — | ⬜ | *not described yet* |
| 15 | [`map_contractOtherCopies`](15-map_contractOtherCopies.md) | lemma | 315–339 | — | — | ⬜ | *not described yet* |
| 16 | [`map_contractOtherCopies_one`](16-map_contractOtherCopies_one.md) | lemma | 342–350 | — | — | ⬜ | *not described yet* |
| 17 | [`conjSubst_contractOtherCopies_one`](17-conjSubst_contractOtherCopies_one.md) | lemma | 353–380 | — | — | ⬜ | *not described yet* |
| 18 | [`contractOtherCopies_one_mem_restrictTotalDegree`](18-contractOtherCopies_one_mem_restrictTotalDegree.md) | lemma | 383–394 | — | — | ⬜ | *not described yet* |
| 19 | [`abs_weight_div_sub_defect_le`](19-abs_weight_div_sub_defect_le.md) | lemma | 397–443 | — | — | ⬜ | *not described yet* |
| 20 | [`lt_weight_and_lt_defect_of_not_dvd_coeff_contractOtherCopies`](20-lt_weight_and_lt_defect_of_not_dvd_coeff_contractOtherCopies.md) | lemma | 446–481 | — | — | ⬜ | *not described yet* |
| 21 | [`partialAverage`](21-partialAverage.md) | def | 484–493 | — | — | ⬜ | *not described yet* |
| 22 | [`partialAverage_empty`](22-partialAverage_empty.md) | lemma | 496–500 | — | — | ⬜ | *not described yet* |
| 23 | [`partialAverage_univ_mulVec_mem_defectConditions`](23-partialAverage_univ_mulVec_mem_defectConditions.md) | lemma | 503–535 | — | — | ⬜ | *not described yet* |
| 24 | [`pow_dvd_pairing_partialAverage_insert_sub`](24-pow_dvd_pairing_partialAverage_insert_sub.md) | lemma | 538–602 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_average_mem_defectConditions_and_dvd_sub`](25-exists_average_mem_defectConditions_and_dvd_sub.md) | theorem | 605–662 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/ElementaryDivisors/Edges.lean`](../Edges.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/FrobeniusFactors.lean`](../FrobeniusFactors.lean/README.md)

**Used by files:** [`src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean`](../ElementaryDivisorTheorem.lean/README.md)
<!-- /frag:index -->
