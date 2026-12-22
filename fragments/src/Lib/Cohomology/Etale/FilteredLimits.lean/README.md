<!-- frag:readme file src/Lib/Cohomology/Etale/FilteredLimits.lean -->
# `src/Lib/Cohomology/Etale/FilteredLimits.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 998 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [FilteredLimits.lean](../../../../../../src/Lib/Cohomology/Etale/FilteredLimits.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–76 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsFilteredColimit`, `cohomologyFunctor`, `ContinuousUpTo`](02-IsFilteredColimit-and-2-more.md) | definitions | 79–106 | — | — | ⬜ | *not described yet* |
| 3 | [`isFilteredColimit_iff_bijective`](03-isFilteredColimit_iff_bijective.md) | lemma | 109–129 | — | — | ⬜ | *not described yet* |
| 4 | [`ContinuousUpTo.of_cech`](04-ContinuousUpTo.of_cech.md) | lemma | 132–226 | — | — | ⬜ | *not described yet* |
| 5 | [`isFilteredColimit_locConstSpec`](05-isFilteredColimit_locConstSpec.md) | lemma | 229–284 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `locConstClass`, `IsAcyclicOver`](06-locConstClass-and-1-more.md) | definitions | 287–299 | — | — | ⬜ | *not described yet* |
| 7 | [`map_locConstClass`](07-map_locConstClass.md) | lemma | 302–320 | — | — | ⬜ | *not described yet* |
| 8 | [`bijective_const_of_isDomain`](08-bijective_const_of_isDomain.md) | lemma | 323–330 | — | — | ⬜ | *not described yet* |
| 9 | [`IsAcyclicOver.isCohomEquiv`](09-IsAcyclicOver.isCohomEquiv.md) | lemma | 333–369 | — | — | ⬜ | *not described yet* |
| 10 | [`IsTest.filtered_colimit`](10-IsTest.filtered_colimit.md) | lemma | 372–397 | — | — | ⬜ | *not described yet* |
| 11 | [`IsAcyclicOver.of_bijective`](11-IsAcyclicOver.of_bijective.md) | lemma | 400–419 | — | — | ⬜ | *not described yet* |
| 12 | [`onTests`](12-onTests.md) | abbrev | 422–424 | — | — | ⬜ | *not described yet* |
| 13 | [`continuousUpTo_locConstCoeff`](13-continuousUpTo_locConstCoeff.md) | lemma | 427–463 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `IsSolution`, `SolutionName`, `IsSolutionClosed`](14-IsSolution-and-2-more.md) | definitions | 466–512 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_isSolutionClosed`](15-exists_isSolutionClosed.md) | lemma | 515–533 | — | — | ⬜ | *not described yet* |
| 16 | [`IsSolutionClosed.map_dvd_iff`](16-IsSolutionClosed.map_dvd_iff.md) | lemma | 536–546 | — | — | ⬜ | *not described yet* |
| 17 | [`IsSolutionClosed.isTest`](17-IsSolutionClosed.isTest.md) | lemma | 549–581 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_natTrans_isTest_and_factors`](18-exists_natTrans_isTest_and_factors.md) | lemma | 584–619 | — | — | ⬜ | *not described yet* |
| 19 | [`IsRelAffine`](19-IsRelAffine.md) | abbrev | 622–645 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `IsRelAffine.baseChange`, `IsRelAffine.comp`, `unitPoints_le_range_reprMap`](20-IsRelAffine.baseChange-and-2-more.md) | theorems | 648–669 | — | — | ⬜ | *not described yet* |
| 21 | [`isRelAffine_ι_of_forall_map_mem_iff`](21-isRelAffine_-_of_forall_map_mem_iff.md) | lemma | 672–711 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `isRelAffine_zeroPoints`, `TestCohomology.map_comp`, `baseChangeOf.ext`](22-isRelAffine_zeroPoints-and-2-more.md) | theorems | 714–759 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `pullbackOver`, `instance : (pullbackOver s).IsRightAdjoint`, `IsCohomContinuous`](23-pullbackOver-and-2-more.md) | definitions | 762–791 | — | — | ⬜ | *not described yet* |
| 24 | [`IsCohomContinuous.of_isRelAffine`](24-IsCohomContinuous.of_isRelAffine.md) | lemma | 794–805 | — | — | ⬜ | *not described yet* |
| 25 | [`TestCohomology.antitoneFamily`](25-TestCohomology.antitoneFamily.md) | abbrev | 808–812 | — | — | ⬜ | *not described yet* |
| 26 | [`IsCohomContinuous.isFilteredColimit_antitoneFamily`](26-IsCohomContinuous.isFilteredColimit_antitoneFamily.md) | lemma | 815–836 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `baseChangeFunctor`, `baseChangeTransition`](27-baseChangeFunctor-and-1-more.md) | definitions | 839–849 | — | — | ⬜ | *not described yet* |
| 28 | [`IsCohomContinuous.isFilteredColimit_adjoin`](28-IsCohomContinuous.isFilteredColimit_adjoin.md) | lemma | 852–881 | — | — | ⬜ | *not described yet* |
| 29 | [`isCorepresentable_cech`](29-isCorepresentable_cech.md) | lemma | 884–895 | — | — | ⬜ | *not described yet* |
| 30 | [`IsCohomContinuous.of_hasCohomDenseImage`](30-IsCohomContinuous.of_hasCohomDenseImage.md) | lemma | 898–998 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/DenseSubfunctors.lean`](../DenseSubfunctors.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/EllAdicCohomology.lean`](../EllAdicCohomology.lean/README.md) · [`src/Lib/Cohomology/ProperBaseChange/PlaceSpace.lean`](../../ProperBaseChange/PlaceSpace.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCovers.lean`](../../../PadicComparison/Descent/TestCovers.lean/README.md)
<!-- /frag:index -->
