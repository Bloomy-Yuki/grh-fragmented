<!-- frag:readme file src/Lib/General/Geometry/EtaleCharts.lean -->
# `src/Lib/General/Geometry/EtaleCharts.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1154 · **Fragments:** 58 · **Reviewed:** 0/58 · **Source:** [EtaleCharts.lean](../../../../../../src/Lib/General/Geometry/EtaleCharts.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`HodgeTest`](02-HodgeTest.md) | structure | 69–79 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `affineSpace`, `unimodular`, `structureMap`, `fieldLocus`, `ComesFromPoints`, `offPoints`, `IsOpenSubfunctor`, `IsSeparatedFunctor`, `IsAffinelyCovered`, `HasCoveringPoints`](03-affineSpace-and-9-more.md) | definitions | 82–160 | — | — | ⬜ | *not described yet* |
| 4 | [`offDiagonal`](04-offDiagonal.md) | def | 163–165 | — | — | ⬜ | *not described yet* |
| 5 | [`EtaleChart`](05-EtaleChart.md) | structure | 168–182 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `IsSquareZero`, `EtaleChart.locus`, `EtaleChart.mono_pointMap`](06-IsSquareZero-and-2-more.md) | definitions | 185–200 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `EtaleChart.mem_locus_iff`, `EtaleChart.eq_comp_of_map_point_eq`, `projSpace.span_eq_top_of_isUnit`](07-EtaleChart.mem_locus_iff-and-2-more.md) | theorems | 203–223 | — | — | ⬜ | *not described yet* |
| 8 | [`map_eq_top_iff_forall_isField`](08-map_eq_top_iff_forall_isField.md) | lemma | 226–244 | — | — | ⬜ | *not described yet* |
| 9 | [`IsOpenSubfunctor.fieldLocus_le`](09-IsOpenSubfunctor.fieldLocus_le.md) | lemma | 247–260 | — | — | ⬜ | *not described yet* |
| 10 | [`IsOpenSubfunctor.exists_basicOpen`](10-IsOpenSubfunctor.exists_basicOpen.md) | lemma | 263–279 | — | — | ⬜ | *not described yet* |
| 11 | [`isOpenSubfunctor_fieldLocus`](11-isOpenSubfunctor_fieldLocus.md) | lemma | 282–292 | — | — | ⬜ | *not described yet* |
| 12 | [`IsOpenSubfunctor.mem_of_isSquareZero`](12-IsOpenSubfunctor.mem_of_isSquareZero.md) | lemma | 295–309 | — | — | ⬜ | *not described yet* |
| 13 | [`IsOpenSubfunctor.inf`](13-IsOpenSubfunctor.inf.md) | lemma | 312–320 | — | — | ⬜ | *not described yet* |
| 14 | [`IsOpenSubfunctor.preimage`](14-IsOpenSubfunctor.preimage.md) | lemma | 323–327 | — | — | ⬜ | *not described yet* |
| 15 | [`IsOpenSubfunctor.whisker_restrictAlg`](15-IsOpenSubfunctor.whisker_restrictAlg.md) | lemma | 330–337 | — | — | ⬜ | *not described yet* |
| 16 | [`map_map_structureMap`](16-map_map_structureMap.md) | lemma | 340–346 | — | — | ⬜ | *not described yet* |
| 17 | [`isOpenSubfunctor_offPoints`](17-isOpenSubfunctor_offPoints.md) | lemma | 349–367 | — | — | ⬜ | *not described yet* |
| 18 | [`isOpenSubfunctor_offDiagonal`](18-isOpenSubfunctor_offDiagonal.md) | lemma | 370–372 | — | — | ⬜ | *not described yet* |
| 19 | [`mem_offDiagonal_of_ne`](19-mem_offDiagonal_of_ne.md) | lemma | 375–388 | — | — | ⬜ | *not described yet* |
| 20 | [`isZariskiLocallyTop_of_open_cover`](20-isZariskiLocallyTop_of_open_cover.md) | lemma | 391–409 | — | — | ⬜ | *not described yet* |
| 21 | [`IsChartCovered`](21-IsChartCovered.md) | class | 412–418 | — | — | ⬜ | *not described yet* |
| 22 | [`HasAtlas`](22-HasAtlas.md) | class | 421–430 | — | — | ⬜ | *not described yet* |
| 23 | [`instance [IsSeparatedFunctor X] [IsSeparatedFunctor Y] : Is…`](23-instance-IsSeparatedFunctor-X-IsSeparatedFunctor-Y-Is.md) | instance | 433–457 | — | — | ⬜ | *not described yet* |
| 24 | [`CommAlg.toAway`](24-CommAlg.toAway.md) | abbrev | 460–462 | — | — | ⬜ | *not described yet* |
| 25 | [`CommAlg.exists_toAway_comp_iff`](25-CommAlg.exists_toAway_comp_iff.md) | lemma | 465–473 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `EtaleChart.point_mem_locus`, `EtaleChart.fieldLocus_eq_of_le_locus`](26-EtaleChart.point_mem_locus-and-1-more.md) | theorems | 476–487 | — | — | ⬜ | *not described yet* |
| 27 | [`EtaleChart.isOpenSubfunctor_of_le_locus`](27-EtaleChart.isOpenSubfunctor_of_le_locus.md) | lemma | 490–527 | — | — | ⬜ | *not described yet* |
| 28 | [Short definitions: `polyEval`, `EtaleChart.polyAlgebra`](28-polyEval-and-1-more.md) | definitions | 530–539 | — | — | ⬜ | *not described yet* |
| 29 | [`instance : Smooth k a.coordRing`](29-instance-Smooth-k-a.coordRing.md) | instance | 542–550 | — | — | ⬜ | *not described yet* |
| 30 | [`map_aeval_of_forall_eq`](30-map_aeval_of_forall_eq.md) | lemma | 553–559 | — | — | ⬜ | *not described yet* |
| 31 | [`existsUnique_lift_of_etale_polyEval`](31-existsUnique_lift_of_etale_polyEval.md) | lemma | 562–588 | — | — | ⬜ | *not described yet* |
| 32 | [`etale_polyEval_of_existsUnique_lift`](32-etale_polyEval_of_existsUnique_lift.md) | lemma | 591–628 | — | — | ⬜ | *not described yet* |
| 33 | [`etale_polyEval_iff`](33-etale_polyEval_iff.md) | lemma | 631–640 | — | — | ⬜ | *not described yet* |
| 34 | [`EtaleChart.lift_unique`](34-EtaleChart.lift_unique.md) | lemma | 643–652 | — | — | ⬜ | *not described yet* |
| 35 | [`EtaleChart.restrict`](35-EtaleChart.restrict.md) | def | 655–685 | — | — | ⬜ | *not described yet* |
| 36 | [`EtaleChart.away`](36-EtaleChart.away.md) | def | 688–710 | — | — | ⬜ | *not described yet* |
| 37 | [`EtaleChart.mem_locus_away`](37-EtaleChart.mem_locus_away.md) | lemma | 713–723 | — | — | ⬜ | *not described yet* |
| 38 | [`IsOpenSubfunctor.exists_mem_locus_and_point_mem`](38-IsOpenSubfunctor.exists_mem_locus_and_point_mem.md) | lemma | 726–740 | — | — | ⬜ | *not described yet* |
| 39 | [Short definitions: `tensorInl`, `tensorInr`](39-tensorInl-and-1-more.md) | definitions | 743–752 | — | — | ⬜ | *not described yet* |
| 40 | [`existsUnique_tensor_desc`](40-existsUnique_tensor_desc.md) | lemma | 755–760 | — | — | ⬜ | *not described yet* |
| 41 | [`range_pointMap_prod`](41-range_pointMap_prod.md) | lemma | 763–782 | — | — | ⬜ | *not described yet* |
| 42 | [`EtaleChart.prod`](42-EtaleChart.prod.md) | def | 785–820 | — | — | ⬜ | *not described yet* |
| 43 | [`EtaleChart.mem_locus_prod_iff`](43-EtaleChart.mem_locus_prod_iff.md) | lemma | 823–831 | — | — | ⬜ | *not described yet* |
| 44 | [`HasAtlas.isChartCovered`](44-HasAtlas.isChartCovered.md) | instance | 834–838 | — | — | ⬜ | *not described yet* |
| 45 | [`IsChartCovered.prod`](45-IsChartCovered.prod.md) | instance | 841–850 | — | — | ⬜ | *not described yet* |
| 46 | [`EtaleChart.exists_locus_eq_inf`](46-EtaleChart.exists_locus_eq_inf.md) | lemma | 853–896 | — | — | ⬜ | *not described yet* |
| 47 | [`EtaleChart.nonempty_basis_kaehler`](47-EtaleChart.nonempty_basis_kaehler.md) | lemma | 899–912 | — | — | ⬜ | *not described yet* |
| 48 | [`EtaleChart.exists_eq_iff_coordinate_eq`](48-EtaleChart.exists_eq_iff_coordinate_eq.md) | lemma | 915–963 | — | — | ⬜ | *not described yet* |
| 49 | [`EtaleChart.range_pointMap_eq_preimage_locus`](49-EtaleChart.range_pointMap_eq_preimage_locus.md) | lemma | 966–974 | — | — | ⬜ | *not described yet* |
| 50 | [`EtaleChart.comap`](50-EtaleChart.comap.md) | def | 977–989 | — | — | ⬜ | *not described yet* |
| 51 | [`IsChartCovered.comap`](51-IsChartCovered.comap.md) | lemma | 992–999 | — | — | ⬜ | *not described yet* |
| 52 | [`IsCharting`](52-IsCharting.md) | def | 1002–1015 | — | — | ⬜ | *not described yet* |
| 53 | [`EtaleChart.etale_polyEval_coordinate_add_ite`](53-EtaleChart.etale_polyEval_coordinate_add_ite.md) | lemma | 1018–1028 | — | — | ⬜ | *not described yet* |
| 54 | [`IsClosedClass.freeAb_iSup_locus`](54-IsClosedClass.freeAb_iSup_locus.md) | lemma | 1031–1058 | — | — | ⬜ | *not described yet* |
| 55 | [`HasAtlas.exists_isCharting`](55-HasAtlas.exists_isCharting.md) | lemma | 1061–1102 | — | — | ⬜ | *not described yet* |
| 56 | [`Comparison.isClosedClass`](56-Comparison.isClosedClass.md) | lemma | 1105–1134 | — | — | ⬜ | *not described yet* |
| 57 | [`Comparison.IsBijectiveOn`](57-Comparison.IsBijectiveOn.md) | abbrev | 1137–1140 | — | — | ⬜ | *not described yet* |
| 58 | [`IsCharted`](58-IsCharted.md) | class | 1143–1154 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/DenseSubfunctors.lean`](../../../Cohomology/Etale/DenseSubfunctors.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Hodge/Site.lean`](../../../Cohomology/Hodge/Site.lean/README.md) · [`src/Lib/General/Geometry/PointsOfProperSchemes.lean`](../PointsOfProperSchemes.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCovers.lean`](../../../PadicComparison/Descent/TestCovers.lean/README.md)
<!-- /frag:index -->
