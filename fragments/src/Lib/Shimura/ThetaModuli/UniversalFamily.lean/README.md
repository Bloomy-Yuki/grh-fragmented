<!-- frag:readme file src/Lib/Shimura/ThetaModuli/UniversalFamily.lean -->
# `src/Lib/Shimura/ThetaModuli/UniversalFamily.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 577 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [UniversalFamily.lean](../../../../../../src/Lib/Shimura/ThetaModuli/UniversalFamily.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`IsGoodOver`](02-IsGoodOver.md) | def | 57–60 | — | — | ⬜ | *not described yet* |
| 3 | [`isUnit_star_sub_and_card_of_isGoodOver`](03-isUnit_star_sub_and_card_of_isGoodOver.md) | lemma | 63–79 | — | — | ⬜ | *not described yet* |
| 4 | [`HasPeakCharts`](04-HasPeakCharts.md) | def | 82–89 | — | — | ⬜ | *not described yet* |
| 5 | [`hasPeakCharts_of_hasGoodReduction`](05-hasPeakCharts_of_hasGoodReduction.md) | lemma | 92–132 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_isCutOutAt_and_hasPeakCharts`](06-exists_isCutOutAt_and_hasPeakCharts.md) | lemma | 135–198 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `FamilyParameter`, `FamilyParameter.torus`, `FamilyParameter.levelCoords`](07-FamilyParameter-and-2-more.md) | definitions | 200–215 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_isHomogeneousCoords_levelCoords`](08-exists_isHomogeneousCoords_levelCoords.md) | lemma | 218–227 | — | — | ⬜ | *not described yet* |
| 9 | [`levelPoint`](09-levelPoint.md) | def | 230–235 | — | — | ⬜ | *not described yet* |
| 10 | [`isHomogeneousCoords_levelPoint`](10-isHomogeneousCoords_levelPoint.md) | lemma | 238–243 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `ThetaClosure`, `coordBundle`, `complexPoint`, `toIntegers`](11-ThetaClosure-and-3-more.md) | definitions | 246–269 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `isLinearSystem_coordBundle`, `isHomogeneousCoords_complexPoint`](12-isLinearSystem_coordBundle-and-1-more.md) | theorems | 272–283 | — | — | ⬜ | *not described yet* |
| 13 | [`hasProjEmbedding`](13-hasProjEmbedding.md) | instance | 286–289 | — | — | ⬜ | *not described yet* |
| 14 | [`isProjEmbedding_pi_coordBundle`](14-isProjEmbedding_pi_coordBundle.md) | lemma | 292–295 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_arc_isGoodAt`](15-exists_arc_isGoodAt.md) | lemma | 298–327 | — | — | ⬜ | *not described yet* |
| 16 | [`HasThetaFibres`](16-HasThetaFibres.md) | def | 330–333 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_hasThetaFibres`](17-exists_hasThetaFibres.md) | lemma | 336–386 | — | — | ⬜ | *not described yet* |
| 18 | [`holomorphicAt_complexPoint`](18-holomorphicAt_complexPoint.md) | lemma | 389–406 | — | — | ⬜ | *not described yet* |
| 19 | [`holomorphicAt_uniformisation`](19-holomorphicAt_uniformisation.md) | lemma | 409–435 | — | — | ⬜ | *not described yet* |
| 20 | [`point_eq_of_isLevelIso`](20-point_eq_of_isLevelIso.md) | lemma | 438–468 | — | — | ⬜ | *not described yet* |
| 21 | [`IsGenericParameter`](21-IsGenericParameter.md) | def | 471–475 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_finite_isDenseFamily`](22-exists_finite_isDenseFamily.md) | lemma | 478–496 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_smooth_near_arc`](23-exists_smooth_near_arc.md) | lemma | 499–534 | — | — | ⬜ | *not described yet* |
| 24 | [`nonempty_universalFamily`](24-nonempty_universalFamily.md) | theorem | 537–577 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/SmoothnessCriterion.lean`](../../../General/Geometry/SmoothnessCriterion.lean/README.md) · [`src/Lib/Shimura/Deformation/TangentBound.lean`](../../Deformation/TangentBound.lean/README.md) · [`src/Lib/Shimura/GoodReduction/MultiplicativeNorm.lean`](../../GoodReduction/MultiplicativeNorm.lean/README.md) · [`src/Lib/Shimura/IntegralModel/BallImmersion.lean`](../../IntegralModel/BallImmersion.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/FamilyFromPoints.lean`](../FamilyFromPoints.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/SeedRepresentation.lean`](../../../GaloisRep/Main/SeedRepresentation.lean/README.md)
<!-- /frag:index -->
