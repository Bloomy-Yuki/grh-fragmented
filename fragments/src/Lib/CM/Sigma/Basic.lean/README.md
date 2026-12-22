<!-- frag:readme file src/Lib/CM/Sigma/Basic.lean -->
# `src/Lib/CM/Sigma/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1077 · **Fragments:** 53 · **Reviewed:** 0/53 · **Source:** [Basic.lean](../../../../../../src/Lib/CM/Sigma/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`PeriodPair.eq_of_eq_off_lattice`](02-PeriodPair.eq_of_eq_off_lattice.md) | lemma | 68–77 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `PeriodPair.area`, `PeriodPair.hermitianForm`, `PeriodPair.IsIsogeny`](03-PeriodPair.area-and-2-more.md) | definitions | 80–93 | — | — | ⬜ | *not described yet* |
| 4 | [`area_pos`](04-area_pos.md) | lemma | 96–101 | — | — | ⬜ | *not described yet* |
| 5 | [`sigmaSign`](05-sigmaSign.md) | def | 104–106 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `sigmaSign_neg`, `hermitianForm_apply`, `two_nsmul_hermitianForm_apply`, `riemannForm_hermitianForm`, `exists_riemannForm_periods_eq_sign`, `half_mem_lattice_iff_even`](06-sigmaSign_neg-and-5-more.md) | theorems | 109–148 | — | — | ⬜ | *not described yet* |
| 7 | [`isAppellHumbert_hermitianForm`](07-isAppellHumbert_hermitianForm.md) | instance | 151–181 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_isIsogeny_of_mul_mem_lattice`](08-exists_isIsogeny_of_mul_mem_lattice.md) | lemma | 184–199 | — | — | ⬜ | *not described yet* |
| 9 | [`instance : IsPosRiemann L.hermitianForm`](09-instance-IsPosRiemann-L.hermitianForm.md) | instance | 202–203 | — | — | ⬜ | *not described yet* |
| 10 | [`riemannForm_periods_mul_eq_sub`](10-riemannForm_periods_mul_eq_sub.md) | lemma | 206–211 | — | — | ⬜ | *not described yet* |
| 11 | [`addSubgroupOf_dualLattice_nsmul_eq_range`](11-addSubgroupOf_dualLattice_nsmul_eq_range.md) | lemma | 214–251 | — | — | ⬜ | *not described yet* |
| 12 | [`IsAppellHumbert.finrank_thetaSpace_nsmul`](12-IsAppellHumbert.finrank_thetaSpace_nsmul.md) | lemma | 254–270 | — | — | ⬜ | *not described yet* |
| 13 | [`_root_.PeriodPair.weierstrassPMulSq`](13-_root_.PeriodPair.weierstrassPMulSq.md) | def | 273–277 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `_root_.PeriodPair.weierstrassPMulSq_of_mem`, `_root_.PeriodPair.weierstrassPMulSq_of_notMem`](14-_root_.PeriodPair.weierstrassPMulSq_of_mem-and-1-more.md) | theorems | 280–288 | — | — | ⬜ | *not described yet* |
| 15 | [`differentiable_weierstrassPMulSq`](15-differentiable_weierstrassPMulSq.md) | lemma | 291–322 | — | — | ⬜ | *not described yet* |
| 16 | [`theta_eq_zero_of_mem_lattice`](16-theta_eq_zero_of_mem_lattice.md) | lemma | 325–328 | — | — | ⬜ | *not described yet* |
| 17 | [`weierstrassPMulSq_mem_thetaSpace`](17-weierstrassPMulSq_mem_thetaSpace.md) | lemma | 331–349 | — | — | ⬜ | *not described yet* |
| 18 | [`linearIndependent_sq_weierstrassPMulSq`](18-linearIndependent_sq_weierstrassPMulSq.md) | lemma | 352–370 | — | — | ⬜ | *not described yet* |
| 19 | [`IsAppellHumbert.thetaSpace_two_eq_span_pair`](19-IsAppellHumbert.thetaSpace_two_eq_span_pair.md) | lemma | 373–392 | — | — | ⬜ | *not described yet* |
| 20 | [`IsAppellHumbert.weierstrassPMulSq_ne_zero`](20-IsAppellHumbert.weierstrassPMulSq_ne_zero.md) | lemma | 395–404 | — | — | ⬜ | *not described yet* |
| 21 | [`IsAppellHumbert.theta_eq_zero_iff_mem_lattice`](21-IsAppellHumbert.theta_eq_zero_iff_mem_lattice.md) | lemma | 407–415 | — | — | ⬜ | *not described yet* |
| 22 | [`IsAppellHumbert.deriv_theta_ne_zero`](22-IsAppellHumbert.deriv_theta_ne_zero.md) | lemma | 418–424 | — | — | ⬜ | *not described yet* |
| 23 | [`IsAppellHumbert.thetaSpace_two_eq_span`](23-IsAppellHumbert.thetaSpace_two_eq_span.md) | lemma | 427–437 | — | — | ⬜ | *not described yet* |
| 24 | [`comp_neg_mem_thetaSpace`](24-comp_neg_mem_thetaSpace.md) | lemma | 440–444 | — | — | ⬜ | *not described yet* |
| 25 | [`theta_half_period_eq_neg`](25-theta_half_period_eq_neg.md) | lemma | 447–462 | — | — | ⬜ | *not described yet* |
| 26 | [`not_even_of_mem_thetaSpace`](26-not_even_of_mem_thetaSpace.md) | lemma | 465–481 | — | — | ⬜ | *not described yet* |
| 27 | [`sub_comp_neg_ne_zero_of_mem_thetaSpace`](27-sub_comp_neg_ne_zero_of_mem_thetaSpace.md) | lemma | 484–490 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_odd_mem_thetaSpace_deriv_eq_one`](28-exists_odd_mem_thetaSpace_deriv_eq_one.md) | lemma | 493–512 | — | — | ⬜ | *not described yet* |
| 29 | [`_root_.PeriodPair.σ`](29-_root_.PeriodPair.md) | def | 515–518 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `sigma_mem_thetaSpace`, `sigma_add_of_mem_lattice`, `differentiable_sigma`, `sigma_neg`, `sigma_apply_zero`, `deriv_sigma_zero`, `_root_.PeriodPair.sigma_ne_zero`, `sigma_eq_zero_iff`, `deriv_sigma_ne_zero`, `thetaSpace_two_eq_span_sigma`](30-sigma_mem_thetaSpace-and-9-more.md) | theorems | 521–573 | — | — | ⬜ | *not described yet* |
| 31 | [`sigma_add_mul_sigma_sub_mem_thetaSpace`](31-sigma_add_mul_sigma_sub_mem_thetaSpace.md) | lemma | 576–593 | — | — | ⬜ | *not described yet* |
| 32 | [`sigma_add_mul_sigma_sub`](32-sigma_add_mul_sigma_sub.md) | lemma | 596–619 | — | — | ⬜ | *not described yet* |
| 33 | [`PeriodPair.exists_weierstrassP_eq_of_cubic`](33-PeriodPair.exists_weierstrassP_eq_of_cubic.md) | lemma | 622–658 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `New.analyticAt_weierstrassP`, `New.analyticAt_derivWeierstrassP`](34-New.analyticAt_weierstrassP-and-1-more.md) | theorems | 661–670 | — | — | ⬜ | *not described yet* |
| 35 | [`New.sigma_two_mul`](35-New.sigma_two_mul.md) | lemma | 673–686 | — | — | ⬜ | *not described yet* |
| 36 | [`New.derivWeierstrassP_eq_zero_iff`](36-New.derivWeierstrassP_eq_zero_iff.md) | lemma | 689–692 | — | — | ⬜ | *not described yet* |
| 37 | [`New.deriv_derivWeierstrassP`](37-New.deriv_derivWeierstrassP.md) | lemma | 695–722 | — | — | ⬜ | *not described yet* |
| 38 | [Short definitions: `taylorAtZero`, `taylorVia`, `linearSeries`, `quadGen`, `quadInt`](38-taylorAtZero-and-4-more.md) | definitions | 725–764 | — | — | ⬜ | *not described yet* |
| 39 | [`CMLattice`](39-CMLattice.md) | structure | 767–790 | — | — | ⬜ | *not described yet* |
| 40 | [Short definitions: `Λ`, `twistedTranslate`, `multiplier`, `sections`, `θ`, `translatedX`, `translatedY`, `translatedYThetaCube`](40-fragment-and-7-more.md) | definitions | 793–833 | — | — | ⬜ | *not described yet* |
| 41 | [`translatedY_zero`](41-translatedY_zero.md) | lemma | 836–848 | — | — | ⬜ | *not described yet* |
| 42 | [`area_eq_norm_sq_mul_abs_im`](42-area_eq_norm_sq_mul_abs_im.md) | lemma | 851–871 | — | — | ⬜ | *not described yet* |
| 43 | [`riemannZeta_six_eq`](43-riemannZeta_six_eq.md) | lemma | 874–879 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_lattice_eq_mul_tau`](44-exists_lattice_eq_mul_tau.md) | lemma | 882–903 | — | — | ⬜ | *not described yet* |
| 45 | [`G_eq_riemannZeta_mul_eisenstein`](45-G_eq_riemannZeta_mul_eisenstein.md) | lemma | 906–918 | — | — | ⬜ | *not described yet* |
| 46 | [`g₂_eq_eisenstein`](46-g2_eq_eisenstein.md) | lemma | 921–929 | — | — | ⬜ | *not described yet* |
| 47 | [`g₃_eq_eisenstein`](47-g3_eq_eisenstein.md) | lemma | 932–940 | — | — | ⬜ | *not described yet* |
| 48 | [Short theorems: `g₂_pow_three_sub_g₃_sq_eq_discriminant`, `weierstrass_disc_ne_zero`](48-g2_pow_three_sub_g3_sq_eq_discriminant-and-1-more.md) | theorems | 943–956 | — | — | ⬜ | *not described yet* |
| 49 | [`exists_g₂_g₃_eq_pow_mul_eisenstein`](49-exists_g2_g3_eq_pow_mul_eisenstein.md) | lemma | 959–977 | — | — | ⬜ | *not described yet* |
| 50 | [`exists_lattice_of_E₄_cube_mul_eq`](50-exists_lattice_of_E4_cube_mul_eq.md) | lemma | 980–1016 | — | — | ⬜ | *not described yet* |
| 51 | [`exists_eq_zero_of_weight_twelve_of_tendsto_one`](51-exists_eq_zero_of_weight_twelve_of_tendsto_one.md) | lemma | 1019–1037 | — | — | ⬜ | *not described yet* |
| 52 | [`tendsto_E₄_atImInfty`](52-tendsto_E4_atImInfty.md) | lemma | 1040–1050 | — | — | ⬜ | *not described yet* |
| 53 | [`exists_lattice_of_g₂_g₃`](53-exists_lattice_of_g2_g3.md) | lemma | 1053–1077 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/NumberTheory/ImaginaryQuadraticField.lean`](../../../General/NumberTheory/ImaginaryQuadraticField.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/DimensionFormula.lean`](../../../Shimura/ComplexTheta/DimensionFormula.lean/README.md)

**Used by files:** [`src/Lib/CM/KroneckerLimit.lean`](../../KroneckerLimit.lean/README.md) · [`src/Lib/General/Algebra/IntegralPowerSeries.lean`](../../../General/Algebra/IntegralPowerSeries.lean/README.md) · [`src/Lib/General/Analysis/MeanValueAndTaylor.lean`](../../../General/Analysis/MeanValueAndTaylor.lean/README.md) · [`src/Lib/General/NumberTheory/SUnitsAndClassNumber.lean`](../../../General/NumberTheory/SUnitsAndClassNumber.lean/README.md) · [`src/New/Spanning/Frames/RealPlaceGauge.lean`](../../../../New/Spanning/Frames/RealPlaceGauge.lean/README.md)
<!-- /frag:index -->
