<!-- frag:readme file src/New/Congruences/Lifting/SafeMoves.lean -->
# `src/New/Congruences/Lifting/SafeMoves.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 882 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [SafeMoves.lean](../../../../../../src/New/Congruences/Lifting/SafeMoves.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`wittPairing_constantAt_and_extensionForm`](02-wittPairing_constantAt_and_extensionForm.md) | lemma | 73–88 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `antitone_shiftedOrders`, `z_mem_wittOfMaxIdeal`](03-antitone_shiftedOrders-and-1-more.md) | theorems | 91–106 | — | — | ⬜ | *not described yet* |
| 4 | [`z_smul_map_mem_smallPart`](04-z_smul_map_mem_smallPart.md) | lemma | 109–119 | — | — | ⬜ | *not described yet* |
| 5 | [`SidePairing.isSafe_of_orders`](05-SidePairing.isSafe_of_orders.md) | lemma | 122–178 | — | — | ⬜ | *not described yet* |
| 6 | [`SidePairing.isSafeMoveFst_of_orders`](06-SidePairing.isSafeMoveFst_of_orders.md) | lemma | 181–201 | — | — | ⬜ | *not described yet* |
| 7 | [`SidePairing.isSafeMoveSnd_of_orders`](07-SidePairing.isSafeMoveSnd_of_orders.md) | lemma | 204–230 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_letterPart_of_mem_pointsOver`](08-mem_letterPart_of_mem_pointsOver.md) | lemma | 233–236 | — | — | ⬜ | *not described yet* |
| 9 | [`eq_ite_add_one_of_isLeast_cut`](09-eq_ite_add_one_of_isLeast_cut.md) | lemma | 239–258 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `liesOver_of_mem_pointsOver`, `liesOver_phi_pow_smul`, `projTrivial_sum_of_liesOver`](10-liesOver_of_mem_pointsOver-and-2-more.md) | theorems | 262–283 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_pointsOver_of_le`](11-mem_pointsOver_of_le.md) | lemma | 286–295 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_pointsOver_of_exponent_le`](12-mem_pointsOver_of_exponent_le.md) | lemma | 298–304 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_pointsOver_raisedOrdersAtZero_of_gap`](13-mem_pointsOver_raisedOrdersAtZero_of_gap.md) | lemma | 307–325 | — | — | ⬜ | *not described yet* |
| 14 | [`mem_stopPoints_of_le`](14-mem_stopPoints_of_le.md) | lemma | 328–337 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `mem_stopPoints_of_mem_pointsOver`, `shiftedOrders_raisedOrdersAtZero_add_ruleBound`, `raisedOrdersAtZero_mono`, `antitone_raisedOrdersAtZero`](15-mem_stopPoints_of_mem_pointsOver-and-3-more.md) | theorems | 340–365 | — | — | ⬜ | *not described yet* |
| 16 | [`SidePairing.isSafeMoveFst_of_killsCokernel`](16-SidePairing.isSafeMoveFst_of_killsCokernel.md) | lemma | 368–386 | — | — | ⬜ | *not described yet* |
| 17 | [`SidePairing.isSafeMoveSnd_of_killsCokernel`](17-SidePairing.isSafeMoveSnd_of_killsCokernel.md) | lemma | 389–409 | — | — | ⬜ | *not described yet* |
| 18 | [`ruleBound_le_inf_add_shiftedOrders`](18-ruleBound_le_inf_add_shiftedOrders.md) | lemma | 412–423 | — | — | ⬜ | *not described yet* |
| 19 | [`ruleBound_zero_le_inf_add_standardDepth`](19-ruleBound_zero_le_inf_add_standardDepth.md) | lemma | 426–433 | — | — | ⬜ | *not described yet* |
| 20 | [`SidePairing.exists_isSafePath_of_stop`](20-SidePairing.exists_isSafePath_of_stop.md) | lemma | 436–483 | — | — | ⬜ | *not described yet* |
| 21 | [`SidePairing.isSafeMoveSnd_cocycle`](21-SidePairing.isSafeMoveSnd_cocycle.md) | lemma | 486–510 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `isSafePath_refl`, `smul_sub_mem_letterPart`](22-isSafePath_refl-and-1-more.md) | theorems | 513–521 | — | — | ⬜ | *not described yet* |
| 23 | [`isSafeMoveFst_sum`](23-isSafeMoveFst_sum.md) | lemma | 524–534 | — | — | ⬜ | *not described yet* |
| 24 | [`isSafeMoveSnd_sum`](24-isSafeMoveSnd_sum.md) | lemma | 537–550 | — | — | ⬜ | *not described yet* |
| 25 | [`SidePairing.isScaledCupCoboundary_of_isSafePath`](25-SidePairing.isScaledCupCoboundary_of_isSafePath.md) | lemma | 553–598 | — | — | ⬜ | *not described yet* |
| 26 | [`SidePairing.isScaledCupCoboundary_of_stops`](26-SidePairing.isScaledCupCoboundary_of_stops.md) | lemma | 601–680 | — | — | ⬜ | *not described yet* |
| 27 | [`SidePairing.isScaledCupCoboundary_of_stops_at_all_letters`](27-SidePairing.isScaledCupCoboundary_of_stops_at_all_letters.md) | lemma | 683–705 | — | — | ⬜ | *not described yet* |
| 28 | [`forall_mem_U_stepBack_of_lt_one`](28-forall_mem_U_stepBack_of_lt_one.md) | lemma | 708–712 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_stopPoints_of_down`](29-mem_stopPoints_of_down.md) | lemma | 715–733 | — | — | ⬜ | *not described yet* |
| 30 | [`ruleBound_zero_le_inf_add_plainDepth`](30-ruleBound_zero_le_inf_add_plainDepth.md) | lemma | 736–745 | — | — | ⬜ | *not described yet* |
| 31 | [`SidePairing.isSafeMoveFst_of_neg_le_jumps`](31-SidePairing.isSafeMoveFst_of_neg_le_jumps.md) | lemma | 748–769 | — | — | ⬜ | *not described yet* |
| 32 | [`SidePairing.isSafeMoveSnd_of_up`](32-SidePairing.isSafeMoveSnd_of_up.md) | lemma | 772–793 | — | — | ⬜ | *not described yet* |
| 33 | [`mem_standardPoints_of_plainDepth`](33-mem_standardPoints_of_plainDepth.md) | lemma | 796–801 | — | — | ⬜ | *not described yet* |
| 34 | [`SidePairing.exists_mem_stopPoints_isSafeMoveSnd`](34-SidePairing.exists_mem_stopPoints_isSafeMoveSnd.md) | lemma | 804–821 | — | — | ⬜ | *not described yet* |
| 35 | [`SidePairing.exists_mem_stopPoints_isSafeMoveFst`](35-SidePairing.exists_mem_stopPoints_isSafeMoveFst.md) | lemma | 824–840 | — | — | ⬜ | *not described yet* |
| 36 | [`low_or_far_of_fitsWindows`](36-low_or_far_of_fitsWindows.md) | lemma | 843–848 | — | — | ⬜ | *not described yet* |
| 37 | [`jump_le_of_fitsWindows`](37-jump_le_of_fitsWindows.md) | lemma | 851–862 | — | — | ⬜ | *not described yet* |
| 38 | [`neg_le_jump_of_fitsWindows`](38-neg_le_jump_of_fitsWindows.md) | lemma | 865–882 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Congruences/Lifting/SidePoints.lean`](../SidePoints.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/CutExponentBounds.lean`](../CutExponentBounds.lean/README.md) · [`src/New/Congruences/Lifting/DeepPoints.lean`](../DeepPoints.lean/README.md)
<!-- /frag:index -->
