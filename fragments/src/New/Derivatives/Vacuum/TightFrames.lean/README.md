<!-- frag:readme file src/New/Derivatives/Vacuum/TightFrames.lean -->
# `src/New/Derivatives/Vacuum/TightFrames.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1001 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [TightFrames.lean](../../../../../../src/New/Derivatives/Vacuum/TightFrames.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–81 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `cmCurve`, `cmPeriod`](02-cmCurve-and-1-more.md) | definitions | 84–93 | — | — | ⬜ | *not described yet* |
| 3 | [`latticeModule_cmCurve`](03-latticeModule_cmCurve.md) | lemma | 96–101 | — | — | ⬜ | *not described yet* |
| 4 | [`chowlaSelbergUnit`](04-chowlaSelbergUnit.md) | def | 104–106 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `norm_iota_chowlaSelbergUnit`, `area_mul_norm_chowlaSelbergUnit_sq`](05-norm_iota_chowlaSelbergUnit-and-1-more.md) | theorems | 109–120 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `areaScale`, `periodFactor`, `jetScale`](06-areaScale-and-2-more.md) | definitions | 123–141 | — | — | ⬜ | *not described yet* |
| 7 | [`IsTightFrame.mul_left`](07-IsTightFrame.mul_left.md) | lemma | 144–163 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_norm_adeleExtension_alpha_mul_eq_one`](08-exists_norm_adeleExtension_alpha_mul_eq_one.md) | lemma | 166–198 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `coe_trace_eq_sum`, `finiteImage_id_eq_inv_alpha_mul`](09-coe_trace_eq_sum-and-1-more.md) | theorems | 201–215 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_coe_eq_trace_of_isIntegral`](10-exists_coe_eq_trace_of_isIntegral.md) | lemma | 218–235 | — | — | ⬜ | *not described yet* |
| 11 | [`sum_mul_conj_mem_quadInt`](11-sum_mul_conj_mem_quadInt.md) | lemma | 238–264 | — | — | ⬜ | *not described yet* |
| 12 | [`adeleExtension_alpha`](12-adeleExtension_alpha.md) | lemma | 267–279 | — | — | ⬜ | *not described yet* |
| 13 | [`norm_iota_vacuumRoot`](13-norm_iota_vacuumRoot.md) | lemma | 282–312 | — | — | ⬜ | *not described yet* |
| 14 | [`span_vacuumRoot_eq`](14-span_vacuumRoot_eq.md) | lemma | 315–344 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `norm_iota_periodFactor`, `norm_periodFactor_mul_conj_le_one`](15-norm_iota_periodFactor-and-1-more.md) | theorems | 347–363 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_iota_periodFactor_eq_one`](16-norm_iota_periodFactor_eq_one.md) | lemma | 366–397 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `finiteImage_coe_mem`, `eq_of_phi_eq_of_isPrimitiveRoot`](17-finiteImage_coe_mem-and-1-more.md) | theorems | 400–414 | — | — | ⬜ | *not described yet* |
| 18 | [`isTightFrame_pow`](18-isTightFrame_pow.md) | lemma | 417–434 | — | — | ⬜ | *not described yet* |
| 19 | [`isTightFrame_zeta_pow`](19-isTightFrame_zeta_pow.md) | lemma | 437–449 | — | — | ⬜ | *not described yet* |
| 20 | [`iteratedDeriv_integral_exp_mul_realVac`](20-iteratedDeriv_integral_exp_mul_realVac.md) | lemma | 452–503 | — | — | ⬜ | *not described yet* |
| 21 | [`taylor_line_eq_subst_jetSeries`](21-taylor_line_eq_subst_jetSeries.md) | lemma | 506–545 | — | — | ⬜ | *not described yet* |
| 22 | [`eq_zero_of_jetSeries_eq_zero`](22-eq_zero_of_jetSeries_eq_zero.md) | lemma | 548–563 | — | — | ⬜ | *not described yet* |
| 23 | [`_root_.New.taylorAtZero_prod_comp_mul`](23-_root_.New.taylorAtZero_prod_comp_mul.md) | lemma | 566–575 | — | — | ⬜ | *not described yet* |
| 24 | [`_root_.New.mvPowerSeries_eq_of_forall_line`](24-_root_.New.mvPowerSeries_eq_of_forall_line.md) | lemma | 578–598 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `entireTheta_zero`, `theta_eq_prod_of_entireTheta_smul`](25-entireTheta_zero-and-1-more.md) | theorems | 601–611 | — | — | ⬜ | *not described yet* |
| 26 | [`jetSeries_eq_prod_of_entireTheta_smul`](26-jetSeries_eq_prod_of_entireTheta_smul.md) | lemma | 614–650 | — | — | ⬜ | *not described yet* |
| 27 | [`jetSeries_eq_prod`](27-jetSeries_eq_prod.md) | lemma | 653–667 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `cmPeriod_mem_cmCurve_lattice`, `norm_map_selfDualAddChar`](28-cmPeriod_mem_cmCurve_lattice-and-1-more.md) | theorems | 670–692 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `resolutionShift`, `resolutionFormCoeff`, `resolutionLinearForm`](29-resolutionShift-and-2-more.md) | definitions | 695–714 | — | — | ⬜ | *not described yet* |
| 30 | [`resolutionLinearForm_apply_eq_dotProduct`](30-resolutionLinearForm_apply_eq_dotProduct.md) | lemma | 717–720 | — | — | ⬜ | *not described yet* |
| 31 | [`resolutionLinearForm_realImage`](31-resolutionLinearForm_realImage.md) | lemma | 723–736 | — | — | ⬜ | *not described yet* |
| 32 | [`mul_sum_mul_conj_mem_lattice`](32-mul_sum_mul_conj_mem_lattice.md) | lemma | 739–746 | — | — | ⬜ | *not described yet* |
| 33 | [`IsResolutionProduct`](33-IsResolutionProduct.md) | structure | 749–764 | — | — | ⬜ | *not described yet* |
| 34 | [`IsResolutionProduct.theta_translate`](34-IsResolutionProduct.theta_translate.md) | lemma | 767–775 | — | — | ⬜ | *not described yet* |
| 35 | [`IsResolutionProduct.jetSeries_translate`](35-IsResolutionProduct.jetSeries_translate.md) | lemma | 778–803 | — | — | ⬜ | *not described yet* |
| 36 | [`IsResolutionProduct.norm_iota_apply_le_one`](36-IsResolutionProduct.norm_iota_apply_le_one.md) | lemma | 806–846 | — | — | ⬜ | *not described yet* |
| 37 | [`sum_pullForm_resolutionLinearForm_apply`](37-sum_pullForm_resolutionLinearForm_apply.md) | lemma | 849–880 | — | — | ⬜ | *not described yet* |
| 38 | [`normalizedShift_prod_comp_of_mem_lattice`](38-normalizedShift_prod_comp_of_mem_lattice.md) | lemma | 883–910 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_isResolutionProduct_of_isTightFrame`](39-exists_isResolutionProduct_of_isTightFrame.md) | lemma | 913–1001 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean`](../../../../Lib/Adelic/AutomorphicForms/PAdicGauge.lean/README.md) · [`src/Lib/CM/ChowlaSelberg.lean`](../../../../Lib/CM/ChowlaSelberg.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../../../Lib/Shimura/Uniformisation/HolomorphicFamilies.lean/README.md) · [`src/Lib/Weil/Construction/FourierInversion.lean`](../../../../Lib/Weil/Construction/FourierInversion.lean/README.md) · [`src/New/Derivatives/Field/WeilData.lean`](../../Field/WeilData.lean/README.md)

**Used by files:** [`src/New/Derivatives/FormalGroup/ThetaProducts.lean`](../../FormalGroup/ThetaProducts.lean/README.md) · [`src/New/Derivatives/Vacuum/IntegralVacuum.lean`](../IntegralVacuum.lean/README.md)
<!-- /frag:index -->
