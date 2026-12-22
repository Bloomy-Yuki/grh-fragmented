<!-- frag:readme file src/Lib/Cyclotomic/Kolyvagin/DerivativeCocycles.lean -->
# `src/Lib/Cyclotomic/Kolyvagin/DerivativeCocycles.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1100 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [DerivativeCocycles.lean](../../../../../../src/Lib/Cyclotomic/Kolyvagin/DerivativeCocycles.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `mem_principalUnits_iff`, `val_toMul_galUnitsRep`](02-mem_principalUnits_iff-and-1-more.md) | theorems | 62–68 | — | — | ⬜ | *not described yet* |
| 3 | [`_root_.New.IsFrob.sub_nsmul_mem_principalUnits`](03-_root_.New.IsFrob.sub_nsmul_mem_principalUnits.md) | lemma | 71–84 | — | — | ⬜ | *not described yet* |
| 4 | [`eq_of_mem_principalUnits`](04-eq_of_mem_principalUnits.md) | lemma | 87–102 | — | — | ⬜ | *not described yet* |
| 5 | [`mem_cycloGalGroup_of_mem_inertiaGroup`](05-mem_cycloGalGroup_of_mem_inertiaGroup.md) | lemma | 105–120 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_inertia_cyclotomicChar_eq`](06-exists_inertia_cyclotomicChar_eq.md) | lemma | 123–136 | — | — | ⬜ | *not described yet* |
| 7 | [`cyclotomicPowDirichlet_smul`](07-cyclotomicPowDirichlet_smul.md) | lemma | 139–161 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_monoidHom_units_zmod_eq_ofAdd_one`](08-exists_monoidHom_units_zmod_eq_ofAdd_one.md) | lemma | 164–175 | — | — | ⬜ | *not described yet* |
| 9 | [`galUnitsRep_conj_of_nsmul_eq_zero`](09-galUnitsRep_conj_of_nsmul_eq_zero.md) | lemma | 178–184 | — | — | ⬜ | *not described yet* |
| 10 | [`shift_indep_of_distribution`](10-shift_indep_of_distribution.md) | lemma | 187–238 | — | — | ⬜ | *not described yet* |
| 11 | [`derivativeSum`](11-derivativeSum.md) | def | 241–255 | — | — | ⬜ | *not described yet* |
| 12 | [`derivativeSum_empty`](12-derivativeSum_empty.md) | lemma | 258–265 | — | — | ⬜ | *not described yet* |
| 13 | [`derivativeSum_insert`](13-derivativeSum_insert.md) | lemma | 268–276 | — | — | ⬜ | *not described yet* |
| 14 | [`cyclotomicPowDirichlet_smul_derivativeSum`](14-cyclotomicPowDirichlet_smul_derivativeSum.md) | lemma | 279–317 | — | — | ⬜ | *not described yet* |
| 15 | [`derivativeSum_eq_of_prime`](15-derivativeSum_eq_of_prime.md) | lemma | 320–340 | — | — | ⬜ | *not described yet* |
| 16 | [`derivativeSum_congr`](16-derivativeSum_congr.md) | lemma | 343–352 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_cyclotomicPowDirichlet_smul_derivativeSum`](17-exists_cyclotomicPowDirichlet_smul_derivativeSum.md) | lemma | 355–373 | — | — | ⬜ | *not described yet* |
| 18 | [`sub_one_smul_sum_eq_zero`](18-sub_one_smul_sum_eq_zero.md) | lemma | 376–416 | — | — | ⬜ | *not described yet* |
| 19 | [`commutatorLog`](19-commutatorLog.md) | def | 419–426 | — | — | ⬜ | *not described yet* |
| 20 | [`rootPowHom_commutatorLog`](20-rootPowHom_commutatorLog.md) | lemma | 429–439 | — | — | ⬜ | *not described yet* |
| 21 | [`isLocallyConstant_commutatorLog`](21-isLocallyConstant_commutatorLog.md) | lemma | 442–449 | — | — | ⬜ | *not described yet* |
| 22 | [`nsmul_exponent_eq_sub`](22-nsmul_exponent_eq_sub.md) | lemma | 452–474 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_inertia_smul_add_ofZMod`](23-exists_inertia_smul_add_ofZMod.md) | lemma | 477–497 | — | — | ⬜ | *not described yet* |
| 24 | [`exponent_eq_of_inertia`](24-exponent_eq_of_inertia.md) | lemma | 500–531 | — | — | ⬜ | *not described yet* |
| 25 | [`telescoping_mem_principalUnits`](25-telescoping_mem_principalUnits.md) | lemma | 534–571 | — | — | ⬜ | *not described yet* |
| 26 | [`derivative_sub_frob_mem_principalUnits`](26-derivative_sub_frob_mem_principalUnits.md) | lemma | 574–632 | — | — | ⬜ | *not described yet* |
| 27 | [`IsKolyvaginSystem`](27-IsKolyvaginSystem.md) | structure | 635–658 | — | — | ⬜ | *not described yet* |
| 28 | [`nsmul_galUnitsRep_sub_eq_zero_of_isJacobiFamily`](28-nsmul_galUnitsRep_sub_eq_zero_of_isJacobiFamily.md) | lemma | 661–679 | — | — | ⬜ | *not described yet* |
| 29 | [`rootPowHom_commutatorLog_of_isJacobiFamily`](29-rootPowHom_commutatorLog_of_isJacobiFamily.md) | lemma | 682–693 | — | — | ⬜ | *not described yet* |
| 30 | [`sum_commutatorLog_add_ofZMod_eq_of_isJacobiFamily`](30-sum_commutatorLog_add_ofZMod_eq_of_isJacobiFamily.md) | lemma | 696–723 | — | — | ⬜ | *not described yet* |
| 31 | [`derivativeSum_commutatorLog_eq_of_isJacobiFamily`](31-derivativeSum_commutatorLog_eq_of_isJacobiFamily.md) | lemma | 726–746 | — | — | ⬜ | *not described yet* |
| 32 | [`nsmul_floorDiff_mul_sub_commutatorLog_eq_of_isFrob`](32-nsmul_floorDiff_mul_sub_commutatorLog_eq_of_isFrob.md) | lemma | 749–770 | — | — | ⬜ | *not described yet* |
| 33 | [`cyclotomicPowDirichlet_sub_one_smul_sum_eq_zero_of_isJacobiFamily`](33-cyclotomicPowDirichlet_sub_one_smul_sum_eq_zero_of_isJacobiF.md) | lemma | 773–809 | — | — | ⬜ | *not described yet* |
| 34 | [`derivativeSum_commutatorLog_mul_eq_of_isJacobiFamily`](34-derivativeSum_commutatorLog_mul_eq_of_isJacobiFamily.md) | lemma | 812–853 | — | — | ⬜ | *not described yet* |
| 35 | [`derivativeSum_commutatorLog_self_eq_zero_of_isJacobiFamily`](35-derivativeSum_commutatorLog_self_eq_zero_of_isJacobiFamily.md) | lemma | 856–868 | — | — | ⬜ | *not described yet* |
| 36 | [`derivativeSum_commutatorLog_mem_vanishingCocycles_of_isJacobiFamily`](36-derivativeSum_commutatorLog_mem_vanishingCocycles_of_isJacob.md) | lemma | 871–915 | — | — | ⬜ | *not described yet* |
| 37 | [`sum_mul_commutatorLog_eq_of_isJacobiFamily`](37-sum_mul_commutatorLog_eq_of_isJacobiFamily.md) | lemma | 918–977 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_mem_inertiaGroup_derivativeSum_insert_eq_of_isJacobiFamily`](38-exists_mem_inertiaGroup_derivativeSum_insert_eq_of_isJacobiF.md) | lemma | 980–1022 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_isKolyvaginSystem`](39-exists_isKolyvaginSystem.md) | lemma | 1025–1100 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GreenbergWiles/SelmerLevels.lean`](../../../ClassField/GreenbergWiles/SelmerLevels.lean/README.md) · [`src/Lib/Cyclotomic/Stickelberger.lean`](../../Stickelberger.lean/README.md)

**Used by files:** [`src/Lib/Cyclotomic/Kolyvagin/ReciprocityComponentBounds.lean`](../ReciprocityComponentBounds.lean/README.md)
<!-- /frag:index -->
