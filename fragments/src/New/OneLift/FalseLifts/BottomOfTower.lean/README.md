<!-- frag:readme file src/New/OneLift/FalseLifts/BottomOfTower.lean -->
# `src/New/OneLift/FalseLifts/BottomOfTower.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1621 · **Fragments:** 81 · **Reviewed:** 0/81 · **Source:** [BottomOfTower.lean](../../../../../../src/New/OneLift/FalseLifts/BottomOfTower.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `submatrix_inclMatrix`, `inclMatrix_apply_of_notMem_range`, `inclMatrix_mulVec_apply_embedding`, `inclMatrix_mulVec_apply_of_notMem_range`, `inclMatrix_mulVec_vecMul`](02-submatrix_inclMatrix-and-4-more.md) | theorems | 64–91 | — | — | ⬜ | *not described yet* |
| 3 | [`completeColumns`](03-completeColumns.md) | def | 94–97 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `completeColumns_mul_inclMatrix`, `det_completeColumns`, `completeColumns_apply_of_notMem`, `map_completeColumns`, `vecMul_inclMatrix`](04-completeColumns_mul_inclMatrix-and-4-more.md) | theorems | 100–134 | — | — | ⬜ | *not described yet* |
| 5 | [`rowShear`](05-rowShear.md) | def | 137–139 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `rowShear_mul_eq_self_of_vecMul_eq_zero`, `rowShear_mul_inclMatrix`](06-rowShear_mul_eq_self_of_vecMul_eq_zero-and-1-more.md) | theorems | 142–153 | — | — | ⬜ | *not described yet* |
| 7 | [`transpose_rowShear_mul_inclMatrix`](07-transpose_rowShear_mul_inclMatrix.md) | lemma | 156–172 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `det_rowShear`, `map_rowShear`, `submatrix_eq_of_transpose_mul_inclMatrix`](08-det_rowShear-and-2-more.md) | theorems | 175–195 | — | — | ⬜ | *not described yet* |
| 9 | [`apply_eq_zero_of_transpose_mul_inclMatrix`](09-apply_eq_zero_of_transpose_mul_inclMatrix.md) | lemma | 198–205 | — | — | ⬜ | *not described yet* |
| 10 | [`hyperplaneGroup`](10-hyperplaneGroup.md) | def | 208–223 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_hyperplaneGroup`](11-mem_hyperplaneGroup.md) | lemma | 226–227 | — | — | ⬜ | *not described yet* |
| 12 | [`instance [Finite k] (l : r → k) : Fintype (hyperplaneGroup…`](12-instance-Finite-k-l-r-k-Fintype-hyperplaneGroup.md) | instance | 230–231 | — | — | ⬜ | *not described yet* |
| 13 | [`sum_inv_det_hyperplaneGroup_eq_zero`](13-sum_inv_det_hyperplaneGroup_eq_zero.md) | lemma | 234–251 | — | — | ⬜ | *not described yet* |
| 14 | [`coeff_hyperplaneSum_eq_ite`](14-coeff_hyperplaneSum_eq_ite.md) | lemma | 254–260 | — | — | ⬜ | *not described yet* |
| 15 | [`hyperplaneSum_zero`](15-hyperplaneSum_zero.md) | lemma | 263–269 | — | — | ⬜ | *not described yet* |
| 16 | [`asAlgebraHom_hyperplaneSum`](16-asAlgebraHom_hyperplaneSum.md) | lemma | 272–285 | — | — | ⬜ | *not described yet* |
| 17 | [`HasIntegralBlockRatio`](17-HasIntegralBlockRatio.md) | structure | 288–305 | — | — | ⬜ | *not described yet* |
| 18 | [`IsAnnihilatingRow`](18-IsAnnihilatingRow.md) | structure | 308–318 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_isAnnihilatingRow_of_max`](19-exists_isAnnihilatingRow_of_max.md) | lemma | 321–339 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_isAnnihilatingRow_of_det_eq_zero`](20-exists_isAnnihilatingRow_of_det_eq_zero.md) | lemma | 342–364 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_isAnnihilatingRow_of_one_le`](21-exists_isAnnihilatingRow_of_one_le.md) | lemma | 367–398 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_isAnnihilatingRow_of_not_hasIntegralBlockRatio`](22-exists_isAnnihilatingRow_of_not_hasIntegralBlockRatio.md) | lemma | 401–421 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_of_nested_cosets`](23-mem_of_nested_cosets.md) | lemma | 424–455 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_fixed_forall_linearMap_eq_of_finite`](24-exists_fixed_forall_linearMap_eq_of_finite.md) | lemma | 458–477 | — | — | ⬜ | *not described yet* |
| 25 | [`factorialIdele`](25-factorialIdele.md) | def | 480–487 | — | — | ⬜ | *not described yet* |
| 26 | [`val_factorialIdele`](26-val_factorialIdele.md) | lemma | 490–491 | — | — | ⬜ | *not described yet* |
| 27 | [`factorialBox`](27-factorialBox.md) | def | 494–498 | — | — | ⬜ | *not described yet* |
| 28 | [`mem_factorialBox`](28-mem_factorialBox.md) | lemma | 501–504 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_factorialBox_iff_exists`](29-mem_factorialBox_iff_exists.md) | lemma | 507–517 | — | — | ⬜ | *not described yet* |
| 30 | [`isOpen_factorialBox`](30-isOpen_factorialBox.md) | lemma | 520–521 | — | — | ⬜ | *not described yet* |
| 31 | [`cosetIndicator_factorialIdele`](31-cosetIndicator_factorialIdele.md) | lemma | 524–530 | — | — | ⬜ | *not described yet* |
| 32 | [`isLocallyConstant_cosetIndicator_factorialIdele`](32-isLocallyConstant_cosetIndicator_factorialIdele.md) | lemma | 533–545 | — | — | ⬜ | *not described yet* |
| 33 | [`antitone_factorialBox`](33-antitone_factorialBox.md) | lemma | 548–556 | — | — | ⬜ | *not described yet* |
| 34 | [`eventually_const`](34-eventually_const.md) | lemma | 559–585 | — | — | ⬜ | *not described yet* |
| 35 | [`mem_of_eventually_coset`](35-mem_of_eventually_coset.md) | lemma | 588–617 | — | — | ⬜ | *not described yet* |
| 36 | [`matrixAt`](36-matrixAt.md) | def | 620–626 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `matrixAt_apply`, `matrixAt_mul`, `matrixAt_inclMatrix_mul`](37-matrixAt_apply-and-2-more.md) | theorems | 629–648 | — | — | ⬜ | *not described yet* |
| 38 | [`leftMul`](38-leftMul.md) | def | 651–662 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `leftMul_apply`, `matrixAt_leftMul`](39-leftMul_apply-and-1-more.md) | theorems | 665–671 | — | — | ⬜ | *not described yet* |
| 40 | [`leftMul_mem_integralBox_iff`](40-leftMul_mem_integralBox_iff.md) | lemma | 674–686 | — | — | ⬜ | *not described yet* |
| 41 | [`cosetIndicator_leftMul_inv`](41-cosetIndicator_leftMul_inv.md) | lemma | 689–698 | — | — | ⬜ | *not described yet* |
| 42 | [`cosetIndicator_leftMul_inv_of_fixed`](42-cosetIndicator_leftMul_inv_of_fixed.md) | lemma | 701–711 | — | — | ⬜ | *not described yet* |
| 43 | [`exists_atPlace_eq`](43-exists_atPlace_eq.md) | lemma | 714–739 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_stdLevel_atPlace_eq`](44-exists_stdLevel_atPlace_eq.md) | lemma | 742–751 | — | — | ⬜ | *not described yet* |
| 45 | [`mem_levelGroup_of_reduceAt`](45-mem_levelGroup_of_reduceAt.md) | lemma | 754–766 | — | — | ⬜ | *not described yet* |
| 46 | [`translatedBlockFn`](46-translatedBlockFn.md) | def | 769–772 | — | — | ⬜ | *not described yet* |
| 47 | [`isSchwartzBruhat_residueDatum_residueBlockDatum`](47-isSchwartzBruhat_residueDatum_residueBlockDatum.md) | lemma | 775–780 | — | — | ⬜ | *not described yet* |
| 48 | [`instance (A : Gf E r) : IsSchwartzBruhat O.places (O.transl…`](48-instance-A-Gf-E-r-IsSchwartzBruhat-O.places-O.transl.md) | instance | 783–789 | — | — | ⬜ | *not described yet* |
| 49 | [`residueBlockDatum_mul`](49-residueBlockDatum_mul.md) | lemma | 792–818 | — | — | ⬜ | *not described yet* |
| 50 | [`residueDatum_of_eq_map`](50-residueDatum_of_eq_map.md) | lemma | 821–843 | — | — | ⬜ | *not described yet* |
| 51 | [`idem_smul_eq_of_matrixAt_eq`](51-idem_smul_eq_of_matrixAt_eq.md) | lemma | 846–856 | — | — | ⬜ | *not described yet* |
| 52 | [Short theorems: `exists_eq_map_of_mem_integralBox`, `residueDatum_of_notMem`](52-exists_eq_map_of_mem_integralBox-and-1-more.md) | theorems | 859–874 | — | — | ⬜ | *not described yet* |
| 53 | [`translatedBlockFn_leftMul`](53-translatedBlockFn_leftMul.md) | lemma | 877–912 | — | — | ⬜ | *not described yet* |
| 54 | [`exists_leftMul_eq_of_translatedBlockFn_ne_zero`](54-exists_leftMul_eq_of_translatedBlockFn_ne_zero.md) | lemma | 915–968 | — | — | ⬜ | *not described yet* |
| 55 | [`levelTranslate`](55-levelTranslate.md) | def | 971–978 | — | — | ⬜ | *not described yet* |
| 56 | [`levelTranslate_apply`](56-levelTranslate_apply.md) | lemma | 981–982 | — | — | ⬜ | *not described yet* |
| 57 | [`finite_range_levelTranslate`](57-finite_range_levelTranslate.md) | lemma | 985–1007 | — | — | ⬜ | *not described yet* |
| 58 | [`eq_smul_translatedBlockFn`](58-eq_smul_translatedBlockFn.md) | lemma | 1010–1041 | — | — | ⬜ | *not described yet* |
| 59 | [`translatedBlockFn_eq_one_of_hasIntegralBlockRatio`](59-translatedBlockFn_eq_one_of_hasIntegralBlockRatio.md) | lemma | 1044–1083 | — | — | ⬜ | *not described yet* |
| 60 | [`smul_chosenGLRep_eq_apply_of_triangular`](60-smul_chosenGLRep_eq_apply_of_triangular.md) | lemma | 1086–1146 | — | — | ⬜ | *not described yet* |
| 61 | [`isAutomorphic_star_algFormCoeff`](61-isAutomorphic_star_algFormCoeff.md) | lemma | 1149–1153 | — | — | ⬜ | *not described yet* |
| 62 | [`descentPairing`](62-descentPairing.md) | def | 1156–1172 | — | — | ⬜ | *not described yet* |
| 63 | [`descentPairing_apply`](63-descentPairing_apply.md) | lemma | 1175–1181 | — | — | ⬜ | *not described yet* |
| 64 | [`BlockDescentVanishes`](64-BlockDescentVanishes.md) | def | 1184–1189 | — | — | ⬜ | *not described yet* |
| 65 | [`isConjDisjoint_places`](65-isConjDisjoint_places.md) | lemma | 1192–1195 | — | — | ⬜ | *not described yet* |
| 66 | [`descentPairing_translate`](66-descentPairing_translate.md) | lemma | 1198–1232 | — | — | ⬜ | *not described yet* |
| 67 | [`descentPairing_levelTranslate`](67-descentPairing_levelTranslate.md) | lemma | 1235–1248 | — | — | ⬜ | *not described yet* |
| 68 | [`blockDatum_val`](68-blockDatum_val.md) | lemma | 1251–1259 | — | — | ⬜ | *not described yet* |
| 69 | [`exists_pairWeil_blockDatum_eq_smul`](69-exists_pairWeil_blockDatum_eq_smul.md) | lemma | 1262–1281 | — | — | ⬜ | *not described yet* |
| 70 | [`descentPairing_translatedBlockFn_eq_zero`](70-descentPairing_translatedBlockFn_eq_zero.md) | lemma | 1284–1317 | — | — | ⬜ | *not described yet* |
| 71 | [`levelTranslate_idem_smul`](71-levelTranslate_idem_smul.md) | lemma | 1320–1326 | — | — | ⬜ | *not described yet* |
| 72 | [`eventually_descentPairing_eq_zero_of_hasIntegralBlockRatio`](72-eventually_descentPairing_eq_zero_of_hasIntegralBlockRatio.md) | lemma | 1329–1377 | — | — | ⬜ | *not described yet* |
| 73 | [Short definitions: `blockAction`, `HyperplaneSumsAnnihilate`](73-blockAction-and-1-more.md) | definitions | 1380–1396 | — | — | ⬜ | *not described yet* |
| 74 | [`sum_formAction_mulSingle_eq_zero`](74-sum_formAction_mulSingle_eq_zero.md) | lemma | 1399–1429 | — | — | ⬜ | *not described yet* |
| 75 | [`blockAction_mulSingle`](75-blockAction_mulSingle.md) | lemma | 1432–1442 | — | — | ⬜ | *not described yet* |
| 76 | [`blockAction_mulSingle_inl`](76-blockAction_mulSingle_inl.md) | lemma | 1445–1459 | — | — | ⬜ | *not described yet* |
| 77 | [`blockAction_mulSingle_inr`](77-blockAction_mulSingle_inr.md) | lemma | 1462–1471 | — | — | ⬜ | *not described yet* |
| 78 | [`sum_blockAction_eq_zero`](78-sum_blockAction_eq_zero.md) | lemma | 1474–1491 | — | — | ⬜ | *not described yet* |
| 79 | [`exists_leftMul_eq_and_blockAction_eq`](79-exists_leftMul_eq_and_blockAction_eq.md) | lemma | 1494–1550 | — | — | ⬜ | *not described yet* |
| 80 | [`descentPairing_eq_zero_of_not_hasIntegralBlockRatio`](80-descentPairing_eq_zero_of_not_hasIntegralBlockRatio.md) | lemma | 1553–1583 | — | — | ⬜ | *not described yet* |
| 81 | [`descentsVanish_of_hyperplaneSumsAnnihilate`](81-descentsVanish_of_hyperplaneSumsAnnihilate.md) | theorem | 1586–1621 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Periods/DescentVanishing.lean`](../../../../Lib/Weil/Periods/DescentVanishing.lean/README.md) · [`src/New/UpperBound/Objects/AuxiliaryPair.lean`](../../../UpperBound/Objects/AuxiliaryPair.lean/README.md)

**Used by files:** [`src/New/Congruences/GaloisRepresentations/BaseLevelOfLabel.lean`](../../../Congruences/GaloisRepresentations/BaseLevelOfLabel.lean/README.md) · [`src/New/OneLift/FalseLifts/HyperbolicPlaneStep.lean`](../HyperbolicPlaneStep.lean/README.md)
<!-- /frag:index -->
