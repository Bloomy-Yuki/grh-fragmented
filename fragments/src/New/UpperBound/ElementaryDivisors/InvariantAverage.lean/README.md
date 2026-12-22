<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/InvariantAverage.lean -->
# `src/New/UpperBound/ElementaryDivisors/InvariantAverage.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1058 · **Fragments:** 50 · **Reviewed:** 0/50 · **Source:** [InvariantAverage.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/InvariantAverage.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`cast_choose_dvd_pow`](02-cast_choose_dvd_pow.md) | lemma | 62–81 | — | — | ⬜ | *not described yet* |
| 3 | [`cast_multinomial_dvd_pow`](03-cast_multinomial_dvd_pow.md) | lemma | 84–94 | — | — | ⬜ | *not described yet* |
| 4 | [`IsAdjointWeight`](04-IsAdjointWeight.md) | def | 97–102 | — | — | ⬜ | *not described yet* |
| 5 | [`prod_factorial_mul_coeff_linSubst`](05-prod_factorial_mul_coeff_linSubst.md) | lemma | 105–117 | — | — | ⬜ | *not described yet* |
| 6 | [`coeff_linSubst_monomial_eq_zero`](06-coeff_linSubst_monomial_eq_zero.md) | lemma | 120–126 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_isAdjointWeight`](07-exists_isAdjointWeight.md) | lemma | 129–161 | — | — | ⬜ | *not described yet* |
| 8 | [`conjSubst`](08-conjSubst.md) | def | 164–173 | — | — | ⬜ | *not described yet* |
| 9 | [`conjSubst_diagGL_X`](09-conjSubst_diagGL_X.md) | lemma | 176–183 | — | — | ⬜ | *not described yet* |
| 10 | [`evalAtOne`](10-evalAtOne.md) | def | 186–189 | — | — | ⬜ | *not described yet* |
| 11 | [`evalAtOne_apply`](11-evalAtOne_apply.md) | lemma | 192–195 | — | — | ⬜ | *not described yet* |
| 12 | [`evalAtOne_conjSubst`](12-evalAtOne_conjSubst.md) | lemma | 198–211 | — | — | ⬜ | *not described yet* |
| 13 | [`prod_zpow_eq_zpow_sum`](13-prod_zpow_eq_zpow_sum.md) | lemma | 214–217 | — | — | ⬜ | *not described yet* |
| 14 | [`conjSubst_diagGL_zpow_monomial`](14-conjSubst_diagGL_zpow_monomial.md) | lemma | 220–240 | — | — | ⬜ | *not described yet* |
| 15 | [`apply_monomial_eq_zero_of_weight_ne`](15-apply_monomial_eq_zero_of_weight_ne.md) | lemma | 243–274 | — | — | ⬜ | *not described yet* |
| 16 | [`IsAverage`](16-IsAverage.md) | structure | 277–297 | — | — | ⬜ | *not described yet* |
| 17 | [`map_C_mul_mul_C`](17-map_C_mul_mul_C.md) | lemma | 300–306 | — | — | ⬜ | *not described yet* |
| 18 | [`eq_top_of_forall_linearMap_residueField_eq_zero`](18-eq_top_of_forall_linearMap_residueField_eq_zero.md) | lemma | 309–318 | — | — | ⬜ | *not described yet* |
| 19 | [`eq_top_of_eval_monomial`](19-eq_top_of_eval_monomial.md) | lemma | 321–365 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `leviGeneric`, `leviTensor`, `schurMap`, `leviMonomialValues`, `scaledCoeff`, `dualOperator`, `tensorOrbit`, `largeWeightSubmodule`, `finite_largeWeightSubmodule`](20-leviGeneric-and-8-more.md) | definitions | 368–435 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `tensorOrbit_apply`, `schurMap_mulVec_single_mem_largeWeightSubmodule`, `leviTensor_apply`, `scaledCoeff_apply`, `dualOperator_apply`, `weight_eq_of_coeff_leviTensor_ne_zero`, `isHomogeneous_leviTensor`](21-tensorOrbit_apply-and-6-more.md) | theorems | 438–483 | — | — | ⬜ | *not described yet* |
| 22 | [`schurMap_apply_monomial`](22-schurMap_apply_monomial.md) | lemma | 486–499 | — | — | ⬜ | *not described yet* |
| 23 | [`schurMap_aeval`](23-schurMap_aeval.md) | lemma | 502–510 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `leviGeneric_map_eval`, `schurMap_leviMonomialValues`, `dualOperator_monomial`](24-leviGeneric_map_eval-and-2-more.md) | theorems | 513–539 | — | — | ⬜ | *not described yet* |
| 25 | [`dualOperator_monomial_mulVec_single_eq_zero`](25-dualOperator_monomial_mulVec_single_eq_zero.md) | lemma | 542–552 | — | — | ⬜ | *not described yet* |
| 26 | [`trace_leviTensor`](26-trace_leviTensor.md) | lemma | 555–561 | — | — | ⬜ | *not described yet* |
| 27 | [`trace_dualOperator_monomial`](27-trace_dualOperator_monomial.md) | lemma | 564–581 | — | — | ⬜ | *not described yet* |
| 28 | [`ite_inv_mul_eq_of_mem_levi`](28-ite_inv_mul_eq_of_mem_levi.md) | lemma | 584–592 | — | — | ⬜ | *not described yet* |
| 29 | [`leviGeneric_map_linSubst_transpose`](29-leviGeneric_map_linSubst_transpose.md) | lemma | 595–611 | — | — | ⬜ | *not described yet* |
| 30 | [`dualOperator_conjSubst`](30-dualOperator_conjSubst.md) | lemma | 614–655 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `schurMap_leviMonomialValues_mul`, `schurMap_leviMonomialValues_inv_mul`, `isHomogeneous_det_leviGeneric`](31-schurMap_leviMonomialValues_mul-and-2-more.md) | theorems | 658–682 | — | — | ⬜ | *not described yet* |
| 32 | [`eq_top_of_schurMap_eq_leviMonomialValues`](32-eq_top_of_schurMap_eq_leviMonomialValues.md) | lemma | 685–710 | — | — | ⬜ | *not described yet* |
| 33 | [`largeWeightSubmodule_le_of_forall_leviMonomialValues`](33-largeWeightSubmodule_le_of_forall_leviMonomialValues.md) | lemma | 713–729 | — | — | ⬜ | *not described yet* |
| 34 | [`schurMap_mem_largeWeightSubmodule`](34-schurMap_mem_largeWeightSubmodule.md) | lemma | 732–755 | — | — | ⬜ | *not described yet* |
| 35 | [`largeWeightRep`](35-largeWeightRep.md) | def | 758–768 | — | — | ⬜ | *not described yet* |
| 36 | [`coe_largeWeightRep_apply`](36-coe_largeWeightRep_apply.md) | lemma | 771–777 | — | — | ⬜ | *not described yet* |
| 37 | [`trace_mem_of_forall_mem_smul_top`](37-trace_mem_of_forall_mem_smul_top.md) | lemma | 780–791 | — | — | ⬜ | *not described yet* |
| 38 | [`largeWeightTrace`](38-largeWeightTrace.md) | def | 794–799 | — | — | ⬜ | *not described yet* |
| 39 | [`largeWeightTrace_apply`](39-largeWeightTrace_apply.md) | lemma | 802–810 | — | — | ⬜ | *not described yet* |
| 40 | [`averagePart`](40-averagePart.md) | def | 813–818 | — | — | ⬜ | *not described yet* |
| 41 | [`averagePart_apply`](41-averagePart_apply.md) | lemma | 821–825 | — | — | ⬜ | *not described yet* |
| 42 | [`averagePart_conjSubst`](42-averagePart_conjSubst.md) | lemma | 828–857 | — | — | ⬜ | *not described yet* |
| 43 | [`range_dualOperator_monomial_le`](43-range_dualOperator_monomial_le.md) | lemma | 860–874 | — | — | ⬜ | *not described yet* |
| 44 | [`dualOperator_mulVec_single_mem_smul`](44-dualOperator_mulVec_single_mem_smul.md) | lemma | 877–899 | — | — | ⬜ | *not described yet* |
| 45 | [`dualOperator_mulVec_mem_smul`](45-dualOperator_mulVec_mem_smul.md) | lemma | 902–936 | — | — | ⬜ | *not described yet* |
| 46 | [`free_largeWeightSubmodule`](46-free_largeWeightSubmodule.md) | lemma | 939–947 | — | — | ⬜ | *not described yet* |
| 47 | [`averagePart_monomial_eq_zero_of_lt`](47-averagePart_monomial_eq_zero_of_lt.md) | lemma | 950–976 | — | — | ⬜ | *not described yet* |
| 48 | [`largeWeightTrace_mem`](48-largeWeightTrace_mem.md) | lemma | 979–1000 | — | — | ⬜ | *not described yet* |
| 49 | [`sum_trace_dualOperator`](49-sum_trace_dualOperator.md) | lemma | 1003–1021 | — | — | ⬜ | *not described yet* |
| 50 | [`exists_isAverage`](50-exists_isAverage.md) | theorem | 1024–1058 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/Basic.lean`](../../../../Lib/GLn/SchurModule/Basic.lean/README.md) · [`src/Lib/General/Groups/BesselGroups.lean`](../../../../Lib/General/Groups/BesselGroups.lean/README.md)

**Used by files:** [`src/New/UpperBound/ElementaryDivisors/Edges.lean`](../Edges.lean/README.md)
<!-- /frag:index -->
