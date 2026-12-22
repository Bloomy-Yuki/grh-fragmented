<!-- frag:readme file src/Lib/PadicHodge/BlochKato.lean -->
# `src/Lib/PadicHodge/BlochKato.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 949 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [BlochKato.lean](../../../../../src/Lib/PadicHodge/BlochKato.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–79 | — | — | ⬜ | *not described yet* |
| 2 | [`comp_mem`](02-comp_mem.md) | lemma | 82–91 | — | — | ⬜ | *not described yet* |
| 3 | [`coboundary_mem`](03-coboundary_mem.md) | lemma | 94–96 | — | — | ⬜ | *not described yet* |
| 4 | [`apply_mul`](04-apply_mul.md) | lemma | 99–117 | — | — | ⬜ | *not described yet* |
| 5 | [`mem_of_smul_mem`](05-mem_of_smul_mem.md) | lemma | 120–140 | — | — | ⬜ | *not described yet* |
| 6 | [`IsPotentiallyCrystalline.exists_hodge_basis`](06-IsPotentiallyCrystalline.exists_hodge_basis.md) | lemma | 143–247 | — | — | ⬜ | *not described yet* |
| 7 | [`extensionRep`](07-extensionRep.md) | def | 250–262 | — | — | ⬜ | *not described yet* |
| 8 | [`isAdmissible_extensionRep`](08-isAdmissible_extensionRep.md) | lemma | 265–292 | — | — | ⬜ | *not described yet* |
| 9 | [`jump_extensionRep_le`](09-jump_extensionRep_le.md) | lemma | 295–321 | — | — | ⬜ | *not described yet* |
| 10 | [`crysCocycles.eventually_eq_pow_smul`](10-crysCocycles.eventually_eq_pow_smul.md) | lemma | 324–366 | — | — | ⬜ | *not described yet* |
| 11 | [`pPowMultiples`](11-pPowMultiples.md) | abbrev | 369–388 | — | — | ⬜ | *not described yet* |
| 12 | [`index_pPowMultiples`](12-index_pPowMultiples.md) | lemma | 391–405 | — | — | ⬜ | *not described yet* |
| 13 | [`zmodPowToUnits`](13-zmodPowToUnits.md) | def | 408–414 | — | — | ⬜ | *not described yet* |
| 14 | [`map_cyclotomicGp_smul`](14-map_cyclotomicGp_smul.md) | lemma | 417–425 | — | — | ⬜ | *not described yet* |
| 15 | [`nsmul_zmodPowToUnits`](15-nsmul_zmodPowToUnits.md) | lemma | 428–433 | — | — | ⬜ | *not described yet* |
| 16 | [`crysCocycles.continuous_comp`](16-crysCocycles.continuous_comp.md) | lemma | 436–449 | — | — | ⬜ | *not described yet* |
| 17 | [`IsPotentiallyCrystalline.comp_mem_Z1`](17-IsPotentiallyCrystalline.comp_mem_Z1.md) | lemma | 452–468 | — | — | ⬜ | *not described yet* |
| 18 | [`IsPotentiallyCrystalline.reducedCocycle`](18-IsPotentiallyCrystalline.reducedCocycle.md) | abbrev | 471–476 | — | — | ⬜ | *not described yet* |
| 19 | [`IsPotentiallyCrystalline.ker_reducedCocycle`](19-IsPotentiallyCrystalline.ker_reducedCocycle.md) | lemma | 479–499 | — | — | ⬜ | *not described yet* |
| 20 | [`IsPotentiallyCrystalline.holdsCorestrictions`](20-IsPotentiallyCrystalline.holdsCorestrictions.md) | lemma | 502–557 | — | — | ⬜ | *not described yet* |
| 21 | [`rank_comap_eq_add`](21-rank_comap_eq_add.md) | lemma | 560–581 | — | — | ⬜ | *not described yet* |
| 22 | [`rank_eq_of_le_of_torsion`](22-rank_eq_of_le_of_torsion.md) | lemma | 584–592 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_pow_mul_coboundary_integral`](23-exists_pow_mul_coboundary_integral.md) | lemma | 595–617 | — | — | ⬜ | *not described yet* |
| 24 | [`crysCocycles.finite_and_finrank_eq_of_rank_eq`](24-crysCocycles.finite_and_finrank_eq_of_rank_eq.md) | lemma | 620–629 | — | — | ⬜ | *not described yet* |
| 25 | [`frobEnd_algebraMap_padicInt`](25-frobEnd_algebraMap_padicInt.md) | lemma | 632–634 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_padicInt_eq_pow_smul_of_frobEnd_eq`](26-exists_padicInt_eq_pow_smul_of_frobEnd_eq.md) | lemma | 637–660 | — | — | ⬜ | *not described yet* |
| 27 | [`rank_comap_coboundary_eq`](27-rank_comap_coboundary_eq.md) | lemma | 663–683 | — | — | ⬜ | *not described yet* |
| 28 | [`rank_comap_frob_sub_prod_eq`](28-rank_comap_frob_sub_prod_eq.md) | lemma | 686–739 | — | — | ⬜ | *not described yet* |
| 29 | [`crysCocycles.finrank_eq`](29-crysCocycles.finrank_eq.md) | lemma | 742–838 | — | — | ⬜ | *not described yet* |
| 30 | [`crysCocycles.fg`](30-crysCocycles.fg.md) | lemma | 841–846 | — | — | ⬜ | *not described yet* |
| 31 | [`IsPotentiallyCrystalline.exists_coboundary_eq_smul`](31-IsPotentiallyCrystalline.exists_coboundary_eq_smul.md) | lemma | 849–884 | — | — | ⬜ | *not described yet* |
| 32 | [`crysCocycles.apply_eq_zero_of_cyclotomicGp`](32-crysCocycles.apply_eq_zero_of_cyclotomicGp.md) | lemma | 887–949 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Crystalline/FixedRatios.lean`](../Crystalline/FixedRatios.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/HodgeTateJumps.lean`](../Crystalline/HodgeTateJumps.lean/README.md)

**Used by files:** [`src/Lib/ClassField/LocalDuality/CrystallineDuality.lean`](../../ClassField/LocalDuality/CrystallineDuality.lean/README.md) · [`src/New/Congruences/FirstOrder/TateTwistCocycles.lean`](../../../New/Congruences/FirstOrder/TateTwistCocycles.lean/README.md)
<!-- /frag:index -->
