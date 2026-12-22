<!-- frag:readme file src/Lib/General/LinearAlgebra/MinorProducts.lean -->
# `src/Lib/General/LinearAlgebra/MinorProducts.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 515 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [MinorProducts.lean](../../../../../../src/Lib/General/LinearAlgebra/MinorProducts.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `DiscreteSeries.neg_sum_abs_le_and_le_sum_abs`, `weightMinors_transpose`, `conj_weightMinors`](02-DiscreteSeries.neg_sum_abs_le_and_le_sum_abs-and-2-more.md) | theorems | 45–60 | — | — | ⬜ | *not described yet* |
| 3 | [`weightMinors_neg`](03-weightMinors_neg.md) | theorem | 63–78 | — | — | ⬜ | *not described yet* |
| 4 | [`weightMinors_eq_det_zpow_mul_prod`](04-weightMinors_eq_det_zpow_mul_prod.md) | theorem | 81–112 | — | — | ⬜ | *not described yet* |
| 5 | [`analyticAt_weightMinors`](05-analyticAt_weightMinors.md) | lemma | 115–129 | — | — | ⬜ | *not described yet* |
| 6 | [`weightMinors_const`](06-weightMinors_const.md) | theorem | 132–135 | — | — | ⬜ | *not described yet* |
| 7 | [`weightMinors_add_ite`](07-weightMinors_add_ite.md) | theorem | 138–175 | — | — | ⬜ | *not described yet* |
| 8 | [`DiscreteSeries.weightMinors_ite_eq_zpow`](08-DiscreteSeries.weightMinors_ite_eq_zpow.md) | theorem | 178–182 | — | — | ⬜ | *not described yet* |
| 9 | [`weightMinors_diagonal_mul`](09-weightMinors_diagonal_mul.md) | lemma | 185–208 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `weightMinors_one`, `weightMinors_diagonal`, `DiscreteSeries.det_eq_prod_diag_of_blockTriangular`, `IsBorelMatrix.mul`, `IsBorelMatrix.inv`, `IsBorelMatrix.diag_ne_zero`, `IsBorelMatrix.mul_apply_diag`](10-weightMinors_one-and-6-more.md) | theorems | 211–250 | — | — | ⬜ | *not described yet* |
| 11 | [`IsBorelMatrix.inv_apply_diag`](11-IsBorelMatrix.inv_apply_diag.md) | theorem | 253–259 | — | — | ⬜ | *not described yet* |
| 12 | [`New.fischer_det_inequality`](12-New.fischer_det_inequality.md) | theorem | 262–284 | — | — | ⬜ | *not described yet* |
| 13 | [`New.fischer_inequality`](13-New.fischer_inequality.md) | theorem | 287–301 | — | — | ⬜ | *not described yet* |
| 14 | [`New.hadamard_det_inequality`](14-New.hadamard_det_inequality.md) | lemma | 304–325 | — | — | ⬜ | *not described yet* |
| 15 | [`enumSubset`](15-enumSubset.md) | abbrev | 328–345 | — | — | ⬜ | *not described yet* |
| 16 | [`alternatingMap_eq_sum_minors`](16-alternatingMap_eq_sum_minors.md) | lemma | 348–370 | — | — | ⬜ | *not described yet* |
| 17 | [`det_mul_eq_sum_minors`](17-det_mul_eq_sum_minors.md) | theorem | 373–387 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_alternatingMap_det_fromCols`](18-exists_alternatingMap_det_fromCols.md) | lemma | 390–415 | — | — | ⬜ | *not described yet* |
| 19 | [`det_fromCols_eq_sum_minors`](19-det_fromCols_eq_sum_minors.md) | theorem | 418–438 | — | — | ⬜ | *not described yet* |
| 20 | [`norm_det_fromCols_one_submatrix`](20-norm_det_fromCols_one_submatrix.md) | lemma | 441–461 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_norm_det_fromCols_sq_le`](21-sum_norm_det_fromCols_sq_le.md) | theorem | 464–515 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/Defs.lean`](../../../DiscreteSeries/FlenstedJensen/Defs.lean/README.md) · [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../Analysis/HolomorphicIntegrals.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Holomorphic/MaximalCompactMinors.lean`](../../../DiscreteSeries/Holomorphic/MaximalCompactMinors.lean/README.md) · [`src/Lib/GLn/SchurModule/TensorModel.lean`](../../../GLn/SchurModule/TensorModel.lean/README.md) · [`src/Lib/General/LinearAlgebra/GramDeterminant.lean`](../GramDeterminant.lean/README.md)
<!-- /frag:index -->
