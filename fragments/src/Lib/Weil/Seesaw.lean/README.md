<!-- frag:readme file src/Lib/Weil/Seesaw.lean -->
# `src/Lib/Weil/Seesaw.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 791 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [Seesaw.lean](../../../../../src/Lib/Weil/Seesaw.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `kernelPair`, `modLift`, `modTransposedLift`](02-kernelPair-and-2-more.md) | definitions | 78–101 | — | — | ⬜ | *not described yet* |
| 3 | [`pairWeil_modDatum_single`](03-pairWeil_modDatum_single.md) | theorem | 104–131 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `IsConjKernelPair`, `IsEdgeFamily`](04-IsConjKernelPair-and-1-more.md) | definitions | 134–148 | — | — | ⬜ | *not described yet* |
| 5 | [`isConjKernelPair_kernelPair`](05-isConjKernelPair_kernelPair.md) | theorem | 151–170 | — | — | ⬜ | *not described yet* |
| 6 | [`isEdgeFamily_of_paramsCorrespond`](06-isEdgeFamily_of_paramsCorrespond.md) | theorem | 173–191 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `pairLift`, `pairTransposedLift`, `IsPairEdge`](07-pairLift-and-2-more.md) | definitions | 194–228 | — | — | ⬜ | *not described yet* |
| 8 | [`isPairEdge_of_isJointHarmonic`](08-isPairEdge_of_isJointHarmonic.md) | lemma | 231–245 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `IsEdgeFamily.isPairEdge`, `IsEdgeFamily.isPairEdge_star`, `IsPairEdge.isCuspKernel`, `IsPairEdge.isCuspKernel_star`](09-IsEdgeFamily.isPairEdge-and-3-more.md) | theorems | 248–278 | — | — | ⬜ | *not described yet* |
| 10 | [`IsPairEdge.isArrow`](10-IsPairEdge.isArrow.md) | lemma | 281–292 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `IsPairEdge.isArrow_lift`, `IsPairEdge.isArrow_swap_star`, `IsPairEdge.isArrow_swap`](11-IsPairEdge.isArrow_lift-and-2-more.md) | theorems | 295–322 | — | — | ⬜ | *not described yet* |
| 12 | [`IsPairEdge.exists_lift_eq_realConv`](12-IsPairEdge.exists_lift_eq_realConv.md) | lemma | 325–344 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_integral_realConv_mul_realConv`](13-exists_integral_realConv_mul_realConv.md) | lemma | 347–361 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `IsConjKernelPair.form_mem_rapidFunctions`, `IsEdgeFamily.isArrow_lift`](14-IsConjKernelPair.form_mem_rapidFunctions-and-1-more.md) | theorems | 364–381 | — | — | ⬜ | *not described yet* |
| 15 | [`IsEdgeFamily.isArrow_swap`](15-IsEdgeFamily.isArrow_swap.md) | theorem | 384–392 | — | — | ⬜ | *not described yet* |
| 16 | [`IsEdgeFamily.isArrow_modDatum`](16-IsEdgeFamily.isArrow_modDatum.md) | theorem | 395–403 | — | — | ⬜ | *not described yet* |
| 17 | [`IsEdgeFamily.exists_lift_eq_realConv`](17-IsEdgeFamily.exists_lift_eq_realConv.md) | theorem | 406–416 | — | — | ⬜ | *not described yet* |
| 18 | [`IsEdgeFamily.petersson_lift_eq_mul_inner_modTransposedLift`](18-IsEdgeFamily.petersson_lift_eq_mul_inner_modTransposedLift.md) | theorem | 419–458 | — | — | ⬜ | *not described yet* |
| 19 | [`Space.height_reindex`](19-Space.height_reindex.md) | lemma | 461–490 | — | — | ⬜ | *not described yet* |
| 20 | [`Space.integrable_moderate_mul_forms`](20-Space.integrable_moderate_mul_forms.md) | lemma | 493–504 | — | — | ⬜ | *not described yet* |
| 21 | [`Space.periodPairing`](21-Space.periodPairing.md) | def | 507–526 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `Exchange.IsEdgeFamily.isConjKernelPair_source`, `Exchange.IsEdgeFamily.isConjKernelPair_target`](22-Exchange.IsEdgeFamily.isConjKernelPair_source-and-1-more.md) | theorems | 529–544 | — | — | ⬜ | *not described yet* |
| 23 | [`Exchange.integrable_kernel_mul_forms`](23-Exchange.integrable_kernel_mul_forms.md) | lemma | 547–561 | — | — | ⬜ | *not described yet* |
| 24 | [`Exchange.exists_continuousLinearMap_eq_integral_kernel_mul_forms`](24-Exchange.exists_continuousLinearMap_eq_integral_kernel_mul_f.md) | lemma | 564–600 | — | — | ⬜ | *not described yet* |
| 25 | [`Exchange.integrable_mul_weight_mul_forms`](25-Exchange.integrable_mul_weight_mul_forms.md) | lemma | 603–619 | — | — | ⬜ | *not described yet* |
| 26 | [`Exchange.integral_kernel_mul_forms_eq_integral_periodPairing`](26-Exchange.integral_kernel_mul_forms_eq_integral_periodPairing.md) | lemma | 622–656 | — | — | ⬜ | *not described yet* |
| 27 | [`Exchange.IsSeesawMatched`](27-Exchange.IsSeesawMatched.md) | def | 659–689 | — | — | ⬜ | *not described yet* |
| 28 | [`Exchange.seesaw_periods`](28-Exchange.seesaw_periods.md) | lemma | 692–791 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/KernelLaws.lean`](../DualPair/KernelLaws.lean/README.md) · [`src/Lib/Weil/Lift.lean`](../Lift.lean/README.md)

**Used by files:** [`src/New/Determinant/Exchange/OneSquare.lean`](../../../New/Determinant/Exchange/OneSquare.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../../../New/UpperBound/Objects/Rows.lean/README.md)
<!-- /frag:index -->
