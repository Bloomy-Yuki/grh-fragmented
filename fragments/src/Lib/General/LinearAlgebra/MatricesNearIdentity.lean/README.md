<!-- frag:readme file src/Lib/General/LinearAlgebra/MatricesNearIdentity.lean -->
# `src/Lib/General/LinearAlgebra/MatricesNearIdentity.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 456 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [MatricesNearIdentity.lean](../../../../../../src/Lib/General/LinearAlgebra/MatricesNearIdentity.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–30 | — | — | ⬜ | *not described yet* |
| 2 | [`New.hasDerivAt_det_of_eq_one`](02-New.hasDerivAt_det_of_eq_one.md) | lemma | 33–48 | — | — | ⬜ | *not described yet* |
| 3 | [`intDiagonal`](03-intDiagonal.md) | abbrev | 51–70 | — | — | ⬜ | *not described yet* |
| 4 | [`frobenius_norm_sq_eq_sum`](04-frobenius_norm_sq_eq_sum.md) | lemma | 73–75 | — | — | ⬜ | *not described yet* |
| 5 | [`norm_trace_mul_le_norm_mul_norm`](05-norm_trace_mul_le_norm_mul_norm.md) | lemma | 78–89 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `norm_trace_mul_le`, `trace_star_mul_self_eq_norm_sq`, `frobenius_norm_mul_of_unitary`, `norm_smul_le_of_le_one`, `det_one_add_ne_zero`, `one_add_mul_inv_one_add`, `inv_one_add_mul_one_add`](06-norm_trace_mul_le-and-6-more.md) | theorems | 92–125 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_inv_one_add_sub_one_le`](07-norm_inv_one_add_sub_one_le.md) | lemma | 128–138 | — | — | ⬜ | *not described yet* |
| 8 | [`logOneAdd`](08-logOneAdd.md) | def | 141–142 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `det_one_add_smul_ne_zero`, `continuousAt_inv_one_add_smul_mul`, `continuousOn_inv_one_add_smul_mul`](09-det_one_add_smul_ne_zero-and-2-more.md) | theorems | 145–160 | — | — | ⬜ | *not described yet* |
| 10 | [`hasDerivAt_integral_inv_one_add_smul_mul`](10-hasDerivAt_integral_inv_one_add_smul_mul.md) | lemma | 163–173 | — | — | ⬜ | *not described yet* |
| 11 | [`commute_inv_one_add_smul`](11-commute_inv_one_add_smul.md) | lemma | 176–177 | — | — | ⬜ | *not described yet* |
| 12 | [`commute_intervalIntegral`](12-commute_intervalIntegral.md) | lemma | 180–189 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `intervalIntegrable_trace_mul_inv_one_add_smul_mul`, `integral_trace_mul_inv_one_add_smul_mul`](13-intervalIntegrable_trace_mul_inv_one_add_smul_mul-and-1-more.md) | theorems | 192–205 | — | — | ⬜ | *not described yet* |
| 14 | [`hasDerivAt_det_exp_smul`](14-hasDerivAt_det_exp_smul.md) | lemma | 208–221 | — | — | ⬜ | *not described yet* |
| 15 | [`det_exp`](15-det_exp.md) | lemma | 224–236 | — | — | ⬜ | *not described yet* |
| 16 | [`hasDerivWithinAt_exp_neg_of_commute`](16-hasDerivWithinAt_exp_neg_of_commute.md) | lemma | 239–254 | — | — | ⬜ | *not described yet* |
| 17 | [`inv_one_add_smul_mul_mul_one_add_smul`](17-inv_one_add_smul_mul_mul_one_add_smul.md) | lemma | 257–261 | — | — | ⬜ | *not described yet* |
| 18 | [`exp_logOneAdd`](18-exp_logOneAdd.md) | lemma | 264–296 | — | — | ⬜ | *not described yet* |
| 19 | [`det_one_add_eq_exp_trace_logOneAdd`](19-det_one_add_eq_exp_trace_logOneAdd.md) | lemma | 299–301 | — | — | ⬜ | *not described yet* |
| 20 | [`conjTranspose_inv_one_add_smul_mul_form`](20-conjTranspose_inv_one_add_smul_mul_form.md) | lemma | 304–331 | — | — | ⬜ | *not described yet* |
| 21 | [`logOneAdd_mem_unitaryLie`](21-logOneAdd_mem_unitaryLie.md) | lemma | 334–361 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_exp_sub_one_le`](22-norm_exp_sub_one_le.md) | lemma | 364–378 | — | — | ⬜ | *not described yet* |
| 23 | [`norm_logOneAdd_le`](23-norm_logOneAdd_le.md) | lemma | 381–389 | — | — | ⬜ | *not described yet* |
| 24 | [`norm_proj_mul_le`](24-norm_proj_mul_le.md) | lemma | 392–402 | — | — | ⬜ | *not described yet* |
| 25 | [`coordProj`](25-coordProj.md) | def | 405–408 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `isStarProjection_coordProj`, `norm_entryMask_le`](26-isStarProjection_coordProj-and-1-more.md) | theorems | 411–421 | — | — | ⬜ | *not described yet* |
| 27 | [`pos_of_mem_spectrum_add_star`](27-pos_of_mem_spectrum_add_star.md) | lemma | 424–442 | — | — | ⬜ | *not described yet* |
| 28 | [`isAccretive_of_norm_sub_one_lt`](28-isAccretive_of_norm_sub_one_lt.md) | lemma | 445–456 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/Defs.lean`](../../../DiscreteSeries/FlenstedJensen/Defs.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean`](../../../Shimura/ComplexTheta/AppellHumbertData.lean/README.md)

**Used by files:** [`src/Lib/Weil/Fock/PolynomialVectors.lean`](../../../Weil/Fock/PolynomialVectors.lean/README.md) · [`src/New/Appendix/DiscreteSeries/MinorSecondOrder.lean`](../../../../New/Appendix/DiscreteSeries/MinorSecondOrder.lean/README.md) · [`src/New/Appendix/DiscreteSeries/SteepParameters.lean`](../../../../New/Appendix/DiscreteSeries/SteepParameters.lean/README.md)
<!-- /frag:index -->
