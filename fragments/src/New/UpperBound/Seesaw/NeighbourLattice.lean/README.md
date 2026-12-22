<!-- frag:readme file src/New/UpperBound/Seesaw/NeighbourLattice.lean -->
# `src/New/UpperBound/Seesaw/NeighbourLattice.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1138 · **Fragments:** 52 · **Reviewed:** 0/52 · **Source:** [NeighbourLattice.lean](../../../../../../src/New/UpperBound/Seesaw/NeighbourLattice.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–43 | — | — | ⬜ | *not described yet* |
| 2 | [`selfOrConj`](02-selfOrConj.md) | def | 46–49 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_weightedTranslations`](03-mem_weightedTranslations.md) | lemma | 52–59 | — | — | ⬜ | *not described yet* |
| 4 | [`conjTranspose_mulVec_mem_weightedTranslations`](04-conjTranspose_mulVec_mem_weightedTranslations.md) | lemma | 62–83 | — | — | ⬜ | *not described yet* |
| 5 | [`star_mem_weightedTranslations`](05-star_mem_weightedTranslations.md) | lemma | 86–97 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `PairIndex`, `PairIndex.lastSource`, `PairIndex.lastTarget`](06-PairIndex-and-2-more.md) | definitions | 100–110 | — | — | ⬜ | *not described yet* |
| 7 | [`IsNeighbourVector`](07-IsNeighbourVector.md) | structure | 113–134 | — | — | ⬜ | *not described yet* |
| 8 | [`IsScalingAtM`](08-IsScalingAtM.md) | structure | 137–152 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `neighbourAxis`, `neighbourScale`, `neighbourMatrix`, `neighbourCoeff`, `neighbourTranslation`](09-neighbourAxis-and-4-more.md) | definitions | 155–193 | — | — | ⬜ | *not described yet* |
| 10 | [`conjTranspose_mul_one_add_smul_vecMulVec`](10-conjTranspose_mul_one_add_smul_vecMulVec.md) | lemma | 196–221 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `IsSplitSquarefree.isConjDisjoint`, `IsSplitSquarefree.natCast_eq_mul_star`, `IsSplitSquarefree.mem_integralAdeles`, `IsSplitSquarefree.star_mem_integralAdeles`, `IsSplitSquarefree.one_sub_idem_mul_inv_mem`, `star_idem_mul_self`, `star_mul_star_inv`, `IsScalingAtM.apply_mul_star_eq_one`, `IsScalingAtM.idem_mul`](11-IsSplitSquarefree.isConjDisjoint-and-8-more.md) | theorems | 224–275 | — | — | ⬜ | *not described yet* |
| 12 | [`IsScalingAtM.star_idem_mul`](12-IsScalingAtM.star_idem_mul.md) | lemma | 278–286 | — | — | ⬜ | *not described yet* |
| 13 | [`star_mul_neighbourScale_mem`](13-star_mul_neighbourScale_mem.md) | lemma | 289–303 | — | — | ⬜ | *not described yet* |
| 14 | [`neighbourScale_apply_of_notMem`](14-neighbourScale_apply_of_notMem.md) | lemma | 306–311 | — | — | ⬜ | *not described yet* |
| 15 | [`star_one_add_neighbourScale_mul`](15-star_one_add_neighbourScale_mul.md) | lemma | 314–342 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `normNegOne_mem`, `neighbourAxis_mem`, `neighbourMatrix_apply`, `neighbourMatrix_apply_of_notMem`, `neighbourCoeff_apply_of_notMem`](16-normNegOne_mem-and-4-more.md) | theorems | 345–376 | — | — | ⬜ | *not described yet* |
| 17 | [`mul_neighbourCoeff`](17-mul_neighbourCoeff.md) | lemma | 379–390 | — | — | ⬜ | *not described yet* |
| 18 | [`neighbourCoeff_sub_lastSource`](18-neighbourCoeff_sub_lastSource.md) | lemma | 393–419 | — | — | ⬜ | *not described yet* |
| 19 | [`star_normNegOne_mul_neighbourCoeff_sub_lastTarget`](19-star_normNegOne_mul_neighbourCoeff_sub_lastTarget.md) | lemma | 422–454 | — | — | ⬜ | *not described yet* |
| 20 | [`idem_conjClosure_mul_neighbourCoeff`](20-idem_conjClosure_mul_neighbourCoeff.md) | lemma | 457–466 | — | — | ⬜ | *not described yet* |
| 21 | [`isNeighbourVector_col_neighbourMatrix`](21-isNeighbourVector_col_neighbourMatrix.md) | lemma | 469–507 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `star_neighbourAxis_dotProduct`, `star_neighbourAxis_dotProduct_self`](22-star_neighbourAxis_dotProduct-and-1-more.md) | theorems | 510–525 | — | — | ⬜ | *not described yet* |
| 23 | [`neighbourMatrix_mulVec`](23-neighbourMatrix_mulVec.md) | lemma | 528–537 | — | — | ⬜ | *not described yet* |
| 24 | [`neighbourUnitary`](24-neighbourUnitary.md) | def | 540–548 | — | — | ⬜ | *not described yet* |
| 25 | [`coe_neighbourUnitary`](25-coe_neighbourUnitary.md) | lemma | 551–555 | — | — | ⬜ | *not described yet* |
| 26 | [`IsScalingAtM.idem_mul_apply`](26-IsScalingAtM.idem_mul_apply.md) | lemma | 558–564 | — | — | ⬜ | *not described yet* |
| 27 | [`IsScalingAtM.star_idem_mul_apply`](27-IsScalingAtM.star_idem_mul_apply.md) | lemma | 567–573 | — | — | ⬜ | *not described yet* |
| 28 | [`commute_neighbourMatrix_diagonal`](28-commute_neighbourMatrix_diagonal.md) | lemma | 576–588 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `scalingUnitary`, `vanishingAbove`](29-scalingUnitary-and-1-more.md) | definitions | 591–604 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `mem_vanishingAbove`, `mulVec_mem_vanishingAbove`, `sub_idem_smul_mem_vanishingAbove`](30-mem_vanishingAbove-and-2-more.md) | theorems | 607–622 | — | — | ⬜ | *not described yet* |
| 31 | [Short definitions: `kroneckerOne`, `latticeUnitary`, `neighbourLattice`, `awayLattice`, `AwayLatticeQuotient`](31-kroneckerOne-and-4-more.md) | definitions | 625–662 | — | — | ⬜ | *not described yet* |
| 32 | [`coe_kroneckerOne`](32-coe_kroneckerOne.md) | lemma | 665–670 | — | — | ⬜ | *not described yet* |
| 33 | [`kroneckerOne_smul`](33-kroneckerOne_smul.md) | lemma | 673–679 | — | — | ⬜ | *not described yet* |
| 34 | [`star_idem_mul_star_residueOverN`](34-star_idem_mul_star_residueOverN.md) | lemma | 682–688 | — | — | ⬜ | *not described yet* |
| 35 | [`star_idem_mul_neighbour_add_translation`](35-star_idem_mul_neighbour_add_translation.md) | lemma | 691–719 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_class_star_idem_mul_mem_iff`](36-exists_class_star_idem_mul_mem_iff.md) | lemma | 722–765 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_add_neighbourTranslation_mem_iff`](37-exists_add_neighbourTranslation_mem_iff.md) | lemma | 768–799 | — | — | ⬜ | *not described yet* |
| 38 | [`star_idem_smul_neighbourTranslation`](38-star_idem_smul_neighbourTranslation.md) | lemma | 802–810 | — | — | ⬜ | *not described yet* |
| 39 | [`kroneckerOne_scalingUnitary_smul`](39-kroneckerOne_scalingUnitary_smul.md) | lemma | 813–820 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `coe_latticeUnitary`, `latticeUnitary_smul`](40-coe_latticeUnitary-and-1-more.md) | theorems | 823–839 | — | — | ⬜ | *not described yet* |
| 41 | [`instance (hπ : IsSplitSquarefree P (N : E) π) (hκ : IsScali…`](41-instance-h-IsSplitSquarefree-P-N-E-h-IsScali.md) | instance | 842–849 | — | — | ⬜ | *not described yet* |
| 42 | [`latticeUnitary_smul_of_mem_vanishingAbove`](42-latticeUnitary_smul_of_mem_vanishingAbove.md) | lemma | 852–872 | — | — | ⬜ | *not described yet* |
| 43 | [`mem_neighbourLattice_iff_of_mem_vanishingAbove`](43-mem_neighbourLattice_iff_of_mem_vanishingAbove.md) | lemma | 875–894 | — | — | ⬜ | *not described yet* |
| 44 | [`awayLattice_le_weightedTranslations`](44-awayLattice_le_weightedTranslations.md) | lemma | 897–912 | — | — | ⬜ | *not described yet* |
| 45 | [`card_awayLatticeQuotient_dvd`](45-card_awayLatticeQuotient_dvd.md) | lemma | 915–953 | — | — | ⬜ | *not described yet* |
| 46 | [`neighbourTranslation_mem_neighbourLattice`](46-neighbourTranslation_mem_neighbourLattice.md) | lemma | 956–984 | — | — | ⬜ | *not described yet* |
| 47 | [`idem_mul_neighbour_add_translation_mem`](47-idem_mul_neighbour_add_translation_mem.md) | lemma | 987–1014 | — | — | ⬜ | *not described yet* |
| 48 | [`existsUnique_add_neighbourTranslation_mem`](48-existsUnique_add_neighbourTranslation_mem.md) | lemma | 1017–1050 | — | — | ⬜ | *not described yet* |
| 49 | [`idem_conjClosure_smul_neighbourTranslation`](49-idem_conjClosure_smul_neighbourTranslation.md) | lemma | 1053–1062 | — | — | ⬜ | *not described yet* |
| 50 | [`neighbourCosetRep`](50-neighbourCosetRep.md) | def | 1065–1071 | — | — | ⬜ | *not described yet* |
| 51 | [`neighbourCosetRep_mem_neighbourLattice`](51-neighbourCosetRep_mem_neighbourLattice.md) | lemma | 1074–1082 | — | — | ⬜ | *not described yet* |
| 52 | [`existsUnique_sub_neighbourCosetRep_mem`](52-existsUnique_sub_neighbourCosetRep_mem.md) | lemma | 1085–1138 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/Seesaw/EdgePairEvaluation.lean`](../EdgePairEvaluation.lean/README.md)

**Used by files:** [`src/New/UpperBound/Seesaw/NeighbourVacuum.lean`](../NeighbourVacuum.lean/README.md)
<!-- /frag:index -->
