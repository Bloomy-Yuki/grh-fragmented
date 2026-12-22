<!-- frag:readme file src/Lib/DiscreteSeries/Holomorphic/PeaksAwayFromCusp.lean -->
# `src/Lib/DiscreteSeries/Holomorphic/PeaksAwayFromCusp.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 659 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [PeaksAwayFromCusp.lean](../../../../../../src/Lib/DiscreteSeries/Holomorphic/PeaksAwayFromCusp.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Rows.exists_int_separating`](02-New.Rows.exists_int_separating.md) | lemma | 59–72 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Rows.sum_filter_lt_add_one`](03-New.Rows.sum_filter_lt_add_one.md) | lemma | 75–80 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Rows.transvection_gram`](04-New.Rows.transvection_gram.md) | lemma | 83–94 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Rows.exists_unitary_mul_triangular_of_pos`](05-New.Rows.exists_unitary_mul_triangular_of_pos.md) | lemma | 97–169 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Rows.sum_mul_le_of_sign_mul_nonneg`](06-New.Rows.sum_mul_le_of_sign_mul_nonneg.md) | lemma | 172–188 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Rows.sum_mul_le_of_sign_mul_nonpos`](07-New.Rows.sum_mul_le_of_sign_mul_nonpos.md) | lemma | 191–207 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Rows.one_sub_mul_sum_filter_pos`](08-New.Rows.one_sub_mul_sum_filter_pos.md) | lemma | 210–233 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Rows.sum_log_sub_log_eq`](09-New.Rows.sum_log_sub_log_eq.md) | lemma | 236–249 | — | — | ⬜ | *not described yet* |
| 10 | [`New.Rows.mul_log_sub_log_nonneg`](10-New.Rows.mul_log_sub_log_nonneg.md) | lemma | 252–258 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Rows.exists_unitary_mul_triangular`](11-New.Rows.exists_unitary_mul_triangular.md) | lemma | 261–333 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Rows.transvection_mul`](12-New.Rows.transvection_mul.md) | lemma | 336–343 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Rows.exists_unitary_mul_triangular_upperHalfPlane`](13-New.Rows.exists_unitary_mul_triangular_upperHalfPlane.md) | lemma | 346–363 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Rows.norm_I_le_of_periodic`](14-New.Rows.norm_I_le_of_periodic.md) | lemma | 366–389 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Rows.IsPeak`](15-New.Rows.IsPeak.md) | structure | 392–397 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `norm_le`, `ne_zero`, `of_norm_le`](16-norm_le-and-2-more.md) | theorems | 400–414 | — | — | ⬜ | *not described yet* |
| 17 | [`New.Rows.exists_isPeak`](17-New.Rows.exists_isPeak.md) | lemma | 417–427 | — | — | ⬜ | *not described yet* |
| 18 | [`New.Rows.exists_isPeak_of_mem_rapidOfLevel`](18-New.Rows.exists_isPeak_of_mem_rapidOfLevel.md) | lemma | 430–437 | — | — | ⬜ | *not described yet* |
| 19 | [`New.Rows.tendsto_prod_div_sqrt_atImInfty`](19-New.Rows.tendsto_prod_div_sqrt_atImInfty.md) | lemma | 440–449 | — | — | ⬜ | *not described yet* |
| 20 | [`New.Rows.norm_le_of_transvection_invariant`](20-New.Rows.norm_le_of_transvection_invariant.md) | lemma | 452–538 | — | — | ⬜ | *not described yet* |
| 21 | [`New.Rows.ofMatrix_transvection_mem_Gamma`](21-New.Rows.ofMatrix_transvection_mem_Gamma.md) | lemma | 541–558 | — | — | ⬜ | *not described yet* |
| 22 | [`New.Rows.ofMatrix_transvection_snd_mem_principalLevel`](22-New.Rows.ofMatrix_transvection_snd_mem_principalLevel.md) | lemma | 561–581 | — | — | ⬜ | *not described yet* |
| 23 | [`New.Rows.IsPeak.le_firstMinimum`](23-New.Rows.IsPeak.le_firstMinimum.md) | theorem | 584–659 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/HolomorphicData.lean`](../../../Weil/DualPair/HolomorphicData.lean/README.md)

**Used by files:** [`src/New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean`](../../../../New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean/README.md)
<!-- /frag:index -->
