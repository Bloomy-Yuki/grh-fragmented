<!-- frag:readme file src/New/Appendix/DiscreteSeries/Periods.lean -->
# `src/New/Appendix/DiscreteSeries/Periods.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 585 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [Periods.lean](../../../../../../src/New/Appendix/DiscreteSeries/Periods.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`norm_mul_sub_mul_le`](02-norm_mul_sub_mul_le.md) | lemma | 67–79 | — | — | ⬜ | *not described yet* |
| 3 | [`norm_le_two_mul_re_add`](03-norm_le_two_mul_re_add.md) | lemma | 82–89 | — | — | ⬜ | *not described yet* |
| 4 | [`inv_one_add_sq_pow_le_exp_pow_four`](04-inv_one_add_sq_pow_le_exp_pow_four.md) | lemma | 92–108 | — | — | ⬜ | *not described yet* |
| 5 | [`le_pow_mul_of_le`](05-le_pow_mul_of_le.md) | lemma | 111–144 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `eighteen_mul_le_of_mul_pow_three_le`, `IsLaplaceDatum.norm_laplaceIntegrand`](06-eighteen_mul_le_of_mul_pow_three_le-and-1-more.md) | theorems | 147–166 | — | — | ⬜ | *not described yet* |
| 7 | [`IsLaplaceDatum.norm_laplaceIntegrand_le_of_far`](07-IsLaplaceDatum.norm_laplaceIntegrand_le_of_far.md) | lemma | 169–193 | — | — | ⬜ | *not described yet* |
| 8 | [`coe_sum_eq_fromBlocks`](08-coe_sum_eq_fromBlocks.md) | lemma | 196–201 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_coe_sum_eq_max`](09-norm_coe_sum_eq_max.md) | lemma | 204–210 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_sum_sub_one`](10-norm_sum_sub_one.md) | lemma | 213–223 | — | — | ⬜ | *not described yet* |
| 11 | [`isProperMap_sum`](11-isProperMap_sum.md) | lemma | 226–245 | — | — | ⬜ | *not described yet* |
| 12 | [`IsLaplaceDatum.one_div_four_le_norm_laplaceIntegrand`](12-IsLaplaceDatum.one_div_four_le_norm_laplaceIntegrand.md) | lemma | 248–273 | — | — | ⬜ | *not described yet* |
| 13 | [`IsLaplaceDatum.norm_laplaceIntegrand_le_mul_re_add_of_near`](13-IsLaplaceDatum.norm_laplaceIntegrand_le_mul_re_add_of_near.md) | lemma | 276–333 | — | — | ⬜ | *not described yet* |
| 14 | [`IsLaplaceDatum.norm_laplaceIntegrand_le_mul_re_add`](14-IsLaplaceDatum.norm_laplaceIntegrand_le_mul_re_add.md) | lemma | 336–373 | — | — | ⬜ | *not described yet* |
| 15 | [`IsLaplaceDatum.norm_laplaceIntegrand_le_pow`](15-IsLaplaceDatum.norm_laplaceIntegrand_le_pow.md) | lemma | 376–396 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_le_two_mul_re_add_mul`](16-norm_le_two_mul_re_add_mul.md) | lemma | 399–409 | — | — | ⬜ | *not described yet* |
| 17 | [`IsLaplaceDatum.norm_laplaceIntegrand_le_two_mul_re_add_mul_pow`](17-IsLaplaceDatum.norm_laplaceIntegrand_le_two_mul_re_add_mul_p.md) | lemma | 412–444 | — | — | ⬜ | *not described yet* |
| 18 | [`IsLaplaceDatum.norm_laplaceIntegrand_le_two_mul_re_add`](18-IsLaplaceDatum.norm_laplaceIntegrand_le_two_mul_re_add.md) | lemma | 447–468 | — | — | ⬜ | *not described yet* |
| 19 | [`measureReal_div_four_le`](19-measureReal_div_four_le.md) | lemma | 471–489 | — | — | ⬜ | *not described yet* |
| 20 | [`norm_le_add_one_of_norm_sub_one_le`](20-norm_le_add_one_of_norm_sub_one_le.md) | lemma | 492–496 | — | — | ⬜ | *not described yet* |
| 21 | [`measure_large_ball_le_pow_mul_small_ball`](21-measure_large_ball_le_pow_mul_small_ball.md) | lemma | 499–515 | — | — | ⬜ | *not described yet* |
| 22 | [`IsLaplaceDatum.laplace_method`](22-IsLaplaceDatum.laplace_method.md) | theorem | 518–585 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../../../Lib/General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/New/Appendix/DiscreteSeries/GaussianShape.lean`](../GaussianShape.lean/README.md) · [`src/New/Appendix/DiscreteSeries/Localization.lean`](../Localization.lean/README.md)

**Used by files:** [`src/New/Appendix/DiscreteSeries/PositionGroup.lean`](../PositionGroup.lean/README.md)
<!-- /frag:index -->
