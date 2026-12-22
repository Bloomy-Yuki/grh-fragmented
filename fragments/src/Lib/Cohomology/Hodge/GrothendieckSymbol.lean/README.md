<!-- frag:readme file src/Lib/Cohomology/Hodge/GrothendieckSymbol.lean -->
# `src/Lib/Cohomology/Hodge/GrothendieckSymbol.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1146 · **Fragments:** 48 · **Reviewed:** 0/48 · **Source:** [GrothendieckSymbol.lean](../../../../../../src/Lib/Cohomology/Hodge/GrothendieckSymbol.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`eq_comp_structureMap_of_ker_le`](02-eq_comp_structureMap_of_ker_le.md) | lemma | 73–81 | — | — | ⬜ | *not described yet* |
| 3 | [`CutsOutLocus`](03-CutsOutLocus.md) | def | 84–88 | — | — | ⬜ | *not described yet* |
| 4 | [`mem_offPoints_iff`](04-mem_offPoints_iff.md) | lemma | 91–113 | — | — | ⬜ | *not described yet* |
| 5 | [`CutsOutLocus.preimage_fieldLocus_not`](05-CutsOutLocus.preimage_fieldLocus_not.md) | lemma | 116–142 | — | — | ⬜ | *not described yet* |
| 6 | [`jouanolouRel`](06-jouanolouRel.md) | def | 145–180 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_jouanolouRel_of_unimodular`](07-exists_jouanolouRel_of_unimodular.md) | lemma | 183–193 | — | — | ⬜ | *not described yet* |
| 8 | [`instance : Module c.baseAlg (hodgeCoeff.obj c)`](08-instance-Module-c.baseAlg-hodgeCoeff.obj-c.md) | instance | 196–200 | — | — | ⬜ | *not described yet* |
| 9 | [`detCochain`](09-detCochain.md) | def | 203–212 | — | — | ⬜ | *not described yet* |
| 10 | [`sum_minor_eq_mul_det`](10-sum_minor_eq_mul_det.md) | lemma | 215–231 | — | — | ⬜ | *not described yet* |
| 11 | [`detCocycle`](11-detCocycle.md) | def | 234–255 | — | — | ⬜ | *not described yet* |
| 12 | [`pi_comp_detCocycle`](12-pi_comp_detCocycle.md) | lemma | 258–261 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `volumeForm`, `symbolClass`, `IsInducedByCoords`, `unimodularLocus`](13-volumeForm-and-3-more.md) | definitions | 264–292 | — | — | ⬜ | *not described yet* |
| 14 | [`someUnitLocus_le_unimodularLocus`](14-someUnitLocus_le_unimodularLocus.md) | lemma | 295–310 | — | — | ⬜ | *not described yet* |
| 15 | [`grothendieckSymbol`](15-grothendieckSymbol.md) | def | 313–323 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_jouanolouRel_of_le_unimodularLocus`](16-exists_jouanolouRel_of_le_unimodularLocus.md) | lemma | 326–329 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `formOfExteriorPower`, `fractionClass`](17-formOfExteriorPower-and-1-more.md) | definitions | 332–344 | — | — | ⬜ | *not described yet* |
| 18 | [`smul_grothendieckSymbol_eq_fractionClass`](18-smul_grothendieckSymbol_eq_fractionClass.md) | lemma | 347–393 | — | — | ⬜ | *not described yet* |
| 19 | [`fractionClass_smul_eq_zero`](19-fractionClass_smul_eq_zero.md) | lemma | 396–420 | — | — | ⬜ | *not described yet* |
| 20 | [`grothendieckSymbol_transformation`](20-grothendieckSymbol_transformation.md) | lemma | 423–463 | — | — | ⬜ | *not described yet* |
| 21 | [`IsInducedByCoords.map_symbolClass`](21-IsInducedByCoords.map_symbolClass.md) | lemma | 466–473 | — | — | ⬜ | *not described yet* |
| 22 | [`symbolClass_transformation`](22-symbolClass_transformation.md) | lemma | 476–497 | — | — | ⬜ | *not described yet* |
| 23 | [`symbolClass_one`](23-symbolClass_one.md) | lemma | 500–544 | — | — | ⬜ | *not described yet* |
| 24 | [Short definitions: `affineSpace.snoc`, `unimodularSup`](24-affineSpace.snoc-and-1-more.md) | definitions | 547–560 | — | — | ⬜ | *not described yet* |
| 25 | [`unimodularSup_le_preimage_snoc`](25-unimodularSup_le_preimage_snoc.md) | lemma | 563–575 | — | — | ⬜ | *not described yet* |
| 26 | [`snocRel`](26-snocRel.md) | abbrev | 578–589 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_snocRel`](27-exists_snocRel.md) | lemma | 592–613 | — | — | ⬜ | *not described yet* |
| 28 | [`relFreeAb.tmul_mk_congr`](28-relFreeAb.tmul_mk_congr.md) | lemma | 616–624 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `snocRel.firstPoint`, `snocRel.lastPoint`](29-snocRel.firstPoint-and-1-more.md) | definitions | 627–636 | — | — | ⬜ | *not described yet* |
| 30 | [`snocRel.dropLast`](30-snocRel.dropLast.md) | def | 639–648 | — | — | ⬜ | *not described yet* |
| 31 | [`snocRel.split`](31-snocRel.split.md) | def | 651–668 | — | — | ⬜ | *not described yet* |
| 32 | [`snocRel.reindexWitness_comp_split`](32-snocRel.reindexWitness_comp_split.md) | lemma | 671–680 | — | — | ⬜ | *not described yet* |
| 33 | [`snocRel.detTensor`](33-snocRel.detTensor.md) | def | 683–693 | — | — | ⬜ | *not described yet* |
| 34 | [`snocRel.exists_detTensor_boundary_eq`](34-snocRel.exists_detTensor_boundary_eq.md) | lemma | 696–754 | — | — | ⬜ | *not described yet* |
| 35 | [`symbolClass_succ`](35-symbolClass_succ.md) | lemma | 757–830 | — | — | ⬜ | *not described yet* |
| 36 | [`map_cup_symbolClass_eq_map_symbolClass`](36-map_cup_symbolClass_eq_map_symbolClass.md) | lemma | 833–847 | — | — | ⬜ | *not described yet* |
| 37 | [`EtaleChart.exists_section_isCohomEquiv`](37-EtaleChart.exists_section_isCohomEquiv.md) | lemma | 850–892 | — | — | ⬜ | *not described yet* |
| 38 | [`EtaleChart.symbolClass_eq_of_cutsOutLocus`](38-EtaleChart.symbolClass_eq_of_cutsOutLocus.md) | lemma | 895–933 | — | — | ⬜ | *not described yet* |
| 39 | [`hodge_excision`](39-hodge_excision.md) | lemma | 936–957 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `HodgeH.map_comp`, `HodgeH.map_zero`](40-HodgeH.map_comp-and-1-more.md) | theorems | 960–969 | — | — | ⬜ | *not described yet* |
| 41 | [`IsLocalSymbol`](41-IsLocalSymbol.md) | def | 972–982 | — | — | ⬜ | *not described yet* |
| 42 | [`IsLocalSymbol.map`](42-IsLocalSymbol.map.md) | lemma | 985–996 | — | — | ⬜ | *not described yet* |
| 43 | [Short definitions: `IsPointSum`, `pointClass`](43-IsPointSum-and-1-more.md) | definitions | 999–1013 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_isOpenSubfunctor_le_offPoints`](44-exists_isOpenSubfunctor_le_offPoints.md) | lemma | 1016–1026 | — | — | ⬜ | *not described yet* |
| 45 | [`EtaleChart.exists_isLocalSymbol`](45-EtaleChart.exists_isLocalSymbol.md) | lemma | 1029–1041 | — | — | ⬜ | *not described yet* |
| 46 | [`IsPointSum.map_eq_smul_pointClass`](46-IsPointSum.map_eq_smul_pointClass.md) | lemma | 1044–1070 | — | — | ⬜ | *not described yet* |
| 47 | [`IsPointSum.map_eq_pointClass`](47-IsPointSum.map_eq_pointClass.md) | lemma | 1073–1078 | — | — | ⬜ | *not described yet* |
| 48 | [`IsPointSum.map_eq_sum_pointClass`](48-IsPointSum.map_eq_sum_pointClass.md) | lemma | 1081–1146 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Hodge/DepthVanishing.lean`](../DepthVanishing.lean/README.md) · [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../../../General/Groups/CongruenceSubgroups.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/ExtCocycles.lean`](../../../PadicComparison/HodgeTate/ExtCocycles.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Hodge/DiagonalClass.lean`](../DiagonalClass.lean/README.md)
<!-- /frag:index -->
