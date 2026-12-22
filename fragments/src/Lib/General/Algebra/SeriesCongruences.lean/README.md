<!-- frag:readme file src/Lib/General/Algebra/SeriesCongruences.lean -->
# `src/Lib/General/Algebra/SeriesCongruences.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 435 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [SeriesCongruences.lean](../../../../../../src/Lib/General/Algebra/SeriesCongruences.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–43 | — | — | ⬜ | *not described yet* |
| 2 | [`primePowerSeries`](02-primePowerSeries.md) | def | 46–51 | — | — | ⬜ | *not described yet* |
| 3 | [`map_primePowerSeries`](03-map_primePowerSeries.md) | lemma | 54–58 | — | — | ⬜ | *not described yet* |
| 4 | [`primePowerSeries_even_pow`](04-primePowerSeries_even_pow.md) | lemma | 61–80 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_eq_pow_add_pow_of_coeff_mul_ne_zero`](05-exists_eq_pow_add_pow_of_coeff_mul_ne_zero.md) | lemma | 83–97 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_pow_add_pow_eq`](06-exists_pow_add_pow_eq.md) | lemma | 100–107 | — | — | ⬜ | *not described yet* |
| 7 | [`injective_pow_add_one_mul_pow`](07-injective_pow_add_one_mul_pow.md) | lemma | 110–124 | — | — | ⬜ | *not described yet* |
| 8 | [`pow_add_pow_eq_iff`](08-pow_add_pow_eq_iff.md) | lemma | 127–138 | — | — | ⬜ | *not described yet* |
| 9 | [`coeff_primePowerSeries_mul`](09-coeff_primePowerSeries_mul.md) | lemma | 141–162 | — | — | ⬜ | *not described yet* |
| 10 | [`coeff_primePowerSeries_odd_mul_even`](10-coeff_primePowerSeries_odd_mul_even.md) | lemma | 165–174 | — | — | ⬜ | *not described yet* |
| 11 | [`coeff_primePowerSeries_univ_sq`](11-coeff_primePowerSeries_univ_sq.md) | lemma | 177–182 | — | — | ⬜ | *not described yet* |
| 12 | [`hasSum_smul_X_pow_mul_X_pow`](12-hasSum_smul_X_pow_mul_X_pow.md) | lemma | 185–208 | — | — | ⬜ | *not described yet* |
| 13 | [`hasSum_primePowerSeries_odd_mul_even`](13-hasSum_primePowerSeries_odd_mul_even.md) | lemma | 211–223 | — | — | ⬜ | *not described yet* |
| 14 | [`hasSum_primePowerSeries_univ_sq_sub`](14-hasSum_primePowerSeries_univ_sq_sub.md) | lemma | 226–257 | — | — | ⬜ | *not described yet* |
| 15 | [`dvd_sum_pow_sub_sum`](15-dvd_sum_pow_sub_sum.md) | lemma | 260–278 | — | — | ⬜ | *not described yet* |
| 16 | [`C_dvd_iff_forall_dvd_coeff`](16-C_dvd_iff_forall_dvd_coeff.md) | lemma | 281–285 | — | — | ⬜ | *not described yet* |
| 17 | [`degree_le_order_prod_pow`](17-degree_le_order_prod_pow.md) | lemma | 288–296 | — | — | ⬜ | *not described yet* |
| 18 | [`continuous_subst_of_constantCoeff_eq_zero`](18-continuous_subst_of_constantCoeff_eq_zero.md) | lemma | 299–317 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `continuous_pderiv`, `summable_of_finite_order_le`](19-continuous_pderiv-and-1-more.md) | theorems | 320–335 | — | — | ⬜ | *not described yet* |
| 20 | [`summable_smul_pow_pow`](20-summable_smul_pow_pow.md) | lemma | 338–356 | — | — | ⬜ | *not described yet* |
| 21 | [`dvd_iff_norm_le`](21-dvd_iff_norm_le.md) | lemma | 359–370 | — | — | ⬜ | *not described yet* |
| 22 | [`dvd_of_hasSum`](22-dvd_of_hasSum.md) | lemma | 373–379 | — | — | ⬜ | *not described yet* |
| 23 | [`C_dvd_of_hasSum`](23-C_dvd_of_hasSum.md) | lemma | 382–392 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `C_dvd_iff_dvd_coeff`, `dvd_sub_smul_of_dvd_sub`](24-C_dvd_iff_dvd_coeff-and-1-more.md) | theorems | 395–415 | — | — | ⬜ | *not described yet* |
| 25 | [`norm_sub_le_of_norm_one_sub_mul_sub_le`](25-norm_sub_le_of_norm_one_sub_mul_sub_le.md) | lemma | 418–435 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/AdicCompletion.lean`](../AdicCompletion.lean/README.md)

**Used by files:** [`src/New/Derivatives/Divisibility/NormalForm.lean`](../../../../New/Derivatives/Divisibility/NormalForm.lean/README.md) · [`src/New/Derivatives/Divisibility/NullFrames.lean`](../../../../New/Derivatives/Divisibility/NullFrames.lean/README.md) · [`src/New/Derivatives/FormalGroup/Exponent.lean`](../../../../New/Derivatives/FormalGroup/Exponent.lean/README.md)
<!-- /frag:index -->
