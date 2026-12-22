<!-- frag:readme file src/New/UpperBound/Seesaw/EdgePairEvaluation.lean -->
# `src/New/UpperBound/Seesaw/EdgePairEvaluation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1283 · **Fragments:** 58 · **Reviewed:** 0/58 · **Source:** [EdgePairEvaluation.lean](../../../../../../src/New/UpperBound/Seesaw/EdgePairEvaluation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–89 | — | — | ⬜ | *not described yet* |
| 2 | [`zeroTermFin`](02-zeroTermFin.md) | def | 92–99 | — | — | ⬜ | *not described yet* |
| 3 | [`zeroTermFin_eq`](03-zeroTermFin_eq.md) | lemma | 102–108 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_zeroTermFin_ne_zero`](04-exists_zeroTermFin_ne_zero.md) | lemma | 111–129 | — | — | ⬜ | *not described yet* |
| 5 | [`zeroTermFin_omega`](05-zeroTermFin_omega.md) | lemma | 132–141 | — | — | ⬜ | *not described yet* |
| 6 | [`zeroTermFin_mem_finitePart`](06-zeroTermFin_mem_finitePart.md) | lemma | 144–166 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_zeroTerm_rho_integrated_eq`](07-exists_zeroTerm_rho_integrated_eq.md) | lemma | 169–193 | — | — | ⬜ | *not described yet* |
| 8 | [`zeroTermFin_finHeisenbergOp_finFrameVector`](08-zeroTermFin_finHeisenbergOp_finFrameVector.md) | lemma | 196–212 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_sub_orthogonal_of_zeroTermFin_ne_zero`](09-exists_sub_orthogonal_of_zeroTermFin_ne_zero.md) | lemma | 215–266 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `_root_.New.Space.Splitting.iFin`, `_root_.New.Space.Splitting.isotropicBasisFin`](10-_root_.New.Space.Splitting.iFin-and-1-more.md) | definitions | 269–279 | — | — | ⬜ | *not described yet* |
| 11 | [`zeroTermLattice`](11-zeroTermLattice.md) | def | 282–291 | — | — | ⬜ | *not described yet* |
| 12 | [`finFrameVector_zero`](12-finFrameVector_zero.md) | lemma | 294–302 | — | — | ⬜ | *not described yet* |
| 13 | [`conjTranspose_isotropicBasisFin_iFin_mulVec_finFrameVector`](13-conjTranspose_isotropicBasisFin_iFin_mulVec_finFrameVector.md) | lemma | 305–320 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_eq_iFin_add_isotropicBasisFin_of_mulVec_eq_zero`](14-exists_eq_iFin_add_isotropicBasisFin_of_mulVec_eq_zero.md) | lemma | 323–335 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_eq_add_of_zeroTermFin_ne_zero`](15-exists_eq_add_of_zeroTermFin_ne_zero.md) | lemma | 338–349 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_finHeisenbergOp_add_vacElem`](16-exists_finHeisenbergOp_add_vacElem.md) | lemma | 352–360 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_zeroTermFin_finHeisenbergOp_add`](17-exists_zeroTermFin_finHeisenbergOp_add.md) | lemma | 363–378 | — | — | ⬜ | *not described yet* |
| 18 | [`zeroTermFin_vacElem_ne_zero`](18-zeroTermFin_vacElem_ne_zero.md) | lemma | 381–395 | — | — | ⬜ | *not described yet* |
| 19 | [`finHeisenbergOp_zeroTermFin_vacElem`](19-finHeisenbergOp_zeroTermFin_vacElem.md) | lemma | 398–405 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_omega_vacElem_eq_sum`](20-exists_omega_vacElem_eq_sum.md) | lemma | 408–439 | — | — | ⬜ | *not described yet* |
| 21 | [`conjTranspose_mulVec_iFin_add_isotropicBasisFin`](21-conjTranspose_mulVec_iFin_add_isotropicBasisFin.md) | lemma | 442–458 | — | — | ⬜ | *not described yet* |
| 22 | [`map_stdLattice_le_zeroTermLattice`](22-map_stdLattice_le_zeroTermLattice.md) | lemma | 461–474 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_zeroTermLattice_iff`](23-mem_zeroTermLattice_iff.md) | lemma | 477–493 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_isIntMatrix_iFin_mul_add_isotropicBasisFin_mul`](24-exists_isIntMatrix_iFin_mul_add_isotropicBasisFin_mul.md) | lemma | 496–521 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_zeroTermLattice_eq_map`](25-exists_zeroTermLattice_eq_map.md) | lemma | 524–531 | — | — | ⬜ | *not described yet* |
| 26 | [`mem_map_stdLattice_iff_selfDualAddChar`](26-mem_map_stdLattice_iff_selfDualAddChar.md) | lemma | 534–551 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `mem_zeroTermLattice_iff_selfDualAddChar`, `zeroTermLattice_eq_map_of_le`](27-mem_zeroTermLattice_iff_selfDualAddChar-and-1-more.md) | theorems | 554–569 | — | — | ⬜ | *not described yet* |
| 28 | [`relIndex_map_stdLattice_ne_zero`](28-relIndex_map_stdLattice_ne_zero.md) | lemma | 572–583 | — | — | ⬜ | *not described yet* |
| 29 | [`relIndex_zeroTermLattice_ne_zero`](29-relIndex_zeroTermLattice_ne_zero.md) | lemma | 586–593 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_zeroTermFin_vacElem_eq_sum`](30-exists_zeroTermFin_vacElem_eq_sum.md) | lemma | 596–614 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_zeroTermFin_finHeisenbergOp_eq_smul`](31-exists_zeroTermFin_finHeisenbergOp_eq_smul.md) | lemma | 617–650 | — | — | ⬜ | *not described yet* |
| 32 | [`GradeZeroPart`](32-GradeZeroPart.md) | structure | 653–689 | — | — | ⬜ | *not described yet* |
| 33 | [`ratCoordMatrix_sum`](33-ratCoordMatrix_sum.md) | lemma | 692–698 | — | — | ⬜ | *not described yet* |
| 34 | [`GradeZeroPart.J_eq_zero_of_add_ne_zero`](34-GradeZeroPart.J_eq_zero_of_add_ne_zero.md) | lemma | 701–710 | — | — | ⬜ | *not described yet* |
| 35 | [`GradeZeroPart.proj_pos_mul_J`](35-GradeZeroPart.proj_pos_mul_J.md) | lemma | 713–721 | — | — | ⬜ | *not described yet* |
| 36 | [`GradeZeroPart.inv_J_apply_eq_zero_of_pos`](36-GradeZeroPart.inv_J_apply_eq_zero_of_pos.md) | lemma | 724–732 | — | — | ⬜ | *not described yet* |
| 37 | [`GradeZeroPart.card_pos_eq_card_neg`](37-GradeZeroPart.card_pos_eq_card_neg.md) | lemma | 735–747 | — | — | ⬜ | *not described yet* |
| 38 | [`GradeZeroPart.splitting`](38-GradeZeroPart.splitting.md) | def | 750–783 | — | — | ⬜ | *not described yet* |
| 39 | [`GradeZeroPart.hom`](39-GradeZeroPart.hom.md) | def | 786–804 | — | — | ⬜ | *not described yet* |
| 40 | [Short definitions: `stackedStringMap`, `stackedStringMapFin`](40-stackedStringMap-and-1-more.md) | definitions | 807–818 | — | — | ⬜ | *not described yet* |
| 41 | [`inclX_mul_stringMap_mul_inclX_inv`](41-inclX_mul_stringMap_mul_inclX_inv.md) | lemma | 821–828 | — | — | ⬜ | *not described yet* |
| 42 | [`HasConsecutiveStrings`](42-HasConsecutiveStrings.md) | structure | 831–842 | — | — | ⬜ | *not described yet* |
| 43 | [`DoubleLiftData`](43-DoubleLiftData.md) | structure | 845–874 | — | — | ⬜ | *not described yet* |
| 44 | [`even_length_middle`](44-even_length_middle.md) | lemma | 877–886 | — | — | ⬜ | *not described yet* |
| 45 | [`even_gradeOf`](45-even_gradeOf.md) | lemma | 889–898 | — | — | ⬜ | *not described yet* |
| 46 | [Short definitions: `homZeroPart`, `splitting`](46-homZeroPart-and-1-more.md) | definitions | 901–915 | — | — | ⬜ | *not described yet* |
| 47 | [`finEval`](47-finEval.md) | def | 918–926 | — | — | ⬜ | *not described yet* |
| 48 | [`arrowTensor_finEval`](48-arrowTensor_finEval.md) | lemma | 929–941 | — | — | ⬜ | *not described yet* |
| 49 | [`_root_.New.Seesaw.GradeZeroPart.zeroTerm_hom_omega`](49-_root_.New.Seesaw.GradeZeroPart.zeroTerm_hom_omega.md) | lemma | 944–987 | — | — | ⬜ | *not described yet* |
| 50 | [`zeroTerm_splitting_tripleWeil`](50-zeroTerm_splitting_tripleWeil.md) | lemma | 990–1050 | — | — | ⬜ | *not described yet* |
| 51 | [`finEval_arrowProduct_equivariant`](51-finEval_arrowProduct_equivariant.md) | lemma | 1053–1101 | — | — | ⬜ | *not described yet* |
| 52 | [`middleDoubleLift`](52-middleDoubleLift.md) | def | 1104–1158 | — | — | ⬜ | *not described yet* |
| 53 | [`lastDoubleLift`](53-lastDoubleLift.md) | def | 1161–1208 | — | — | ⬜ | *not described yet* |
| 54 | [`gradingY`](54-gradingY.md) | def | 1211–1232 | — | — | ⬜ | *not described yet* |
| 55 | [`lastGrading`](55-lastGrading.md) | def | 1235–1242 | — | — | ⬜ | *not described yet* |
| 56 | [`doubleLiftEvalY`](56-doubleLiftEvalY.md) | def | 1245–1260 | — | — | ⬜ | *not described yet* |
| 57 | [Short definitions: `residueMatrixCount`, `translatedPointDatumY`](57-residueMatrixCount-and-1-more.md) | definitions | 1263–1272 | — | — | ⬜ | *not described yet* |
| 58 | [`evaluatedDatum`](58-evaluatedDatum.md) | def | 1275–1283 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/TwoEdges.lean`](../../../../Lib/Weil/DualPair/TwoEdges.lean/README.md) · [`src/Lib/Weil/MixedModel/AdaptedSplitting.lean`](../../../../Lib/Weil/MixedModel/AdaptedSplitting.lean/README.md) · [`src/Lib/Weil/Periods/ConstantTerm.lean`](../../../../Lib/Weil/Periods/ConstantTerm.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../../Objects/Rows.lean/README.md)

**Used by files:** [`src/New/Spanning/Unfolding/FillingAdmissible.lean`](../../../Spanning/Unfolding/FillingAdmissible.lean/README.md) · [`src/New/UpperBound/Objects/PoincareMap.lean`](../../Objects/PoincareMap.lean/README.md) · [`src/New/UpperBound/Seesaw/Frequency.lean`](../Frequency.lean/README.md) · [`src/New/UpperBound/Seesaw/LevelIdeles.lean`](../LevelIdeles.lean/README.md) · [`src/New/UpperBound/Seesaw/NeighbourLattice.lean`](../NeighbourLattice.lean/README.md)
<!-- /frag:index -->
