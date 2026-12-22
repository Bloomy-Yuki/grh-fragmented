<!-- frag:readme file src/New/Congruences/Lifting/HodgeExpansion.lean -->
# `src/New/Congruences/Lifting/HodgeExpansion.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 825 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [HodgeExpansion.lean](../../../../../../src/New/Congruences/Lifting/HodgeExpansion.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–74 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `wittPairing`, `IsEquivariantPairing`](02-wittPairing-and-1-more.md) | definitions | 77–88 | — | — | ⬜ | *not described yet* |
| 3 | [`wittPairing_letterProj_left`](03-wittPairing_letterProj_left.md) | lemma | 91–100 | — | — | ⬜ | *not described yet* |
| 4 | [`wittPairing_mem_saturateBy`](04-wittPairing_mem_saturateBy.md) | lemma | 103–113 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `shiftedOrders`, `ShiftsHodgeFil`, `RespectsGaloisAction`](05-shiftedOrders-and-2-more.md) | definitions | 116–135 | — | — | ⬜ | *not described yet* |
| 6 | [`apply_mem_hodgeFil_of_forall_formsOfType`](06-apply_mem_hodgeFil_of_forall_formsOfType.md) | lemma | 138–195 | — | — | ⬜ | *not described yet* |
| 7 | [`valueAt_coordRetract_sub_mem_hodgeFil`](07-valueAt_coordRetract_sub_mem_hodgeFil.md) | lemma | 198–223 | — | — | ⬜ | *not described yet* |
| 8 | [`valueAt_coordRetract_mem_hodgeFil`](08-valueAt_coordRetract_mem_hodgeFil.md) | lemma | 226–230 | — | — | ⬜ | *not described yet* |
| 9 | [`coordRetract_mem_withOrders`](09-coordRetract_mem_withOrders.md) | lemma | 233–243 | — | — | ⬜ | *not described yet* |
| 10 | [`apply_phi_pow_succ_smul_mem_hodgeFil_zero`](10-apply_phi_pow_succ_smul_mem_hodgeFil_zero.md) | lemma | 246–261 | — | — | ⬜ | *not described yet* |
| 11 | [`phi_pow_smul_mem_withOrders`](11-phi_pow_smul_mem_withOrders.md) | lemma | 264–280 | — | — | ⬜ | *not described yet* |
| 12 | [`smul_mem_ainfLattice_of_frobE_smul_mem`](12-smul_mem_ainfLattice_of_frobE_smul_mem.md) | lemma | 283–325 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_saturateBy_powers_of_mem_withOrders`](13-mem_saturateBy_powers_of_mem_withOrders.md) | lemma | 328–347 | — | — | ⬜ | *not described yet* |
| 14 | [`mem_withOrders_stdOrders_iff`](14-mem_withOrders_stdOrders_iff.md) | lemma | 350–398 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_stdOrdersPart_iff`](15-mem_stdOrdersPart_iff.md) | lemma | 401–412 | — | — | ⬜ | *not described yet* |
| 16 | [`prod_frobEUnit_zpow_smul_mem_withOrders_stdOrders_add_iff`](16-prod_frobEUnit_zpow_smul_mem_withOrders_stdOrders_add_iff.md) | lemma | 415–423 | — | — | ⬜ | *not described yet* |
| 17 | [`prod_frobEUnit_zpow_smul_mem_kisinLoc_and_withOrders_iff`](17-prod_frobEUnit_zpow_smul_mem_kisinLoc_and_withOrders_iff.md) | lemma | 426–442 | — | — | ⬜ | *not described yet* |
| 18 | [`letterProj_mem_withOrders`](18-letterProj_mem_withOrders.md) | lemma | 445–456 | — | — | ⬜ | *not described yet* |
| 19 | [`letterProj_mem_stdOrdersPart`](19-letterProj_mem_stdOrdersPart.md) | lemma | 459–469 | — | — | ⬜ | *not described yet* |
| 20 | [`frobEUnit_pow_smul_mem_frobKisinAinf_one`](20-frobEUnit_pow_smul_mem_frobKisinAinf_one.md) | lemma | 472–492 | — | — | ⬜ | *not described yet* |
| 21 | [`apply_smul_wittPairing_mem_hodgeFil`](21-apply_smul_wittPairing_mem_hodgeFil.md) | lemma | 495–539 | — | — | ⬜ | *not described yet* |
| 22 | [`wittPairing_mem_ainfLattice`](22-wittPairing_mem_ainfLattice.md) | lemma | 542–549 | — | — | ⬜ | *not described yet* |
| 23 | [`wittPairing_mem_kisinAinf`](23-wittPairing_mem_kisinAinf.md) | lemma | 552–569 | — | — | ⬜ | *not described yet* |
| 24 | [`wittPairing_mem_withOrders`](24-wittPairing_mem_withOrders.md) | lemma | 572–610 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `raiseOrder`, `raiseOrdersAt`](25-raiseOrder-and-1-more.md) | definitions | 613–636 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_thetaBdR_sub_sum_smul_eq_zero`](26-exists_thetaBdR_sub_sum_smul_eq_zero.md) | lemma | 639–663 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_sub_sum_smul_mem_withOrders_raiseOrder`](27-exists_sub_sum_smul_mem_withOrders_raiseOrder.md) | lemma | 666–714 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_eq_one_and_sum_smul_eq_zero`](28-exists_eq_one_and_sum_smul_eq_zero.md) | lemma | 717–738 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_sub_smul_one_eq_E_mul`](29-exists_sub_smul_one_eq_E_mul.md) | lemma | 741–748 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_sum_smul_mem_locKisinPart_sup`](30-exists_sum_smul_mem_locKisinPart_sup.md) | lemma | 751–825 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/MatrixNormBounds.lean`](../../../../Lib/General/LinearAlgebra/MatrixNormBounds.lean/README.md) · [`src/New/Congruences/Lifting/ExponentLattices.lean`](../ExponentLattices.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/CupProductBound.lean`](../CupProductBound.lean/README.md)
<!-- /frag:index -->
