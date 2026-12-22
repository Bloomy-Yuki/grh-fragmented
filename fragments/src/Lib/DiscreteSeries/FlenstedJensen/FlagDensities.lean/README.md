<!-- frag:readme file src/Lib/DiscreteSeries/FlenstedJensen/FlagDensities.lean -->
# `src/Lib/DiscreteSeries/FlenstedJensen/FlagDensities.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 861 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [FlagDensities.lean](../../../../../../src/Lib/DiscreteSeries/FlenstedJensen/FlagDensities.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `openOrbit`, `IsFlagDensity`](02-openOrbit-and-1-more.md) | definitions | 62–74 | — | — | ⬜ | *not described yet* |
| 3 | [`IsBorelMatrix.unitary_eq_of_mul_eq`](03-IsBorelMatrix.unitary_eq_of_mul_eq.md) | lemma | 77–92 | — | — | ⬜ | *not described yet* |
| 4 | [`IsBorelMatrix.mul_mul_inv_apply`](04-IsBorelMatrix.mul_mul_inv_apply.md) | lemma | 95–109 | — | — | ⬜ | *not described yet* |
| 5 | [`skewCoords_signMatrix_mul_lowerLiePart_apply`](05-skewCoords_signMatrix_mul_lowerLiePart_apply.md) | lemma | 112–137 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `re_add_im_skewOfReal_div`, `im_sub_re_skewOfReal_swap_div`, `im_skewOfReal_diag`](06-re_add_im_skewOfReal_div-and-2-more.md) | theorems | 140–161 | — | — | ⬜ | *not described yet* |
| 7 | [`prod_prod_ite_div_eq_prod_zpow_twoRho_sq`](07-prod_prod_ite_div_eq_prod_zpow_twoRho_sq.md) | lemma | 164–184 | — | — | ⬜ | *not described yet* |
| 8 | [`abs_det_lowerLiePart`](08-abs_det_lowerLiePart.md) | lemma | 187–247 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_mul_isBorelMatrix_of_mem_openOrbit`](09-exists_mul_isBorelMatrix_of_mem_openOrbit.md) | lemma | 250–262 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_chart_exp_lowerLiePart_mul_borel`](10-exists_chart_exp_lowerLiePart_mul_borel.md) | lemma | 265–289 | — | — | ⬜ | *not described yet* |
| 11 | [`openOrbit_mem_nhds`](11-openOrbit_mem_nhds.md) | lemma | 292–308 | — | — | ⬜ | *not described yet* |
| 12 | [`hasFDerivAt_unitary_factor_of_mem_openOrbit`](12-hasFDerivAt_unitary_factor_of_mem_openOrbit.md) | lemma | 311–345 | — | — | ⬜ | *not described yet* |
| 13 | [`isOpen_openOrbit`](13-isOpen_openOrbit.md) | lemma | 348–349 | — | — | ⬜ | *not described yet* |
| 14 | [`abs_det_logDerivU_unitary_factor`](14-abs_det_logDerivU_unitary_factor.md) | lemma | 352–391 | — | — | ⬜ | *not described yet* |
| 15 | [`lintegral_openOrbit_le`](15-lintegral_openOrbit_le.md) | lemma | 394–462 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_openOrbit_one`](16-mem_openOrbit_one.md) | lemma | 465–470 | — | — | ⬜ | *not described yet* |
| 17 | [`lintegral_mul_left_eq_setLIntegral_openOrbit`](17-lintegral_mul_left_eq_setLIntegral_openOrbit.md) | lemma | 473–503 | — | — | ⬜ | *not described yet* |
| 18 | [`integrable_mul_left_of_isFlagDensity`](18-integrable_mul_left_of_isFlagDensity.md) | lemma | 506–519 | — | — | ⬜ | *not described yet* |
| 19 | [`integral_mul_left_eq_setIntegral_openOrbit`](19-integral_mul_left_eq_setIntegral_openOrbit.md) | lemma | 522–542 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `integrable_haar_of_isFlagDensity`, `integral_haar_eq_setIntegral_openOrbit`](20-integrable_haar_of_isFlagDensity-and-1-more.md) | theorems | 545–561 | — | — | ⬜ | *not described yet* |
| 21 | [`integral_eq_sub_setIntegral_compl_openOrbit`](21-integral_eq_sub_setIntegral_compl_openOrbit.md) | lemma | 564–577 | — | — | ⬜ | *not described yet* |
| 22 | [`integral_unitary_mul_left_of_density`](22-integral_unitary_mul_left_of_density.md) | lemma | 580–589 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `PosIndex`, `NegIndex`, `signBlocks`](23-PosIndex-and-2-more.md) | definitions | 592–617 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `signBlocks_mul`, `det_signBlocks`, `signBlocks_one`, `conjTranspose_signBlocks`](24-signBlocks_mul-and-3-more.md) | theorems | 620–642 | — | — | ⬜ | *not described yet* |
| 25 | [`signBlocks_apply`](25-signBlocks_apply.md) | theorem | 645–652 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `signBlocks_mem_blockDiagAlg`, `signBlocks_eq_one_iff`, `signBlocks_preserves_form`](26-signBlocks_mem_blockDiagAlg-and-2-more.md) | theorems | 655–673 | — | — | ⬜ | *not described yet* |
| 27 | [`isBorelMatrix_signBlocks`](27-isBorelMatrix_signBlocks.md) | theorem | 676–684 | — | — | ⬜ | *not described yet* |
| 28 | [`diagChar_signBlocks`](28-diagChar_signBlocks.md) | theorem | 687–694 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_eq_signBlocks`](29-exists_eq_signBlocks.md) | theorem | 697–703 | — | — | ⬜ | *not described yet* |
| 30 | [`continuous_signBlocks`](30-continuous_signBlocks.md) | theorem | 706–712 | — | — | ⬜ | *not described yet* |
| 31 | [`signBlocksHom`](31-signBlocksHom.md) | def | 715–723 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `coe_signBlocksHom`, `continuous_signBlocksHom`](32-coe_signBlocksHom-and-1-more.md) | theorems | 726–732 | — | — | ⬜ | *not described yet* |
| 33 | [`signBlocksHom_surjective`](33-signBlocksHom_surjective.md) | theorem | 735–748 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `measurePreserving_signBlocksHom`, `integral_haarK_eq_integral_signBlocksHom`](34-measurePreserving_signBlocksHom-and-1-more.md) | theorems | 751–763 | — | — | ⬜ | *not described yet* |
| 35 | [`twoRho_subtype`](35-twoRho_subtype.md) | theorem | 766–781 | — | — | ⬜ | *not described yet* |
| 36 | [`integral_haarK_mul_left_of_density`](36-integral_haarK_mul_left_of_density.md) | theorem | 784–861 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Holomorphic/HighestVectorExtension.lean`](../../Holomorphic/HighestVectorExtension.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/FlenstedJensen/CasimirEigenfunction.lean`](../CasimirEigenfunction.lean/README.md)
<!-- /frag:index -->
