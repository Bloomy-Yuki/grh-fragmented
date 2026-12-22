<!-- frag:readme file src/Lib/CM/Integrality/IntegralSections.lean -->
# `src/Lib/CM/Integrality/IntegralSections.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 588 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [IntegralSections.lean](../../../../../../src/Lib/CM/Integrality/IntegralSections.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`norm_coeff_le_one_of_norm_eval_le_one`](02-norm_coeff_le_one_of_norm_eval_le_one.md) | lemma | 50–72 | — | — | ⬜ | *not described yet* |
| 3 | [`translatedY_sub_translatedY_neg`](03-translatedY_sub_translatedY_neg.md) | lemma | 75–87 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_eq_theta_pow_mul_eval`](04-exists_eq_theta_pow_mul_eval.md) | lemma | 90–113 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_translatedX_eq`](05-exists_translatedX_eq.md) | lemma | 116–121 | — | — | ⬜ | *not described yet* |
| 6 | [`eq_zero_of_even_of_eq_theta_pow_mul_eval`](06-eq_zero_of_even_of_eq_theta_pow_mul_eval.md) | lemma | 124–149 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `exists_eq_theta_pow_mul_eval_of_even`, `monomialDeg_sub_sub`, `eq_of_mem_sections_of_eq_off_translate`](07-exists_eq_theta_pow_mul_eval_of_even-and-2-more.md) | theorems | 152–170 | — | — | ⬜ | *not described yet* |
| 8 | [`theta_pow_mul_eval_eq_sum`](08-theta_pow_mul_eval_eq_sum.md) | lemma | 173–183 | — | — | ⬜ | *not described yet* |
| 9 | [`theta_pow_mul_eval_eq_sum_range`](09-theta_pow_mul_eval_eq_sum_range.md) | lemma | 186–196 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_mem_span_monomialSection_eq_theta_pow_mul_eval`](10-exists_mem_span_monomialSection_eq_theta_pow_mul_eval.md) | lemma | 199–213 | — | — | ⬜ | *not described yet* |
| 11 | [`taylorVia_eq_of_eq_theta_pow_mul_eval`](11-taylorVia_eq_of_eq_theta_pow_mul_eval.md) | lemma | 216–225 | — | — | ⬜ | *not described yet* |
| 12 | [`torsionValue_theta_neg`](12-torsionValue_theta_neg.md) | lemma | 228–235 | — | — | ⬜ | *not described yet* |
| 13 | [`HasIntegralValues.norm_le_one_of_eq_theta_pow_mul`](13-HasIntegralValues.norm_le_one_of_eq_theta_pow_mul.md) | lemma | 238–244 | — | — | ⬜ | *not described yet* |
| 14 | [`squarePair_snd`](14-squarePair_snd.md) | lemma | 247–255 | — | — | ⬜ | *not described yet* |
| 15 | [`halvingPoint`](15-halvingPoint.md) | def | 258–259 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `two_pow_mul_halvingPoint`, `two_mul_halvingPoint_succ`, `two_pow_mul_two_t_mem`, `two_pow_mul_halvingPoint_mem`, `isTorsion_halvingPoint`, `eq_one_of_sq_mul_eq_one`](16-two_pow_mul_halvingPoint-and-5-more.md) | theorems | 262–290 | — | — | ⬜ | *not described yet* |
| 17 | [`norm_det_squarePair_halvingPoint`](17-norm_det_squarePair_halvingPoint.md) | lemma | 293–310 | — | — | ⬜ | *not described yet* |
| 18 | [`norm_torsionValue_theta_halvingPoint`](18-norm_torsionValue_theta_halvingPoint.md) | lemma | 313–333 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_torsionValue_sigma_halvingPoint`](19-norm_torsionValue_sigma_halvingPoint.md) | lemma | 336–355 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `add_t_notMem_of_norm_eq_one`, `norm_translatedX_le_one`, `norm_translatedY_le_one`](20-add_t_notMem_of_norm_eq_one-and-2-more.md) | theorems | 358–378 | — | — | ⬜ | *not described yet* |
| 21 | [`norm_translatedX_halvingPoint_sub`](21-norm_translatedX_halvingPoint_sub.md) | lemma | 381–399 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_deriv_translatedX_halvingPoint`](22-norm_deriv_translatedX_halvingPoint.md) | lemma | 402–415 | — | — | ⬜ | *not described yet* |
| 23 | [`norm_coeff_le_one_of_norm_eval_halvingPoint_le_one`](23-norm_coeff_le_one_of_norm_eval_halvingPoint_le_one.md) | lemma | 418–428 | — | — | ⬜ | *not described yet* |
| 24 | [`norm_coeff_le_one_of_hasIntegralValues`](24-norm_coeff_le_one_of_hasIntegralValues.md) | lemma | 431–469 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_span_monomialSection`](25-mem_span_monomialSection.md) | lemma | 472–494 | — | — | ⬜ | *not described yet* |
| 26 | [`IsIntegralEvenExpansion`](26-IsIntegralEvenExpansion.md) | structure | 497–509 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_polynomial_of_even`](27-exists_polynomial_of_even.md) | lemma | 512–537 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_taylorVia_eq_theta_pow_mul_of_mem_span`](28-exists_taylorVia_eq_theta_pow_mul_of_mem_span.md) | lemma | 540–570 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_taylorVia_eq_theta_pow_mul`](29-exists_taylorVia_eq_theta_pow_mul.md) | lemma | 573–588 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/FormalGroup/IntegralParameter.lean`](../../FormalGroup/IntegralParameter.lean/README.md)

**Used by files:** [`src/Lib/CM/Integrality/IsogenyIntegrality.lean`](../IsogenyIntegrality.lean/README.md)
<!-- /frag:index -->
