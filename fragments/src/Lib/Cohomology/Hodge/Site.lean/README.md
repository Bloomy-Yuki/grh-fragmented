<!-- frag:readme file src/Lib/Cohomology/Hodge/Site.lean -->
# `src/Lib/Cohomology/Hodge/Site.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 448 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [Site.lean](../../../../../../src/Lib/Cohomology/Hodge/Site.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [`exteriorMap`](02-exteriorMap.md) | def | 53–60 | — | — | ⬜ | *not described yet* |
| 3 | [`exteriorMap_iota`](03-exteriorMap_iota.md) | lemma | 63–65 | — | — | ⬜ | *not described yet* |
| 4 | [`exteriorMap_smul`](04-exteriorMap_smul.md) | lemma | 68–74 | — | — | ⬜ | *not described yet* |
| 5 | [`exteriorMap_iotaMulti`](05-exteriorMap_iotaMulti.md) | lemma | 77–79 | — | — | ⬜ | *not described yet* |
| 6 | [`instance : Category (HodgeTest k)`](06-instance-Category-HodgeTest-k.md) | instance | 82–91 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `HodgeTest.id_fst`, `HodgeTest.id_snd_apply`, `HodgeTest.comp_fst`, `HodgeTest.comp_snd_apply`](07-HodgeTest.id_fst-and-3-more.md) | theorems | 94–108 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `HodgeTest.withIndex`, `semilinearOfBasis`](08-HodgeTest.withIndex-and-1-more.md) | definitions | 111–125 | — | — | ⬜ | *not described yet* |
| 9 | [`semilinearOfBasis_single`](09-semilinearOfBasis_single.md) | lemma | 128–130 | — | — | ⬜ | *not described yet* |
| 10 | [`HodgeTest.sqZeroExt`](10-HodgeTest.sqZeroExt.md) | def | 133–143 | — | — | ⬜ | *not described yet* |
| 11 | [`exteriorAlg`](11-exteriorAlg.md) | def | 146–165 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `hodgeCoeff`, `_root_.CategoryTheory.Functor.mulPairing`, `HodgeTest.formBasis`](12-hodgeCoeff-and-2-more.md) | definitions | 168–192 | — | — | ⬜ | *not described yet* |
| 13 | [`exteriorMap_formBasis`](13-exteriorMap_formBasis.md) | lemma | 195–209 | — | — | ⬜ | *not described yet* |
| 14 | [`HodgeTest.withIndex_map_snd_single`](14-HodgeTest.withIndex_map_snd_single.md) | lemma | 212–215 | — | — | ⬜ | *not described yet* |
| 15 | [`HodgeTest.repr_withIndex_map`](15-HodgeTest.repr_withIndex_map.md) | lemma | 218–233 | — | — | ⬜ | *not described yet* |
| 16 | [`HodgeTest.baseProj`](16-HodgeTest.baseProj.md) | abbrev | 236–239 | — | — | ⬜ | *not described yet* |
| 17 | [`HodgeTest.hom_ext`](17-HodgeTest.hom_ext.md) | lemma | 242–252 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `HodgeTest.snd_sqZeroExt_map_apply`, `HodgeTest.baseProj_apply`, `HodgeTest.sqZeroExt_map_comp_baseProj`](18-HodgeTest.snd_sqZeroExt_map_apply-and-2-more.md) | theorems | 255–264 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `HodgeH`, `HodgeH.map`](19-HodgeH-and-1-more.md) | definitions | 267–277 | — | — | ⬜ | *not described yet* |
| 20 | [`HodgeTest.scaleModule`](20-HodgeTest.scaleModule.md) | def | 280–292 | — | — | ⬜ | *not described yet* |
| 21 | [`HodgeH.scale`](21-HodgeH.scale.md) | abbrev | 295–298 | — | — | ⬜ | *not described yet* |
| 22 | [`HodgeTest.existsUnique_lift_away`](22-HodgeTest.existsUnique_lift_away.md) | lemma | 301–333 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `HodgeTest.baseComparison`, `HodgeH.baseChange`](23-HodgeTest.baseComparison-and-1-more.md) | definitions | 336–350 | — | — | ⬜ | *not described yet* |
| 24 | [`HodgeH.baseChange_map`](24-HodgeH.baseChange_map.md) | lemma | 353–358 | — | — | ⬜ | *not described yet* |
| 25 | [`EtaleChart.existsUnique_univPoint`](25-EtaleChart.existsUnique_univPoint.md) | lemma | 361–374 | — | — | ⬜ | *not described yet* |
| 26 | [`EtaleChart.univPoint`](26-EtaleChart.univPoint.md) | def | 377–381 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `EtaleChart.univPoint_comp_baseProj`, `EtaleChart.univPoint_coordinate`, `EtaleChart.leftInverse_fst_univPoint`](27-EtaleChart.univPoint_comp_baseProj-and-2-more.md) | theorems | 384–396 | — | — | ⬜ | *not described yet* |
| 28 | [`EtaleChart.bijective_pointMap_univPoint`](28-EtaleChart.bijective_pointMap_univPoint.md) | lemma | 399–428 | — | — | ⬜ | *not described yet* |
| 29 | [`EtaleChart.exists_univPoint`](29-EtaleChart.exists_univPoint.md) | lemma | 431–438 | — | — | ⬜ | *not described yet* |
| 30 | [`instance [CharZero k] (F : C ⥤ ModuleCat k) : HasFlatValues…`](30-instance-CharZero-k-F-C-ModuleCat-k-HasFlatValues.md) | instance | 441–448 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Hodge/CupProduct.lean`](../CupProduct.lean/README.md) · [`src/Lib/General/Geometry/EtaleCharts.lean`](../../../General/Geometry/EtaleCharts.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Hodge/DepthVanishing.lean`](../DepthVanishing.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/ExtCocycles.lean`](../../../PadicComparison/HodgeTate/ExtCocycles.lean/README.md)
<!-- /frag:index -->
