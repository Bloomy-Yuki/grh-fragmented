<!-- frag:readme file src/New/Appendix/DiscreteSeries/MinorSecondOrder.lean -->
# `src/New/Appendix/DiscreteSeries/MinorSecondOrder.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 642 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [MinorSecondOrder.lean](../../../../../../src/New/Appendix/DiscreteSeries/MinorSecondOrder.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–36 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_exp_eq_add_mul`](02-exists_exp_eq_add_mul.md) | lemma | 39–68 | — | — | ⬜ | *not described yet* |
| 3 | [`norm_trace_inv_one_add_smul_mul_sub_le`](03-norm_trace_inv_one_add_smul_mul_sub_le.md) | lemma | 71–93 | — | — | ⬜ | *not described yet* |
| 4 | [`norm_trace_logOneAdd_sub_le`](04-norm_trace_logOneAdd_sub_le.md) | lemma | 96–119 | — | — | ⬜ | *not described yet* |
| 5 | [`IsExpansion`](05-IsExpansion.md) | structure | 122–131 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsExpansion.nonneg`, `IsExpansion.norm_le`](06-IsExpansion.nonneg-and-1-more.md) | theorems | 134–143 | — | — | ⬜ | *not described yet* |
| 7 | [`isExpansion_exp`](07-isExpansion_exp.md) | lemma | 146–166 | — | — | ⬜ | *not described yet* |
| 8 | [`IsExpansion.mul`](08-IsExpansion.mul.md) | lemma | 169–195 | — | — | ⬜ | *not described yet* |
| 9 | [`IsExpansion.exists_det_one_add_mul_eq_exp`](09-IsExpansion.exists_det_one_add_mul_eq_exp.md) | lemma | 198–229 | — | — | ⬜ | *not described yet* |
| 10 | [`crossTrace`](10-crossTrace.md) | def | 232–234 | — | — | ⬜ | *not described yet* |
| 11 | [`crossTrace_eq_trace_sub_trace`](11-crossTrace_eq_trace_sub_trace.md) | lemma | 237–240 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `crossTraceSum`, `expMinor`, `logMinorQuadratic`, `logMinorRemainder`](12-crossTraceSum-and-3-more.md) | definitions | 243–266 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_expMinor_eq_cexp`](13-exists_expMinor_eq_cexp.md) | lemma | 269–296 | — | — | ⬜ | *not described yet* |
| 14 | [`expMinor_eq_cexp_logMinorQuadratic_add_logMinorRemainder`](14-expMinor_eq_cexp_logMinorQuadratic_add_logMinorRemainder.md) | lemma | 299–310 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_logMinorRemainder_le_of_norm_le`](15-norm_logMinorRemainder_le_of_norm_le.md) | lemma | 313–328 | — | — | ⬜ | *not described yet* |
| 16 | [`expMinor_mul_mem_slitPlane`](16-expMinor_mul_mem_slitPlane.md) | lemma | 331–345 | — | — | ⬜ | *not described yet* |
| 17 | [`one_add_mul_exp_sub_one`](17-one_add_mul_exp_sub_one.md) | lemma | 348–360 | — | — | ⬜ | *not described yet* |
| 18 | [`logMinorRemainder_eq_zero`](18-logMinorRemainder_eq_zero.md) | lemma | 363–382 | — | — | ⬜ | *not described yet* |
| 19 | [`logMinorRemainder_conj`](19-logMinorRemainder_conj.md) | lemma | 385–413 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `crossPart`, `scaleCross`](20-crossPart-and-1-more.md) | definitions | 416–425 | — | — | ⬜ | *not described yet* |
| 21 | [`scaleCross_one`](21-scaleCross_one.md) | lemma | 428–428 | — | — | ⬜ | *not described yet* |
| 22 | [`commute_scaleCross_zero`](22-commute_scaleCross_zero.md) | lemma | 431–442 | — | — | ⬜ | *not described yet* |
| 23 | [`scaleCross_neg`](23-scaleCross_neg.md) | lemma | 445–469 | — | — | ⬜ | *not described yet* |
| 24 | [`norm_crossPart`](24-norm_crossPart.md) | lemma | 472–479 | — | — | ⬜ | *not described yet* |
| 25 | [`norm_sub_crossPart_le`](25-norm_sub_crossPart_le.md) | lemma | 482–498 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `norm_scaleCross_le`, `differentiable_matrix_det`](26-norm_scaleCross_le-and-1-more.md) | theorems | 501–516 | — | — | ⬜ | *not described yet* |
| 27 | [`differentiable_expMinor_scaleCross`](27-differentiable_expMinor_scaleCross.md) | lemma | 519–528 | — | — | ⬜ | *not described yet* |
| 28 | [`differentiable_logMinorQuadratic_scaleCross`](28-differentiable_logMinorQuadratic_scaleCross.md) | lemma | 531–539 | — | — | ⬜ | *not described yet* |
| 29 | [`norm_le_mul_sq_of_even`](29-norm_le_mul_sq_of_even.md) | lemma | 542–556 | — | — | ⬜ | *not described yet* |
| 30 | [`logMinorRemainder_scaleCross_neg`](30-logMinorRemainder_scaleCross_neg.md) | lemma | 559–570 | — | — | ⬜ | *not described yet* |
| 31 | [`norm_logMinorRemainder_le`](31-norm_logMinorRemainder_le.md) | lemma | 573–604 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_det_one_add_proj_mul_eq_exp`](32-exists_det_one_add_proj_mul_eq_exp.md) | theorem | 607–642 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/MatricesNearIdentity.lean`](../../../../Lib/General/LinearAlgebra/MatricesNearIdentity.lean/README.md)

**Used by files:** [`src/New/Appendix/DiscreteSeries/OneMinor.lean`](../OneMinor.lean/README.md)
<!-- /frag:index -->
