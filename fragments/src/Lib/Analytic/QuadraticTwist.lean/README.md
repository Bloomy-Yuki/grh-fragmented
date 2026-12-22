<!-- frag:readme file src/Lib/Analytic/QuadraticTwist.lean -->
# `src/Lib/Analytic/QuadraticTwist.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 895 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [QuadraticTwist.lean](../../../../../src/Lib/Analytic/QuadraticTwist.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `thetaTailIntegral`, `mollifier`](02-thetaTailIntegral-and-1-more.md) | definitions | 62–72 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `thetaTailIntegral_eq_add`, `integral_norm_thetaSeries_div_nonneg`](03-thetaTailIntegral_eq_add-and-1-more.md) | theorems | 75–89 | — | — | ⬜ | *not described yet* |
| 4 | [`mollifier_differentiableOn_and_bounded`](04-mollifier_differentiableOn_and_bounded.md) | lemma | 92–114 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `norm_integral_cpow_smul_thetaSeries_le`, `norm_mollifier_le`, `norm_cpow_smul_thetaSeries_le`](05-norm_integral_cpow_smul_thetaSeries_le-and-2-more.md) | theorems | 117–142 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_mul_mollifier_sub_le`](06-norm_mul_mollifier_sub_le.md) | lemma | 145–188 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_gaussianMellin_mul_LFunction_le`](07-norm_gaussianMellin_mul_LFunction_le.md) | lemma | 191–211 | — | — | ⬜ | *not described yet* |
| 8 | [`three_lines_bound_of_LFunction_eq_zero`](08-three_lines_bound_of_LFunction_eq_zero.md) | theorem | 214–285 | — | — | ⬜ | *not described yet* |
| 9 | [`eventually_rpow_lt_thetaTailIntegral`](09-eventually_rpow_lt_thetaTailIntegral.md) | theorem | 288–317 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `norm_jacobiSym_le_one`, `norm_mul_jacobiSym_le_one`](10-norm_jacobiSym_le_one-and-1-more.md) | theorems | 320–326 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_dirichletCharacter_eq_jacobiSym`](11-exists_dirichletCharacter_eq_jacobiSym.md) | lemma | 329–343 | — | — | ⬜ | *not described yet* |
| 12 | [`dirichletCharacter_jacobiSym_ne_one`](12-dirichletCharacter_jacobiSym_ne_one.md) | lemma | 346–379 | — | — | ⬜ | *not described yet* |
| 13 | [`norm_sum_jacobiSym_le`](13-norm_sum_jacobiSym_le.md) | lemma | 382–395 | — | — | ⬜ | *not described yet* |
| 14 | [`norm_sum_jacobiSym_ordCompl_le`](14-norm_sum_jacobiSym_ordCompl_le.md) | lemma | 398–414 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_abs_gaussianMonomial_le_rpow`](15-exists_abs_gaussianMonomial_le_rpow.md) | lemma | 417–430 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_mul_abs_gaussianMonomial_mul_le`](16-exists_mul_abs_gaussianMonomial_mul_le.md) | lemma | 433–449 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_summable_ge_of_isSquare`](17-exists_summable_ge_of_isSquare.md) | lemma | 452–484 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_summable_ge_of_isSquare_ordCompl`](18-exists_summable_ge_of_isSquare_ordCompl.md) | lemma | 487–513 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_summable_mul_norm_sum_jacobiSym_le`](19-exists_summable_mul_norm_sum_jacobiSym_le.md) | lemma | 516–567 | — | — | ⬜ | *not described yet* |
| 20 | [`sum_sq_thetaSeries_jacobiSym_le`](20-sum_sq_thetaSeries_jacobiSym_le.md) | theorem | 570–614 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_integral_norm_thetaSeries_div_le`](21-sum_integral_norm_thetaSeries_div_le.md) | lemma | 617–655 | — | — | ⬜ | *not described yet* |
| 22 | [`sum_thetaTailIntegral_le`](22-sum_thetaTailIntegral_le.md) | lemma | 658–670 | — | — | ⬜ | *not described yet* |
| 23 | [`legendreSym_eq_jacobiSym_ordCompl`](23-legendreSym_eq_jacobiSym_ordCompl.md) | lemma | 673–688 | — | — | ⬜ | *not described yet* |
| 24 | [`isPrimitive_quadTwist`](24-isPrimitive_quadTwist.md) | lemma | 691–714 | — | — | ⬜ | *not described yet* |
| 25 | [`IsPrimeWithTwistZero`](25-IsPrimeWithTwistZero.md) | structure | 717–723 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_card_zero_quadTwist_le`](26-exists_card_zero_quadTwist_le.md) | lemma | 726–773 | — | — | ⬜ | *not described yet* |
| 27 | [`IsBadPrime`](27-IsBadPrime.md) | def | 776–779 | — | — | ⬜ | *not described yet* |
| 28 | [`zero_density_quadTwist`](28-zero_density_quadTwist.md) | lemma | 782–843 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_entireL_quadTwist_ne_zero`](29-exists_entireL_quadTwist_ne_zero.md) | lemma | 846–895 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Analytic/DirichletTheta.lean`](../DirichletTheta.lean/README.md) · [`src/Lib/Analytic/EntireLFunction.lean`](../EntireLFunction.lean/README.md)

**Used by files:** [`src/New/Reduction/Zeros/Criterion.lean`](../../../New/Reduction/Zeros/Criterion.lean/README.md)
<!-- /frag:index -->
