<!-- frag:readme file src/Lib/CM/Integrality/LogTheta.lean -->
# `src/Lib/CM/Integrality/LogTheta.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 774 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [LogTheta.lean](../../../../../../src/Lib/CM/Integrality/LogTheta.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `continuous_rescale`, `continuous_expSubst_smul`](02-continuous_rescale-and-1-more.md) | theorems | 60–72 | — | — | ⬜ | *not described yet* |
| 3 | [`IsSeriesGenerator.isClosed`](03-IsSeriesGenerator.isClosed.md) | lemma | 75–86 | — | — | ⬜ | *not described yet* |
| 4 | [`coeff_two_subst`](04-coeff_two_subst.md) | lemma | 89–105 | — | — | ⬜ | *not described yet* |
| 5 | [`IsSeriesGenerator.norm_coeff_two_le_one`](05-IsSeriesGenerator.norm_coeff_two_le_one.md) | lemma | 108–117 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `expSubst_mul_expSubst_neg_eq_one`, `expSubst_natCast_smul_eq_pow`, `deriv_theta_zero`](06-expSubst_mul_expSubst_neg_eq_one-and-2-more.md) | theorems | 120–140 | — | — | ⬜ | *not described yet* |
| 7 | [`deriv_theta_sq`](07-deriv_theta_sq.md) | lemma | 143–160 | — | — | ⬜ | *not described yet* |
| 8 | [`negLogTheta`](08-negLogTheta.md) | def | 163–167 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `constantCoeff_taylorVia_theta`, `constantCoeff_taylorVia_translatedX`, `constantCoeff_negLogTheta`, `taylorVia_theta_eq_expSubst`, `derivative_taylorVia_theta`, `coeff_one_negLogTheta`](09-constantCoeff_taylorVia_theta-and-5-more.md) | theorems | 170–197 | — | — | ⬜ | *not described yet* |
| 10 | [`derivative_taylorVia_theta_sq`](10-derivative_taylorVia_theta_sq.md) | lemma | 200–213 | — | — | ⬜ | *not described yet* |
| 11 | [`derivative_derivative_negLogTheta`](11-derivative_derivative_negLogTheta.md) | lemma | 216–244 | — | — | ⬜ | *not described yet* |
| 12 | [`expSubst_sub_rescale_eq`](12-expSubst_sub_rescale_eq.md) | lemma | 247–259 | — | — | ⬜ | *not described yet* |
| 13 | [`expSubst_smul_negLogTheta_sub_rescale_eq`](13-expSubst_smul_negLogTheta_sub_rescale_eq.md) | lemma | 262–271 | — | — | ⬜ | *not described yet* |
| 14 | [`X_sq_dvd_taylorVia_translatedX`](14-X_sq_dvd_taylorVia_translatedX.md) | lemma | 274–285 | — | — | ⬜ | *not described yet* |
| 15 | [`coeff_two_taylorVia_translatedX`](15-coeff_two_taylorVia_translatedX.md) | lemma | 288–298 | — | — | ⬜ | *not described yet* |
| 16 | [`expSubst_sub_rescale_mem_of_mem_quadInt`](16-expSubst_sub_rescale_mem_of_mem_quadInt.md) | lemma | 301–316 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_integralSeriesRing_of_mem_normPairClosure`](17-mem_integralSeriesRing_of_mem_normPairClosure.md) | lemma | 319–329 | — | — | ⬜ | *not described yet* |
| 18 | [`rescale_translatedY_mem_of_mem_normPairClosure`](18-rescale_translatedY_mem_of_mem_normPairClosure.md) | lemma | 332–346 | — | — | ⬜ | *not described yet* |
| 19 | [`expSubst_sub_rescale_mem`](19-expSubst_sub_rescale_mem.md) | lemma | 349–362 | — | — | ⬜ | *not described yet* |
| 20 | [`mul_coeff_two_negLogTheta_mem_valRingCp`](20-mul_coeff_two_negLogTheta_mem_valRingCp.md) | lemma | 365–386 | — | — | ⬜ | *not described yet* |
| 21 | [`norm_sqrt_mul_coeff_two_negLogTheta_le_one`](21-norm_sqrt_mul_coeff_two_negLogTheta_le_one.md) | lemma | 389–417 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `mvPowerSeries_constantCoeff_eq`, `hasSubst_linearSeries`, `pderiv_linearSeries`, `pderiv_subst_linearSeries`](22-mvPowerSeries_constantCoeff_eq-and-3-more.md) | theorems | 420–474 | — | — | ⬜ | *not described yet* |
| 23 | [`rescale_subst_linearSeries_eq_mul`](23-rescale_subst_linearSeries_eq_mul.md) | lemma | 477–487 | — | — | ⬜ | *not described yet* |
| 24 | [`eulerAddition`](24-eulerAddition.md) | def | 490–499 | — | — | ⬜ | *not described yet* |
| 25 | [`eulerAddition_mem`](25-eulerAddition_mem.md) | lemma | 502–509 | — | — | ⬜ | *not described yet* |
| 26 | [`derivation_eulerAddition`](26-derivation_eulerAddition.md) | lemma | 512–528 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `constantCoeff_translatedY_subst_linearSeries`, `hasSubst_translatedY_subst`](27-constantCoeff_translatedY_subst_linearSeries-and-1-more.md) | theorems | 531–550 | — | — | ⬜ | *not described yet* |
| 28 | [`multiSeriesRing`](28-multiSeriesRing.md) | def | 553–558 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `mem_multiSeriesRing_iff`, `C_mem_multiSeriesRing`, `smul_mem_multiSeriesRing`](29-mem_multiSeriesRing_iff-and-2-more.md) | theorems | 561–579 | — | — | ⬜ | *not described yet* |
| 30 | [`constantCoeff_subst_translatedY_subst`](30-constantCoeff_subst_translatedY_subst.md) | lemma | 582–594 | — | — | ⬜ | *not described yet* |
| 31 | [`norm_constantCoeff_le_of_mem_multiSeriesRing`](31-norm_constantCoeff_le_of_mem_multiSeriesRing.md) | lemma | 597–601 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_mul_eq_one_of_mem_multiSeriesRing`](32-exists_mul_eq_one_of_mem_multiSeriesRing.md) | lemma | 604–614 | — | — | ⬜ | *not described yet* |
| 33 | [`taylorVia_curve_eq_subst_linearSeries`](33-taylorVia_curve_eq_subst_linearSeries.md) | lemma | 617–627 | — | — | ⬜ | *not described yet* |
| 34 | [`pderiv_translatedX_subst_linearSeries`](34-pderiv_translatedX_subst_linearSeries.md) | lemma | 630–638 | — | — | ⬜ | *not described yet* |
| 35 | [`pderiv_translatedY_subst_linearSeries`](35-pderiv_translatedY_subst_linearSeries.md) | lemma | 641–650 | — | — | ⬜ | *not described yet* |
| 36 | [`subst_mem_multiSeriesRing`](36-subst_mem_multiSeriesRing.md) | lemma | 653–680 | — | — | ⬜ | *not described yet* |
| 37 | [`eq_of_pderiv_sub_eq_of_rescale_eq`](37-eq_of_pderiv_sub_eq_of_rescale_eq.md) | lemma | 683–701 | — | — | ⬜ | *not described yet* |
| 38 | [`translatedY_add_mem_multiSeriesRing`](38-translatedY_add_mem_multiSeriesRing.md) | lemma | 704–774 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/Integrality/IsogenyIntegrality.lean`](../IsogenyIntegrality.lean/README.md) · [`src/Lib/General/Algebra/SeriesBounds.lean`](../../../General/Algebra/SeriesBounds.lean/README.md) · [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../../General/NumberTheory/PadicLimitsValuation.lean/README.md)

**Used by files:** [`src/Lib/CM/FormalGroup/FormalParameter.lean`](../../FormalGroup/FormalParameter.lean/README.md) · [`src/New/Derivatives/FormalGroup/Resolution.lean`](../../../../New/Derivatives/FormalGroup/Resolution.lean/README.md)
<!-- /frag:index -->
