<!-- frag:readme file src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean -->
# `src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 951 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [LargeSideConstantTerm.lean](../../../../../../src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–72 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `rankTwist_eq_mul_of_splitting`, `smul_localDatum`](02-rankTwist_eq_mul_of_splitting-and-1-more.md) | theorems | 75–88 | — | — | ⬜ | *not described yet* |
| 3 | [`pairWeil_stdRowDatum_eq_self`](03-pairWeil_stdRowDatum_eq_self.md) | theorem | 91–123 | — | — | ⬜ | *not described yet* |
| 4 | [`planeDatum`](04-planeDatum.md) | abbrev | 126–133 | — | — | ⬜ | *not described yet* |
| 5 | [`planeConstantTerm`](05-planeConstantTerm.md) | abbrev | 136–143 | — | — | ⬜ | *not described yet* |
| 6 | [`homSlice_zero_planeDatum`](06-homSlice_zero_planeDatum.md) | theorem | 146–169 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : LocallyCompactSpace (maxCompact E t)`](07-instance-LocallyCompactSpace-maxCompact-E-t.md) | instance | 172–173 | — | — | ⬜ | *not described yet* |
| 8 | [`integrable_theta_cone`](08-integrable_theta_cone.md) | theorem | 176–222 | — | — | ⬜ | *not described yet* |
| 9 | [`lineValue`](09-lineValue.md) | def | 225–236 | — | — | ⬜ | *not described yet* |
| 10 | [`theta_lineTerm_levi`](10-theta_lineTerm_levi.md) | theorem | 239–287 | — | — | ⬜ | *not described yet* |
| 11 | [`tsum_lineValue_poisson`](11-tsum_lineValue_poisson.md) | theorem | 290–334 | — | — | ⬜ | *not described yet* |
| 12 | [`zetaIntegrand`](12-zetaIntegrand.md) | def | 337–345 | — | — | ⬜ | *not described yet* |
| 13 | [`zetaIntegrand_eq_tsum`](13-zetaIntegrand_eq_tsum.md) | theorem | 348–379 | — | — | ⬜ | *not described yet* |
| 14 | [`stdKernelForm`](14-stdKernelForm.md) | def | 382–391 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `stdKernelForm_apply`, `integral_stdKernelForm`](15-stdKernelForm_apply-and-1-more.md) | theorems | 394–408 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_lineValue_eq`](16-exists_lineValue_eq.md) | theorem | 411–451 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `coneKernel`, `zetaMeasure`](17-coneKernel-and-1-more.md) | definitions | 454–466 | — | — | ⬜ | *not described yet* |
| 18 | [`LineValueFactors`](18-LineValueFactors.md) | def | 469–480 | — | — | ⬜ | *not described yet* |
| 19 | [`shiftIdele`](19-shiftIdele.md) | abbrev | 483–486 | — | — | ⬜ | *not described yet* |
| 20 | [`coneKernel_eq`](20-coneKernel_eq.md) | theorem | 489–507 | — | — | ⬜ | *not described yet* |
| 21 | [`integrable_coneKernel`](21-integrable_coneKernel.md) | theorem | 510–516 | — | — | ⬜ | *not described yet* |
| 22 | [`integral_coneKernel`](22-integral_coneKernel.md) | theorem | 519–529 | — | — | ⬜ | *not described yet* |
| 23 | [`continuousOn_integral_coneKernel`](23-continuousOn_integral_coneKernel.md) | theorem | 532–550 | — | — | ⬜ | *not described yet* |
| 24 | [`lineValue_zero_of_factor`](24-lineValue_zero_of_factor.md) | theorem | 552–560 | — | — | ⬜ | *not described yet* |
| 25 | [`baseChange_mul_lineValue_eq_coneKernel_mul`](25-baseChange_mul_lineValue_eq_coneKernel_mul.md) | theorem | 563–598 | — | — | ⬜ | *not described yet* |
| 26 | [`integral_zetaIntegrand_of_one_lt`](26-integral_zetaIntegrand_of_one_lt.md) | theorem | 601–641 | — | — | ⬜ | *not described yet* |
| 27 | [`integral_zetaIntegrand_of_one_le`](27-integral_zetaIntegrand_of_one_le.md) | theorem | 644–688 | — | — | ⬜ | *not described yet* |
| 28 | [`analyticOnNhd_integral_zetaIntegrand`](28-analyticOnNhd_integral_zetaIntegrand.md) | theorem | 691–723 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_planeConstantTerm_eq_integral`](29-exists_planeConstantTerm_eq_integral.md) | theorem | 726–771 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_zetaIntegral`](30-exists_zetaIntegral.md) | theorem | 774–863 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_planeConstantTerm_eq_thetaLarge`](31-exists_planeConstantTerm_eq_thetaLarge.md) | theorem | 866–901 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_planeConstantTerm_eq_thetaLarge_cone`](32-exists_planeConstantTerm_eq_thetaLarge_cone.md) | theorem | 904–922 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_planeConstantTerm_eq_thetaLarge_dualCone`](33-exists_planeConstantTerm_eq_thetaLarge_dualCone.md) | theorem | 925–951 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Tower/ConstantTerm.lean`](../ConstantTerm.lean/README.md) · [`src/Lib/SiegelWeil/Tower/FiniteTateIntegral.lean`](../FiniteTateIntegral.lean/README.md) · [`src/Lib/SiegelWeil/Tower/LineGaussSums.lean`](../LineGaussSums.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Tower/FunctionalEquation.lean`](../FunctionalEquation.lean/README.md) · [`src/New/Determinant/Exchange/ConeImage.lean`](../../../../New/Determinant/Exchange/ConeImage.lean/README.md) · [`src/New/Determinant/Exchange/LargeTriple.lean`](../../../../New/Determinant/Exchange/LargeTriple.lean/README.md)
<!-- /frag:index -->
