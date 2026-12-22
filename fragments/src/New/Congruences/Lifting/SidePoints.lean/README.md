<!-- frag:readme file src/New/Congruences/Lifting/SidePoints.lean -->
# `src/New/Congruences/Lifting/SidePoints.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 921 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [SidePoints.lean](../../../../../../src/New/Congruences/Lifting/SidePoints.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `FitsWindows`, `raisedOrdersAtZero`, `twoWindows`](02-FitsWindows-and-2-more.md) | definitions | 49–64 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_twoWindows`](03-mem_twoWindows.md) | lemma | 67–68 | — | — | ⬜ | *not described yet* |
| 4 | [`NoMultipleNear`](04-NoMultipleNear.md) | def | 71–74 | — | — | ⬜ | *not described yet* |
| 5 | [`NoMultipleNear.eq_zero_of_dvd`](05-NoMultipleNear.eq_zero_of_dvd.md) | lemma | 77–82 | — | — | ⬜ | *not described yet* |
| 6 | [`card_filter_dvd_Icc_le`](06-card_filter_dvd_Icc_le.md) | lemma | 85–104 | — | — | ⬜ | *not described yet* |
| 7 | [`sum_padicValInt_Icc_le`](07-sum_padicValInt_Icc_le.md) | lemma | 107–138 | — | — | ⬜ | *not described yet* |
| 8 | [`sum_twoWindows_le`](08-sum_twoWindows_le.md) | lemma | 141–159 | — | — | ⬜ | *not described yet* |
| 9 | [`tateLattice`](09-tateLattice.md) | abbrev | 162–194 | — | — | ⬜ | *not described yet* |
| 10 | [`JumpLattice.mem_withOrders_raisedOrdersAtZero_of_gap`](10-JumpLattice.mem_withOrders_raisedOrdersAtZero_of_gap.md) | lemma | 197–216 | — | — | ⬜ | *not described yet* |
| 11 | [`stepBack_zero`](11-stepBack_zero.md) | lemma | 219–223 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `inclKer`, `localizedProjTrivial`, `deepElements`, `kerWithOrders`, `IsOperatorOfCost`, `SidePairing`, `pointsOver`, `standardDepth`, `plainDepth`, `stopOrders`](12-inclKer-and-9-more.md) | definitions | 226–303 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `ruleBound`, `standardPoints`, `stopPoints`](13-ruleBound-and-2-more.md) | definitions | 306–323 | — | — | ⬜ | *not described yet* |
| 14 | [`LiesOver`](14-LiesOver.md) | structure | 326–334 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `wittFst_inclKer`, `wittPairing_wittFst_mulZeta`, `isUnit_letterTeich_sub`](15-wittFst_inclKer-and-2-more.md) | theorems | 337–369 | — | — | ⬜ | *not described yet* |
| 16 | [`wittPairing_wittFst_eq_zero_of_ne`](16-wittPairing_wittFst_eq_zero_of_ne.md) | lemma | 372–382 | — | — | ⬜ | *not described yet* |
| 17 | [`isSafe_sum`](17-isSafe_sum.md) | lemma | 385–406 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_mem_form_cocycle_eq_coboundary`](18-exists_mem_form_cocycle_eq_coboundary.md) | lemma | 409–442 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_linearMap_form_cocycle_eq_coboundary`](19-exists_linearMap_form_cocycle_eq_coboundary.md) | lemma | 445–467 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_extend_form`](20-exists_extend_form.md) | lemma | 470–495 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `IsOperatorOfCost.apply_mem_of_kerWithOrders_le`, `locKisinPart_kerWithOrders_le_deepElements`, `IsOperatorOfCost.mem_deepElements`](21-IsOperatorOfCost.apply_mem_of_kerWithOrders_le-and-2-more.md) | theorems | 498–522 | — | — | ⬜ | *not described yet* |
| 22 | [`IsOperatorOfCost.comp`](22-IsOperatorOfCost.comp.md) | lemma | 525–535 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_kisinLocAinf_of_inclKer`](23-mem_kisinLocAinf_of_inclKer.md) | lemma | 538–560 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_letterPart_of_inclKer`](24-mem_letterPart_of_inclKer.md) | lemma | 563–567 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_withOrders_of_inclKer`](25-mem_withOrders_of_inclKer.md) | lemma | 570–595 | — | — | ⬜ | *not described yet* |
| 26 | [`mem_kisinLoc_of_inclKer`](26-mem_kisinLoc_of_inclKer.md) | lemma | 598–611 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_inclKer_eq_of_kerWithOrders`](27-exists_inclKer_eq_of_kerWithOrders.md) | lemma | 614–623 | — | — | ⬜ | *not described yet* |
| 28 | [`pointsOver_nonempty_of_killsCokernel`](28-pointsOver_nonempty_of_killsCokernel.md) | lemma | 626–649 | — | — | ⬜ | *not described yet* |
| 29 | [`depthOperator`](29-depthOperator.md) | def | 652–662 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `depthOperator_apply`, `depthOperator_mem_withOrders`](30-depthOperator_apply-and-1-more.md) | theorems | 665–679 | — | — | ⬜ | *not described yet* |
| 31 | [`projTrivial_depthOperator_eq_zero`](31-projTrivial_depthOperator_eq_zero.md) | lemma | 682–691 | — | — | ⬜ | *not described yet* |
| 32 | [`depthOperator_mem_kerWithOrders`](32-depthOperator_mem_kerWithOrders.md) | lemma | 694–701 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_isOperatorOfCost_mem_hodgeFil_succ`](33-exists_isOperatorOfCost_mem_hodgeFil_succ.md) | lemma | 704–744 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_isOperatorOfCost_and_mem_deepElements`](34-exists_isOperatorOfCost_and_mem_deepElements.md) | lemma | 747–792 | — | — | ⬜ | *not described yet* |
| 35 | [`pointsOver_nonempty_of_costs`](35-pointsOver_nonempty_of_costs.md) | lemma | 795–829 | — | — | ⬜ | *not described yet* |
| 36 | [Short theorems: `zTauUnit_inv_smul_sub_mem_kerWithOrders`, `sub_mem_kerWithOrders_of_pointsOver`](36-zTauUnit_inv_smul_sub_mem_kerWithOrders-and-1-more.md) | theorems | 832–849 | — | — | ⬜ | *not described yet* |
| 37 | [`phi_pow_smul_mem_pointsOver`](37-phi_pow_smul_mem_pointsOver.md) | lemma | 852–878 | — | — | ⬜ | *not described yet* |
| 38 | [`wittPairing_constantAt_one`](38-wittPairing_constantAt_one.md) | lemma | 881–887 | — | — | ⬜ | *not described yet* |
| 39 | [`map_wittPairing_extensionForm`](39-map_wittPairing_extensionForm.md) | lemma | 890–921 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Congruences/Lifting/CupProductBound.lean`](../CupProductBound.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/LongGap.lean`](../LongGap.lean/README.md) · [`src/New/Congruences/Lifting/SafeMoves.lean`](../SafeMoves.lean/README.md)
<!-- /frag:index -->
