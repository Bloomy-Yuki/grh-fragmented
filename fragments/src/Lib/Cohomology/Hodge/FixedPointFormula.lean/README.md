<!-- frag:readme file src/Lib/Cohomology/Hodge/FixedPointFormula.lean -->
# `src/Lib/Cohomology/Hodge/FixedPointFormula.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1088 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [FixedPointFormula.lean](../../../../../../src/Lib/Cohomology/Hodge/FixedPointFormula.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–91 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `ConstIfCoincident`, `IsCoincidenceSet`](02-ConstIfCoincident-and-1-more.md) | definitions | 94–108 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_isCoincidenceSet`](03-exists_isCoincidenceSet.md) | lemma | 111–175 | — | — | ⬜ | *not described yet* |
| 4 | [`HasJacobianRatio`](04-HasJacobianRatio.md) | def | 178–195 | — | — | ⬜ | *not described yet* |
| 5 | [`jetTangent`](05-jetTangent.md) | abbrev | 198–202 | — | — | ⬜ | *not described yet* |
| 6 | [`EtaleChart.tangent_mem_range_of_jet`](06-EtaleChart.tangent_mem_range_of_jet.md) | lemma | 205–283 | — | — | ⬜ | *not described yet* |
| 7 | [`EtaleChart.mem_range_jetTangent_of_injective`](07-EtaleChart.mem_range_jetTangent_of_injective.md) | lemma | 286–298 | — | — | ⬜ | *not described yet* |
| 8 | [`EtaleChart.exists_linearEquiv_coordinate_jetTangent`](08-EtaleChart.exists_linearEquiv_coordinate_jetTangent.md) | lemma | 301–314 | — | — | ⬜ | *not described yet* |
| 9 | [`IsTangentPoly.hasJacobianRatio_eval_div`](09-IsTangentPoly.hasJacobianRatio_eval_div.md) | lemma | 317–377 | — | — | ⬜ | *not described yet* |
| 10 | [`IsTangentPoly.constIfCoincident`](10-IsTangentPoly.constIfCoincident.md) | lemma | 380–413 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `scaledGraph`, `constMap`](11-scaledGraph-and-1-more.md) | definitions | 416–442 | — | — | ⬜ | *not described yet* |
| 12 | [`symbolClass_baseChange`](12-symbolClass_baseChange.md) | lemma | 445–461 | — | — | ⬜ | *not described yet* |
| 13 | [`preimage_lift_le_preimage_scaledGraph`](13-preimage_lift_le_preimage_scaledGraph.md) | lemma | 464–482 | — | — | ⬜ | *not described yet* |
| 14 | [`ker_le_of_cuts_out_coincidences`](14-ker_le_of_cuts_out_coincidences.md) | lemma | 485–523 | — | — | ⬜ | *not described yet* |
| 15 | [`map_comp_map_point_eq_app_map_of_map_point_eq`](15-map_comp_map_point_eq_app_map_of_map_point_eq.md) | lemma | 526–536 | — | — | ⬜ | *not described yet* |
| 16 | [`offPoints_whisker_le_preimage_scaledGraph`](16-offPoints_whisker_le_preimage_scaledGraph.md) | lemma | 539–560 | — | — | ⬜ | *not described yet* |
| 17 | [`apply_tangent_sub_sum_eq_zero`](17-apply_tangent_sub_sum_eq_zero.md) | lemma | 563–602 | — | — | ⬜ | *not described yet* |
| 18 | [`map_pointMap_map_scaledGraph_eq_smul_symbolClass`](18-map_pointMap_map_scaledGraph_eq_smul_symbolClass.md) | lemma | 605–714 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_diagonal_local_terms`](19-exists_diagonal_local_terms.md) | lemma | 717–809 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_diagonal_map_scaledGraph_eq_sum_pointClass`](20-exists_diagonal_map_scaledGraph_eq_sum_pointClass.md) | lemma | 812–825 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_diagonal_pointClass`](21-exists_diagonal_pointClass.md) | lemma | 828–874 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `exists_isPointSum_singleton`, `exists_map_lift_constMap_eq_pointClass`, `map_pointClass_eq_sum_of_isCoincidenceSet`](22-exists_isPointSum_singleton-and-2-more.md) | theorems | 877–903 | — | — | ⬜ | *not described yet* |
| 23 | [`map_constMap_eq_of_forall_affine_eq`](23-map_constMap_eq_of_forall_affine_eq.md) | lemma | 906–951 | — | — | ⬜ | *not described yet* |
| 24 | [`pointClass_eq_of_functions_eq`](24-pointClass_eq_of_functions_eq.md) | lemma | 954–981 | — | — | ⬜ | *not described yet* |
| 25 | [`New.Variety.pull_cup_along_pair`](25-New.Variety.pull_cup_along_pair.md) | lemma | 984–1016 | — | — | ⬜ | *not described yet* |
| 26 | [`New.Variety.IsPointSum.cup_pointClass`](26-New.Variety.IsPointSum.cup_pointClass.md) | lemma | 1019–1088 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/Defs.lean`](../../../Adelic/Unitary/Defs.lean/README.md) · [`src/Lib/Cohomology/Hodge/DiagonalClass.lean`](../DiagonalClass.lean/README.md) · [`src/Lib/Cohomology/Hodge/Kunneth.lean`](../Kunneth.lean/README.md) · [`src/Lib/General/Algebra/MultivariatePolynomials.lean`](../../../General/Algebra/MultivariatePolynomials.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/ProjectiveNonvanishing.lean`](../../PointClass/ProjectiveNonvanishing.lean/README.md)
<!-- /frag:index -->
