<!-- frag:readme file src/Lib/General/Algebra/CartanMap.lean -->
# `src/Lib/General/Algebra/CartanMap.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 685 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [CartanMap.lean](../../../../../../src/Lib/General/Algebra/CartanMap.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsHigmanProjective`, `TrivialOn`](02-IsHigmanProjective-and-1-more.md) | definitions | 49–62 | — | — | ⬜ | *not described yet* |
| 3 | [`TrivialOn.conj_apply_eq_of_mk_eq`](03-TrivialOn.conj_apply_eq_of_mk_eq.md) | lemma | 65–71 | — | — | ⬜ | *not described yet* |
| 4 | [`TrivialOn.isHigmanProjective_iff`](04-TrivialOn.isHigmanProjective_iff.md) | lemma | 74–83 | — | — | ⬜ | *not described yet* |
| 5 | [`permModule`](05-permModule.md) | abbrev | 86–93 | — | — | ⬜ | *not described yet* |
| 6 | [`FiniteKilledFixedInj`](06-FiniteKilledFixedInj.md) | structure | 96–107 | — | — | ⬜ | *not described yet* |
| 7 | [`FiniteKilledFixedInj.left_of_isShortExact`](07-FiniteKilledFixedInj.left_of_isShortExact.md) | lemma | 110–126 | — | — | ⬜ | *not described yet* |
| 8 | [`FiniteKilledFixedInj.right_of_isShortExact`](08-FiniteKilledFixedInj.right_of_isShortExact.md) | lemma | 129–147 | — | — | ⬜ | *not described yet* |
| 9 | [`isHigmanProjective_of_coprime_index`](09-isHigmanProjective_of_coprime_index.md) | lemma | 150–159 | — | — | ⬜ | *not described yet* |
| 10 | [`FiniteKilledFixedInj.isHigmanProjective_of_coprime`](10-FiniteKilledFixedInj.isHigmanProjective_of_coprime.md) | lemma | 162–168 | — | — | ⬜ | *not described yet* |
| 11 | [`devissage_induction`](11-devissage_induction.md) | lemma | 171–223 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_open_sylow`](12-exists_open_sylow.md) | lemma | 226–241 | — | — | ⬜ | *not described yet* |
| 13 | [`diagonalPermModule`](13-diagonalPermModule.md) | abbrev | 244–254 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_normal_pow_mem_not_dvd_card`](14-exists_normal_pow_mem_not_dvd_card.md) | lemma | 257–277 | — | — | ⬜ | *not described yet* |
| 15 | [`FiniteKilledFixedInj.diagonalPermModule`](15-FiniteKilledFixedInj.diagonalPermModule.md) | lemma | 280–304 | — | — | ⬜ | *not described yet* |
| 16 | [`isHigmanProjective_diagonalPermModule`](16-isHigmanProjective_diagonalPermModule.md) | lemma | 307–330 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_diagonalPermModule_isHigmanProjective`](17-exists_diagonalPermModule_isHigmanProjective.md) | lemma | 333–351 | — | — | ⬜ | *not described yet* |
| 18 | [`orbitCompl`](18-orbitCompl.md) | abbrev | 354–356 | — | — | ⬜ | *not described yet* |
| 19 | [`eq_one_of_prod_quotient`](19-eq_one_of_prod_quotient.md) | lemma | 359–400 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_isShortExact_permModule`](20-exists_isShortExact_permModule.md) | lemma | 403–445 | — | — | ⬜ | *not described yet* |
| 21 | [`perm_pow_eq_one_of_map_sub`](21-perm_pow_eq_one_of_map_sub.md) | lemma | 448–456 | — | — | ⬜ | *not described yet* |
| 22 | [`sumValuesHom`](22-sumValuesHom.md) | def | 459–461 | — | — | ⬜ | *not described yet* |
| 23 | [`hyperplaneAction`](23-hyperplaneAction.md) | abbrev | 464–477 | — | — | ⬜ | *not described yet* |
| 24 | [`hyperplaneAction_toPerm_apply`](24-hyperplaneAction_toPerm_apply.md) | lemma | 480–484 | — | — | ⬜ | *not described yet* |
| 25 | [`hyperplaneAction_toPerm_sub`](25-hyperplaneAction_toPerm_sub.md) | lemma | 487–495 | — | — | ⬜ | *not described yet* |
| 26 | [`sum_hyperplaneAction_toPerm_apply_one`](26-sum_hyperplaneAction_toPerm_apply_one.md) | lemma | 498–504 | — | — | ⬜ | *not described yet* |
| 27 | [`IsMultiplicative`](27-IsMultiplicative.md) | def | 507–514 | — | — | ⬜ | *not described yet* |
| 28 | [`apply_eq_of_equiv`](28-apply_eq_of_equiv.md) | lemma | 517–533 | — | — | ⬜ | *not described yet* |
| 29 | [`apply_restrictAlong_eq_of_inv_mul_mem`](29-apply_restrictAlong_eq_of_inv_mul_mem.md) | lemma | 536–561 | — | — | ⬜ | *not described yet* |
| 30 | [`apply_diagonalPermModule_eq_of_affine`](30-apply_diagonalPermModule_eq_of_affine.md) | lemma | 564–616 | — | — | ⬜ | *not described yet* |
| 31 | [`IsMultiplicative.eq_one_of_eq_one_on_isHigmanProjective`](31-IsMultiplicative.eq_one_of_eq_one_on_isHigmanProjective.md) | lemma | 619–685 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean`](../../../ClassField/GaloisCohomology/ContinuousCocycles.lean/README.md)

**Used by files:** [`src/Lib/ClassField/LocalDuality/DualityInequality.lean`](../../../ClassField/LocalDuality/DualityInequality.lean/README.md)
<!-- /frag:index -->
