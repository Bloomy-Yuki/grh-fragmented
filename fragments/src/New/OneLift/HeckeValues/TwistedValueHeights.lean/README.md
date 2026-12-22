<!-- frag:readme file src/New/OneLift/HeckeValues/TwistedValueHeights.lean -->
# `src/New/OneLift/HeckeValues/TwistedValueHeights.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1138 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [TwistedValueHeights.lean](../../../../../../src/New/OneLift/HeckeValues/TwistedValueHeights.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.New.rationalU1_sup_integralU1_le_comap`](02-_root_.New.rationalU1_sup_integralU1_le_comap.md) | lemma | 73–94 | — | — | ⬜ | *not described yet* |
| 3 | [`_root_.New.exists_norm_le_norm_twisted_classSum`](03-_root_.New.exists_norm_le_norm_twisted_classSum.md) | theorem | 97–161 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_mul_eq_norm_map_le_norm_map_mul`](04-exists_mul_eq_norm_map_le_norm_map_mul.md) | theorem | 164–180 | — | — | ⬜ | *not described yet* |
| 5 | [`pointForm_mem_integralForms`](05-pointForm_mem_integralForms.md) | theorem | 183–200 | — | — | ⬜ | *not described yet* |
| 6 | [`CriticalPair.trivialLiftClassSum`](06-CriticalPair.trivialLiftClassSum.md) | def | 203–219 | — | — | ⬜ | *not described yet* |
| 7 | [`CriticalPair.trivialLiftClassSum_mem`](07-CriticalPair.trivialLiftClassSum_mem.md) | theorem | 222–247 | — | — | ⬜ | *not described yet* |
| 8 | [`CriticalPair.smul_apply_trivialLiftClassSum`](08-CriticalPair.smul_apply_trivialLiftClassSum.md) | theorem | 250–294 | — | — | ⬜ | *not described yet* |
| 9 | [`CriticalPair.kernelForm_eq_modKernelStdSpace_of_hasEmptyRow`](09-CriticalPair.kernelForm_eq_modKernelStdSpace_of_hasEmptyRow.md) | lemma | 297–316 | — | — | ⬜ | *not described yet* |
| 10 | [`twistRow`](10-twistRow.md) | def | 319–326 | — | — | ⬜ | *not described yet* |
| 11 | [`testColumn`](11-testColumn.md) | def | 329–341 | — | — | ⬜ | *not described yet* |
| 12 | [`testColumn_injective`](12-testColumn_injective.md) | lemma | 344–353 | — | — | ⬜ | *not described yet* |
| 13 | [`inner_pointForm_kernelForm`](13-inner_pointForm_kernelForm.md) | theorem | 356–453 | — | — | ⬜ | *not described yet* |
| 14 | [`isTestForm_trivialLiftClassSum_pointForm`](14-isTestForm_trivialLiftClassSum_pointForm.md) | theorem | 456–577 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_isTestForm_inner_kernelForm_eq`](15-exists_isTestForm_inner_kernelForm_eq.md) | theorem | 580–668 | — | — | ⬜ | *not described yet* |
| 16 | [`modKernel_div_apply`](16-modKernel_div_apply.md) | lemma | 671–680 | — | — | ⬜ | *not described yet* |
| 17 | [`norm_map_mul_le_iff_le_div`](17-norm_map_mul_le_iff_le_div.md) | lemma | 683–688 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_root_prod_integralAlgebraicPart`](18-exists_root_prod_integralAlgebraicPart.md) | lemma | 691–721 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_isTestForm_le_norm_inner_trivialLift`](19-exists_isTestForm_le_norm_inner_trivialLift.md) | theorem | 724–884 | — | — | ⬜ | *not described yet* |
| 20 | [`heightLe_inv_ratio`](20-heightLe_inv_ratio.md) | theorem | 887–1002 | — | — | ⬜ | *not described yet* |
| 21 | [`isMainPair_lowerPoint_exchangePair_none`](21-isMainPair_lowerPoint_exchangePair_none.md) | lemma | 1005–1026 | — | — | ⬜ | *not described yet* |
| 22 | [`isRamified_lowerPoint_exchangePair`](22-isRamified_lowerPoint_exchangePair.md) | lemma | 1029–1038 | — | — | ⬜ | *not described yet* |
| 23 | [`heckeValueProd_eq_mul_prod_ratio_sq`](23-heckeValueProd_eq_mul_prod_ratio_sq.md) | lemma | 1041–1059 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_heckeValueProd_eq_mul_prod_ratio`](24-exists_heckeValueProd_eq_mul_prod_ratio.md) | lemma | 1062–1100 | — | — | ⬜ | *not described yet* |
| 25 | [`heightLe_inv_heckeValueProd_div`](25-heightLe_inv_heckeValueProd_div.md) | theorem | 1103–1138 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Congruences/GaloisRepresentations/SelmerHypotheses.lean`](../../../Congruences/GaloisRepresentations/SelmerHypotheses.lean/README.md) · [`src/New/Derivatives/Sharpness/BoundAttained.lean`](../../../Derivatives/Sharpness/BoundAttained.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ThreeExchanges.lean`](../../ComparisonOperator/ThreeExchanges.lean/README.md) · [`src/New/OneLift/FalseLifts/PeriodsOfFalseLifts.lean`](../../FalseLifts/PeriodsOfFalseLifts.lean/README.md) · [`src/New/OneLift/HeckeValues/AlgebraicPartSize.lean`](../AlgebraicPartSize.lean/README.md) · [`src/New/OneLift/HeckeValues/CentralAction.lean`](../CentralAction.lean/README.md)

**Used by files:** [`src/New/OneLift/LiftVolumeHeight.lean`](../../LiftVolumeHeight.lean/README.md)
<!-- /frag:index -->
