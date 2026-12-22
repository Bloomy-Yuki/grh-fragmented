<!-- frag:readme file src/Lib/DiscreteSeries/Character/WeylCharacterFormula.lean -->
# `src/Lib/DiscreteSeries/Character/WeylCharacterFormula.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1067 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [WeylCharacterFormula.lean](../../../../../../src/Lib/DiscreteSeries/Character/WeylCharacterFormula.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`torusEval`](02-torusEval.md) | def | 69–75 | — | — | ⬜ | *not described yet* |
| 3 | [`torusEval_eq_sum`](03-torusEval_eq_sum.md) | lemma | 78–83 | — | — | ⬜ | *not described yet* |
| 4 | [`oppositePairs`](04-oppositePairs.md) | def | 86–88 | — | — | ⬜ | *not described yet* |
| 5 | [`mem_oppositePairs`](05-mem_oppositePairs.md) | lemma | 91–94 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `alternant`, `IsWeylAntisymm`](06-alternant-and-1-more.md) | definitions | 97–106 | — | — | ⬜ | *not described yet* |
| 7 | [`leadingMonomials`](07-leadingMonomials.md) | def | 109–126 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_leadingMonomials_iff`](08-mem_leadingMonomials_iff.md) | lemma | 129–133 | — | — | ⬜ | *not described yet* |
| 9 | [`single_sub_single_mem_leadingMonomials`](09-single_sub_single_mem_leadingMonomials.md) | lemma | 136–149 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `_root_.New.HCParam.rootProd`, `_root_.New.HCParam.lowerCount`](10-_root_.New.HCParam.rootProd-and-1-more.md) | definitions | 152–164 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `_root_.New.HCParam.lowerCount_nonneg`, `_root_.New.HCParam.lowerCount_le_card`](11-_root_.New.HCParam.lowerCount_nonneg-and-1-more.md) | theorems | 167–174 | — | — | ⬜ | *not described yet* |
| 12 | [`rootProd_mem_leadingMonomials`](12-rootProd_mem_leadingMonomials.md) | lemma | 177–195 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `torusEval_rootProd`, `torusEval_rootProd_ne_zero`, `alternant_apply`](13-torusEval_rootProd-and-2-more.md) | theorems | 198–220 | — | — | ⬜ | *not described yet* |
| 14 | [`torusEval_alternant`](14-torusEval_alternant.md) | lemma | 223–233 | — | — | ⬜ | *not described yet* |
| 15 | [`continuous_torusEval`](15-continuous_torusEval.md) | lemma | 236–241 | — | — | ⬜ | *not described yet* |
| 16 | [`eq_of_torusEval_eq`](16-eq_of_torusEval_eq.md) | lemma | 244–254 | — | — | ⬜ | *not described yet* |
| 17 | [`denseRange_torusEval`](17-denseRange_torusEval.md) | lemma | 257–275 | — | — | ⬜ | *not described yet* |
| 18 | [`torusEval_comp_perm`](18-torusEval_comp_perm.md) | lemma | 278–283 | — | — | ⬜ | *not described yet* |
| 19 | [`torusEval_comp_eq_mul_iff`](19-torusEval_comp_eq_mul_iff.md) | lemma | 286–302 | — | — | ⬜ | *not described yet* |
| 20 | [`isWeylAntisymm_alternant`](20-isWeylAntisymm_alternant.md) | lemma | 305–315 | — | — | ⬜ | *not described yet* |
| 21 | [`apply_comp_perm_of_conj_invariant`](21-apply_comp_perm_of_conj_invariant.md) | lemma | 318–338 | — | — | ⬜ | *not described yet* |
| 22 | [`torusEval_rootProd_noncompact`](22-torusEval_rootProd_noncompact.md) | lemma | 341–364 | — | — | ⬜ | *not described yet* |
| 23 | [`torusEval_rootProd_noncompact_comp`](23-torusEval_rootProd_noncompact_comp.md) | lemma | 367–379 | — | — | ⬜ | *not described yet* |
| 24 | [`alternant_coeff_of_isKDominant`](24-alternant_coeff_of_isKDominant.md) | lemma | 382–413 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_perm_comp_eq_and_apply_le_apply`](25-exists_perm_comp_eq_and_apply_le_apply.md) | lemma | 416–431 | — | — | ⬜ | *not described yet* |
| 26 | [`isKDominant_sub_lowerCount`](26-isKDominant_sub_lowerCount.md) | lemma | 434–456 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_sign_isKDominant`](27-exists_sign_isKDominant.md) | lemma | 459–484 | — | — | ⬜ | *not described yet* |
| 28 | [`_root_.New.HCParam.kTypeChar`](28-_root_.New.HCParam.kTypeChar.md) | def | 487–506 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_maxCompactU_of_blocks`](29-exists_maxCompactU_of_blocks.md) | lemma | 509–529 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_eq_const_add_partition`](30-exists_eq_const_add_partition.md) | lemma | 532–569 | — | — | ⬜ | *not described yet* |
| 31 | [`prod_weightMinors_toSquareBlock`](31-prod_weightMinors_toSquareBlock.md) | lemma | 572–606 | — | — | ⬜ | *not described yet* |
| 32 | [`kTypeChar_diagTorusK_eq_trace_schur`](32-kTypeChar_diagTorusK_eq_trace_schur.md) | lemma | 609–686 | — | — | ⬜ | *not described yet* |
| 33 | [`filter_lt_eq_map_Iio`](33-filter_lt_eq_map_Iio.md) | lemma | 689–705 | — | — | ⬜ | *not described yet* |
| 34 | [`torusEval_rootProd_eq_prod_vandermonde`](34-torusEval_rootProd_eq_prod_vandermonde.md) | lemma | 708–727 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_kTypeChar_diagTorusK_eq_trace_schur`](35-exists_kTypeChar_diagTorusK_eq_trace_schur.md) | lemma | 730–756 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_kTypeChar_diagTorusK_eq_torusEval`](36-exists_kTypeChar_diagTorusK_eq_torusEval.md) | lemma | 759–778 | — | — | ⬜ | *not described yet* |
| 37 | [`torusEval_rootProd_mul_kTypeChar_eq_alternant`](37-torusEval_rootProd_mul_kTypeChar_eq_alternant.md) | lemma | 781–809 | — | — | ⬜ | *not described yet* |
| 38 | [`weyl_character_kTypeChar`](38-weyl_character_kTypeChar.md) | lemma | 812–825 | — | — | ⬜ | *not described yet* |
| 39 | [`weyl_denominator`](39-weyl_denominator.md) | lemma | 828–837 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_conj_diagTorusK`](40-exists_conj_diagTorusK.md) | lemma | 840–894 | — | — | ⬜ | *not described yet* |
| 41 | [`New.HCParam.prod_prod_lowerCount_sub`](41-New.HCParam.prod_prod_lowerCount_sub.md) | lemma | 897–928 | — | — | ⬜ | *not described yet* |
| 42 | [`New.weyl_dimension_formula`](42-New.weyl_dimension_formula.md) | lemma | 931–1000 | — | — | ⬜ | *not described yet* |
| 43 | [`det_zpow_add`](43-det_zpow_add.md) | lemma | 1003–1026 | — | — | ⬜ | *not described yet* |
| 44 | [`trace_weylRep`](44-trace_weylRep.md) | lemma | 1029–1067 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/SchurOrthogonality.lean`](../../../GLn/SchurModule/SchurOrthogonality.lean/README.md) · [`src/Lib/General/LinearAlgebra/Eigenvalues.lean`](../../../General/LinearAlgebra/Eigenvalues.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Character/MultiplicityOrbitalIntegral.lean`](../MultiplicityOrbitalIntegral.lean/README.md) · [`src/Lib/DiscreteSeries/Character/OpenOrbitIntegral.lean`](../OpenOrbitIntegral.lean/README.md) · [`src/Lib/Shimura/Transfer/WeightOccurs.lean`](../../../Shimura/Transfer/WeightOccurs.lean/README.md)
<!-- /frag:index -->
