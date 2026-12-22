<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/FrobeniusFactors.lean -->
# `src/New/UpperBound/ElementaryDivisors/FrobeniusFactors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 879 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [FrobeniusFactors.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/FrobeniusFactors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `frobGenericMatrix`, `parityCofactor`, `substitutionLetterMatrix`, `substitutionOperator`, `letterConj`, `_root_.New.rootVector`, `indexWeight`, `copyWeight`, `scaledIndexWeight`, `entryWeight`](02-frobGenericMatrix-and-9-more.md) | definitions | 68–145 | — | — | ⬜ | *not described yet* |
| 3 | [`_root_.New.mul_adjugate_conj_mul`](03-_root_.New.mul_adjugate_conj_mul.md) | lemma | 148–154 | — | — | ⬜ | *not described yet* |
| 4 | [`letterMatrix_mul_parityCofactor_letterConj_mul`](04-letterMatrix_mul_parityCofactor_letterConj_mul.md) | lemma | 157–182 | — | — | ⬜ | *not described yet* |
| 5 | [`parityCofactor_map`](05-parityCofactor_map.md) | lemma | 185–190 | — | — | ⬜ | *not described yet* |
| 6 | [`letterMatrix_inv_apply_eq_zero`](06-letterMatrix_inv_apply_eq_zero.md) | lemma | 193–204 | — | — | ⬜ | *not described yet* |
| 7 | [`substitutionLetterMatrix_map`](07-substitutionLetterMatrix_map.md) | lemma | 207–247 | — | — | ⬜ | *not described yet* |
| 8 | [`substitutionOperator_map_eq_conj`](08-substitutionOperator_map_eq_conj.md) | lemma | 250–259 | — | — | ⬜ | *not described yet* |
| 9 | [`substitutionOperator_frobeniusCycle_map`](09-substitutionOperator_frobeniusCycle_map.md) | lemma | 262–266 | — | — | ⬜ | *not described yet* |
| 10 | [`substitutionOperator_one`](10-substitutionOperator_one.md) | lemma | 269–279 | — | — | ⬜ | *not described yet* |
| 11 | [`_root_.New.adjugate_transpose_mem`](11-_root_.New.adjugate_transpose_mem.md) | lemma | 282–311 | — | — | ⬜ | *not described yet* |
| 12 | [`_root_.New.symPowMatrix_mem`](12-_root_.New.symPowMatrix_mem.md) | lemma | 314–331 | — | — | ⬜ | *not described yet* |
| 13 | [`_root_.New.reverse_prod_map_range_mem`](13-_root_.New.reverse_prod_map_range_mem.md) | lemma | 334–354 | — | — | ⬜ | *not described yet* |
| 14 | [`parityCofactor_mem`](14-parityCofactor_mem.md) | lemma | 357–370 | — | — | ⬜ | *not described yet* |
| 15 | [`substitutionOperator_mem`](15-substitutionOperator_mem.md) | lemma | 373–420 | — | — | ⬜ | *not described yet* |
| 16 | [`abs_indexWeight_le`](16-abs_indexWeight_le.md) | lemma | 423–430 | — | — | ⬜ | *not described yet* |
| 17 | [`mul_defectWeight_eq_indexWeight_mul`](17-mul_defectWeight_eq_indexWeight_mul.md) | lemma | 433–471 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `_root_.New.mem_gaussFiltration_adicFiltration_iff`, `_root_.New.le_weight_of_mem_gaussFiltration_zero`, `X_mem_gaussFiltration`](18-_root_.New.mem_gaussFiltration_adicFiltration_iff-and-2-more.md) | theorems | 474–496 | — | — | ⬜ | *not described yet* |
| 19 | [`p_dvd_letterConj_pow_sub`](19-p_dvd_letterConj_pow_sub.md) | lemma | 499–540 | — | — | ⬜ | *not described yet* |
| 20 | [`conjFrobGenericMatrix`](20-conjFrobGenericMatrix.md) | def | 543–549 | — | — | ⬜ | *not described yet* |
| 21 | [`conjFrobGenericMatrix_one`](21-conjFrobGenericMatrix_one.md) | lemma | 552–555 | — | — | ⬜ | *not described yet* |
| 22 | [`letterConj_mem_gaussFiltration`](22-letterConj_mem_gaussFiltration.md) | lemma | 558–575 | — | — | ⬜ | *not described yet* |
| 23 | [`conjFrobGenericMatrix_mem_gaussFiltration`](23-conjFrobGenericMatrix_mem_gaussFiltration.md) | lemma | 578–616 | — | — | ⬜ | *not described yet* |
| 24 | [`weight_entryWeight`](24-weight_entryWeight.md) | lemma | 619–644 | — | — | ⬜ | *not described yet* |
| 25 | [`abs_scaledIndexWeight_le`](25-abs_scaledIndexWeight_le.md) | lemma | 647–653 | — | — | ⬜ | *not described yet* |
| 26 | [`abs_entryWeight_le`](26-abs_entryWeight_le.md) | lemma | 656–664 | — | — | ⬜ | *not described yet* |
| 27 | [`abs_scaledIndexWeight_sub_scaledIndexWeight_sub_entryWeight_le`](27-abs_scaledIndexWeight_sub_scaledIndexWeight_sub_entryWeight_.md) | lemma | 667–694 | — | — | ⬜ | *not described yet* |
| 28 | [`substitutionOperator_conj_mem_gaussFiltration`](28-substitutionOperator_conj_mem_gaussFiltration.md) | lemma | 697–755 | — | — | ⬜ | *not described yet* |
| 29 | [`abs_defect_sub_mul_le_one`](29-abs_defect_sub_mul_le_one.md) | lemma | 758–769 | — | — | ⬜ | *not described yet* |
| 30 | [`abs_defect_sub_copyWeight_le`](30-abs_defect_sub_copyWeight_le.md) | lemma | 772–837 | — | — | ⬜ | *not described yet* |
| 31 | [`degree_le_of_coeff_substitutionOperator`](31-degree_le_of_coeff_substitutionOperator.md) | lemma | 840–879 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/ElementaryDivisors/RootLemma.lean`](../RootLemma.lean/README.md)

**Used by files:** [`src/New/UpperBound/ElementaryDivisors/AveragingMap.lean`](../AveragingMap.lean/README.md)
<!-- /frag:index -->
