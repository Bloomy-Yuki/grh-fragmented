<!-- frag:readme file src/Lib/Cohomology/PointClass/ProjectiveNonvanishing.lean -->
# `src/Lib/Cohomology/PointClass/ProjectiveNonvanishing.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 998 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [ProjectiveNonvanishing.lean](../../../../../../src/Lib/Cohomology/PointClass/ProjectiveNonvanishing.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`isUnit_of_unimodular_one`](02-isUnit_of_unimodular_one.md) | lemma | 68–72 | — | — | ⬜ | *not described yet* |
| 3 | [`Gm.ofCoord`](03-Gm.ofCoord.md) | def | 75–81 | — | — | ⬜ | *not described yet* |
| 4 | [`thickeningOver.oneSubMu`](04-thickeningOver.oneSubMu.md) | def | 84–100 | — | — | ⬜ | *not described yet* |
| 5 | [`thickeningOver.shortExact_oneSubMu`](05-thickeningOver.shortExact_oneSubMu.md) | lemma | 103–128 | — | — | ⬜ | *not described yet* |
| 6 | [`pull_mk₀_comp_contractionPow_one_eq_pull_extClass_oneSubMu`](06-pull_mk0_comp_contractionPow_one_eq_pull_extClass_oneSubMu.md) | lemma | 131–205 | — | — | ⬜ | *not described yet* |
| 7 | [`hodgeTateMap_symbolClass`](07-hodgeTateMap_symbolClass.md) | lemma | 208–243 | — | — | ⬜ | *not described yet* |
| 8 | [`thickeningOver.teichmullerLift_epsTilt`](08-thickeningOver.teichmullerLift_epsTilt.md) | lemma | 246–277 | — | — | ⬜ | *not described yet* |
| 9 | [`pairRestrictBijective_relFreeAb_of_isOpenSubfunctor`](09-pairRestrictBijective_relFreeAb_of_isOpenSubfunctor.md) | lemma | 280–293 | — | — | ⬜ | *not described yet* |
| 10 | [`projSpace.cutsOutLocus_stdChart_zero_X`](10-projSpace.cutsOutLocus_stdChart_zero_X.md) | lemma | 296–308 | — | — | ⬜ | *not described yet* |
| 11 | [`projSpace.relFreeAb_mk_stdChart_one_eq_zero`](11-projSpace.relFreeAb_mk_stdChart_one_eq_zero.md) | lemma | 311–324 | — | — | ⬜ | *not described yet* |
| 12 | [`projSpace.exists_relative_point_class`](12-projSpace.exists_relative_point_class.md) | lemma | 327–378 | — | — | ⬜ | *not described yet* |
| 13 | [`thickeningOver.teichmullerLift_map`](13-thickeningOver.teichmullerLift_map.md) | lemma | 381–389 | — | — | ⬜ | *not described yet* |
| 14 | [`teichmullerCoordinate`](14-teichmullerCoordinate.md) | def | 392–398 | — | — | ⬜ | *not described yet* |
| 15 | [`teichmullerCoordinate_mul_inv`](15-teichmullerCoordinate_mul_inv.md) | lemma | 401–406 | — | — | ⬜ | *not described yet* |
| 16 | [`teichmullerCoordinate_comp_proj_charTwist`](16-teichmullerCoordinate_comp_proj_charTwist.md) | lemma | 409–431 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_teichmuller_coordinate`](17-exists_teichmuller_coordinate.md) | lemma | 434–451 | — | — | ⬜ | *not described yet* |
| 18 | [`pullbackAlong_tensorPoint_comp_eq_self`](18-pullbackAlong_tensorPoint_comp_eq_self.md) | lemma | 454–468 | — | — | ⬜ | *not described yet* |
| 19 | [`unitsExtClass`](19-unitsExtClass.md) | def | 471–479 | — | — | ⬜ | *not described yet* |
| 20 | [`projSpace.map_unitsExtClass_eq_map_of_comp_eq`](20-projSpace.map_unitsExtClass_eq_map_of_comp_eq.md) | lemma | 482–528 | — | — | ⬜ | *not described yet* |
| 21 | [`projSpace.exists_map_eq_map_of_isTodaCancellation`](21-projSpace.exists_map_eq_map_of_isTodaCancellation.md) | lemma | 531–619 | — | — | ⬜ | *not described yet* |
| 22 | [`eq_zero_of_cup_eq_zero_of_isTodaCancellation`](22-eq_zero_of_cup_eq_zero_of_isTodaCancellation.md) | lemma | 622–674 | — | — | ⬜ | *not described yet* |
| 23 | [`projSpace.exists_hodgeTateMap_pointClass_line`](23-projSpace.exists_hodgeTateMap_pointClass_line.md) | lemma | 677–767 | — | — | ⬜ | *not described yet* |
| 24 | [`New.Variety.projSpace.pointClass_eq_pointClass_affinePoint`](24-New.Variety.projSpace.pointClass_eq_pointClass_affinePoint.md) | lemma | 770–821 | — | — | ⬜ | *not described yet* |
| 25 | [`New.Variety.hodgeTateMap_pointClass_eq_zero_of_ne`](25-New.Variety.hodgeTateMap_pointClass_eq_zero_of_ne.md) | lemma | 824–864 | — | — | ⬜ | *not described yet* |
| 26 | [`New.Variety.projSpace.exists_map_pointClass_eq_nsmul_map_cup`](26-New.Variety.projSpace.exists_map_pointClass_eq_nsmul_map_cup.md) | lemma | 867–907 | — | — | ⬜ | *not described yet* |
| 27 | [`New.Variety.projSpace.hodgeTateMap_pointClass_ne_zero`](27-New.Variety.projSpace.hodgeTateMap_pointClass_ne_zero.md) | lemma | 910–998 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Hodge/FixedPointFormula.lean`](../../Hodge/FixedPointFormula.lean/README.md) · [`src/Lib/Cohomology/PointClass/ProjectiveSpace.lean`](../ProjectiveSpace.lean/README.md) · [`src/Lib/Cohomology/ProjectiveLine/TiltedLineFormula.lean`](../../ProjectiveLine/TiltedLineFormula.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/Map.lean`](../../../PadicComparison/HodgeTate/Map.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/LinearIndependence.lean`](../LinearIndependence.lean/README.md)
<!-- /frag:index -->
