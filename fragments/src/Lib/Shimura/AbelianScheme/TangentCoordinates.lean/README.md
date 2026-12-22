<!-- frag:readme file src/Lib/Shimura/AbelianScheme/TangentCoordinates.lean -->
# `src/Lib/Shimura/AbelianScheme/TangentCoordinates.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 620 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [TangentCoordinates.lean](../../../../../../src/Lib/Shimura/AbelianScheme/TangentCoordinates.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_isAffineOpen_landsIn`](02-exists_isAffineOpen_landsIn.md) | lemma | 65–71 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `IsSqZeroExt`, `IsInfinitesimal`, `tangentCoords`, `IsEtaleChart`, `Variety.sqZeroReduction`, `isSqZeroExt_fstHom`](03-IsSqZeroExt-and-5-more.md) | definitions | 74–112 | — | — | ⬜ | *not described yet* |
| 4 | [`IsLieChart`](04-IsLieChart.md) | def | 115–129 | — | — | ⬜ | *not described yet* |
| 5 | [`HasSignature`](05-HasSignature.md) | def | 132–139 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsSqZeroExt.surjective_and_mul_eq_zero`, `IsSqZeroExt.isNilpotent_ker`](06-IsSqZeroExt.surjective_and_mul_eq_zero-and-1-more.md) | theorems | 142–157 | — | — | ⬜ | *not described yet* |
| 7 | [`IsSqZeroExt.surjective_specMap`](07-IsSqZeroExt.surjective_specMap.md) | lemma | 160–169 | — | — | ⬜ | *not described yet* |
| 8 | [`IsSqZeroExt.landsIn_of_comp`](08-IsSqZeroExt.landsIn_of_comp.md) | lemma | 172–177 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_isEtaleChart`](09-exists_isEtaleChart.md) | lemma | 180–230 | — | — | ⬜ | *not described yet* |
| 10 | [`tangentCoords_zero`](10-tangentCoords_zero.md) | lemma | 233–234 | — | — | ⬜ | *not described yet* |
| 11 | [`HasSignature.of_points`](11-HasSignature.of_points.md) | lemma | 237–289 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `IsInfinitesimal.smul`, `IsInfinitesimal.map_comp_left`](12-IsInfinitesimal.smul-and-1-more.md) | theorems | 292–300 | — | — | ⬜ | *not described yet* |
| 13 | [`IsInfinitesimal.precomp`](13-IsInfinitesimal.precomp.md) | lemma | 303–314 | — | — | ⬜ | *not described yet* |
| 14 | [`existsUnique_tangentCoords_eq`](14-existsUnique_tangentCoords_eq.md) | lemma | 317–340 | — | — | ⬜ | *not described yet* |
| 15 | [`tangentCoords_comp`](15-tangentCoords_comp.md) | lemma | 343–354 | — | — | ⬜ | *not described yet* |
| 16 | [`map_tangentCoords_eq_zero`](16-map_tangentCoords_eq_zero.md) | lemma | 357–368 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_zero_of_tangentCoords_eq_zero`](17-eq_zero_of_tangentCoords_eq_zero.md) | lemma | 371–379 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `IsLieChart.isEtaleChart`, `IsLieChart.zero_landsIn`, `IsLieChart.tangentCoords_smul`, `IsLieChart.tangentCoords_add`](18-IsLieChart.isEtaleChart-and-3-more.md) | theorems | 382–413 | — | — | ⬜ | *not described yet* |
| 19 | [`IsLieChart.of_isEtaleChart`](19-IsLieChart.of_isEtaleChart.md) | lemma | 416–429 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_isLieChart`](20-exists_isLieChart.md) | lemma | 432–512 | — | — | ⬜ | *not described yet* |
| 21 | [`IsInfinitesimal.eq_zero_of_isUnit_and_nsmul_eq_zero_of_cast_eq_zero`](21-IsInfinitesimal.eq_zero_of_isUnit_and_nsmul_eq_zero_of_cast_.md) | lemma | 515–544 | — | — | ⬜ | *not described yet* |
| 22 | [`IsInfinitesimal.eq_zero_of_nsmul_eq_zero`](22-IsInfinitesimal.eq_zero_of_nsmul_eq_zero.md) | lemma | 547–553 | — | — | ⬜ | *not described yet* |
| 23 | [`IsInfinitesimal.nsmul_eq_zero`](23-IsInfinitesimal.nsmul_eq_zero.md) | lemma | 556–566 | — | — | ⬜ | *not described yet* |
| 24 | [`New.Variety.eq_zero_of_nsmul_eq_zero_of_comp_eq_zero`](24-New.Variety.eq_zero_of_nsmul_eq_zero_of_comp_eq_zero.md) | lemma | 569–620 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/PointsOfProperSchemes.lean`](../../../General/Geometry/PointsOfProperSchemes.lean/README.md)

**Used by files:** [`src/Lib/Shimura/ThetaModuli/ThetaFamilyRigidity.lean`](../../ThetaModuli/ThetaFamilyRigidity.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../Uniformisation/HolomorphicFamilies.lean/README.md)
<!-- /frag:index -->
