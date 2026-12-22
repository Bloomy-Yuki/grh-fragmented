<!-- frag:readme file src/Lib/Cohomology/ProperBaseChange/PlaceSpace.lean -->
# `src/Lib/Cohomology/ProperBaseChange/PlaceSpace.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 617 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [PlaceSpace.lean](../../../../../../src/Lib/Cohomology/ProperBaseChange/PlaceSpace.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–40 | — | — | ⬜ | *not described yet* |
| 2 | [`IsProperOver`](02-IsProperOver.md) | structure | 43–60 | — | — | ⬜ | *not described yet* |
| 3 | [`IsProperOver.ext_of_jointly_injective`](03-IsProperOver.ext_of_jointly_injective.md) | lemma | 63–74 | — | — | ⬜ | *not described yet* |
| 4 | [`IsProperOver.injective_map_valuationSubring`](04-IsProperOver.injective_map_valuationSubring.md) | lemma | 77–81 | — | — | ⬜ | *not described yet* |
| 5 | [`ResiduePlace`](05-ResiduePlace.md) | structure | 84–92 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `prodValuationRing`, `projHom`, `PlaceField`, `toFieldProd`](06-prodValuationRing-and-3-more.md) | definitions | 95–116 | — | — | ⬜ | *not described yet* |
| 7 | [`ne_zero_of_notMem_valuationSubring`](07-ne_zero_of_notMem_valuationSubring.md) | lemma | 119–121 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `denominator`, `numerator`](08-denominator-and-1-more.md) | definitions | 124–139 | — | — | ⬜ | *not described yet* |
| 9 | [`isCoprime_denominator_numerator`](09-isCoprime_denominator_numerator.md) | lemma | 142–153 | — | — | ⬜ | *not described yet* |
| 10 | [`fractionGraph`](10-fractionGraph.md) | def | 156–164 | — | — | ⬜ | *not described yet* |
| 11 | [`ValuativeLift`](11-ValuativeLift.md) | structure | 167–182 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_fractionGraph`](12-mem_fractionGraph.md) | lemma | 185–213 | — | — | ⬜ | *not described yet* |
| 13 | [`placeSpace`](13-placeSpace.md) | def | 216–236 | — | — | ⬜ | *not described yet* |
| 14 | [`placeSpaceMap`](14-placeSpaceMap.md) | def | 239–244 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_algebraMap_residueField_comp_eq`](15-exists_algebraMap_residueField_comp_eq.md) | lemma | 247–259 | — | — | ⬜ | *not described yet* |
| 16 | [`placeGraph`](16-placeGraph.md) | def | 262–270 | — | — | ⬜ | *not described yet* |
| 17 | [`placeGraph_map`](17-placeGraph_map.md) | lemma | 273–281 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `killingPlaces`, `finiteValueSubring`](18-killingPlaces-and-1-more.md) | definitions | 284–297 | — | — | ⬜ | *not described yet* |
| 19 | [`placesFiniteOn`](19-placesFiniteOn.md) | def | 300–308 | — | — | ⬜ | *not described yet* |
| 20 | [`placeGraph_unique`](20-placeGraph_unique.md) | lemma | 311–322 | — | — | ⬜ | *not described yet* |
| 21 | [`isRelAffine_killingPlaces`](21-isRelAffine_killingPlaces.md) | lemma | 325–332 | — | — | ⬜ | *not described yet* |
| 22 | [`mem_finiteValueSubring_iff`](22-mem_finiteValueSubring_iff.md) | lemma | 335–351 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_fractionGraph_projHom`](23-mem_fractionGraph_projHom.md) | lemma | 354–359 | — | — | ⬜ | *not described yet* |
| 24 | [`projHom_mem_killingPlaces`](24-projHom_mem_killingPlaces.md) | lemma | 362–371 | — | — | ⬜ | *not described yet* |
| 25 | [`isRelAffine_placesFiniteOn`](25-isRelAffine_placesFiniteOn.md) | lemma | 374–392 | — | — | ⬜ | *not described yet* |
| 26 | [`baseRingMap_mem_placeGraph`](26-baseRingMap_mem_placeGraph.md) | lemma | 395–408 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_isLocalHom_eq_projHom_comp`](27-exists_isLocalHom_eq_projHom_comp.md) | lemma | 411–503 | — | — | ⬜ | *not described yet* |
| 28 | [`isProperOver_placeSpace`](28-isProperOver_placeSpace.md) | lemma | 506–551 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_valuationSubring_eq_finiteValueSubring`](29-exists_valuationSubring_eq_finiteValueSubring.md) | lemma | 554–591 | — | — | ⬜ | *not described yet* |
| 30 | [`finiteValueSubring_mem_or_inv_mem`](30-finiteValueSubring_mem_or_inv_mem.md) | lemma | 594–600 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_eq_projHom_comp_of_le_finiteValueSubring`](31-exists_eq_projHom_comp_of_le_finiteValueSubring.md) | lemma | 603–617 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/FilteredLimits.lean`](../../Etale/FilteredLimits.lean/README.md)

**Used by files:** [`src/Lib/General/Geometry/PointsOfProperSchemes.lean`](../../../General/Geometry/PointsOfProperSchemes.lean/README.md)
<!-- /frag:index -->
