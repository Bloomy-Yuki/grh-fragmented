<!-- frag:readme file src/Lib/General/Algebra/SeriesBounds.lean -->
# `src/Lib/General/Algebra/SeriesBounds.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 463 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [SeriesBounds.lean](../../../../../../src/Lib/General/Algebra/SeriesBounds.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_val_coeff_le_val_eval`](02-New.exists_val_coeff_le_val_eval.md) | lemma | 59–112 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `derivative_expSubst`, `constantCoeff_expSubst`, `constantCoeff_smul_sub_rescale`](03-derivative_expSubst-and-2-more.md) | theorems | 115–143 | — | — | ⬜ | *not described yet* |
| 4 | [`mul_derivative_logOf`](04-mul_derivative_logOf.md) | lemma | 146–156 | — | — | ⬜ | *not described yet* |
| 5 | [`logOf_expSubst`](05-logOf_expSubst.md) | lemma | 159–166 | — | — | ⬜ | *not described yet* |
| 6 | [`expSubst_logOf`](06-expSubst_logOf.md) | lemma | 169–182 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_coeff_pow_le`](07-norm_coeff_pow_le.md) | lemma | 185–201 | — | — | ⬜ | *not described yet* |
| 8 | [`norm_coeff_subst_le`](08-norm_coeff_subst_le.md) | lemma | 204–220 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_coeff_expSubst_le_one`](09-norm_coeff_expSubst_le_one.md) | lemma | 223–240 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `norm_coeff_pow_le_of_lt`, `norm_coeff_subst_le_of_lt`](10-norm_coeff_pow_le_of_lt-and-1-more.md) | theorems | 243–260 | — | — | ⬜ | *not described yet* |
| 11 | [`norm_coeff_le_of_aeval`](11-norm_coeff_le_of_aeval.md) | lemma | 263–297 | — | — | ⬜ | *not described yet* |
| 12 | [`norm_pow_le_norm_factorial_succ`](12-norm_pow_le_norm_factorial_succ.md) | lemma | 300–316 | — | — | ⬜ | *not described yet* |
| 13 | [`norm_pow_le_norm_succ`](13-norm_pow_le_norm_succ.md) | lemma | 319–324 | — | — | ⬜ | *not described yet* |
| 14 | [`norm_coeff_expSubst_sub_one_le`](14-norm_coeff_expSubst_sub_one_le.md) | lemma | 327–345 | — | — | ⬜ | *not described yet* |
| 15 | [`inv_smul_rescale_log_mem`](15-inv_smul_rescale_log_mem.md) | lemma | 348–361 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_pow_eq_one_add_X`](16-exists_pow_eq_one_add_X.md) | lemma | 364–382 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_of_pow_eq_pow_of_constantCoeff_eq_one`](17-eq_of_pow_eq_pow_of_constantCoeff_eq_one.md) | lemma | 385–392 | — | — | ⬜ | *not described yet* |
| 18 | [`subst_mem`](18-subst_mem.md) | lemma | 395–414 | — | — | ⬜ | *not described yet* |
| 19 | [`mem_of_expSubst_smul_eq`](19-mem_of_expSubst_smul_eq.md) | lemma | 417–434 | — | — | ⬜ | *not described yet* |
| 20 | [`expSubst_mem_of_pow_mem`](20-expSubst_mem_of_pow_mem.md) | lemma | 437–463 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/FormalGroup/IntegralParameter.lean`](../../../CM/FormalGroup/IntegralParameter.lean/README.md) · [`src/Lib/General/Algebra/AbsIntegrallyClosed.lean`](../AbsIntegrallyClosed.lean/README.md)

**Used by files:** [`src/Lib/CM/Integrality/LogTheta.lean`](../../../CM/Integrality/LogTheta.lean/README.md) · [`src/New/Congruences/FirstOrder/HeckeStrings.lean`](../../../../New/Congruences/FirstOrder/HeckeStrings.lean/README.md) · [`src/New/Derivatives/Divisibility/NormalForm.lean`](../../../../New/Derivatives/Divisibility/NormalForm.lean/README.md)
<!-- /frag:index -->
