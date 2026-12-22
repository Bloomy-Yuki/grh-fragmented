<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean -->
# `src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1330 · **Fragments:** 48 · **Reviewed:** 0/48 · **Source:** [ElementaryDivisorTheorem.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_elementary_divisors_mod_summand`](02-exists_elementary_divisors_mod_summand.md) | lemma | 60–102 | — | — | ⬜ | *not described yet* |
| 3 | [`valuedIn`](03-valuedIn.md) | def | 105–112 | — | — | ⬜ | *not described yet* |
| 4 | [`mem_valuedIn`](04-mem_valuedIn.md) | lemma | 115–116 | — | — | ⬜ | *not described yet* |
| 5 | [`card_add_card_le_mul_finrank`](05-card_add_card_le_mul_finrank.md) | lemma | 119–147 | — | — | ⬜ | *not described yet* |
| 6 | [`smul_top_le_of_le_sup_smul_top`](06-smul_top_le_of_le_sup_smul_top.md) | lemma | 150–164 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_finset_card_le_smul_top_le_sup_span`](07-exists_finset_card_le_smul_top_le_sup_span.md) | lemma | 167–239 | — | — | ⬜ | *not described yet* |
| 8 | [`colengthDvd_mul_mul_of_smul_top_le`](08-colengthDvd_mul_mul_of_smul_top_le.md) | lemma | 242–265 | — | — | ⬜ | *not described yet* |
| 9 | [`regroup`](09-regroup.md) | def | 268–276 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `regroup_apply`, `regroup_surjective`](10-regroup_apply-and-1-more.md) | theorems | 279–285 | — | — | ⬜ | *not described yet* |
| 11 | [`edgewise`](11-edgewise.md) | def | 288–291 | — | — | ⬜ | *not described yet* |
| 12 | [`edgewise_mul`](12-edgewise_mul.md) | lemma | 294–298 | — | — | ⬜ | *not described yet* |
| 13 | [`edgewise_mulVec`](13-edgewise_mulVec.md) | lemma | 301–309 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `pairingMap`, `nearInverse`](14-pairingMap-and-1-more.md) | definitions | 312–327 | — | — | ⬜ | *not described yet* |
| 15 | [`pairingMap_mul_nearInverse_apply`](15-pairingMap_mul_nearInverse_apply.md) | lemma | 330–359 | — | — | ⬜ | *not described yet* |
| 16 | [`EdgeCoordinates`](16-EdgeCoordinates.md) | structure | 362–388 | — | — | ⬜ | *not described yet* |
| 17 | [`IsLargeDegree`](17-IsLargeDegree.md) | structure | 391–421 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `card_isEven_add_self`, `two_le_card_letters`](18-card_isEven_add_self-and-1-more.md) | theorems | 424–434 | — | — | ⬜ | *not described yet* |
| 19 | [`congruencePrecision`](19-congruencePrecision.md) | def | 437–439 | — | — | ⬜ | *not described yet* |
| 20 | [`two_le_mul_multinomialExponent`](20-two_le_mul_multinomialExponent.md) | lemma | 442–449 | — | — | ⬜ | *not described yet* |
| 21 | [`multinomialExponent_le_mul_log`](21-multinomialExponent_le_mul_log.md) | lemma | 452–467 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `congruencePrecision_le_mul_log`, `two_le_rank`, `four_le_mul`, `mul_log_le_div`](22-congruencePrecision_le_mul_log-and-3-more.md) | theorems | 470–497 | — | — | ⬜ | *not described yet* |
| 23 | [`mul_pow_le_degree`](23-mul_pow_le_degree.md) | lemma | 500–516 | — | — | ⬜ | *not described yet* |
| 24 | [`twenty_seven_le_log_q`](24-twenty_seven_le_log_q.md) | lemma | 519–529 | — | — | ⬜ | *not described yet* |
| 25 | [`mul_degree_add_lt_P_pow`](25-mul_degree_add_lt_P_pow.md) | lemma | 532–556 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `one_lt_degree`, `degree_lt_q`](26-one_lt_degree-and-1-more.md) | theorems | 559–566 | — | — | ⬜ | *not described yet* |
| 27 | [`mul_log_pow_mul_le`](27-mul_log_pow_mul_le.md) | lemma | 569–578 | — | — | ⬜ | *not described yet* |
| 28 | [`multinomialExponent_mul_le_degree`](28-multinomialExponent_mul_le_degree.md) | lemma | 581–602 | — | — | ⬜ | *not described yet* |
| 29 | [`mul_multinomialExponent_le_divisorConstant`](29-mul_multinomialExponent_le_divisorConstant.md) | lemma | 605–620 | — | — | ⬜ | *not described yet* |
| 30 | [`mul_defectThreshold_le_mul_degree`](30-mul_defectThreshold_le_mul_degree.md) | lemma | 623–661 | — | — | ⬜ | *not described yet* |
| 31 | [`IsEdgeCondition`](31-IsEdgeCondition.md) | structure | 664–693 | — | — | ⬜ | *not described yet* |
| 32 | [`mem_translatesIn_of_pow_smul_mem`](32-mem_translatesIn_of_pow_smul_mem.md) | lemma | 696–709 | — | — | ⬜ | *not described yet* |
| 33 | [`sqrtPrime_mem_maximalIdeal`](33-sqrtPrime_mem_maximalIdeal.md) | lemma | 712–717 | — | — | ⬜ | *not described yet* |
| 34 | [`charP_residueField`](34-charP_residueField.md) | lemma | 720–726 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_isEdgeCondition`](35-exists_isEdgeCondition.md) | theorem | 729–783 | — | — | ⬜ | *not described yet* |
| 36 | [Short definitions: `depthPower`, `edgeHeckeOperator`](36-depthPower-and-1-more.md) | definitions | 786–812 | — | — | ⬜ | *not described yet* |
| 37 | [`edgeHeckeOperator_apply`](37-edgeHeckeOperator_apply.md) | lemma | 815–826 | — | — | ⬜ | *not described yet* |
| 38 | [`IsEdgePairing.transpose_mul_diagonal_mul`](38-IsEdgePairing.transpose_mul_diagonal_mul.md) | lemma | 829–855 | — | — | ⬜ | *not described yet* |
| 39 | [`IsEdgePairing.edgeHeckeOperator_regroup`](39-IsEdgePairing.edgeHeckeOperator_regroup.md) | lemma | 858–930 | — | — | ⬜ | *not described yet* |
| 40 | [`divisorConstant_nonneg`](40-divisorConstant_nonneg.md) | lemma | 933–939 | — | — | ⬜ | *not described yet* |
| 41 | [`IsLargeDegree.exists_basis_det_dvd`](41-IsLargeDegree.exists_basis_det_dvd.md) | lemma | 942–982 | — | — | ⬜ | *not described yet* |
| 42 | [`IsEdgePairing.pairingMap_mul_nearInverse_one`](42-IsEdgePairing.pairingMap_mul_nearInverse_one.md) | lemma | 985–1012 | — | — | ⬜ | *not described yet* |
| 43 | [`IsEdgeCondition.pow_dvd_mul_sub_smul_one`](43-IsEdgeCondition.pow_dvd_mul_sub_smul_one.md) | lemma | 1015–1060 | — | — | ⬜ | *not described yet* |
| 44 | [`IsEdgeCondition.exists_finset_smul_top_le_range_sup_span`](44-IsEdgeCondition.exists_finset_smul_top_le_range_sup_span.md) | lemma | 1063–1138 | — | — | ⬜ | *not described yet* |
| 45 | [`exists_colengthDvd_range_pairingMap_mul_edgeRestriction`](45-exists_colengthDvd_range_pairingMap_mul_edgeRestriction.md) | lemma | 1141–1217 | — | — | ⬜ | *not described yet* |
| 46 | [`_root_.New.EdgeCoordinates.surjective_origin_originBasisChange`](46-_root_.New.EdgeCoordinates.surjective_origin_originBasisChan.md) | lemma | 1220–1233 | — | — | ⬜ | *not described yet* |
| 47 | [`elementary_divisors`](47-elementary_divisors.md) | theorem | 1236–1293 | — | — | ⬜ | *not described yet* |
| 48 | [`elementary_divisors_length`](48-elementary_divisors_length.md) | theorem | 1296–1330 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Reduction/Lattices/Colength.lean`](../../../Reduction/Lattices/Colength.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/AveragingMap.lean`](../AveragingMap.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/DefectCount.lean`](../DefectCount.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/Depth.lean`](../Depth.lean/README.md)

**Used by files:** [`src/New/UpperBound/Divisibility/HeckeEdges.lean`](../../Divisibility/HeckeEdges.lean/README.md)
<!-- /frag:index -->
