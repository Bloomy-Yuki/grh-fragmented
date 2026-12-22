<!-- frag:readme file src/Lib/Shimura/ThetaModuli/FamilyFromPoints.lean -->
# `src/Lib/Shimura/ThetaModuli/FamilyFromPoints.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1160 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [FamilyFromPoints.lean](../../../../../../src/Lib/Shimura/ThetaModuli/FamilyFromPoints.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Variety.ThetaNull.IsLocalCombination`](02-New.Variety.ThetaNull.IsLocalCombination.md) | def | 55–62 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Variety.ThetaNull.exists_isLinearSystem`](03-New.Variety.ThetaNull.exists_isLinearSystem.md) | lemma | 65–155 | — | — | ⬜ | *not described yet* |
| 4 | [`LineBundle.IsHomogeneousCoords.pi`](04-LineBundle.IsHomogeneousCoords.pi.md) | lemma | 158–186 | — | — | ⬜ | *not described yet* |
| 5 | [`smooth_of_allSpecializeTo_isReduced`](05-smooth_of_allSpecializeTo_isReduced.md) | lemma | 189–253 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_isAbelianScheme`](06-exists_isAbelianScheme.md) | lemma | 256–329 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `Variety.ThetaNull.IsNonvanishingIndex`, `ThetaFamily.IsModelledOn`](07-Variety.ThetaNull.IsNonvanishingIndex-and-1-more.md) | definitions | 332–351 | — | — | ⬜ | *not described yet* |
| 8 | [`ThetaTori.ThetaTorus.isCutOutAt_range_thetaCoord`](08-ThetaTori.ThetaTorus.isCutOutAt_range_thetaCoord.md) | lemma | 354–378 | — | — | ⬜ | *not described yet* |
| 9 | [`ThetaTori.ThetaTorus.thetaCoord_add_torsionLift`](09-ThetaTori.ThetaTorus.thetaCoord_add_torsionLift.md) | lemma | 381–394 | — | — | ⬜ | *not described yet* |
| 10 | [`ThetaTori.ThetaTorus.sum_bicharacter_sq_eq_zero`](10-ThetaTori.ThetaTorus.sum_bicharacter_sq_eq_zero.md) | lemma | 397–414 | — | — | ⬜ | *not described yet* |
| 11 | [`ThetaTori.ThetaTorus.exists_eigenline`](11-ThetaTori.ThetaTorus.exists_eigenline.md) | lemma | 417–440 | — | — | ⬜ | *not described yet* |
| 12 | [`ThetaTori.ThetaTorus.map_eq_zero_of_mem_periodLattice`](12-ThetaTori.ThetaTorus.map_eq_zero_of_mem_periodLattice.md) | lemma | 443–463 | — | — | ⬜ | *not described yet* |
| 13 | [`isRiemannTuple_paddingTuple`](13-isRiemannTuple_paddingTuple.md) | lemma | 466–476 | — | — | ⬜ | *not described yet* |
| 14 | [`isRiemannTuple_paddingTuple_one_zero`](14-isRiemannTuple_paddingTuple_one_zero.md) | lemma | 479–481 | — | — | ⬜ | *not described yet* |
| 15 | [`PEL.hasClassLaws_of_riemann_relation`](15-PEL.hasClassLaws_of_riemann_relation.md) | lemma | 484–544 | — | — | ⬜ | *not described yet* |
| 16 | [`Variety.exists_isRegularOn_bicharacter`](16-Variety.exists_isRegularOn_bicharacter.md) | lemma | 547–607 | — | — | ⬜ | *not described yet* |
| 17 | [`Variety.exists_isRegularOn_riemann_coefficient`](17-Variety.exists_isRegularOn_riemann_coefficient.md) | lemma | 610–664 | — | — | ⬜ | *not described yet* |
| 18 | [`Variety.exists_maps_of_riemann_relation`](18-Variety.exists_maps_of_riemann_relation.md) | lemma | 667–736 | — | — | ⬜ | *not described yet* |
| 19 | [`paddingTuple_inl`](19-paddingTuple_inl.md) | lemma | 739–742 | — | — | ⬜ | *not described yet* |
| 20 | [`Variety.exists_add_and_intAction`](20-Variety.exists_add_and_intAction.md) | lemma | 744–803 | — | — | ⬜ | *not described yet* |
| 21 | [`Variety.hasClassLaws_picClass`](21-Variety.hasClassLaws_picClass.md) | lemma | 806–851 | — | — | ⬜ | *not described yet* |
| 22 | [`Variety.exists_isThetaStructure`](22-Variety.exists_isThetaStructure.md) | lemma | 854–942 | — | — | ⬜ | *not described yet* |
| 23 | [`Variety.exists_linearMap_coe_eq_of_comp_eq_torsionLift`](23-Variety.exists_linearMap_coe_eq_of_comp_eq_torsionLift.md) | lemma | 945–970 | — | — | ⬜ | *not described yet* |
| 24 | [`Variety.fibrePointMap`](24-Variety.fibrePointMap.md) | def | 973–978 | — | — | ⬜ | *not described yet* |
| 25 | [`Variety.fibrePointMap_left`](25-Variety.fibrePointMap_left.md) | lemma | 981–989 | — | — | ⬜ | *not described yet* |
| 26 | [`Variety.exists_uniformisation_pullback_of_isSeparatingFamily`](26-Variety.exists_uniformisation_pullback_of_isSeparatingFamily.md) | lemma | 992–1024 | — | — | ⬜ | *not described yet* |
| 27 | [`Variety.exists_isLieChart_hasSignature`](27-Variety.exists_isLieChart_hasSignature.md) | lemma | 1027–1061 | — | — | ⬜ | *not described yet* |
| 28 | [`Variety.exists_thetaFamily_of_points`](28-Variety.exists_thetaFamily_of_points.md) | theorem | 1064–1160 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/SerreTheorem.lean`](../../../General/Geometry/SerreTheorem.lean/README.md) · [`src/Lib/Shimura/ThetaNormality/RiemannRelation.lean`](../../ThetaNormality/RiemannRelation.lean/README.md) · [`src/Lib/Shimura/Uniformisation/TorusModel.lean`](../../Uniformisation/TorusModel.lean/README.md)

**Used by files:** [`src/Lib/Shimura/ThetaModuli/UniversalFamily.lean`](../UniversalFamily.lean/README.md)
<!-- /frag:index -->
