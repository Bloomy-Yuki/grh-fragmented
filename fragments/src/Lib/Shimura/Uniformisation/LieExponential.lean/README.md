<!-- frag:readme file src/Lib/Shimura/Uniformisation/LieExponential.lean -->
# `src/Lib/Shimura/Uniformisation/LieExponential.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 832 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [LieExponential.lean](../../../../../../src/Lib/Shimura/Uniformisation/LieExponential.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`New.hasStrictFDerivAt_chart_add`](02-New.hasStrictFDerivAt_chart_add.md) | lemma | 54–76 | — | — | ⬜ | *not described yet* |
| 3 | [`New.exists_chart_nsmul_approx`](03-New.exists_chart_nsmul_approx.md) | lemma | 79–123 | — | — | ⬜ | *not described yet* |
| 4 | [`New.isFullRankLattice_ker_of_isolated`](04-New.isFullRankLattice_ker_of_isolated.md) | lemma | 126–151 | — | — | ⬜ | *not described yet* |
| 5 | [`tendsto_norm_natCast_hyperfilter`](05-tendsto_norm_natCast_hyperfilter.md) | lemma | 154–156 | — | — | ⬜ | *not described yet* |
| 6 | [`New.IsExpLimit`](06-New.IsExpLimit.md) | def | 159–164 | — | — | ⬜ | *not described yet* |
| 7 | [`New.isExpLimit_add`](07-New.isExpLimit_add.md) | lemma | 167–193 | — | — | ⬜ | *not described yet* |
| 8 | [`New.eventually_norm_sub_le_of_isExpLimit`](08-New.eventually_norm_sub_le_of_isExpLimit.md) | lemma | 196–226 | — | — | ⬜ | *not described yet* |
| 9 | [`New.analyticAt_chart_comp_of_hasFDerivAt`](09-New.analyticAt_chart_comp_of_hasFDerivAt.md) | lemma | 229–255 | — | — | ⬜ | *not described yet* |
| 10 | [`New.isExpLimit_fderiv_apply`](10-New.isExpLimit_fderiv_apply.md) | lemma | 258–275 | — | — | ⬜ | *not described yet* |
| 11 | [`New.exists_lie_exponential`](11-New.exists_lie_exponential.md) | lemma | 278–372 | — | — | ⬜ | *not described yet* |
| 12 | [`instance : TopologicalSpace (ComplexPoint A)`](12-instance-TopologicalSpace-ComplexPoint-A.md) | instance | 375–393 | — | — | ⬜ | *not described yet* |
| 13 | [`continuousAt_complexPoint_iff`](13-continuousAt_complexPoint_iff.md) | lemma | 396–423 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_zero_set_chart`](14-exists_zero_set_chart.md) | lemma | 426–469 | — | — | ⬜ | *not described yet* |
| 15 | [`ofSection_aeval_eq_eval`](15-ofSection_aeval_eq_eval.md) | lemma | 472–488 | — | — | ⬜ | *not described yet* |
| 16 | [`surjective_fderiv_relations`](16-surjective_fderiv_relations.md) | lemma | 491–517 | — | — | ⬜ | *not described yet* |
| 17 | [`concreteCategory_hom_eq_hom`](17-concreteCategory_hom_eq_hom.md) | lemma | 520–522 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_point_of_relations_eq_zero`](18-exists_point_of_relations_eq_zero.md) | lemma | 525–558 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_holomorphic_chart`](19-exists_holomorphic_chart.md) | lemma | 561–651 | — | — | ⬜ | *not described yet* |
| 20 | [`LineBundle.IsProjEmbedding.compactSpace_complexPoint`](20-LineBundle.IsProjEmbedding.compactSpace_complexPoint.md) | lemma | 654–718 | — | — | ⬜ | *not described yet* |
| 21 | [`isTopologicalAddGroup_complexPoint`](21-isTopologicalAddGroup_complexPoint.md) | lemma | 721–732 | — | — | ⬜ | *not described yet* |
| 22 | [`holomorphicAt_of_analyticAt_chart_comp`](22-holomorphicAt_of_analyticAt_chart_comp.md) | lemma | 735–757 | — | — | ⬜ | *not described yet* |
| 23 | [`LineBundle.IsProjEmbedding.nonempty_uniformisation`](23-LineBundle.IsProjEmbedding.nonempty_uniformisation.md) | lemma | 760–832 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../../General/Analysis/HolomorphicIntegrals.lean/README.md) · [`src/Lib/General/Geometry/GeometricPoints.lean`](../../../General/Geometry/GeometricPoints.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../HolomorphicFamilies.lean/README.md)

**Used by files:** [`src/Lib/Shimura/HeckeTower/Model.lean`](../../HeckeTower/Model.lean/README.md) · [`src/Lib/Shimura/Uniformisation/TorusModel.lean`](../TorusModel.lean/README.md)
<!-- /frag:index -->
