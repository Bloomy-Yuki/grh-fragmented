<!-- frag:readme file src/Lib/LocalGL/Iwahori/SortedExponents.lean -->
# `src/Lib/LocalGL/Iwahori/SortedExponents.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 967 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [SortedExponents.lean](../../../../../../src/Lib/LocalGL/Iwahori/SortedExponents.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–74 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.Fin.rev_val_eq_rev_val_add_one_of_covBy`](02-_root_.Fin.rev_val_eq_rev_val_add_one_of_covBy.md) | theorem | 77–82 | — | — | ⬜ | *not described yet* |
| 3 | [`torusChar_comp_swap`](03-torusChar_comp_swap.md) | lemma | 85–102 | — | — | ⬜ | *not described yet* |
| 4 | [`transvectionGL_apply_diagGL_compactMean`](04-transvectionGL_apply_diagGL_compactMean.md) | lemma | 105–117 | — | — | ⬜ | *not described yet* |
| 5 | [`IsExponent.apply_permGL_swap_diagGL_compactMean`](05-IsExponent.apply_permGL_swap_diagGL_compactMean.md) | lemma | 120–136 | — | — | ⬜ | *not described yet* |
| 6 | [`stepTorus`](06-stepTorus.md) | def | 139–140 | — | — | ⬜ | *not described yet* |
| 7 | [`stepTorus_mem_dominantTorus`](07-stepTorus_mem_dominantTorus.md) | lemma | 143–148 | — | — | ⬜ | *not described yet* |
| 8 | [`stepTorus_comp_swap`](08-stepTorus_comp_swap.md) | lemma | 151–158 | — | — | ⬜ | *not described yet* |
| 9 | [`div_stepTorus_mem_dominantTorus`](09-div_stepTorus_mem_dominantTorus.md) | lemma | 161–173 | — | — | ⬜ | *not described yet* |
| 10 | [`IsExponent.apply_permGL_swap_compactMean_of_forall_transvectionGL`](10-IsExponent.apply_permGL_swap_compactMean_of_forall_transvect.md) | lemma | 176–193 | — | — | ⬜ | *not described yet* |
| 11 | [`IsExponent.quadratic_relation_stepTorus`](11-IsExponent.quadratic_relation_stepTorus.md) | lemma | 196–232 | — | — | ⬜ | *not described yet* |
| 12 | [`IsExponent.swap_compactMean_apply_diagGL_of_apply_eq_zero`](12-IsExponent.swap_compactMean_apply_diagGL_of_apply_eq_zero.md) | lemma | 235–292 | — | — | ⬜ | *not described yet* |
| 13 | [`IsExponent.apply_mulSingle_eq_or_apply_permGL_inv_eq_zero`](13-IsExponent.apply_mulSingle_eq_or_apply_permGL_inv_eq_zero.md) | lemma | 295–307 | — | — | ⬜ | *not described yet* |
| 14 | [`IsExponent.apply_permGL_swap_compactMean_ne_zero`](14-IsExponent.apply_permGL_swap_compactMean_ne_zero.md) | lemma | 310–335 | — | — | ⬜ | *not described yet* |
| 15 | [`IsExponent.exists_sorted`](15-IsExponent.exists_sorted.md) | lemma | 338–444 | — | — | ⬜ | *not described yet* |
| 16 | [`IsExponent.eventually_apply_diagGL_pow_eq_zero`](16-IsExponent.eventually_apply_diagGL_pow_eq_zero.md) | lemma | 447–481 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_mul_powers_eq_of_strictMono`](17-exists_mul_powers_eq_of_strictMono.md) | lemma | 484–494 | — | — | ⬜ | *not described yet* |
| 18 | [`IsIwahoriEigen.exists_isExponent`](18-IsIwahoriEigen.exists_isExponent.md) | lemma | 497–543 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_sorted_isIwahoriEigen_of_diagGL_smul`](19-exists_sorted_isIwahoriEigen_of_diagGL_smul.md) | lemma | 546–658 | — | — | ⬜ | *not described yet* |
| 20 | [`New.exists_monovary_card_fiber`](20-New.exists_monovary_card_fiber.md) | lemma | 661–698 | — | — | ⬜ | *not described yet* |
| 21 | [`New.reindexGL_symm_mem_intGL`](21-New.reindexGL_symm_mem_intGL.md) | lemma | 701–707 | — | — | ⬜ | *not described yet* |
| 22 | [`New.exists_reindexGL_apply_eq_smul_of_finsum_ne_zero`](22-New.exists_reindexGL_apply_eq_smul_of_finsum_ne_zero.md) | lemma | 710–757 | — | — | ⬜ | *not described yet* |
| 23 | [`New.blockTriangular_intGL_map_reindexGL_symm_of_valuation_lt_one`](23-New.blockTriangular_intGL_map_reindexGL_symm_of_valuation_lt.md) | lemma | 760–772 | — | — | ⬜ | *not described yet* |
| 24 | [`New.reindexGL_apply_eq_prod_smul_of_blockTriangular`](24-New.reindexGL_apply_eq_prod_smul_of_blockTriangular.md) | lemma | 775–802 | — | — | ⬜ | *not described yet* |
| 25 | [`New.mem_levelSpace_proIwahori_of_forall_apply_eq_prod_smul`](25-New.mem_levelSpace_proIwahori_of_forall_apply_eq_prod_smul.md) | lemma | 805–824 | — | — | ⬜ | *not described yet* |
| 26 | [`New.apply_eq_prod_smul_of_valuation_lt_one`](26-New.apply_eq_prod_smul_of_valuation_lt_one.md) | lemma | 827–854 | — | — | ⬜ | *not described yet* |
| 27 | [`New.eq_of_forall_mulChar_residue_eq`](27-New.eq_of_forall_mulChar_residue_eq.md) | lemma | 857–867 | — | — | ⬜ | *not described yet* |
| 28 | [`Polynomial.prod_X_sub_C_eq_prod_pow_of_card_fiber`](28-Polynomial.prod_X_sub_C_eq_prod_pow_of_card_fiber.md) | lemma | 870–877 | — | — | ⬜ | *not described yet* |
| 29 | [`New.exists_sorted_of_detChar`](29-New.exists_sorted_of_detChar.md) | lemma | 880–967 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/LocalGL/Iwahori/QuadraticRelation.lean`](../QuadraticRelation.lean/README.md) · [`src/Lib/LocalGL/Shintani/LiftingGreenCharacters.lean`](../../Shintani/LiftingGreenCharacters.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/LocalGlobal/IwahoriCompatibility.lean`](../../../GaloisRep/LocalGlobal/IwahoriCompatibility.lean/README.md)
<!-- /frag:index -->
