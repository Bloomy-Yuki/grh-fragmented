<!-- frag:readme file src/Lib/ClassField/HeckeL/EulerProduct.lean -->
# `src/Lib/ClassField/HeckeL/EulerProduct.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 661 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [EulerProduct.lean](../../../../../../src/Lib/ClassField/HeckeL/EulerProduct.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsHeckeOfType`, `CharUnramifiedAt`, `heckeCoeff`, `eulerProd`](02-IsHeckeOfType-and-3-more.md) | definitions | 51–81 | — | — | ⬜ | *not described yet* |
| 3 | [`HasPrimeDensity`](03-HasPrimeDensity.md) | def | 84–94 | — | — | ⬜ | *not described yet* |
| 4 | [`ncard_primesOver_le_finrank`](04-ncard_primesOver_le_finrank.md) | lemma | 97–103 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_inv_minFac_sq_le_finrank`](05-sum_inv_minFac_sq_le_finrank.md) | lemma | 106–137 | — | — | ⬜ | *not described yet* |
| 6 | [`summable_absNorm_rpow`](06-summable_absNorm_rpow.md) | lemma | 140–169 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `norm_neg_mul_cpow_le_rpow_of_norm_le_one`, `norm_neg_mul_cpow_le_inv_of_norm_le_one`](07-norm_neg_mul_cpow_le_rpow_of_norm_le_one-and-1-more.md) | theorems | 172–185 | — | — | ⬜ | *not described yet* |
| 8 | [`norm_log_one_add_neg_mul_cpow_sub_ite_le_of_norm_le_one`](08-norm_log_one_add_neg_mul_cpow_sub_ite_le_of_norm_le_one.md) | lemma | 188–217 | — | — | ⬜ | *not described yet* |
| 9 | [`one_add_neg_mul_cpow_mem_slitPlane_of_norm_le_one`](09-one_add_neg_mul_cpow_mem_slitPlane_of_norm_le_one.md) | lemma | 220–225 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_log_one_add_neg_mul_cpow_le_of_norm_le_one`](10-norm_log_one_add_neg_mul_cpow_le_of_norm_le_one.md) | lemma | 228–237 | — | — | ⬜ | *not described yet* |
| 11 | [`eulerProd_eq_exp`](11-eulerProd_eq_exp.md) | lemma | 240–264 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `eulerProd_eq_exp_neg_tsum_log_of_norm_le_one`, `summable_log_one_add_neg_mul_cpow_of_norm_le_one`](12-eulerProd_eq_exp_neg_tsum_log_of_norm_le_one-and-1-more.md) | theorems | 267–280 | — | — | ⬜ | *not described yet* |
| 13 | [`hasProd_eulerProd`](13-hasProd_eulerProd.md) | lemma | 283–292 | — | — | ⬜ | *not described yet* |
| 14 | [`eulerProd_erase`](14-eulerProd_erase.md) | lemma | 295–323 | — | — | ⬜ | *not described yet* |
| 15 | [`hasPrimeDensity_of_tendsto`](15-hasPrimeDensity_of_tendsto.md) | lemma | 326–388 | — | — | ⬜ | *not described yet* |
| 16 | [`eulerProd_ne_zero_and_abs_log_norm_le`](16-eulerProd_ne_zero_and_abs_log_norm_le.md) | lemma | 391–424 | — | — | ⬜ | *not described yet* |
| 17 | [`hasSum_eulerProd`](17-hasSum_eulerProd.md) | lemma | 427–498 | — | — | ⬜ | *not described yet* |
| 18 | [`HasPrimeDensity.sum`](18-HasPrimeDensity.sum.md) | lemma | 501–523 | — | — | ⬜ | *not described yet* |
| 19 | [`HasPrimeDensity.re_le_re`](19-HasPrimeDensity.re_le_re.md) | lemma | 526–572 | — | — | ⬜ | *not described yet* |
| 20 | [`hasPrimeDensity_const`](20-hasPrimeDensity_const.md) | lemma | 575–600 | — | — | ⬜ | *not described yet* |
| 21 | [`frequently_prime_q`](21-frequently_prime_q.md) | lemma | 603–611 | — | — | ⬜ | *not described yet* |
| 22 | [`hasPrimeDensity_card_degree_one`](22-hasPrimeDensity_card_degree_one.md) | lemma | 614–661 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/Ideles.lean`](../../Places/Ideles.lean/README.md)

**Used by files:** [`src/Lib/CM/ChowlaSelberg.lean`](../../../CM/ChowlaSelberg.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/AlgebraicValues.lean`](../../HeckeCharacter/AlgebraicValues.lean/README.md) · [`src/Lib/ClassField/HeckeL/ContinuationAtOne.lean`](../ContinuationAtOne.lean/README.md) · [`src/Lib/SiegelWeil/Mass.lean`](../../../SiegelWeil/Mass.lean/README.md) · [`src/New/Spanning/MainTerm/Frequencies.lean`](../../../../New/Spanning/MainTerm/Frequencies.lean/README.md)
<!-- /frag:index -->
