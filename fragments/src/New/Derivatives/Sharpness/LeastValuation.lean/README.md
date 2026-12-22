<!-- frag:readme file src/New/Derivatives/Sharpness/LeastValuation.lean -->
# `src/New/Derivatives/Sharpness/LeastValuation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 666 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [LeastValuation.lean](../../../../../../src/New/Derivatives/Sharpness/LeastValuation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`IsLowestTerm`](02-IsLowestTerm.md) | def | 60–63 | — | — | ⬜ | *not described yet* |
| 3 | [`IsLowestTerm.mul`](03-IsLowestTerm.mul.md) | lemma | 66–88 | — | — | ⬜ | *not described yet* |
| 4 | [`IsLowestTerm.prod`](04-IsLowestTerm.prod.md) | lemma | 91–101 | — | — | ⬜ | *not described yet* |
| 5 | [`IsLowestTerm.pow`](05-IsLowestTerm.pow.md) | lemma | 104–108 | — | — | ⬜ | *not described yet* |
| 6 | [`copySubst`](06-copySubst.md) | def | 111–117 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `hasSubst_sum_smul_X`, `copySubst_apply`](07-hasSubst_sum_smul_X-and-1-more.md) | theorems | 120–130 | — | — | ⬜ | *not described yet* |
| 8 | [`pderiv_copySubst`](08-pderiv_copySubst.md) | lemma | 133–142 | — | — | ⬜ | *not described yet* |
| 9 | [`map_copySubst`](09-map_copySubst.md) | lemma | 145–149 | — | — | ⬜ | *not described yet* |
| 10 | [`killCompl_copySubst`](10-killCompl_copySubst.md) | lemma | 152–166 | — | — | ⬜ | *not described yet* |
| 11 | [`rescale_copySubst`](11-rescale_copySubst.md) | lemma | 169–184 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `mapDomain_fst_apply`, `prod_factorial_mapDomain_fst`](12-mapDomain_fst_apply-and-1-more.md) | theorems | 187–200 | — | — | ⬜ | *not described yet* |
| 13 | [`prod_factorial_mul_coeff_copySubst`](13-prod_factorial_mul_coeff_copySubst.md) | lemma | 203–226 | — | — | ⬜ | *not described yet* |
| 14 | [`coeff_copySubst`](14-coeff_copySubst.md) | lemma | 229–243 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_coeff_copySubst_le`](15-norm_coeff_copySubst_le.md) | lemma | 246–257 | — | — | ⬜ | *not described yet* |
| 16 | [`padicInt_sum_four_squares`](16-padicInt_sum_four_squares.md) | lemma | 260–268 | — | — | ⬜ | *not described yet* |
| 17 | [`LeastValLE`](17-LeastValLE.md) | def | 271–288 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `constantCoeff_thetaProd`, `isLowestTerm_thetaProd`, `LeastValLE.mono`, `leastValLE_zero`](18-constantCoeff_thetaProd-and-3-more.md) | theorems | 291–321 | — | — | ⬜ | *not described yet* |
| 19 | [`LeastValLE.add`](19-LeastValLE.add.md) | lemma | 324–337 | — | — | ⬜ | *not described yet* |
| 20 | [`leastValLE_of_copySubst`](20-leastValLE_of_copySubst.md) | lemma | 340–369 | — | — | ⬜ | *not described yet* |
| 21 | [`leastValLE_of_rescale`](21-leastValLE_of_rescale.md) | lemma | 372–390 | — | — | ⬜ | *not described yet* |
| 22 | [`LeastValLE.exists_monomial`](22-LeastValLE.exists_monomial.md) | lemma | 393–421 | — | — | ⬜ | *not described yet* |
| 23 | [`prod_rescale_theta_mem`](23-prod_rescale_theta_mem.md) | lemma | 424–457 | — | — | ⬜ | *not described yet* |
| 24 | [`scaledThetaProd`](24-scaledThetaProd.md) | def | 460–465 | — | — | ⬜ | *not described yet* |
| 25 | [`constantCoeff_scaledThetaProd`](25-constantCoeff_scaledThetaProd.md) | lemma | 468–476 | — | — | ⬜ | *not described yet* |
| 26 | [`scaledThetaProd_eq_prod_subst`](26-scaledThetaProd_eq_prod_subst.md) | lemma | 479–488 | — | — | ⬜ | *not described yet* |
| 27 | [`scaledThetaProd_mem`](27-scaledThetaProd_mem.md) | lemma | 491–507 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_scaledThetaProd_mul_eq_one`](28-exists_scaledThetaProd_mul_eq_one.md) | lemma | 510–528 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_scaledThetaProd_mem_mul_eq_one`](29-exists_scaledThetaProd_mem_mul_eq_one.md) | lemma | 531–548 | — | — | ⬜ | *not described yet* |
| 30 | [`leastValLE_of_unit_coefficients`](30-leastValLE_of_unit_coefficients.md) | lemma | 551–590 | — | — | ⬜ | *not described yet* |
| 31 | [`leastValLE_zero_of_span`](31-leastValLE_zero_of_span.md) | lemma | 593–631 | — | — | ⬜ | *not described yet* |
| 32 | [`rescale_mem_range_seriesToCp_of_mem_multiSeriesRing`](32-rescale_mem_range_seriesToCp_of_mem_multiSeriesRing.md) | lemma | 634–666 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Derivatives/Sharpness/OneCurve.lean`](../OneCurve.lean/README.md)

**Used by files:** [`src/New/Derivatives/Sharpness/Couplings.lean`](../Couplings.lean/README.md)
<!-- /frag:index -->
