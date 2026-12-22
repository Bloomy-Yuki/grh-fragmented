<!-- frag:readme file src/New/Appendix/DiscreteSeries/OneMinor.lean -->
# `src/New/Appendix/DiscreteSeries/OneMinor.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 680 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [OneMinor.lean](../../../../../../src/New/Appendix/DiscreteSeries/OneMinor.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–40 | — | — | ⬜ | *not described yet* |
| 2 | [`norm_det_sq_le_exp`](02-norm_det_sq_le_exp.md) | lemma | 43–62 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `principalMinor_eq_det_coordProj`, `conjTranspose_mul_self_one_sub_mul_mul`](03-principalMinor_eq_det_coordProj-and-1-more.md) | theorems | 65–79 | — | — | ⬜ | *not described yet* |
| 4 | [`norm_lie_sq_of_unitary`](04-norm_lie_sq_of_unitary.md) | lemma | 82–105 | — | — | ⬜ | *not described yet* |
| 5 | [`norm_principalMinor_sq_le_exp`](05-norm_principalMinor_sq_le_exp.md) | theorem | 108–137 | — | — | ⬜ | *not described yet* |
| 6 | [`exp_apply_eq_one_apply_of_le`](06-exp_apply_eq_one_apply_of_le.md) | lemma | 140–167 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `exp_neg_lowerMask_apply_of_le`, `exp_neg_lowerMask_mem_blockDiagAlg`, `isBorelMatrix_exp_neg_lowerMask`, `diagChar_exp_neg_lowerMask`](07-exp_neg_lowerMask_apply_of_le-and-3-more.md) | theorems | 170–202 | — | — | ⬜ | *not described yet* |
| 8 | [`reducedExp`](08-reducedExp.md) | def | 205–209 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `det_reducedExp`, `norm_mul_sub_one_le`](09-det_reducedExp-and-1-more.md) | theorems | 212–227 | — | — | ⬜ | *not described yet* |
| 10 | [`flenstedJensen_reducedExp`](10-flenstedJensen_reducedExp.md) | lemma | 230–271 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `norm_apply_le`, `norm_lie_coordProj_apply`, `lie_coordProj_entryMask`](11-norm_apply_le-and-2-more.md) | theorems | 274–294 | — | — | ⬜ | *not described yet* |
| 12 | [`norm_conj_sub_eq`](12-norm_conj_sub_eq.md) | lemma | 297–304 | — | — | ⬜ | *not described yet* |
| 13 | [`norm_lie_le_add`](13-norm_lie_le_add.md) | lemma | 307–319 | — | — | ⬜ | *not described yet* |
| 14 | [`sum_norm_conj_coordProj_sub_le`](14-sum_norm_conj_coordProj_sub_le.md) | lemma | 322–339 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_trace_conj_coordProj_mul_sub_le`](15-norm_trace_conj_coordProj_mul_sub_le.md) | lemma | 342–378 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `norm_mul_proj_le`, `norm_cross_le`](16-norm_mul_proj_le-and-1-more.md) | theorems | 381–396 | — | — | ⬜ | *not described yet* |
| 17 | [`norm_cross_sub_le`](17-norm_cross_sub_le.md) | lemma | 399–413 | — | — | ⬜ | *not described yet* |
| 18 | [`norm_crossTrace_sub_le`](18-norm_crossTrace_sub_le.md) | lemma | 416–445 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_crossTraceSum_sub_le`](19-norm_crossTraceSum_sub_le.md) | lemma | 448–475 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `crossTrace_coordProj`, `norm_lie_coordProj_neg_lowerMask_le`](20-crossTrace_coordProj-and-1-more.md) | theorems | 478–497 | — | — | ⬜ | *not described yet* |
| 21 | [`apply_of_mem_unitaryLie`](21-apply_of_mem_unitaryLie.md) | lemma | 500–514 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_lie_coordProj_sq_of_mem_unitaryLie`](22-norm_lie_coordProj_sq_of_mem_unitaryLie.md) | lemma | 517–533 | — | — | ⬜ | *not described yet* |
| 23 | [`crossTraceSum_coordProj_eq`](23-crossTraceSum_coordProj_eq.md) | lemma | 536–589 | — | — | ⬜ | *not described yet* |
| 24 | [`principalMinor_conj_eq_det`](24-principalMinor_conj_eq_det.md) | lemma | 592–598 | — | — | ⬜ | *not described yet* |
| 25 | [`mul_sq_add_add_le_mul_sq_add_sq`](25-mul_sq_add_add_le_mul_sq_add_sq.md) | lemma | 601–611 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_principalMinor_conj_reducedExp_eq_cexp`](26-exists_principalMinor_conj_reducedExp_eq_cexp.md) | theorem | 614–680 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/CasimirEigenfunction.lean`](../../../../Lib/DiscreteSeries/FlenstedJensen/CasimirEigenfunction.lean/README.md) · [`src/New/Appendix/DiscreteSeries/MinorSecondOrder.lean`](../MinorSecondOrder.lean/README.md)

**Used by files:** [`src/New/Appendix/DiscreteSeries/GaussianShape.lean`](../GaussianShape.lean/README.md)
<!-- /frag:index -->
