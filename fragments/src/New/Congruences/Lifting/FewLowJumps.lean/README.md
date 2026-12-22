<!-- frag:readme file src/New/Congruences/Lifting/FewLowJumps.lean -->
# `src/New/Congruences/Lifting/FewLowJumps.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1081 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [FewLowJumps.lean](../../../../../../src/New/Congruences/Lifting/FewLowJumps.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `deepConstants`, `negativeWindowDepth`, `fewLowJumpsDepth`](02-deepConstants-and-2-more.md) | definitions | 68–90 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `mem_locKisinPart_kerWithOrders_iff`, `mem_deepElements_iff_mem_range_and_invariantsMod`, `natCast_dvd_frobE_zero_pow_sub_frobE`](03-mem_locKisinPart_kerWithOrders_iff-and-2-more.md) | theorems | 93–121 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_isOperatorOfCost_zero_mem_deepElements`](04-exists_isOperatorOfCost_zero_mem_deepElements.md) | lemma | 124–145 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_sub_mem_deepElements_of_smul_sub_mem`](05-exists_sub_mem_deepElements_of_smul_sub_mem.md) | lemma | 148–218 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_isOperatorOfCost_mem_deepElements_raiseOrder`](06-exists_isOperatorOfCost_mem_deepElements_raiseOrder.md) | lemma | 221–232 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_sum_smul_sub_mem_deepElements`](07-exists_sum_smul_sub_mem_deepElements.md) | lemma | 235–279 | — | — | ⬜ | *not described yet* |
| 8 | [`relLength_deepConstants_raiseOrder_le`](08-relLength_deepConstants_raiseOrder_le.md) | lemma | 282–325 | — | — | ⬜ | *not described yet* |
| 9 | [`sigma_Ico_raiseOrder`](09-sigma_Ico_raiseOrder.md) | lemma | 328–334 | — | — | ⬜ | *not described yet* |
| 10 | [`relLength_deepConstants_le_sum_cost`](10-relLength_deepConstants_le_sum_cost.md) | lemma | 337–391 | — | — | ⬜ | *not described yet* |
| 11 | [`relLength_deepConstants_le`](11-relLength_deepConstants_le.md) | lemma | 394–429 | — | — | ⬜ | *not described yet* |
| 12 | [`pointsOver_raisedOrdersAtZero_nonempty`](12-pointsOver_raisedOrdersAtZero_nonempty.md) | lemma | 432–454 | — | — | ⬜ | *not described yet* |
| 13 | [`pointsOver_raisedOrdersAtZero_nonempty_of_fitsWindows`](13-pointsOver_raisedOrdersAtZero_nonempty_of_fitsWindows.md) | lemma | 457–478 | — | — | ⬜ | *not described yet* |
| 14 | [`pow_smul_constantAt_mem_deepConstants`](14-pow_smul_constantAt_mem_deepConstants.md) | lemma | 481–509 | — | — | ⬜ | *not described yet* |
| 15 | [`relLength_deepConstants_add_one_le`](15-relLength_deepConstants_add_one_le.md) | lemma | 512–558 | — | — | ⬜ | *not described yet* |
| 16 | [`relLength_constantAt_range_deepConstants_le`](16-relLength_constantAt_range_deepConstants_le.md) | lemma | 561–605 | — | — | ⬜ | *not described yet* |
| 17 | [`sum_cost_zero_eq_padicValNat_factorial`](17-sum_cost_zero_eq_padicValNat_factorial.md) | lemma | 608–620 | — | — | ⬜ | *not described yet* |
| 18 | [`sum_cost_zero_le`](18-sum_cost_zero_le.md) | lemma | 623–629 | — | — | ⬜ | *not described yet* |
| 19 | [`sum_cost_zero_Ico_multiple_le`](19-sum_cost_zero_Ico_multiple_le.md) | lemma | 632–658 | — | — | ⬜ | *not described yet* |
| 20 | [`sum_cost_one_Ico_negativeWindowDepth_le`](20-sum_cost_one_Ico_negativeWindowDepth_le.md) | lemma | 661–682 | — | — | ⬜ | *not described yet* |
| 21 | [`relLength_deepConstants_negativeWindowDepth_le`](21-relLength_deepConstants_negativeWindowDepth_le.md) | lemma | 685–766 | — | — | ⬜ | *not described yet* |
| 22 | [`relLength_constantAt_deepConstants_le`](22-relLength_constantAt_deepConstants_le.md) | lemma | 769–798 | — | — | ⬜ | *not described yet* |
| 23 | [`tateDualSide_jump_near`](23-tateDualSide_jump_near.md) | lemma | 801–816 | — | — | ⬜ | *not described yet* |
| 24 | [`tateDualSide_jump_le`](24-tateDualSide_jump_le.md) | lemma | 819–829 | — | — | ⬜ | *not described yet* |
| 25 | [`improvedOrders_add_negativeWindowDepth_one_pos`](25-improvedOrders_add_negativeWindowDepth_one_pos.md) | lemma | 832–867 | — | — | ⬜ | *not described yet* |
| 26 | [`isSafeMoveFst_of_negativeWindowDepth`](26-isSafeMoveFst_of_negativeWindowDepth.md) | lemma | 870–935 | — | — | ⬜ | *not described yet* |
| 27 | [`relLength_iInf_comap_deepConstants_le`](27-relLength_iInf_comap_deepConstants_le.md) | lemma | 938–972 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_relLength_le_and_isScaledCupCoboundary`](28-exists_relLength_le_and_isScaledCupCoboundary.md) | lemma | 975–1081 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Congruences/Lifting/DeepPoints.lean`](../DeepPoints.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/CupOrthogonalityBounds.lean`](../CupOrthogonalityBounds.lean/README.md)
<!-- /frag:index -->
