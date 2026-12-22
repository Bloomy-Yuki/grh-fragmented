<!-- frag:readme file src/Lib/PadicComparison/Duality/LineIntegration.lean -->
# `src/Lib/PadicComparison/Duality/LineIntegration.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1032 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [LineIntegration.lean](../../../../../../src/Lib/PadicComparison/Duality/LineIntegration.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `projLinePow.component`, `topPoints`, `atSection`, `atSectionMod`](02-projLinePow.component-and-3-more.md) | definitions | 70–105 | — | — | ⬜ | *not described yet* |
| 3 | [`zerosEquiv`](03-zerosEquiv.md) | def | 108–117 | — | — | ⬜ | *not described yet* |
| 4 | [`extendToZeros`](04-extendToZeros.md) | def | 120–128 | — | — | ⬜ | *not described yet* |
| 5 | [`zerosEquiv_extendToZeros`](05-zerosEquiv_extendToZeros.md) | lemma | 131–136 | — | — | ⬜ | *not described yet* |
| 6 | [`extendToZeros_naturality`](06-extendToZeros_naturality.md) | lemma | 139–177 | — | — | ⬜ | *not described yet* |
| 7 | [`isZariskiLocallyTop_preimage_topLocus_inf_sup`](07-isZariskiLocallyTop_preimage_topLocus_inf_sup.md) | lemma | 180–214 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_move_kernel_of_eq_imp_eq`](08-exists_move_kernel_of_eq_imp_eq.md) | lemma | 217–304 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_move_kernel`](09-exists_move_kernel.md) | lemma | 307–365 | — | — | ⬜ | *not described yet* |
| 10 | [`map_restrictAlong_restrictAlong`](10-map_restrictAlong_restrictAlong.md) | lemma | 368–393 | — | — | ⬜ | *not described yet* |
| 11 | [`map_foldr_etaAt`](11-map_foldr_etaAt.md) | lemma | 396–408 | — | — | ⬜ | *not described yet* |
| 12 | [`lineBasis_naturality`](12-lineBasis_naturality.md) | lemma | 411–440 | — | — | ⬜ | *not described yet* |
| 13 | [`bijective_iff_of_hasUniversalPoints`](13-bijective_iff_of_hasUniversalPoints.md) | lemma | 443–463 | — | — | ⬜ | *not described yet* |
| 14 | [`onElements`](14-onElements.md) | lemma | 466–473 | — | — | ⬜ | *not described yet* |
| 15 | [`integrate`](15-integrate.md) | def | 476–482 | — | — | ⬜ | *not described yet* |
| 16 | [`integrate_naturality`](16-integrate_naturality.md) | lemma | 485–504 | — | — | ⬜ | *not described yet* |
| 17 | [`integrate_mul_cupClass`](17-integrate_mul_cupClass.md) | lemma | 507–525 | — | — | ⬜ | *not described yet* |
| 18 | [`ComparedTheory`](18-ComparedTheory.md) | structure | 528–551 | — | — | ⬜ | *not described yet* |
| 19 | [`LineStage`](19-LineStage.md) | structure | 554–570 | — | — | ⬜ | *not described yet* |
| 20 | [`NaturalOp`](20-NaturalOp.md) | structure | 573–593 | — | — | ⬜ | *not described yet* |
| 21 | [`LineStage.consTautologicalPoint`](21-LineStage.consTautologicalPoint.md) | def | 596–604 | — | — | ⬜ | *not described yet* |
| 22 | [`NaturalOp.integrate`](22-NaturalOp.integrate.md) | def | 607–620 | — | — | ⬜ | *not described yet* |
| 23 | [`finite_of_exact`](23-finite_of_exact.md) | lemma | 623–630 | — | — | ⬜ | *not described yet* |
| 24 | [`IsFiniteLerayHirsch`](24-IsFiniteLerayHirsch.md) | def | 633–647 | — | — | ⬜ | *not described yet* |
| 25 | [`isClosedClass_isFiniteLerayHirsch`](25-isClosedClass_isFiniteLerayHirsch.md) | lemma | 650–678 | — | — | ⬜ | *not described yet* |
| 26 | [`isFiniteLerayHirsch_of_shortExact`](26-isFiniteLerayHirsch_of_shortExact.md) | lemma | 681–702 | — | — | ⬜ | *not described yet* |
| 27 | [`isFiniteLerayHirsch_iff_of_isCohomEquiv`](27-isFiniteLerayHirsch_iff_of_isCohomEquiv.md) | lemma | 705–725 | — | — | ⬜ | *not described yet* |
| 28 | [`isFiniteLerayHirsch_of_retract`](28-isFiniteLerayHirsch_of_retract.md) | lemma | 728–821 | — | — | ⬜ | *not described yet* |
| 29 | [`isFiniteLerayHirsch_of_integrate_params`](29-isFiniteLerayHirsch_of_integrate_params.md) | lemma | 824–923 | — | — | ⬜ | *not described yet* |
| 30 | [`isFiniteLerayHirsch_topPoints_of_surjective`](30-isFiniteLerayHirsch_topPoints_of_surjective.md) | lemma | 926–1032 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/ProjectiveLine/ChernClass.lean`](../../../Cohomology/ProjectiveLine/ChernClass.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/ProjectiveLine/ConstantLineFormula.lean`](../../../Cohomology/ProjectiveLine/ConstantLineFormula.lean/README.md) · [`src/Lib/PadicComparison/Duality/GoodPairs.lean`](../GoodPairs.lean/README.md)
<!-- /frag:index -->
