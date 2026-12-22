<!-- frag:readme file src/New/Determinant/Exchange/ExplicitMatching.lean -->
# `src/New/Determinant/Exchange/ExplicitMatching.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 990 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [ExplicitMatching.lean](../../../../../../src/New/Determinant/Exchange/ExplicitMatching.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–82 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `blockSigns`, `posBlockEmb`](02-blockSigns-and-1-more.md) | definitions | 85–93 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `coe_inv_posBlockEmb`, `posBlockEmb_mem_blockDiagAlg`](03-coe_inv_posBlockEmb-and-1-more.md) | theorems | 96–109 | — | — | ⬜ | *not described yet* |
| 4 | [`principalMinor_posBlockEmb_eq_det`](04-principalMinor_posBlockEmb_eq_det.md) | lemma | 112–119 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `principalMinor_posBlockEmb_eq_one`, `card_neg_blockSigns`, `continuous_posBlockEmb`](05-principalMinor_posBlockEmb_eq_one-and-2-more.md) | theorems | 122–139 | — | — | ⬜ | *not described yet* |
| 6 | [`matchedPoly`](06-matchedPoly.md) | def | 142–151 | — | — | ⬜ | *not described yet* |
| 7 | [`matchedPoly_smul`](07-matchedPoly_smul.md) | lemma | 154–160 | — | — | ⬜ | *not described yet* |
| 8 | [`posFockVector`](08-posFockVector.md) | abbrev | 163–171 | — | — | ⬜ | *not described yet* |
| 9 | [`differentiable_apply_bind₁_pow_smul`](09-differentiable_apply_bind1_pow_smul.md) | lemma | 174–181 | — | — | ⬜ | *not described yet* |
| 10 | [`realPairWeil_stackedDetProd`](10-realPairWeil_stackedDetProd.md) | lemma | 184–218 | — | — | ⬜ | *not described yet* |
| 11 | [`realPairWeil_matchedPoly`](11-realPairWeil_matchedPoly.md) | lemma | 221–251 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `standardFrame`, `frameTorus`](12-standardFrame-and-1-more.md) | definitions | 254–263 | — | — | ⬜ | *not described yet* |
| 13 | [`det_frameTorus`](13-det_frameTorus.md) | lemma | 266–270 | — | — | ⬜ | *not described yet* |
| 14 | [`stackedDet_standardFrame`](14-stackedDet_standardFrame.md) | lemma | 273–283 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_mul_eq_circle_mean`](15-exists_mul_eq_circle_mean.md) | lemma | 286–380 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_eval_stackedDet_eq`](16-exists_eval_stackedDet_eq.md) | lemma | 383–401 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_stackedDetProd_eq_sum_unitary`](17-exists_stackedDetProd_eq_sum_unitary.md) | lemma | 404–441 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_mul_apply_eq_apply_matchedPoly`](18-exists_mul_apply_eq_apply_matchedPoly.md) | lemma | 444–528 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_clm_eq_thetaIntegral_modDatum`](19-exists_clm_eq_thetaIntegral_modDatum.md) | lemma | 531–562 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_linearMap_eq_integral_modKernel`](20-exists_linearMap_eq_integral_modKernel.md) | lemma | 565–588 | — | — | ⬜ | *not described yet* |
| 21 | [`integral_modKernel_stackedDetProd`](21-integral_modKernel_stackedDetProd.md) | lemma | 591–642 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_stdClassSum_eq_of_exchange`](22-exists_stdClassSum_eq_of_exchange.md) | lemma | 645–710 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_stdClassSum_eq_mul_integral_modKernel`](23-exists_stdClassSum_eq_mul_integral_modKernel.md) | theorem | 713–810 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_mul_stdClassSum_eq_integral_modKernel`](24-exists_mul_stdClassSum_eq_integral_modKernel.md) | lemma | 813–894 | — | — | ⬜ | *not described yet* |
| 25 | [`areMatched_det_one`](25-areMatched_det_one.md) | lemma | 897–911 | — | — | ⬜ | *not described yet* |
| 26 | [`integral_one_quotMeasure_of_isEmpty`](26-integral_one_quotMeasure_of_isEmpty.md) | lemma | 914–932 | — | — | ⬜ | *not described yet* |
| 27 | [`matchedPoly_of_isEmpty`](27-matchedPoly_of_isEmpty.md) | lemma | 935–943 | — | — | ⬜ | *not described yet* |
| 28 | [`modKernel_one_of_isEmpty`](28-modKernel_one_of_isEmpty.md) | lemma | 946–964 | — | — | ⬜ | *not described yet* |
| 29 | [`integral_modKernel_matchedPoly_of_isEmpty`](29-integral_modKernel_matchedPoly_of_isEmpty.md) | lemma | 967–990 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/Polarisation.lean`](../../../../Lib/GLn/SchurModule/Polarisation.lean/README.md) · [`src/New/Determinant/Exchange/TheoremForPartners.lean`](../TheoremForPartners.lean/README.md) · [`src/New/OneLift/ComparisonOperator/DeterminantProducts.lean`](../../../OneLift/ComparisonOperator/DeterminantProducts.lean/README.md) · [`src/New/OneLift/ComparisonOperator/OneExchange.lean`](../../../OneLift/ComparisonOperator/OneExchange.lean/README.md)

**Used by files:** [`src/New/OneLift/ComparisonOperator/ThreeExchanges.lean`](../../../OneLift/ComparisonOperator/ThreeExchanges.lean/README.md)
<!-- /frag:index -->
