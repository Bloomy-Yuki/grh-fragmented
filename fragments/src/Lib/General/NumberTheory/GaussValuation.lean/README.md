<!-- frag:readme file src/Lib/General/NumberTheory/GaussValuation.lean -->
# `src/Lib/General/NumberTheory/GaussValuation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 565 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [GaussValuation.lean](../../../../../../src/Lib/General/NumberTheory/GaussValuation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `norm_coe_le_one`, `ellVal_eq_top_iff`, `ellVal_zero`, `ellVal_congr_norm`](02-norm_coe_le_one-and-3-more.md) | theorems | 45–58 | — | — | ⬜ | *not described yet* |
| 3 | [`ellVal_val_mul`](03-ellVal_val_mul.md) | lemma | 61–71 | — | — | ⬜ | *not described yet* |
| 4 | [`min_ellVal_le_ellVal_add`](04-min_ellVal_le_ellVal_add.md) | lemma | 74–82 | — | — | ⬜ | *not described yet* |
| 5 | [`ellAddVal`](05-ellAddVal.md) | def | 85–89 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `ellAddVal_apply`, `ellVal_neg`, `min_ellVal_le_ellVal_sub`, `ellVal_add_eq_min_of_ne`, `ellVal_sub_eq_min_of_ne`, `le_ellVal_sum`, `ellVal_eq_zero_iff_isUnit`, `ellVal_multiset_prod`, `ellVal_prod`, `splits_of_monic`](06-ellAddVal_apply-and-9-more.md) | theorems | 92–151 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_eval_eq_zero_of_monic`](07-exists_eval_eq_zero_of_monic.md) | lemma | 154–157 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_ellVal_eq`](08-exists_ellVal_eq.md) | lemma | 160–174 | — | — | ⬜ | *not described yet* |
| 9 | [`isAlgClosed_residueField`](09-isAlgClosed_residueField.md) | instance | 177–185 | — | — | ⬜ | *not described yet* |
| 10 | [`gaussVal`](10-gaussVal.md) | def | 188–193 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `gaussVal_le_coeff`, `gaussVal_mono`, `gaussVal_le_eval`, `gaussVal_le_eval_zero`, `gaussVal_le_of_isUnit_coeff`, `gaussVal_zero_comp_C_mul_X`](11-gaussVal_le_coeff-and-5-more.md) | theorems | 196–236 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_eq_C_mul_map_residue_ne_zero`](12-exists_eq_C_mul_map_residue_ne_zero.md) | lemma | 239–260 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_forall_isUnit_eval`](13-exists_forall_isUnit_eval.md) | lemma | 263–274 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_forall_ellVal_eval_eq_gaussVal`](14-exists_forall_ellVal_eval_eq_gaussVal.md) | lemma | 277–298 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `gaussVal_one`, `gaussVal_mul`, `gaussVal_prod`, `exists_ellVal_eval_eq_gaussVal`](15-gaussVal_one-and-3-more.md) | theorems | 301–326 | — | — | ⬜ | *not described yet* |
| 16 | [`gaussVal_X_sub_C`](16-gaussVal_X_sub_C.md) | lemma | 329–344 | — | — | ⬜ | *not described yet* |
| 17 | [`gaussVal_prod_X_sub_C`](17-gaussVal_prod_X_sub_C.md) | lemma | 347–356 | — | — | ⬜ | *not described yet* |
| 18 | [`ellVal_eval_eq_of_roots_eq_zero`](18-ellVal_eval_eq_of_roots_eq_zero.md) | lemma | 359–387 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_eq_mul_prod_roots`](19-exists_eq_mul_prod_roots.md) | lemma | 390–402 | — | — | ⬜ | *not described yet* |
| 20 | [`gaussVal_eq_add_sum_roots`](20-gaussVal_eq_add_sum_roots.md) | theorem | 405–414 | — | — | ⬜ | *not described yet* |
| 21 | [`ellVal_eval_eq_add_sum_roots`](21-ellVal_eval_eq_add_sum_roots.md) | theorem | 417–426 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_one_add_pow_eq`](22-exists_one_add_pow_eq.md) | lemma | 429–460 | — | — | ⬜ | *not described yet* |
| 23 | [`geom_sum_range_mul`](23-geom_sum_range_mul.md) | lemma | 463–470 | — | — | ⬜ | *not described yet* |
| 24 | [`le_ellVal_geom_sum`](24-le_ellVal_geom_sum.md) | lemma | 473–489 | — | — | ⬜ | *not described yet* |
| 25 | [`ellVal_sub_one_of_isPrimitiveRoot`](25-ellVal_sub_one_of_isPrimitiveRoot.md) | lemma | 492–500 | — | — | ⬜ | *not described yet* |
| 26 | [`ellVal_pow_sub_one_of_isPrimitiveRoot`](26-ellVal_pow_sub_one_of_isPrimitiveRoot.md) | lemma | 503–525 | — | — | ⬜ | *not described yet* |
| 27 | [`ellVal_pow_sub_one_le`](27-ellVal_pow_sub_one_le.md) | lemma | 528–565 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../PadicLimitsValuation.lean/README.md)

**Used by files:** [`src/Lib/General/NumberTheory/CoefficientInclusion.lean`](../CoefficientInclusion.lean/README.md) · [`src/New/Congruences/Selmer/RootsOfUnity.lean`](../../../../New/Congruences/Selmer/RootsOfUnity.lean/README.md) · [`src/New/Congruences/Selmer/StickelbergerSystems.lean`](../../../../New/Congruences/Selmer/StickelbergerSystems.lean/README.md)
<!-- /frag:index -->
