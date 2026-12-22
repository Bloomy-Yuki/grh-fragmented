<!-- frag:readme file src/Lib/Cohomology/ProjectiveLine/TiltedLineFormula.lean -->
# `src/Lib/Cohomology/ProjectiveLine/TiltedLineFormula.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1101 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [TiltedLineFormula.lean](../../../../../../src/Lib/Cohomology/ProjectiveLine/TiltedLineFormula.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`IdealFamily.ofMaximalIdeal`](02-IdealFamily.ofMaximalIdeal.md) | def | 69–75 | — | — | ⬜ | *not described yet* |
| 3 | [`IsDetectedAtPoints.isOpen_setOf_map_eq_zero`](03-IsDetectedAtPoints.isOpen_setOf_map_eq_zero.md) | lemma | 78–85 | — | — | ⬜ | *not described yet* |
| 4 | [`IsDetectedAtPoints.eq_zero_of_setOf_map_eq_zero_eq_univ`](04-IsDetectedAtPoints.eq_zero_of_setOf_map_eq_zero_eq_univ.md) | lemma | 88–96 | — | — | ⬜ | *not described yet* |
| 5 | [`IsDetectedAtPoints.isCohomEquiv_of_isField`](05-IsDetectedAtPoints.isCohomEquiv_of_isField.md) | lemma | 99–105 | — | — | ⬜ | *not described yet* |
| 6 | [`TotalH.comp_homClass_sectionEquiv`](06-TotalH.comp_homClass_sectionEquiv.md) | lemma | 108–118 | — | — | ⬜ | *not described yet* |
| 7 | [`isLerayHirschBasis_of_forall_isField`](07-isLerayHirschBasis_of_forall_isField.md) | lemma | 121–217 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_isLerayHirschBasis_of_isCohomDense`](08-exists_isLerayHirschBasis_of_isCohomDense.md) | lemma | 220–331 | — | — | ⬜ | *not described yet* |
| 9 | [`TestOver.hasCoveringPoints`](09-TestOver.hasCoveringPoints.md) | instance | 334–351 | — | — | ⬜ | *not described yet* |
| 10 | [`isAffinelyCovered_projLinePow`](10-isAffinelyCovered_projLinePow.md) | lemma | 354–371 | — | — | ⬜ | *not described yet* |
| 11 | [`isDetectedAtPoints_projLine`](11-isDetectedAtPoints_projLine.md) | lemma | 374–399 | — | — | ⬜ | *not described yet* |
| 12 | [`TotalH.bijective_of_two_triangles`](12-TotalH.bijective_of_two_triangles.md) | lemma | 402–454 | — | — | ⬜ | *not described yet* |
| 13 | [`IsTodaCancellation`](13-IsTodaCancellation.md) | structure | 457–475 | — | — | ⬜ | *not described yet* |
| 14 | [`IsTodaCancellation.pullbackAlong_comp_map_eq`](14-IsTodaCancellation.pullbackAlong_comp_map_eq.md) | lemma | 478–489 | — | — | ⬜ | *not described yet* |
| 15 | [`isCohomEquiv_pushout_desc`](15-isCohomEquiv_pushout_desc.md) | lemma | 492–515 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_isTodaCancellation`](16-exists_isTodaCancellation.md) | lemma | 519–608 | — | — | ⬜ | *not described yet* |
| 17 | [`TorsionCoeff.sliceEquiv_mulClass`](17-TorsionCoeff.sliceEquiv_mulClass.md) | lemma | 611–651 | — | — | ⬜ | *not described yet* |
| 18 | [`etaAt_swap`](18-etaAt_swap.md) | lemma | 654–694 | — | — | ⬜ | *not described yet* |
| 19 | [`isLerayHirschBasis_lineBasis_of_injective`](19-isLerayHirschBasis_lineBasis_of_injective.md) | lemma | 697–796 | — | — | ⬜ | *not described yet* |
| 20 | [`hasLineFormula_of_isTodaCancellation`](20-hasLineFormula_of_isTodaCancellation.md) | lemma | 799–885 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_tilt_lift_compatibleRootsOfUnity`](21-exists_tilt_lift_compatibleRootsOfUnity.md) | lemma | 888–899 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_isTodaCancellation_etaClass_of_squares`](22-exists_isTodaCancellation_etaClass_of_squares.md) | lemma | 902–940 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_isTodaCancellation_etaClass`](23-exists_isTodaCancellation_etaClass.md) | lemma | 943–1074 | — | — | ⬜ | *not described yet* |
| 24 | [`hasLineFormula_tiltTheory`](24-hasLineFormula_tiltTheory.md) | lemma | 1077–1101 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/ProjectiveLine/PerfectLine.lean`](../PerfectLine.lean/README.md) · [`src/Lib/Cohomology/ProperBaseChange/Theorem.lean`](../../ProperBaseChange/Theorem.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/ProjectiveNonvanishing.lean`](../../PointClass/ProjectiveNonvanishing.lean/README.md) · [`src/Lib/Cohomology/ProjectiveLine/ConstantLineFormula.lean`](../ConstantLineFormula.lean/README.md) · [`src/Lib/PadicComparison/Duality/GoodPairs.lean`](../../../PadicComparison/Duality/GoodPairs.lean/README.md)
<!-- /frag:index -->
