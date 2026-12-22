<!-- frag:readme file src/New/Derivatives/Sharpness/Couplings.lean -->
# `src/New/Derivatives/Sharpness/Couplings.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 669 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [Couplings.lean](../../../../../../src/New/Derivatives/Sharpness/Couplings.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`IsCouplingFamily`](02-IsCouplingFamily.md) | structure | 52–61 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `powerDegree`, `partnerDegree`](03-powerDegree-and-1-more.md) | definitions | 64–72 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `powerDegree_apply_of_mem`, `powerDegree_apply_of_notMem`, `partnerDegree_apply`, `degree_powerDegree`](04-powerDegree_apply_of_mem-and-3-more.md) | theorems | 75–92 | — | — | ⬜ | *not described yet* |
| 5 | [`degree_partnerDegree`](05-degree_partnerDegree.md) | lemma | 95–101 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_pderiv_mul_expSubst`](06-exists_pderiv_mul_expSubst.md) | lemma | 104–133 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_pderiv_mul_eq_smul`](07-exists_pderiv_mul_eq_smul.md) | lemma | 136–156 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_jet_mul_prod_X`](08-exists_jet_mul_prod_X.md) | lemma | 159–181 | — | — | ⬜ | *not described yet* |
| 9 | [`pairExponent`](09-pairExponent.md) | def | 184–186 | — | — | ⬜ | *not described yet* |
| 10 | [`mapDomain_fst_pairExponent`](10-mapDomain_fst_pairExponent.md) | lemma | 189–192 | — | — | ⬜ | *not described yet* |
| 11 | [`prod_factorial_pairExponent`](11-prod_factorial_pairExponent.md) | lemma | 195–207 | — | — | ⬜ | *not described yet* |
| 12 | [`IsCouplingFamily.isLowestTerm_pderiv_couplingSum`](12-IsCouplingFamily.isLowestTerm_pderiv_couplingSum.md) | lemma | 210–244 | — | — | ⬜ | *not described yet* |
| 13 | [`isLowestTerm_zero_one`](13-isLowestTerm_zero_one.md) | lemma | 247–255 | — | — | ⬜ | *not described yet* |
| 14 | [`IsCouplingFamily.norm_coeff_powerDegree`](14-IsCouplingFamily.norm_coeff_powerDegree.md) | lemma | 258–294 | — | — | ⬜ | *not described yet* |
| 15 | [`couplingSubst`](15-couplingSubst.md) | def | 297–301 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_couplingSubst_le_one`](16-norm_couplingSubst_le_one.md) | lemma | 304–308 | — | — | ⬜ | *not described yet* |
| 17 | [`pderiv_prod_copySubst_couplingSubst`](17-pderiv_prod_copySubst_couplingSubst.md) | lemma | 311–330 | — | — | ⬜ | *not described yet* |
| 18 | [`coeff_prod_copySubst_rescale`](18-coeff_prod_copySubst_rescale.md) | lemma | 333–340 | — | — | ⬜ | *not described yet* |
| 19 | [`monomial_mul_prod_X_partner`](19-monomial_mul_prod_X_partner.md) | lemma | 343–352 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_jet_prod_copySubst_couplingSubst`](20-exists_jet_prod_copySubst_couplingSubst.md) | lemma | 355–378 | — | — | ⬜ | *not described yet* |
| 21 | [`IsCouplingFamily.norm_coeff_pairExponent`](21-IsCouplingFamily.norm_coeff_pairExponent.md) | lemma | 381–444 | — | — | ⬜ | *not described yet* |
| 22 | [`varpiValuation_mul_add_one_of_inert`](22-varpiValuation_mul_add_one_of_inert.md) | lemma | 447–458 | — | — | ⬜ | *not described yet* |
| 23 | [`norm_pow_div_of_inert`](23-norm_pow_div_of_inert.md) | lemma | 461–474 | — | — | ⬜ | *not described yet* |
| 24 | [`one_lt_norm_pow_div_of_inert`](24-one_lt_norm_pow_div_of_inert.md) | lemma | 477–486 | — | — | ⬜ | *not described yet* |
| 25 | [`isUnit_of_rescale_thetaProd_eq`](25-isUnit_of_rescale_thetaProd_eq.md) | lemma | 489–502 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_prod_rescale_rescale_thetaProd_eq`](26-exists_prod_rescale_rescale_thetaProd_eq.md) | lemma | 505–530 | — | — | ⬜ | *not described yet* |
| 27 | [`leastValLE_partnerDegree_of_isCouplingFamily`](27-leastValLE_partnerDegree_of_isCouplingFamily.md) | lemma | 533–607 | — | — | ⬜ | *not described yet* |
| 28 | [`leastValLE_six_of_isCouplingFamily`](28-leastValLE_six_of_isCouplingFamily.md) | lemma | 610–669 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Derivatives/Sharpness/LeastValuation.lean`](../LeastValuation.lean/README.md)

**Used by files:** [`src/New/Derivatives/Sharpness/Cases.lean`](../Cases.lean/README.md)
<!-- /frag:index -->
