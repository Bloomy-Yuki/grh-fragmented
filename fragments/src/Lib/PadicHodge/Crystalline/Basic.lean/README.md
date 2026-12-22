<!-- frag:readme file src/Lib/PadicHodge/Crystalline/Basic.lean -->
# `src/Lib/PadicHodge/Crystalline/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 766 · **Fragments:** 43 · **Reviewed:** 0/43 · **Source:** [Basic.lean](../../../../../../src/Lib/PadicHodge/Crystalline/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`OverGp`](02-OverGp.md) | class | 57–63 | — | — | ⬜ | *not described yet* |
| 3 | [`GroupOverGp`](03-GroupOverGp.md) | class | 66–74 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `instance : CoeSort (GroupOverGp p) Type`, `tensorAction`, `fixedPeriods`, `IsAdmissible`, `IsCrystalline`](04-instance-CoeSort-GroupOverGp-p-Type-and-4-more.md) | definitions | 77–116 | — | — | ⬜ | *not described yet* |
| 5 | [`crysCocycles`](05-crysCocycles.md) | def | 119–138 | — | — | ⬜ | *not described yet* |
| 6 | [`IsWeilPair`](06-IsWeilPair.md) | def | 141–146 | — | — | ⬜ | *not described yet* |
| 7 | [`isWeilPair_zero_iff`](07-isWeilPair_zero_iff.md) | lemma | 149–155 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `χ`, `nearOne`](08-fragment-and-1-more.md) | definitions | 158–165 | — | — | ⬜ | *not described yet* |
| 9 | [`eventually_nearOne_apply_eq`](09-eventually_nearOne_apply_eq.md) | lemma | 168–174 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `Dpcris`, `IsPotentiallyCrystalline`, `_root_.New.HasHodgeTateWeight`, `matrixRep`](10-Dpcris-and-3-more.md) | definitions | 177–200 | — | — | ⬜ | *not described yet* |
| 11 | [`hodgeTateMaps`](11-hodgeTateMaps.md) | def | 203–227 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `jump`, `HasJumps`, `linearFrob`](12-jump-and-2-more.md) | definitions | 230–250 | — | — | ⬜ | *not described yet* |
| 13 | [`linearFrob_eq_tensorAction_of_exists`](13-linearFrob_eq_tensorAction_of_exists.md) | lemma | 253–259 | — | — | ⬜ | *not described yet* |
| 14 | [`IsPotentiallyCrystalline.linearFrob_eq`](14-IsPotentiallyCrystalline.linearFrob_eq.md) | lemma | 262–270 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `coeffEnd`, `IsKilledBy`](15-coeffEnd-and-1-more.md) | definitions | 273–287 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `isKilledBy_iff`, `IsKilledBy.isPotentiallyCrystalline`, `IsKilledBy.eval₂_eq_zero`](16-isKilledBy_iff-and-2-more.md) | theorems | 290–309 | — | — | ⬜ | *not described yet* |
| 17 | [`flat_padicInt_of_algebra_padic`](17-flat_padicInt_of_algebra_padic.md) | instance | 312–329 | — | — | ⬜ | *not described yet* |
| 18 | [`nearOne_eq_nhds_one`](18-nearOne_eq_nhds_one.md) | lemma | 332–335 | — | — | ⬜ | *not described yet* |
| 19 | [`localFieldOf`](19-localFieldOf.md) | abbrev | 338–341 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_localFieldOf`](20-mem_localFieldOf.md) | lemma | 344–346 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_gp_eq_algHom`](21-exists_gp_eq_algHom.md) | lemma | 349–358 | — | — | ⬜ | *not described yet* |
| 22 | [`nhds_one_le_map_nearOne`](22-nhds_one_le_map_nearOne.md) | lemma | 361–372 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `instance : LinearOrder (Ideal OFlat)`, `baseChangePairing`](23-instance-LinearOrder-Ideal-OFlat-and-1-more.md) | definitions | 375–401 | — | — | ⬜ | *not described yet* |
| 24 | [`baseChangePairing_map_of_map_mul`](24-baseChangePairing_map_of_map_mul.md) | lemma | 404–419 | — | — | ⬜ | *not described yet* |
| 25 | [`baseChangePairing_map`](25-baseChangePairing_map.md) | lemma | 422–431 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `overZp`, `instance : IsTorsionFree Bmax (Bmax ⊗[ℤ_[p]] T)`, `periodTensorMap`](26-overZp-and-2-more.md) | definitions | 434–475 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `baseChange_eq_periodTensorMap`, `tensorAction_smul`](27-baseChange_eq_periodTensorMap-and-1-more.md) | theorems | 478–488 | — | — | ⬜ | *not described yet* |
| 28 | [`tensorAction_periodTensorMap`](28-tensorAction_periodTensorMap.md) | lemma | 491–501 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `tensorAction_tensorAction`, `mem_fixedPeriods_iff`](29-tensorAction_tensorAction-and-1-more.md) | theorems | 504–519 | — | — | ⬜ | *not described yet* |
| 30 | [`isAdmissible_of_one_tmul_mem_span`](30-isAdmissible_of_one_tmul_mem_span.md) | lemma | 522–530 | — | — | ⬜ | *not described yet* |
| 31 | [`fixedPeriods.periodTensorMap_mem`](31-fixedPeriods.periodTensorMap_mem.md) | lemma | 533–542 | — | — | ⬜ | *not described yet* |
| 32 | [`Bmax.pUnit`](32-Bmax.pUnit.md) | def | 545–546 | — | — | ⬜ | *not described yet* |
| 33 | [`Bmax.coe_pUnit`](33-Bmax.coe_pUnit.md) | lemma | 549–549 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_tate_twist_unit`](34-exists_tate_twist_unit.md) | lemma | 552–600 | — | — | ⬜ | *not described yet* |
| 35 | [`tensorAction_mk_one`](35-tensorAction_mk_one.md) | lemma | 603–606 | — | — | ⬜ | *not described yet* |
| 36 | [`IsAdmissible.tate_twist`](36-IsAdmissible.tate_twist.md) | lemma | 609–634 | — | — | ⬜ | *not described yet* |
| 37 | [`IsAdmissible.mono`](37-IsAdmissible.mono.md) | lemma | 637–645 | — | — | ⬜ | *not described yet* |
| 38 | [`IsAdmissible.periodTensorMap_mem_span_fixedPeriods`](38-IsAdmissible.periodTensorMap_mem_span_fixedPeriods.md) | lemma | 648–657 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `IsCrystalline.isPotentiallyCrystalline`, `isAdmissible_of_cyclotomicGp_zpow`, `isAdmissible_comp_iff`](39-IsCrystalline.isPotentiallyCrystalline-and-2-more.md) | theorems | 660–685 | — | — | ⬜ | *not described yet* |
| 40 | [`map_nearOne`](40-map_nearOne.md) | lemma | 688–698 | — | — | ⬜ | *not described yet* |
| 41 | [`IsPotentiallyCrystalline.comp`](41-IsPotentiallyCrystalline.comp.md) | lemma | 701–712 | — | — | ⬜ | *not described yet* |
| 42 | [Short definitions: `repMatrix`, `coordAction`](42-repMatrix-and-1-more.md) | definitions | 715–744 | — | — | ⬜ | *not described yet* |
| 43 | [`equivFun_tensorAction`](43-equivFun_tensorAction.md) | lemma | 747–766 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/DecompositionCompletion.lean`](../../../ClassField/Places/DecompositionCompletion.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/DeRhamPeriods.lean`](../../PeriodRings/DeRhamPeriods.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Places/TameInertia.lean`](../../../ClassField/Places/TameInertia.lean/README.md)
<!-- /frag:index -->
