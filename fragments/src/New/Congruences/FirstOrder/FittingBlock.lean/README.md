<!-- frag:readme file src/New/Congruences/FirstOrder/FittingBlock.lean -->
# `src/New/Congruences/FirstOrder/FittingBlock.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 808 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [FittingBlock.lean](../../../../../../src/New/Congruences/FirstOrder/FittingBlock.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–40 | — | — | ⬜ | *not described yet* |
| 2 | [`HasTriangleCost`](02-HasTriangleCost.md) | def | 43–59 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_mem_fittingIdeal_addVal_constantCoeff_le`](03-exists_mem_fittingIdeal_addVal_constantCoeff_le.md) | lemma | 62–105 | — | — | ⬜ | *not described yet* |
| 4 | [`smul_X_smul_mem_of_forall_form`](04-smul_X_smul_mem_of_forall_form.md) | lemma | 108–129 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_mul_prod_X_mem_fittingIdeal`](05-exists_mul_prod_X_mem_fittingIdeal.md) | lemma | 132–221 | — | — | ⬜ | *not described yet* |
| 6 | [`IsTraceIdeal`](06-IsTraceIdeal.md) | structure | 224–262 | — | — | ⬜ | *not described yet* |
| 7 | [`ribetCocyclesVanishingOn`](07-ribetCocyclesVanishingOn.md) | def | 265–272 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_ribetCocyclesVanishingOn`](08-mem_ribetCocyclesVanishingOn.md) | lemma | 275–283 | — | — | ⬜ | *not described yet* |
| 9 | [`rankOneRep`](09-rankOneRep.md) | abbrev | 286–288 | — | — | ⬜ | *not described yet* |
| 10 | [`IsCharacterCocycle`](10-IsCharacterCocycle.md) | def | 291–301 | — | — | ⬜ | *not described yet* |
| 11 | [`IsDetectedBy`](11-IsDetectedBy.md) | def | 304–308 | — | — | ⬜ | *not described yet* |
| 12 | [`IsCommonRibetElement`](12-IsCommonRibetElement.md) | def | 311–328 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_common_unit_row`](13-exists_common_unit_row.md) | lemma | 331–363 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_rows_det_eq_pow_mul_det`](14-exists_rows_det_eq_pow_mul_det.md) | lemma | 366–410 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_relations_det_eq_pow_mul_det`](15-exists_relations_det_eq_pow_mul_det.md) | lemma | 413–470 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_forall_eq_one_and_forall_eq_zero`](16-exists_forall_eq_one_and_forall_eq_zero.md) | lemma | 473–488 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_apply_eq_ite_of_prod_dvd`](17-exists_apply_eq_ite_of_prod_dvd.md) | lemma | 491–508 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_sum_mul_det_of_mem_fittingIdeal_map`](18-exists_sum_mul_det_of_mem_fittingIdeal_map.md) | lemma | 511–530 | — | — | ⬜ | *not described yet* |
| 19 | [`nonDivisorIdeal`](19-nonDivisorIdeal.md) | abbrev | 533–536 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_nonDivisorIdeal`](20-mem_nonDivisorIdeal.md) | lemma | 539–543 | — | — | ⬜ | *not described yet* |
| 21 | [`X_mem_colon_nonDivisorIdeal`](21-X_mem_colon_nonDivisorIdeal.md) | lemma | 546–563 | — | — | ⬜ | *not described yet* |
| 22 | [`coeff_mul_prod_of_mem_colon`](22-coeff_mul_prod_of_mem_colon.md) | lemma | 566–599 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_mem_span_add_mul_eq_add_mul`](23-exists_mem_span_add_mul_eq_add_mul.md) | lemma | 602–645 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_block_rows`](24-exists_block_rows.md) | lemma | 648–706 | — | — | ⬜ | *not described yet* |
| 25 | [`isCharacterCocycle_of_mem_formsMod`](25-isCharacterCocycle_of_mem_formsMod.md) | lemma | 709–740 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_unit_row`](26-exists_unit_row.md) | lemma | 743–781 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_row_apply_eq_zero`](27-exists_row_apply_eq_zero.md) | lemma | 784–808 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/BlockFittingBound.lean`](../../../../Lib/General/Algebra/BlockFittingBound.lean/README.md) · [`src/New/Congruences/LocalLoss/Basic.lean`](../../LocalLoss/Basic.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/AuxiliaryPrimeTie.lean`](../AuxiliaryPrimeTie.lean/README.md) · [`src/New/Congruences/FirstOrder/RibetMatrices.lean`](../RibetMatrices.lean/README.md) · [`src/New/Congruences/FirstOrder/TateTwistCocycles.lean`](../TateTwistCocycles.lean/README.md)
<!-- /frag:index -->
