<!-- frag:readme file src/New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean -->
# `src/New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1103 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [ThetaKernelEstimates.lean](../../../../../../src/New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Fock.norm_sq_le_norm_sq_add_norm_mulVec_add_sq`](02-New.Fock.norm_sq_le_norm_sq_add_norm_mulVec_add_sq.md) | lemma | 70–81 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Fock.norm_fockInner_realHeisenbergOp_le`](03-New.Fock.norm_fockInner_realHeisenbergOp_le.md) | theorem | 84–178 | — | — | ⬜ | *not described yet* |
| 4 | [`firstMinimum_mul_le_hom`](04-firstMinimum_mul_le_hom.md) | theorem | 181–240 | — | — | ⬜ | *not described yet* |
| 5 | [`dataInner_traceChar`](05-dataInner_traceChar.md) | lemma | 243–302 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_pairHomInf_le_mul`](06-norm_pairHomInf_le_mul.md) | lemma | 305–325 | — | — | ⬜ | *not described yet* |
| 7 | [`le_norm_realCoord`](07-le_norm_realCoord.md) | lemma | 328–354 | — | — | ⬜ | *not described yet* |
| 8 | [`le_norm_realCoord_sub`](08-le_norm_realCoord_sub.md) | lemma | 357–371 | — | — | ⬜ | *not described yet* |
| 9 | [`tsum_inv_norm_realCoord_pow_le`](09-tsum_inv_norm_realCoord_pow_le.md) | lemma | 374–405 | — | — | ⬜ | *not described yet* |
| 10 | [`sum_dataInner_traceChar_div_card`](10-sum_dataInner_traceChar_div_card.md) | lemma | 408–457 | — | — | ⬜ | *not described yet* |
| 11 | [`modKernel_expect_traceChar`](11-modKernel_expect_traceChar.md) | lemma | 460–501 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_norm_modKernel_sub_fockInner_le`](12-exists_norm_modKernel_sub_fockInner_le.md) | theorem | 504–614 | — | — | ⬜ | *not described yet* |
| 13 | [`one_le_maxOpNorm`](13-one_le_maxOpNorm.md) | theorem | 617–647 | — | — | ⬜ | *not described yet* |
| 14 | [`eight_mul_pow_mul_two_pow_le`](14-eight_mul_pow_mul_two_pow_le.md) | lemma | 650–672 | — | — | ⬜ | *not described yet* |
| 15 | [`two_pow_mul_pow_f_le_b_pow_nStar`](15-two_pow_mul_pow_f_le_b_pow_nStar.md) | lemma | 675–688 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `two_mul_card_pow_three_le_nStar`, `eight_mul_card_sq_lt`](16-two_mul_card_pow_three_le_nStar-and-1-more.md) | theorems | 691–709 | — | — | ⬜ | *not described yet* |
| 17 | [`hasLargeGap_and_dsCoeff_eq_holMinors`](17-hasLargeGap_and_dsCoeff_eq_holMinors.md) | lemma | 712–725 | — | — | ⬜ | *not described yet* |
| 18 | [`integrable_tail_and_integral_le`](18-integrable_tail_and_integral_le.md) | lemma | 728–754 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_holMinorsPi_mul_pow_le`](19-norm_holMinorsPi_mul_pow_le.md) | lemma | 757–788 | — | — | ⬜ | *not described yet* |
| 20 | [`integrable_norm_holMinorsPi_mul_pow`](20-integrable_norm_holMinorsPi_mul_pow.md) | lemma | 791–806 | — | — | ⬜ | *not described yet* |
| 21 | [`integral_norm_holMinorsPi_sq_eq_inv_prod`](21-integral_norm_holMinorsPi_sq_eq_inv_prod.md) | lemma | 809–817 | — | — | ⬜ | *not described yet* |
| 22 | [`integral_norm_holMinorsPi_sq_pos`](22-integral_norm_holMinorsPi_sq_pos.md) | lemma | 820–834 | — | — | ⬜ | *not described yet* |
| 23 | [`integral_norm_holMinorsPi_mul_pow_le`](23-integral_norm_holMinorsPi_mul_pow_le.md) | theorem | 837–886 | — | — | ⬜ | *not described yet* |
| 24 | [`integrable_mul_holMinorsPi`](24-integrable_mul_holMinorsPi.md) | theorem | 889–920 | — | — | ⬜ | *not described yet* |
| 25 | [`integrable_holMinorsPi`](25-integrable_holMinorsPi.md) | theorem | 923–935 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_integral_mul_holMinorsPi_mul_le`](26-norm_integral_mul_holMinorsPi_mul_le.md) | lemma | 938–975 | — | — | ⬜ | *not described yet* |
| 27 | [`integral_mul_norm_apply_one_mul_le`](27-integral_mul_norm_apply_one_mul_le.md) | lemma | 978–1011 | — | — | ⬜ | *not described yet* |
| 28 | [`norm_apply_one_le_of_forall_isPeak`](28-norm_apply_one_le_of_forall_isPeak.md) | theorem | 1014–1103 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Holomorphic/ModelFunction.lean`](../../../../Lib/DiscreteSeries/Holomorphic/ModelFunction.lean/README.md) · [`src/Lib/DiscreteSeries/Holomorphic/PeaksAwayFromCusp.lean`](../../../../Lib/DiscreteSeries/Holomorphic/PeaksAwayFromCusp.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ExchangeData.lean`](../ExchangeData.lean/README.md)

**Used by files:** [`src/New/OneLift/ComparisonOperator/ProductsSpan.lean`](../ProductsSpan.lean/README.md)
<!-- /frag:index -->
