<!-- frag:readme file src/Lib/DiscreteSeries/FlenstedJensen/CasimirEigenfunction.lean -->
# `src/Lib/DiscreteSeries/FlenstedJensen/CasimirEigenfunction.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 908 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [CasimirEigenfunction.lean](../../../../../../src/Lib/DiscreteSeries/FlenstedJensen/CasimirEigenfunction.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`twoRho_lt_twoRho`](02-twoRho_lt_twoRho.md) | theorem | 73–82 | — | — | ⬜ | *not described yet* |
| 3 | [`DiscreteSeries.analyticAt_matrix_inv`](03-DiscreteSeries.analyticAt_matrix_inv.md) | theorem | 85–89 | — | — | ⬜ | *not described yet* |
| 4 | [`fderiv_eq_of_borel_equivariant`](04-fderiv_eq_of_borel_equivariant.md) | theorem | 92–125 | — | — | ⬜ | *not described yet* |
| 5 | [`isAnalyticFamily_flenstedJensen`](05-isAnalyticFamily_flenstedJensen.md) | theorem | 128–157 | — | — | ⬜ | *not described yet* |
| 6 | [`HCParam.analyticAt_dsCoeff`](06-HCParam.analyticAt_dsCoeff.md) | theorem | 160–171 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `HCParam.HasGap.paramAddRho_lt_iff`, `HCParam.HasGap.isKDominant_neg_paramAddRho`](07-HCParam.HasGap.paramAddRho_lt_iff-and-1-more.md) | theorems | 174–191 | — | — | ⬜ | *not described yet* |
| 8 | [`HCParam.HasGap.isKDominant_lowestKType`](08-HCParam.HasGap.isKDominant_lowestKType.md) | theorem | 194–220 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `HCParam.splittingIntegrand`, `HCParam.splittingIntegral`](09-HCParam.splittingIntegrand-and-1-more.md) | definitions | 223–237 | — | — | ⬜ | *not described yet* |
| 10 | [`flenstedJensen_eq_splittingIntegral`](10-flenstedJensen_eq_splittingIntegral.md) | theorem | 240–252 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `DiscreteSeries.conjTranspose_mem_blockDiagAlg`, `DiscreteSeries.isBorelMatrix_conjTranspose`](11-DiscreteSeries.conjTranspose_mem_blockDiagAlg-and-1-more.md) | theorems | 255–264 | — | — | ⬜ | *not described yet* |
| 12 | [`splittingIntegrand_mul_borel`](12-splittingIntegrand_mul_borel.md) | theorem | 267–317 | — | — | ⬜ | *not described yet* |
| 13 | [`splittingIntegral_mul_conjTranspose_mul`](13-splittingIntegral_mul_conjTranspose_mul.md) | theorem | 320–344 | — | — | ⬜ | *not described yet* |
| 14 | [`analyticAt_splittingIntegral`](14-analyticAt_splittingIntegral.md) | theorem | 347–366 | — | — | ⬜ | *not described yet* |
| 15 | [`apply_mul_zero_eq_zero_of_polarization`](15-apply_mul_zero_eq_zero_of_polarization.md) | theorem | 369–381 | — | — | ⬜ | *not described yet* |
| 16 | [`fderiv_splittingIntegral_eq_zero`](16-fderiv_splittingIntegral_eq_zero.md) | theorem | 384–406 | — | — | ⬜ | *not described yet* |
| 17 | [`flenstedJensen_eq_of_accretive`](17-flenstedJensen_eq_of_accretive.md) | theorem | 409–442 | — | — | ⬜ | *not described yet* |
| 18 | [`dsCoeff_eq_flenstedJensen`](18-dsCoeff_eq_flenstedJensen.md) | theorem | 445–452 | — | — | ⬜ | *not described yet* |
| 19 | [`flenstedJensen_eq_integral_of_eq_mul_mul_conjTranspose`](19-flenstedJensen_eq_integral_of_eq_mul_mul_conjTranspose.md) | theorem | 455–500 | — | — | ⬜ | *not described yet* |
| 20 | [`splittable`](20-splittable.md) | def | 503–510 | — | — | ⬜ | *not described yet* |
| 21 | [`mem_splittable_iff`](21-mem_splittable_iff.md) | theorem | 513–528 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `eventually_isAccretive_inv_mul`, `isOpen_splittable`](22-eventually_isAccretive_inv_mul-and-1-more.md) | theorems | 531–542 | — | — | ⬜ | *not described yet* |
| 23 | [`HCParam.splitCoeff`](23-HCParam.splitCoeff.md) | def | 545–549 | — | — | ⬜ | *not described yet* |
| 24 | [`splitCoeff_eq_flenstedJensen`](24-splitCoeff_eq_flenstedJensen.md) | theorem | 552–560 | — | — | ⬜ | *not described yet* |
| 25 | [`splitCoeff_mul_mul_conjTranspose`](25-splitCoeff_mul_mul_conjTranspose.md) | theorem | 563–581 | — | — | ⬜ | *not described yet* |
| 26 | [`splitCoeff_eq_dsCoeff`](26-splitCoeff_eq_dsCoeff.md) | theorem | 584–591 | — | — | ⬜ | *not described yet* |
| 27 | [`dsCoeff_eq_integral_of_eq_mul_mul_conjTranspose`](27-dsCoeff_eq_integral_of_eq_mul_mul_conjTranspose.md) | theorem | 594–613 | — | — | ⬜ | *not described yet* |
| 28 | [`analyticOnNhd_splitCoeff`](28-analyticOnNhd_splitCoeff.md) | theorem | 616–634 | — | — | ⬜ | *not described yet* |
| 29 | [`splitCoeff_triangular_mul_mul_triangular`](29-splitCoeff_triangular_mul_mul_triangular.md) | theorem | 637–679 | — | — | ⬜ | *not described yet* |
| 30 | [`flenstedJensen_triangular_mul_mul_triangular`](30-flenstedJensen_triangular_mul_mul_triangular.md) | theorem | 682–700 | — | — | ⬜ | *not described yet* |
| 31 | [`New.HCParam.dsCoeffSmooth`](31-New.HCParam.dsCoeffSmooth.md) | def | 703–726 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `New.continuous_dsCoeff`, `exists_equiv_fin_lt_iff`](32-New.continuous_dsCoeff-and-1-more.md) | theorems | 729–753 | — | — | ⬜ | *not described yet* |
| 33 | [`casimirValue_eq_casimirKValue_paramAddRho`](33-casimirValue_eq_casimirKValue_paramAddRho.md) | theorem | 756–766 | — | — | ⬜ | *not described yet* |
| 34 | [`fderiv_flenstedJensen_integrand_single`](34-fderiv_flenstedJensen_integrand_single.md) | theorem | 769–805 | — | — | ⬜ | *not described yet* |
| 35 | [`apply_casimirK_rightDeriv_of_lowest_weight`](35-apply_casimirK_rightDeriv_of_lowest_weight.md) | theorem | 808–848 | — | — | ⬜ | *not described yet* |
| 36 | [`casimir_dsCoeffSmooth`](36-casimir_dsCoeffSmooth.md) | theorem | 851–908 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/FlagDensities.lean`](../FlagDensities.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/FlenstedJensen/PsiKTypes.lean`](../PsiKTypes.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/CasimirComparison.lean`](../../Theta/CasimirComparison.lean/README.md) · [`src/New/Appendix/DiscreteSeries/OneMinor.lean`](../../../../New/Appendix/DiscreteSeries/OneMinor.lean/README.md)
<!-- /frag:index -->
