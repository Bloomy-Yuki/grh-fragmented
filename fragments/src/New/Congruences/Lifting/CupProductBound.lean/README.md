<!-- frag:readme file src/New/Congruences/Lifting/CupProductBound.lean -->
# `src/New/Congruences/Lifting/CupProductBound.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1330 · **Fragments:** 46 · **Reviewed:** 0/46 · **Source:** [CupProductBound.lean](../../../../../../src/New/Congruences/Lifting/CupProductBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`KummerChart.PairingSide`](02-KummerChart.PairingSide.md) | structure | 61–70 | — | — | ⬜ | *not described yet* |
| 3 | [`KummerChart.PairingSide.extensionLattice`](03-KummerChart.PairingSide.extensionLattice.md) | abbrev | 73–90 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `KummerChart.PairingSide.trivialLattice`, `KummerChart.PairingSide.projTrivial`, `KummerChart.PairingSide.wittFst`](04-KummerChart.PairingSide.trivialLattice-and-2-more.md) | definitions | 93–114 | — | — | ⬜ | *not described yet* |
| 5 | [`KummerChart.PairingSide.tensorLattice`](05-KummerChart.PairingSide.tensorLattice.md) | abbrev | 117–126 | — | — | ⬜ | *not described yet* |
| 6 | [`Pairing.tateDualSide`](06-Pairing.tateDualSide.md) | abbrev | 129–146 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `Pairing.wittPairing`, `Pairing.IsSafe`, `Pairing.IsSafeMoveFst`, `Pairing.IsSafeMoveSnd`](07-Pairing.wittPairing-and-3-more.md) | definitions | 149–178 | — | — | ⬜ | *not described yet* |
| 8 | [`Pairing.IsSafePath`](08-Pairing.IsSafePath.md) | structure | 181–191 | — | — | ⬜ | *not described yet* |
| 9 | [`Pairing.IsScaledCupCoboundary`](09-Pairing.IsScaledCupCoboundary.md) | def | 194–200 | — | — | ⬜ | *not described yet* |
| 10 | [`wittFst_smul`](10-wittFst_smul.md) | lemma | 203–216 | — | — | ⬜ | *not described yet* |
| 11 | [`Pairing.smul_wittPairing`](11-Pairing.smul_wittPairing.md) | lemma | 219–223 | — | — | ⬜ | *not described yet* |
| 12 | [`Pairing.isCupCoboundary_of_eq_coboundary`](12-Pairing.isCupCoboundary_of_eq_coboundary.md) | lemma | 226–294 | — | — | ⬜ | *not described yet* |
| 13 | [`smul_smul_frobGroup_comm`](13-smul_smul_frobGroup_comm.md) | lemma | 297–301 | — | — | ⬜ | *not described yet* |
| 14 | [`eventually_smul_sub_mem_smallPart`](14-eventually_smul_sub_mem_smallPart.md) | lemma | 304–319 | — | — | ⬜ | *not described yet* |
| 15 | [`Pairing.phi_smul_sub_mem_smallPart`](15-Pairing.phi_smul_sub_mem_smallPart.md) | lemma | 322–367 | — | — | ⬜ | *not described yet* |
| 16 | [`Pairing.nsmul_modPairing_eq_coboundary`](16-Pairing.nsmul_modPairing_eq_coboundary.md) | lemma | 370–429 | — | — | ⬜ | *not described yet* |
| 17 | [`Pairing.IsScaledCupCoboundary.of_isSafePath`](17-Pairing.IsScaledCupCoboundary.of_isSafePath.md) | lemma | 432–502 | — | — | ⬜ | *not described yet* |
| 18 | [`PairingSide.add_add_padicValNat_factorial_le`](18-PairingSide.add_add_padicValNat_factorial_le.md) | lemma | 505–559 | — | — | ⬜ | *not described yet* |
| 19 | [`JumpLattice.tau_pow_smul_mem_ainfLattice_of_eq_chi_pow_smul`](19-JumpLattice.tau_pow_smul_mem_ainfLattice_of_eq_chi_pow_smul.md) | lemma | 562–582 | — | — | ⬜ | *not described yet* |
| 20 | [`JumpLattice.kisinModule_eq_span_of_trivial`](20-JumpLattice.kisinModule_eq_span_of_trivial.md) | lemma | 585–622 | — | — | ⬜ | *not described yet* |
| 21 | [`mul_add_pow_mem_of_mul_pow_mem`](21-mul_add_pow_mem_of_mul_pow_mem.md) | lemma | 625–635 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `constantAt`, `liftIdeal`, `KillsCokernel`](22-constantAt-and-2-more.md) | definitions | 638–664 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `mem_liftIdeal_iff`, `p_pow_mem_liftIdeal_self`, `phi_pow_smul_constantAt`](23-mem_liftIdeal_iff-and-2-more.md) | theorems | 667–690 | — | — | ⬜ | *not described yet* |
| 24 | [`mul_E_pow_mem_liftIdeal_one`](24-mul_E_pow_mem_liftIdeal_one.md) | lemma | 693–709 | — | — | ⬜ | *not described yet* |
| 25 | [`liftIdeal_le_of_p_pow_mem`](25-liftIdeal_le_of_p_pow_mem.md) | lemma | 712–726 | — | — | ⬜ | *not described yet* |
| 26 | [`killsCokernel_of_p_pow_mem_liftIdeal`](26-killsCokernel_of_p_pow_mem_liftIdeal.md) | lemma | 729–733 | — | — | ⬜ | *not described yet* |
| 27 | [`constantAt_mem_stdOrdersPart`](27-constantAt_mem_stdOrdersPart.md) | lemma | 736–746 | — | — | ⬜ | *not described yet* |
| 28 | [`phi_pow_smul_mem_liftIdeal_iff`](28-phi_pow_smul_mem_liftIdeal_iff.md) | lemma | 749–770 | — | — | ⬜ | *not described yet* |
| 29 | [`p_pow_mul_z_pow_mem_liftIdeal_iff`](29-p_pow_mul_z_pow_mem_liftIdeal_iff.md) | lemma | 773–781 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_lift_of_mem_liftIdeal`](30-exists_lift_of_mem_liftIdeal.md) | lemma | 784–816 | — | — | ⬜ | *not described yet* |
| 31 | [`smul_sub_mem_withOrders_of_stdOrders_one`](31-smul_sub_mem_withOrders_of_stdOrders_one.md) | lemma | 819–844 | — | — | ⬜ | *not described yet* |
| 32 | [`stdOrders_one_le_add`](32-stdOrders_one_le_add.md) | lemma | 847–852 | — | — | ⬜ | *not described yet* |
| 33 | [`mem_liftIdeal_of_mul_eq_mul_smul_sub`](33-mem_liftIdeal_of_mul_eq_mul_smul_sub.md) | lemma | 855–894 | — | — | ⬜ | *not described yet* |
| 34 | [`mem_liftIdeal_of_eq_zTau_mul_smul_sub`](34-mem_liftIdeal_of_eq_zTau_mul_smul_sub.md) | lemma | 897–918 | — | — | ⬜ | *not described yet* |
| 35 | [`mem_liftIdeal_of_eq_mul_smul_sub`](35-mem_liftIdeal_of_eq_mul_smul_sub.md) | lemma | 921–953 | — | — | ⬜ | *not described yet* |
| 36 | [`mem_liftIdeal_zero_of_mem_liftIdeal_one_letterFrob`](36-mem_liftIdeal_zero_of_mem_liftIdeal_one_letterFrob.md) | lemma | 956–994 | — | — | ⬜ | *not described yet* |
| 37 | [`mem_liftIdeal_of_mul_E_pow`](37-mem_liftIdeal_of_mul_E_pow.md) | lemma | 997–1054 | — | — | ⬜ | *not described yet* |
| 38 | [`p_pow_mul_z_pow_pred_mem_liftIdeal`](38-p_pow_mul_z_pow_pred_mem_liftIdeal.md) | lemma | 1057–1089 | — | — | ⬜ | *not described yet* |
| 39 | [`p_pow_mul_z_pow_mem_liftIdeal_of_le`](39-p_pow_mul_z_pow_mem_liftIdeal_of_le.md) | lemma | 1092–1109 | — | — | ⬜ | *not described yet* |
| 40 | [`p_pow_mul_z_pow_div_mem_liftIdeal`](40-p_pow_mul_z_pow_div_mem_liftIdeal.md) | lemma | 1112–1133 | — | — | ⬜ | *not described yet* |
| 41 | [`exists_forall_z_pow_mem_liftIdeal`](41-exists_forall_z_pow_mem_liftIdeal.md) | lemma | 1136–1162 | — | — | ⬜ | *not described yet* |
| 42 | [`exists_z_pow_mem_liftIdeal`](42-exists_z_pow_mem_liftIdeal.md) | lemma | 1165–1197 | — | — | ⬜ | *not described yet* |
| 43 | [`killsCokernel_zero_zero_of_small_jumps`](43-killsCokernel_zero_zero_of_small_jumps.md) | lemma | 1200–1214 | — | — | ⬜ | *not described yet* |
| 44 | [`killsCokernel_of_isUnramified`](44-killsCokernel_of_isUnramified.md) | lemma | 1217–1262 | — | — | ⬜ | *not described yet* |
| 45 | [`exists_p_pow_mul_z_pow_mem_liftIdeal_and_le`](45-exists_p_pow_mul_z_pow_mem_liftIdeal_and_le.md) | lemma | 1265–1292 | — | — | ⬜ | *not described yet* |
| 46 | [`killsCokernel_zero_of_jumps_le`](46-killsCokernel_zero_of_jumps_le.md) | lemma | 1295–1330 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Congruences/Lifting/HodgeExpansion.lean`](../HodgeExpansion.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/SidePoints.lean`](../SidePoints.lean/README.md) · [`src/New/Congruences/Lifting/TameCharts.lean`](../TameCharts.lean/README.md)
<!-- /frag:index -->
