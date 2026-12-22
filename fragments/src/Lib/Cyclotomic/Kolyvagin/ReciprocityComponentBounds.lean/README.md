<!-- frag:readme file src/Lib/Cyclotomic/Kolyvagin/ReciprocityComponentBounds.lean -->
# `src/Lib/Cyclotomic/Kolyvagin/ReciprocityComponentBounds.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1240 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [ReciprocityComponentBounds.lean](../../../../../../src/Lib/Cyclotomic/Kolyvagin/ReciprocityComponentBounds.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–77 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `apply_mul_of_mem_vanishingCocycles`, `isLocallyConstant_of_mem_vanishingCocycles`, `apply_eq_zero_of_mem_vanishingCocycles`, `mem_decompGroup_of_isFrob`, `mem_decompGroup_of_mem_inertiaGroup`](02-apply_mul_of_mem_vanishingCocycles-and-4-more.md) | theorems | 80–108 | — | — | ⬜ | *not described yet* |
| 3 | [`cyclotomicPowDirichlet_smul_eq_self`](03-cyclotomicPowDirichlet_smul_eq_self.md) | lemma | 111–120 | — | — | ⬜ | *not described yet* |
| 4 | [`openCocycleKer`](04-openCocycleKer.md) | def | 123–126 | — | — | ⬜ | *not described yet* |
| 5 | [`not_cycloGalGroup_le_openCocycleKer`](05-not_cycloGalGroup_le_openCocycleKer.md) | lemma | 129–138 | — | — | ⬜ | *not described yet* |
| 6 | [`finite_vanishingCocycles`](06-finite_vanishingCocycles.md) | lemma | 141–164 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_inertia_cyclotomicPowDirichlet_eq`](07-exists_inertia_cyclotomicPowDirichlet_eq.md) | lemma | 167–184 | — | — | ⬜ | *not described yet* |
| 8 | [`apply_eq_zero_of_mem_inertiaGroup_of_valuation_eq_one`](08-apply_eq_zero_of_mem_inertiaGroup_of_valuation_eq_one.md) | lemma | 187–196 | — | — | ⬜ | *not described yet* |
| 9 | [`pow_sub_one_smul_apply_eq_zero_of_mem_decompGroup`](09-pow_sub_one_smul_apply_eq_zero_of_mem_decompGroup.md) | lemma | 199–220 | — | — | ⬜ | *not described yet* |
| 10 | [`apply_conj_eq_smul_of_cyclotomicCharMod_eq`](10-apply_conj_eq_smul_of_cyclotomicCharMod_eq.md) | lemma | 223–237 | — | — | ⬜ | *not described yet* |
| 11 | [`two_smul_apply_eq_zero_of_mul_self_eq_one`](11-two_smul_apply_eq_zero_of_mul_self_eq_one.md) | lemma | 240–250 | — | — | ⬜ | *not described yet* |
| 12 | [`injective_of_forall_isPlaceOver_inv_smul`](12-injective_of_forall_isPlaceOver_inv_smul.md) | lemma | 253–270 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_range_of_valuation_lt_one`](13-mem_range_of_valuation_lt_one.md) | lemma | 273–296 | — | — | ⬜ | *not described yet* |
| 14 | [`artin_reciprocity_of_mem_component`](14-artin_reciprocity_of_mem_component.md) | lemma | 299–401 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_apply_eq_galUnitsRep_sub`](15-exists_apply_eq_galUnitsRep_sub.md) | lemma | 404–418 | — | — | ⬜ | *not described yet* |
| 16 | [`eq_zero_of_forall_smul_equivFun_symm_eq`](16-eq_zero_of_forall_smul_equivFun_symm_eq.md) | lemma | 421–450 | — | — | ⬜ | *not described yet* |
| 17 | [`reciprocity_mod_ell`](17-reciprocity_mod_ell.md) | lemma | 453–542 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_isFrob_notMem`](18-exists_isFrob_notMem.md) | lemma | 545–578 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_place_above`](19-exists_place_above.md) | lemma | 581–583 | — | — | ⬜ | *not described yet* |
| 20 | [`IsTrivialAbove`](20-IsTrivialAbove.md) | def | 586–589 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_range_eq_sum_units_add`](21-sum_range_eq_sum_units_add.md) | lemma | 592–627 | — | — | ⬜ | *not described yet* |
| 22 | [`sum_floorDiff_dvd`](22-sum_floorDiff_dvd.md) | lemma | 630–704 | — | — | ⬜ | *not described yet* |
| 23 | [`ne_zero_of_coprime`](23-ne_zero_of_coprime.md) | lemma | 707–709 | — | — | ⬜ | *not described yet* |
| 24 | [`nsmul_component_eq_zero`](24-nsmul_component_eq_zero.md) | lemma | 712–783 | — | — | ⬜ | *not described yet* |
| 25 | [`isUnit_natCast_of_not_dvd`](25-isUnit_natCast_of_not_dvd.md) | lemma | 786–790 | — | — | ⬜ | *not described yet* |
| 26 | [`isUnit_totient_mul`](26-isUnit_totient_mul.md) | lemma | 793–801 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_modEq_one_forall_isUnit_pow_sub_one`](27-exists_modEq_one_forall_isUnit_pow_sub_one.md) | lemma | 804–822 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `isUnit_two_of_two_lt`, `exists_modEq_one_coprime_isUnit_pow_sub_one`](28-isUnit_two_of_two_lt-and-1-more.md) | theorems | 825–836 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_cycloGalGroup_and_valuation_eq_one`](29-mem_cycloGalGroup_and_valuation_eq_one.md) | lemma | 839–847 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_isFrob_forall_isTrivialAbove`](30-exists_isFrob_forall_isTrivialAbove.md) | lemma | 850–886 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_ne_zero_forall_isTrivialAbove`](31-exists_ne_zero_forall_isTrivialAbove.md) | lemma | 889–916 | — | — | ⬜ | *not described yet* |
| 32 | [`mem_vanishingCocycles_of_mem_insert`](32-mem_vanishingCocycles_of_mem_insert.md) | lemma | 919–957 | — | — | ⬜ | *not described yet* |
| 33 | [`isUnit_natCast_of_pow_factorization_succ_dvd`](33-isUnit_natCast_of_pow_factorization_succ_dvd.md) | lemma | 960–969 | — | — | ⬜ | *not described yet* |
| 34 | [`finite_component`](34-finite_component.md) | lemma | 972–975 | — | — | ⬜ | *not described yet* |
| 35 | [`finite_vanishingCocycles_inertiaOff_empty`](35-finite_vanishingCocycles_inertiaOff_empty.md) | lemma | 978–986 | — | — | ⬜ | *not described yet* |
| 36 | [`not_cycloGalGroup_le_openCocycleKer_of_ne_zero`](36-not_cycloGalGroup_le_openCocycleKer_of_ne_zero.md) | lemma | 989–1001 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_finset_forall_exists_isFrob`](37-exists_finset_forall_exists_isFrob.md) | lemma | 1004–1036 | — | — | ⬜ | *not described yet* |
| 38 | [`apply_eq_zero_of_mem_inertiaGroup`](38-apply_eq_zero_of_mem_inertiaGroup.md) | lemma | 1039–1046 | — | — | ⬜ | *not described yet* |
| 39 | [`IsTight`](39-IsTight.md) | def | 1049–1059 | — | — | ⬜ | *not described yet* |
| 40 | [`IsTight.modEq_one`](40-IsTight.modEq_one.md) | lemma | 1062–1064 | — | — | ⬜ | *not described yet* |
| 41 | [`IsTight.mem_vanishingCocycles_of_nsmul_eq_zero`](41-IsTight.mem_vanishingCocycles_of_nsmul_eq_zero.md) | lemma | 1067–1076 | — | — | ⬜ | *not described yet* |
| 42 | [`IsTight.insert`](42-IsTight.insert.md) | lemma | 1079–1095 | — | — | ⬜ | *not described yet* |
| 43 | [`nsmul_mem_vanishingCocycles_of_isTight`](43-nsmul_mem_vanishingCocycles_of_isTight.md) | lemma | 1098–1163 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_detecting_points_component`](44-exists_detecting_points_component.md) | lemma | 1166–1240 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/Chebotarev.lean`](../../../ClassField/Global/Chebotarev.lean/README.md) · [`src/Lib/Cyclotomic/Kolyvagin/DerivativeCocycles.lean`](../DerivativeCocycles.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md)

**Used by files:** [`src/Lib/Cyclotomic/OddSha.lean`](../../OddSha.lean/README.md)
<!-- /frag:index -->
