<!-- frag:readme file src/New/Congruences/Lifting/CutExponentBounds.lean -->
# `src/New/Congruences/Lifting/CutExponentBounds.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1112 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [CutExponentBounds.lean](../../../../../../src/New/Congruences/Lifting/CutExponentBounds.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–74 | — | — | ⬜ | *not described yet* |
| 2 | [`Letter.IsNearestCut`](02-Letter.IsNearestCut.md) | structure | 77–84 | — | — | ⬜ | *not described yet* |
| 3 | [`Letter.HasSignBefore`](03-Letter.HasSignBefore.md) | def | 87–91 | — | — | ⬜ | *not described yet* |
| 4 | [`Letter.IsLongGap`](04-Letter.IsLongGap.md) | structure | 94–115 | — | — | ⬜ | *not described yet* |
| 5 | [`Letter.HasThinSuccessors`](05-Letter.HasThinSuccessors.md) | def | 118–120 | — | — | ⬜ | *not described yet* |
| 6 | [`Letter.hasThinSuccessors_stepBack_add`](06-Letter.hasThinSuccessors_stepBack_add.md) | lemma | 123–140 | — | — | ⬜ | *not described yet* |
| 7 | [`Letter.IsKillingCut`](07-Letter.IsKillingCut.md) | inductive | 143–150 | — | — | ⬜ | *not described yet* |
| 8 | [`CutSizes`](08-CutSizes.md) | structure | 153–173 | — | — | ⬜ | *not described yet* |
| 9 | [`Letter.IsKillingCut.shift_eq_zero_or_lt`](09-Letter.IsKillingCut.shift_eq_zero_or_lt.md) | lemma | 176–181 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `cutOrders`, `longGapDepth`, `Letter.windowSteps`](10-cutOrders-and-2-more.md) | definitions | 184–204 | — | — | ⬜ | *not described yet* |
| 11 | [`CutSizes.sum_cost_windowSteps_le`](11-CutSizes.sum_cost_windowSteps_le.md) | lemma | 207–247 | — | — | ⬜ | *not described yet* |
| 12 | [`_root_.New.Lift.FitsWindows.le_add`](12-_root_.New.Lift.FitsWindows.le_add.md) | lemma | 250–254 | — | — | ⬜ | *not described yet* |
| 13 | [`killsCokernel_zero_of_next_le`](13-killsCokernel_zero_of_next_le.md) | lemma | 257–297 | — | — | ⬜ | *not described yet* |
| 14 | [`killsCokernel_of_isKillingCut`](14-killsCokernel_of_isKillingCut.md) | lemma | 300–317 | — | — | ⬜ | *not described yet* |
| 15 | [`pointsOver_nonempty_of_sum_cost_le`](15-pointsOver_nonempty_of_sum_cost_le.md) | lemma | 320–337 | — | — | ⬜ | *not described yet* |
| 16 | [`pointsOver_cutOrders_nonempty`](16-pointsOver_cutOrders_nonempty.md) | lemma | 340–366 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_pointsOver_plainDepth_of_cutOrders`](17-mem_pointsOver_plainDepth_of_cutOrders.md) | lemma | 369–393 | — | — | ⬜ | *not described yet* |
| 18 | [`pointsOver_longGapDepth_nonempty`](18-pointsOver_longGapDepth_nonempty.md) | lemma | 396–463 | — | — | ⬜ | *not described yet* |
| 19 | [`ruleBound_le_inf_add_longGapDepth`](19-ruleBound_le_inf_add_longGapDepth.md) | lemma | 466–479 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_mem_pointsOver_ruleBound_le_of_isLongGap`](20-exists_mem_pointsOver_ruleBound_le_of_isLongGap.md) | lemma | 482–518 | — | — | ⬜ | *not described yet* |
| 21 | [`SidePairing.exists_stop_of_isLongGap`](21-SidePairing.exists_stop_of_isLongGap.md) | lemma | 521–565 | — | — | ⬜ | *not described yet* |
| 22 | [`SidePairing.exists_stop_of_hasSignBefore`](22-SidePairing.exists_stop_of_hasSignBefore.md) | lemma | 568–602 | — | — | ⬜ | *not described yet* |
| 23 | [`SidePairing.jumps_le_of_fitsWindows`](23-SidePairing.jumps_le_of_fitsWindows.md) | lemma | 605–627 | — | — | ⬜ | *not described yet* |
| 24 | [`SidePairing.isScaledCupCoboundary_of_cut_windows`](24-SidePairing.isScaledCupCoboundary_of_cut_windows.md) | lemma | 630–697 | — | — | ⬜ | *not described yet* |
| 25 | [`_root_.New.Lift.KummerChart.cutSizes_zero_shift`](25-_root_.New.Lift.KummerChart.cutSizes_zero_shift.md) | lemma | 700–728 | — | — | ⬜ | *not described yet* |
| 26 | [`_root_.New.Lift.KummerChart.IsUnramified.eight_mul_e_le_sq`](26-_root_.New.Lift.KummerChart.IsUnramified.eight_mul_e_le_sq.md) | lemma | 731–735 | — | — | ⬜ | *not described yet* |
| 27 | [`_root_.New.Lift.KummerChart.Letter.hasSignBefore_or_isLongGap`](27-_root_.New.Lift.KummerChart.Letter.hasSignBefore_or_isLongGa.md) | lemma | 738–793 | — | — | ⬜ | *not described yet* |
| 28 | [`_root_.New.Lift.KummerChart.Letter.exists_hasThinSuccessors_stepBack`](28-_root_.New.Lift.KummerChart.Letter.exists_hasThinSuccessors_.md) | lemma | 796–814 | — | — | ⬜ | *not described yet* |
| 29 | [`_root_.New.Lift.KummerChart.Letter.IsNearestCut.eq_zero_or_add_eq_of_hasThinSuccessors`](29-_root_.New.Lift.KummerChart.Letter.IsNearestCut.eq_zero_or_a.md) | lemma | 817–838 | — | — | ⬜ | *not described yet* |
| 30 | [`SidePairing.isScaledCupCoboundary_sparse_thick`](30-SidePairing.isScaledCupCoboundary_sparse_thick.md) | lemma | 841–898 | — | — | ⬜ | *not described yet* |
| 31 | [`_root_.New.Lift.KummerChart.cutSizes_of_isUnramified`](31-_root_.New.Lift.KummerChart.cutSizes_of_isUnramified.md) | lemma | 901–945 | — | — | ⬜ | *not described yet* |
| 32 | [`_root_.New.Lift.KummerChart.Letter.isLongGap_two_zero`](32-_root_.New.Lift.KummerChart.Letter.isLongGap_two_zero.md) | lemma | 948–977 | — | — | ⬜ | *not described yet* |
| 33 | [`_root_.New.Lift.KummerChart.Letter.letterFrob_stepBack_succ`](33-_root_.New.Lift.KummerChart.Letter.letterFrob_stepBack_succ.md) | lemma | 980–983 | — | — | ⬜ | *not described yet* |
| 34 | [`_root_.New.Lift.KummerChart.Letter.cut_stepBack_one_or_two`](34-_root_.New.Lift.KummerChart.Letter.cut_stepBack_one_or_two.md) | lemma | 986–995 | — | — | ⬜ | *not described yet* |
| 35 | [`_root_.New.Lift.KummerChart.Letter.IsNearestCut.hasSignBefore_or_isLongGap_of_two_sizes`](35-_root_.New.Lift.KummerChart.Letter.IsNearestCut.hasSignBefor.md) | lemma | 998–1041 | — | — | ⬜ | *not described yet* |
| 36 | [`SidePairing.isScaledCupCoboundary_any_pattern`](36-SidePairing.isScaledCupCoboundary_any_pattern.md) | lemma | 1044–1112 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Congruences/Lifting/LongGap.lean`](../LongGap.lean/README.md) · [`src/New/Congruences/Lifting/SafeMoves.lean`](../SafeMoves.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/CupOrthogonalityBounds.lean`](../CupOrthogonalityBounds.lean/README.md)
<!-- /frag:index -->
