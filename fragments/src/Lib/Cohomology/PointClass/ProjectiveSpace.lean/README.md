<!-- frag:readme file src/Lib/Cohomology/PointClass/ProjectiveSpace.lean -->
# `src/Lib/Cohomology/PointClass/ProjectiveSpace.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 663 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [ProjectiveSpace.lean](../../../../../../src/Lib/Cohomology/PointClass/ProjectiveSpace.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Variety.projSpace`](02-New.Variety.projSpace.md) | def | 53–70 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_isUnit_of_span_eq_top`](03-exists_isUnit_of_span_eq_top.md) | lemma | 73–84 | — | — | ⬜ | *not described yet* |
| 4 | [`mk`](04-mk.md) | def | 87–90 | — | — | ⬜ | *not described yet* |
| 5 | [`mk_eq_mk_iff_exists_unit`](05-mk_eq_mk_iff_exists_unit.md) | lemma | 93–97 | — | — | ⬜ | *not described yet* |
| 6 | [`mk_eq_mk_iff_cross_mul`](06-mk_eq_mk_iff_cross_mul.md) | lemma | 100–120 | — | — | ⬜ | *not described yet* |
| 7 | [`affinePoint`](07-affinePoint.md) | abbrev | 123–126 | — | — | ⬜ | *not described yet* |
| 8 | [`mk_mem_stdChart_iff`](08-mk_mem_stdChart_iff.md) | lemma | 129–146 | — | — | ⬜ | *not described yet* |
| 9 | [`map_mk`](09-map_mk.md) | lemma | 149–152 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_isUnit_coord_of_mul_eq_zero`](10-exists_isUnit_coord_of_mul_eq_zero.md) | lemma | 155–177 | — | — | ⬜ | *not described yet* |
| 11 | [`isUnit_mul_sum_of_mul_eq_zero`](11-isUnit_mul_sum_of_mul_eq_zero.md) | lemma | 180–189 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_eq_map_affinePoint_of_mul_eq_zero`](12-exists_eq_map_affinePoint_of_mul_eq_zero.md) | lemma | 192–214 | — | — | ⬜ | *not described yet* |
| 13 | [`isUnit_and_exists_eq_affinePoint_of_mul_eq_zero`](13-isUnit_and_exists_eq_affinePoint_of_mul_eq_zero.md) | lemma | 217–228 | — | — | ⬜ | *not described yet* |
| 14 | [`stdChart`](14-stdChart.md) | def | 231–249 | — | — | ⬜ | *not described yet* |
| 15 | [`hasAtlas`](15-hasAtlas.md) | instance | 252–268 | — | — | ⬜ | *not described yet* |
| 16 | [`span_range_cons_mul_eq_top`](16-span_range_cons_mul_eq_top.md) | lemma | 271–290 | — | — | ⬜ | *not described yet* |
| 17 | [`lineProductMap`](17-lineProductMap.md) | def | 293–317 | — | — | ⬜ | *not described yet* |
| 18 | [`New.Variety.CutsOutLocus.exists_geometric_point_near_prime`](18-New.Variety.CutsOutLocus.exists_geometric_point_near_prime.md) | lemma | 320–352 | — | — | ⬜ | *not described yet* |
| 19 | [`New.Variety.CutsOutLocus.exists_lift_near_prime`](19-New.Variety.CutsOutLocus.exists_lift_near_prime.md) | lemma | 355–416 | — | — | ⬜ | *not described yet* |
| 20 | [`New.Variety.CutsOutLocus.exists_point_of_isUnit_coord`](20-New.Variety.CutsOutLocus.exists_point_of_isUnit_coord.md) | lemma | 419–431 | — | — | ⬜ | *not described yet* |
| 21 | [`New.Variety.CutsOutLocus.galoisCover`](21-New.Variety.CutsOutLocus.galoisCover.md) | def | 434–450 | — | — | ⬜ | *not described yet* |
| 22 | [`New.Variety.CutsOutLocus.exists_cover_point_near_prime`](22-New.Variety.CutsOutLocus.exists_cover_point_near_prime.md) | lemma | 453–509 | — | — | ⬜ | *not described yet* |
| 23 | [`New.Variety.CutsOutLocus.exists_map_mul_eq_map_near_prime`](23-New.Variety.CutsOutLocus.exists_map_mul_eq_map_near_prime.md) | lemma | 512–552 | — | — | ⬜ | *not described yet* |
| 24 | [`New.Variety.injective_H_map_of_comp_eq_nsmul`](24-New.Variety.injective_H_map_of_comp_eq_nsmul.md) | lemma | 555–574 | — | — | ⬜ | *not described yet* |
| 25 | [`New.Variety.CutsOutLocus.IsNoetherNormalization.pullback_injective`](25-New.Variety.CutsOutLocus.IsNoetherNormalization.pullback_inj.md) | lemma | 577–663 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/PointClass/NoetherNormalization.lean`](../NoetherNormalization.lean/README.md) · [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../../PadicComparison/Primitive/PeriodCoefficients.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/ProjectiveNonvanishing.lean`](../ProjectiveNonvanishing.lean/README.md)
<!-- /frag:index -->
