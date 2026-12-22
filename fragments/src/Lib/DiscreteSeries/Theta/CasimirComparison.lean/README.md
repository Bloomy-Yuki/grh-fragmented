<!-- frag:readme file src/Lib/DiscreteSeries/Theta/CasimirComparison.lean -->
# `src/Lib/DiscreteSeries/Theta/CasimirComparison.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 495 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [CasimirComparison.lean](../../../../../../src/Lib/DiscreteSeries/Theta/CasimirComparison.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [`three_mul_sum_range_two_mul_sub_sq`](02-three_mul_sum_range_two_mul_sub_sq.md) | theorem | 49–57 | — | — | ⬜ | *not described yet* |
| 3 | [`three_mul_sum_sq_of_injOn`](03-three_mul_sum_sq_of_injOn.md) | theorem | 60–78 | — | — | ⬜ | *not described yet* |
| 4 | [`three_mul_sum_twoRho_sq`](04-three_mul_sum_twoRho_sq.md) | theorem | 81–101 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_twoRho_eq_zero`](05-sum_twoRho_eq_zero.md) | theorem | 104–111 | — | — | ⬜ | *not described yet* |
| 6 | [`HCParam.HasGap.two_mul_sum_lowestKType`](06-HCParam.HasGap.two_mul_sum_lowestKType.md) | theorem | 114–122 | — | — | ⬜ | *not described yet* |
| 7 | [`HCParam.HasGap.casimirValue_sub_centre`](07-HCParam.HasGap.casimirValue_sub_centre.md) | theorem | 125–148 | — | — | ⬜ | *not described yet* |
| 8 | [`FockDualPair.centredParam_injective`](08-FockDualPair.centredParam_injective.md) | theorem | 151–160 | — | — | ⬜ | *not described yet* |
| 9 | [`IsMatch.three_mul_sum_sq_sub_of_le`](09-IsMatch.three_mul_sum_sq_sub_of_le.md) | theorem | 163–205 | — | — | ⬜ | *not described yet* |
| 10 | [`IsMatch.three_mul_sum_sq_sub`](10-IsMatch.three_mul_sum_sq_sub.md) | theorem | 208–220 | — | — | ⬜ | *not described yet* |
| 11 | [`sum_add_scalar_mul_add_scalar`](11-sum_add_scalar_mul_add_scalar.md) | theorem | 223–240 | — | — | ⬜ | *not described yet* |
| 12 | [`sum_mul_eq_normal_order`](12-sum_mul_eq_normal_order.md) | theorem | 243–267 | — | — | ⬜ | *not described yet* |
| 13 | [`GlModule.centredCasimir`](13-GlModule.centredCasimir.md) | def | 270–274 | — | — | ⬜ | *not described yet* |
| 14 | [`GlModule.centredCasimir_apply`](14-GlModule.centredCasimir_apply.md) | theorem | 277–292 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `centre`, `raise`, `lower`, `quarticOp`, `quadraticOp`](15-centre-and-4-more.md) | definitions | 295–326 | — | — | ⬜ | *not described yet* |
| 16 | [`lower_mul_raise`](16-lower_mul_raise.md) | theorem | 329–336 | — | — | ⬜ | *not described yet* |
| 17 | [`lower_mul_lower`](17-lower_mul_lower.md) | theorem | 339–343 | — | — | ⬜ | *not described yet* |
| 18 | [`sum_columns_eq_quarticOp`](18-sum_columns_eq_quarticOp.md) | theorem | 346–359 | — | — | ⬜ | *not described yet* |
| 19 | [`sign_mul_sign`](19-sign_mul_sign.md) | theorem | 362–370 | — | — | ⬜ | *not described yet* |
| 20 | [`oscRows_E_sub_centre`](20-oscRows_E_sub_centre.md) | theorem | 373–388 | — | — | ⬜ | *not described yet* |
| 21 | [`swap_oscRows_E_sub_centre`](21-swap_oscRows_E_sub_centre.md) | theorem | 391–408 | — | — | ⬜ | *not described yet* |
| 22 | [`centredCasimir_oscRows`](22-centredCasimir_oscRows.md) | theorem | 411–426 | — | — | ⬜ | *not described yet* |
| 23 | [`centredCasimir_swap_oscRows`](23-centredCasimir_swap_oscRows.md) | theorem | 429–449 | — | — | ⬜ | *not described yet* |
| 24 | [`centredCasimir_swap_oscRows_eq_add`](24-centredCasimir_swap_oscRows_eq_add.md) | theorem | 452–457 | — | — | ⬜ | *not described yet* |
| 25 | [`sum_centredParam_sq`](25-sum_centredParam_sq.md) | theorem | 460–471 | — | — | ⬜ | *not described yet* |
| 26 | [`IsMatch.centred_casimirValue_eq`](26-IsMatch.centred_casimirValue_eq.md) | theorem | 474–495 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/CasimirEigenfunction.lean`](../../FlenstedJensen/CasimirEigenfunction.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/FockDualPair.lean`](../FockDualPair.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Theta/LocalCorrespondence.lean`](../LocalCorrespondence.lean/README.md)
<!-- /frag:index -->
