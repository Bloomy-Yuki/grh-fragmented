<!-- frag:readme file src/New/Congruences/Lifting/ExponentLattices.lean -->
# `src/New/Congruences/Lifting/ExponentLattices.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1293 · **Fragments:** 64 · **Reviewed:** 0/64 · **Source:** [ExponentLattices.lean](../../../../../../src/New/Congruences/Lifting/ExponentLattices.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [`cost`](02-cost.md) | def | 71–76 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `associated_pow_natAbs_sub_one`, `zTau_dvd_sub_one_of_mul_eq_smul_E`](03-associated_pow_natAbs_sub_one-and-1-more.md) | theorems | 79–94 | — | — | ⬜ | *not described yet* |
| 4 | [`theta_sub_one_dvd_pow_mul_theta_zTau`](04-theta_sub_one_dvd_pow_mul_theta_zTau.md) | lemma | 97–138 | — | — | ⬜ | *not described yet* |
| 5 | [`p_mul_theta_mul_theta_z_dvd_pow`](05-p_mul_theta_mul_theta_z_dvd_pow.md) | lemma | 141–160 | — | — | ⬜ | *not described yet* |
| 6 | [`theta_zTau_dvd_pow_mul_thetaPhiInv`](06-theta_zTau_dvd_pow_mul_thetaPhiInv.md) | lemma | 163–174 | — | — | ⬜ | *not described yet* |
| 7 | [`IsDepthStep`](07-IsDepthStep.md) | structure | 177–189 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_isDepthStep`](08-exists_isDepthStep.md) | lemma | 192–245 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_smul_frobE_eq_mul_and_zTau_mul_eq`](09-exists_smul_frobE_eq_mul_and_zTau_mul_eq.md) | lemma | 248–262 | — | — | ⬜ | *not described yet* |
| 10 | [`isPrimitiveRoot_thetaPhiInv_teichmuller_epsTilt`](10-isPrimitiveRoot_thetaPhiInv_teichmuller_epsTilt.md) | lemma | 265–275 | — | — | ⬜ | *not described yet* |
| 11 | [`sum_pow_eq_zero_of_isPrimitiveRoot`](11-sum_pow_eq_zero_of_isPrimitiveRoot.md) | lemma | 278–285 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_frobE_dvd_smul_sum_sub_sum`](12-exists_frobE_dvd_smul_sum_sub_sum.md) | lemma | 288–331 | — | — | ⬜ | *not described yet* |
| 13 | [`withOrders`](13-withOrders.md) | def | 334–354 | — | — | ⬜ | *not described yet* |
| 14 | [`stdOrdersPart`](14-stdOrdersPart.md) | abbrev | 357–361 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `valueAt_def`, `valueAt_zero`, `mem_kisinLocAinf_of_smul_of_dvd_frobE`, `frobE_smul_mem_kisinLocAinf_iff`, `mem_kisinLocAinf_of_mem_kisinLoc`, `kisinModule_le_kisinLoc`](15-valueAt_def-and-5-more.md) | theorems | 364–392 | — | — | ⬜ | *not described yet* |
| 16 | [`kisinLoc_induction`](16-kisinLoc_induction.md) | lemma | 395–404 | — | — | ⬜ | *not described yet* |
| 17 | [`frobEUnit_zpow_smul_mem_kisinLoc_iff`](17-frobEUnit_zpow_smul_mem_kisinLoc_iff.md) | lemma | 407–418 | — | — | ⬜ | *not described yet* |
| 18 | [`Hom.wittMap_mem_kisinLocAinf`](18-Hom.wittMap_mem_kisinLocAinf.md) | lemma | 421–427 | — | — | ⬜ | *not described yet* |
| 19 | [`Hom.wittMap_mem_kisinLoc`](19-Hom.wittMap_mem_kisinLoc.md) | lemma | 430–439 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `galMonoid_smul_mem_kisinAinf`, `galMonoid_smul_frobE_dvd_frobE`](20-galMonoid_smul_mem_kisinAinf-and-1-more.md) | theorems | 442–453 | — | — | ⬜ | *not described yet* |
| 21 | [`galMonoid_smul_mem_kisinLocAinf`](21-galMonoid_smul_mem_kisinLocAinf.md) | lemma | 456–466 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `mem_withOrders_iff`, `withOrders_le_kisinLocAinf`, `withOrders_le_letterPart`, `valueAt_mem_hodgeFil_of_mem_withOrders`](22-mem_withOrders_iff-and-3-more.md) | theorems | 469–492 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_withOrders_of_mem_hodgeFil`](23-mem_withOrders_of_mem_hodgeFil.md) | lemma | 495–510 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_withOrders_of_le`](24-mem_withOrders_of_le.md) | lemma | 513–518 | — | — | ⬜ | *not described yet* |
| 25 | [`valueAt_mem_hodgeFil_of_mem_ainfLattice`](25-valueAt_mem_hodgeFil_of_mem_ainfLattice.md) | lemma | 521–534 | — | — | ⬜ | *not described yet* |
| 26 | [`Hom.wittMap_mem_withOrders`](26-Hom.wittMap_mem_withOrders.md) | lemma | 537–551 | — | — | ⬜ | *not described yet* |
| 27 | [`mem_withOrders_of_smul`](27-mem_withOrders_of_smul.md) | lemma | 554–567 | — | — | ⬜ | *not described yet* |
| 28 | [`frobEUnit_zpow_smul_mem_withOrders_add`](28-frobEUnit_zpow_smul_mem_withOrders_add.md) | lemma | 570–594 | — | — | ⬜ | *not described yet* |
| 29 | [`frobEUnit_zpow_smul_mem_withOrders`](29-frobEUnit_zpow_smul_mem_withOrders.md) | lemma | 597–603 | — | — | ⬜ | *not described yet* |
| 30 | [`frobEUnit_zpow_smul_mem_withOrders_add_iff`](30-frobEUnit_zpow_smul_mem_withOrders_add_iff.md) | lemma | 606–615 | — | — | ⬜ | *not described yet* |
| 31 | [`prod_frobEUnit_zpow_smul_mem_withOrders_add_iff`](31-prod_frobEUnit_zpow_smul_mem_withOrders_add_iff.md) | lemma | 618–632 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `prod_frobEUnit_zpow_smul_mem_kisinLoc_iff`, `kisinLocAinf_le_fracSpan`](32-prod_frobEUnit_zpow_smul_mem_kisinLoc_iff-and-1-more.md) | theorems | 635–648 | — | — | ⬜ | *not described yet* |
| 33 | [`valueAt_smul_sub`](33-valueAt_smul_sub.md) | lemma | 651–659 | — | — | ⬜ | *not described yet* |
| 34 | [`smul_sub_mem_withOrders`](34-smul_sub_mem_withOrders.md) | lemma | 662–670 | — | — | ⬜ | *not described yet* |
| 35 | [`galMonoid_smul_eq_toGp_smul`](35-galMonoid_smul_eq_toGp_smul.md) | lemma | 673–681 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_zTau_smul_eq_smul_sub`](36-exists_zTau_smul_eq_smul_sub.md) | lemma | 684–704 | — | — | ⬜ | *not described yet* |
| 37 | [`zTauUnit_inv_smul_sub_mem_kisinLocAinf`](37-zTauUnit_inv_smul_sub_mem_kisinLocAinf.md) | lemma | 707–736 | — | — | ⬜ | *not described yet* |
| 38 | [`frobEUnit_pow_smul_phi_smul_mem_kisinModule`](38-frobEUnit_pow_smul_phi_smul_mem_kisinModule.md) | lemma | 739–746 | — | — | ⬜ | *not described yet* |
| 39 | [`phi_smul_mem_kisinLoc`](39-phi_smul_mem_kisinLoc.md) | lemma | 749–756 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `phi_pow_smul_mem_kisinLoc`, `span_kisinModule`](40-phi_pow_smul_mem_kisinLoc-and-1-more.md) | theorems | 759–770 | — | — | ⬜ | *not described yet* |
| 41 | [`span_kisinLoc`](41-span_kisinLoc.md) | lemma | 773–789 | — | — | ⬜ | *not described yet* |
| 42 | [Short theorems: `sum_map_smul_eq_zero_of_mem_valueFieldPoints`, `sum_map_smul_eq_zero_of_mem_kisinLoc`, `tau_pow_smul_mem_kisinAinf`](42-sum_map_smul_eq_zero_of_mem_valueFieldPoints-and-2-more.md) | theorems | 792–816 | — | — | ⬜ | *not described yet* |
| 43 | [`valueAt_mem_valueField`](43-valueAt_mem_valueField.md) | lemma | 819–860 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_coordRetract`](44-exists_coordRetract.md) | lemma | 863–888 | — | — | ⬜ | *not described yet* |
| 45 | [`coordRetract`](45-coordRetract.md) | def | 891–894 | — | — | ⬜ | *not described yet* |
| 46 | [`coordRetract_smul`](46-coordRetract_smul.md) | lemma | 897–901 | — | — | ⬜ | *not described yet* |
| 47 | [`coordRetract_sum`](47-coordRetract_sum.md) | lemma | 904–913 | — | — | ⬜ | *not described yet* |
| 48 | [`coordRetract_of_mem_kisinLoc`](48-coordRetract_of_mem_kisinLoc.md) | lemma | 916–920 | — | — | ⬜ | *not described yet* |
| 49 | [`Hom.wittMap_coordRetract`](49-Hom.wittMap_coordRetract.md) | lemma | 923–934 | — | — | ⬜ | *not described yet* |
| 50 | [`valueAt_mem_of_hodgeFil_le`](50-valueAt_mem_of_hodgeFil_le.md) | lemma | 937–970 | — | — | ⬜ | *not described yet* |
| 51 | [`zTauUnit_inv_smul_sub_mem_withOrders`](51-zTauUnit_inv_smul_sub_mem_withOrders.md) | lemma | 973–987 | — | — | ⬜ | *not described yet* |
| 52 | [Short definitions: `instance : Module ℤ_[p] L.kisinLoc`, `locKisinPart`, `invariantsMod`](52-instance-Module-Z_-p-L.kisinLoc-and-2-more.md) | definitions | 990–1018 | — | — | ⬜ | *not described yet* |
| 53 | [`cost_le_of_isUnramified`](53-cost_le_of_isUnramified.md) | lemma | 1021–1028 | — | — | ⬜ | *not described yet* |
| 54 | [`improvedOrders`](54-improvedOrders.md) | abbrev | 1031–1036 | — | — | ⬜ | *not described yet* |
| 55 | [Short theorems: `improvedOrders_le`, `min_pos_of_improvedOrders_pos`, `exists_const_sub_mem_hodgeFil_of_smul_sub_mem`, `exists_valueAt_sub_mem_hodgeFil`, `galMonoid_smul_localFieldOf`](55-improvedOrders_le-and-4-more.md) | theorems | 1039–1074 | — | — | ⬜ | *not described yet* |
| 56 | [`valueAt_smul_sub_mem_hodgeFil_of_sub_const_mem`](56-valueAt_smul_sub_mem_hodgeFil_of_sub_const_mem.md) | lemma | 1077–1086 | — | — | ⬜ | *not described yet* |
| 57 | [`mem_invariantsMod_withOrders_iff`](57-mem_invariantsMod_withOrders_iff.md) | lemma | 1089–1109 | — | — | ⬜ | *not described yet* |
| 58 | [`mem_withOrders_improvedOrders`](58-mem_withOrders_improvedOrders.md) | lemma | 1112–1134 | — | — | ⬜ | *not described yet* |
| 59 | [`smul_sub_mem_hodgeFil_one_of_mem_valueField`](59-smul_sub_mem_hodgeFil_one_of_mem_valueField.md) | lemma | 1137–1144 | — | — | ⬜ | *not described yet* |
| 60 | [`smul_sub_phiInvToBdR_mul_mem_hodgeFil_succ`](60-smul_sub_phiInvToBdR_mul_mem_hodgeFil_succ.md) | lemma | 1147–1177 | — | — | ⬜ | *not described yet* |
| 61 | [`depthStepOperator`](61-depthStepOperator.md) | def | 1180–1186 | — | — | ⬜ | *not described yet* |
| 62 | [Short theorems: `depthStepOperator_apply`, `depthStepOperator_singleton`](62-depthStepOperator_apply-and-1-more.md) | theorems | 1189–1196 | — | — | ⬜ | *not described yet* |
| 63 | [`exists_valueAt_depthStepOperator_sub_smul_mem`](63-exists_valueAt_depthStepOperator_sub_smul_mem.md) | lemma | 1199–1247 | — | — | ⬜ | *not described yet* |
| 64 | [`exists_valueAt_sub_mem_hodgeFil_succ`](64-exists_valueAt_sub_mem_hodgeFil_succ.md) | lemma | 1250–1293 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Kisin/FrameTheorem.lean`](../../../../Lib/PadicHodge/Kisin/FrameTheorem.lean/README.md)

**Used by files:** [`src/New/Congruences/Lifting/HodgeExpansion.lean`](../HodgeExpansion.lean/README.md)
<!-- /frag:index -->
