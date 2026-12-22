<!-- frag:readme file src/New/UpperBound/Seesaw/AdmissibleEvaluation.lean -->
# `src/New/UpperBound/Seesaw/AdmissibleEvaluation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 860 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [AdmissibleEvaluation.lean](../../../../../../src/New/UpperBound/Seesaw/AdmissibleEvaluation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [`inv_xFin_mulVec_mem_of_spansLattice`](02-inv_xFin_mulVec_mem_of_spansLattice.md) | lemma | 56–108 | — | — | ⬜ | *not described yet* |
| 3 | [`flipScale`](03-flipScale.md) | def | 111–133 | — | — | ⬜ | *not described yet* |
| 4 | [`coe_flipScale`](04-coe_flipScale.md) | lemma | 136–140 | — | — | ⬜ | *not described yet* |
| 5 | [`inv_xFin_flipSum`](05-inv_xFin_flipSum.md) | lemma | 143–150 | — | — | ⬜ | *not described yet* |
| 6 | [`inv_xFin_flipSum_mulVec_mem_iff`](06-inv_xFin_flipSum_mulVec_mem_iff.md) | lemma | 153–162 | — | — | ⬜ | *not described yet* |
| 7 | [`_root_.New.Grading.gradeZeroRows`](07-_root_.New.Grading.gradeZeroRows.md) | def | 165–168 | — | — | ⬜ | *not described yet* |
| 8 | [`_root_.New.Grading.isIntMatrix_gradeZeroRows`](08-_root_.New.Grading.isIntMatrix_gradeZeroRows.md) | lemma | 171–188 | — | — | ⬜ | *not described yet* |
| 9 | [`_root_.New.Grading.conjTranspose_gradeZeroRows`](09-_root_.New.Grading.conjTranspose_gradeZeroRows.md) | lemma | 191–198 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `liftVector`, `LiftsNeighbours`, `MatchesDenominators`, `neighbourLift`, `planeCoeff`](10-liftVector-and-4-more.md) | definitions | 201–241 | — | — | ⬜ | *not described yet* |
| 11 | [`isotropicCoeff`](11-isotropicCoeff.md) | def | 244–251 | — | — | ⬜ | *not described yet* |
| 12 | [`latticeLift`](12-latticeLift.md) | def | 254–258 | — | — | ⬜ | *not described yet* |
| 13 | [`conjTranspose_latticeLift_mulVec_stackedStringMapFin`](13-conjTranspose_latticeLift_mulVec_stackedStringMapFin.md) | lemma | 261–282 | — | — | ⬜ | *not described yet* |
| 14 | [`latticeLift_eq_latticeUnitary_add_isotropic`](14-latticeLift_eq_latticeUnitary_add_isotropic.md) | lemma | 285–346 | — | — | ⬜ | *not described yet* |
| 15 | [`isIntMatrix_latticeLift`](15-isIntMatrix_latticeLift.md) | lemma | 349–362 | — | — | ⬜ | *not described yet* |
| 16 | [`zeroTermLattice_splitting_eq`](16-zeroTermLattice_splitting_eq.md) | lemma | 365–384 | — | — | ⬜ | *not described yet* |
| 17 | [`evalAt_liftVector_eq_zero`](17-evalAt_liftVector_eq_zero.md) | lemma | 387–416 | — | — | ⬜ | *not described yet* |
| 18 | [`evalAt_neighbourLift_eq_zero`](18-evalAt_neighbourLift_eq_zero.md) | lemma | 419–452 | — | — | ⬜ | *not described yet* |
| 19 | [`conjTranspose_latticeLift_mulVec_mem`](19-conjTranspose_latticeLift_mulVec_mem.md) | lemma | 455–471 | — | — | ⬜ | *not described yet* |
| 20 | [`latticeUnitary_mulVec_conjTranspose_latticeLift_mulVec`](20-latticeUnitary_mulVec_conjTranspose_latticeLift_mulVec.md) | lemma | 474–511 | — | — | ⬜ | *not described yet* |
| 21 | [`conjTranspose_iFin_mulVec_mem`](21-conjTranspose_iFin_mulVec_mem.md) | lemma | 514–536 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_finEval_finHeisenbergOp_vacElem`](22-exists_finEval_finHeisenbergOp_vacElem.md) | lemma | 539–584 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_zeroTermFin_splitting_vacElem_eq_sum`](23-exists_zeroTermFin_splitting_vacElem_eq_sum.md) | lemma | 587–616 | — | — | ⬜ | *not described yet* |
| 24 | [`isAdmissibleEval_finEval`](24-isAdmissibleEval_finEval.md) | theorem | 619–678 | — | — | ⬜ | *not described yet* |
| 25 | [`liftsNeighbours_middleDoubleLift`](25-liftsNeighbours_middleDoubleLift.md) | lemma | 681–739 | — | — | ⬜ | *not described yet* |
| 26 | [`matchesDenominators_middleDoubleLift`](26-matchesDenominators_middleDoubleLift.md) | lemma | 742–752 | — | — | ⬜ | *not described yet* |
| 27 | [`lastScaling`](27-lastScaling.md) | def | 755–758 | — | — | ⬜ | *not described yet* |
| 28 | [`liftsNeighbours_lastDoubleLift`](28-liftsNeighbours_lastDoubleLift.md) | lemma | 761–825 | — | — | ⬜ | *not described yet* |
| 29 | [`matchesDenominators_lastDoubleLift`](29-matchesDenominators_lastDoubleLift.md) | lemma | 828–860 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/Seesaw/NeighbourVacuum.lean`](../NeighbourVacuum.lean/README.md)

**Used by files:** [`src/New/UpperBound/Seesaw/GoodDatum.lean`](../GoodDatum.lean/README.md)
<!-- /frag:index -->
