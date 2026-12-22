<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/DefectCount.lean -->
# `src/New/UpperBound/ElementaryDivisors/DefectCount.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1045 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [DefectCount.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/DefectCount.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–77 | — | — | ⬜ | *not described yet* |
| 2 | [`instance [Finite (IsLocalRing.ResidueField W)] (τ : Fin k →…`](02-instance-Finite-IsLocalRing.ResidueField-W-Fin-k.md) | instance | 80–84 | — | — | ⬜ | *not described yet* |
| 3 | [`index_borel_le`](03-index_borel_le.md) | lemma | 87–125 | — | — | ⬜ | *not described yet* |
| 4 | [`FrobeniusCycle.defectCone`](04-FrobeniusCycle.defectCone.md) | def | 128–140 | — | — | ⬜ | *not described yet* |
| 5 | [`FrobeniusCycle.convex_defectCone_inter_degreeSlab`](05-FrobeniusCycle.convex_defectCone_inter_degreeSlab.md) | lemma | 143–156 | — | — | ⬜ | *not described yet* |
| 6 | [`FrobeniusCycle.embedding_pow_q_pow`](06-FrobeniusCycle.embedding_pow_q_pow.md) | lemma | 159–168 | — | — | ⬜ | *not described yet* |
| 7 | [`FrobeniusCycle.polyAction_commute_expand`](07-FrobeniusCycle.polyAction_commute_expand.md) | lemma | 171–185 | — | — | ⬜ | *not described yet* |
| 8 | [`FrobeniusCycle.sum_eq_of_coeff_polyAction_monomial`](08-FrobeniusCycle.sum_eq_of_coeff_polyAction_monomial.md) | lemma | 188–210 | — | — | ⬜ | *not described yet* |
| 9 | [`residueExponent`](09-residueExponent.md) | def | 213–221 | — | — | ⬜ | *not described yet* |
| 10 | [`residueExponent_mod`](10-residueExponent_mod.md) | lemma | 224–228 | — | — | ⬜ | *not described yet* |
| 11 | [`sum_residueExponent_mem_Icc`](11-sum_residueExponent_mem_Icc.md) | lemma | 231–247 | — | — | ⬜ | *not described yet* |
| 12 | [`powerPacking`](12-powerPacking.md) | def | 250–256 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `expand_polyOfCoeffs`, `powerPacking_apply`](13-expand_polyOfCoeffs-and-1-more.md) | theorems | 259–270 | — | — | ⬜ | *not described yet* |
| 14 | [`coeff_powerPacking`](14-coeff_powerPacking.md) | lemma | 273–292 | — | — | ⬜ | *not described yet* |
| 15 | [`FrobeniusCycle.polyAction_powerPacking`](15-FrobeniusCycle.polyAction_powerPacking.md) | lemma | 295–318 | — | — | ⬜ | *not described yet* |
| 16 | [`FrobeniusCycle.exists_eq_add_of_coeff_polyAction_powerPacking`](16-FrobeniusCycle.exists_eq_add_of_coeff_polyAction_powerPackin.md) | lemma | 321–349 | — | — | ⬜ | *not described yet* |
| 17 | [`FrobeniusCycle.sum_mem_Icc_of_coeff_polyAction_powerPacking`](17-FrobeniusCycle.sum_mem_Icc_of_coeff_polyAction_powerPacking.md) | lemma | 352–371 | — | — | ⬜ | *not described yet* |
| 18 | [`FrobeniusCycle.weight_defectWeight_le_of_coeff_polyAction_powerPacking`](18-FrobeniusCycle.weight_defectWeight_le_of_coeff_polyAction_po.md) | lemma | 374–395 | — | — | ⬜ | *not described yet* |
| 19 | [`FrobeniusCycle.polyAction_X_sub_mem_gaussFiltration`](19-FrobeniusCycle.polyAction_X_sub_mem_gaussFiltration.md) | lemma | 398–432 | — | — | ⬜ | *not described yet* |
| 20 | [`FrobeniusCycle.coeff_polyAction_of_mem_parahoric`](20-FrobeniusCycle.coeff_polyAction_of_mem_parahoric.md) | lemma | 435–481 | — | — | ⬜ | *not described yet* |
| 21 | [`FrobeniusCycle.exists_coeff_ne_zero_weight_defectWeight_nonpos`](21-FrobeniusCycle.exists_coeff_ne_zero_weight_defectWeight_nonp.md) | lemma | 484–524 | — | — | ⬜ | *not described yet* |
| 22 | [`FrobeniusCycle.defectWeight_dotProduct_permStep`](22-FrobeniusCycle.defectWeight_dotProduct_permStep.md) | lemma | 527–561 | — | — | ⬜ | *not described yet* |
| 23 | [`FrobeniusCycle.exists_mem_defectCone_sum_le`](23-FrobeniusCycle.exists_mem_defectCone_sum_le.md) | lemma | 564–614 | — | — | ⬜ | *not described yet* |
| 24 | [`FrobeniusCycle.smul_add_mem_defectCone_inter_degreeSlab`](24-FrobeniusCycle.smul_add_mem_defectCone_inter_degreeSlab.md) | lemma | 617–637 | — | — | ⬜ | *not described yet* |
| 25 | [`FrobeniusCycle.div_mem_defectCone_inter_degreeSlab`](25-FrobeniusCycle.div_mem_defectCone_inter_degreeSlab.md) | lemma | 640–691 | — | — | ⬜ | *not described yet* |
| 26 | [`FrobeniusCycle.finrank_defectConditions_mul_pow_le`](26-FrobeniusCycle.finrank_defectConditions_mul_pow_le.md) | lemma | 694–776 | — | — | ⬜ | *not described yet* |
| 27 | [`FrobeniusCycle.exists_finrank_defectConditions_le_volume`](27-FrobeniusCycle.exists_finrank_defectConditions_le_volume.md) | lemma | 779–835 | — | — | ⬜ | *not described yet* |
| 28 | [`volume_sum_mem_Icc_le`](28-volume_sum_mem_Icc_le.md) | lemma | 838–886 | — | — | ⬜ | *not described yet* |
| 29 | [`volume_degreeSlab_le`](29-volume_degreeSlab_le.md) | lemma | 889–905 | — | — | ⬜ | *not described yet* |
| 30 | [`pow_div_factorial_le_card_monomials`](30-pow_div_factorial_le_card_monomials.md) | lemma | 908–914 | — | — | ⬜ | *not described yet* |
| 31 | [`FrobeniusCycle.index_mul_relIndex_le`](31-FrobeniusCycle.index_mul_relIndex_le.md) | lemma | 917–950 | — | — | ⬜ | *not described yet* |
| 32 | [`FrobeniusCycle.permStep_mem_defectCone_iff`](32-FrobeniusCycle.permStep_mem_defectCone_iff.md) | lemma | 953–965 | — | — | ⬜ | *not described yet* |
| 33 | [`FrobeniusCycle.prod_mul_volume_defectCone_inter_degreeSlab`](33-FrobeniusCycle.prod_mul_volume_defectCone_inter_degreeSlab.md) | lemma | 968–975 | — | — | ⬜ | *not described yet* |
| 34 | [`FrobeniusCycle.index_mul_finrank_defectConditions_le`](34-FrobeniusCycle.index_mul_finrank_defectConditions_le.md) | lemma | 978–1045 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Measure/IntegralOperators.lean`](../../../../Lib/General/Measure/IntegralOperators.lean/README.md) · [`src/Lib/LocalGL/Green/CuspidalFunctions.lean`](../../../../Lib/LocalGL/Green/CuspidalFunctions.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/PieriCone.lean`](../PieriCone.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/RootLemma.lean`](../RootLemma.lean/README.md)

**Used by files:** [`src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean`](../ElementaryDivisorTheorem.lean/README.md)
<!-- /frag:index -->
