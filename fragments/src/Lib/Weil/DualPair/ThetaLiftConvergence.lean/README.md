<!-- frag:readme file src/Lib/Weil/DualPair/ThetaLiftConvergence.lean -->
# `src/Lib/Weil/DualPair/ThetaLiftConvergence.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 596 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [ThetaLiftConvergence.lean](../../../../../../src/Lib/Weil/DualPair/ThetaLiftConvergence.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_norm_le_of_isCompact`](02-exists_norm_le_of_isCompact.md) | lemma | 64–72 | — | — | ⬜ | *not described yet* |
| 3 | [`_root_.New.Space.exists_height_mul_inv_le_max`](03-_root_.New.Space.exists_height_mul_inv_le_max.md) | theorem | 75–146 | — | — | ⬜ | *not described yet* |
| 4 | [`_root_.New.Space.exists_reduction_norm_le_height`](04-_root_.New.Space.exists_reduction_norm_le_height.md) | theorem | 149–186 | — | — | ⬜ | *not described yet* |
| 5 | [`eventually_exists_norm_omega_le_mul_height_pow`](05-eventually_exists_norm_omega_le_mul_height_pow.md) | theorem | 189–223 | — | — | ⬜ | *not described yet* |
| 6 | [`_root_.New.norm_realPairWeil_le`](06-_root_.New.norm_realPairWeil_le.md) | theorem | 226–250 | — | — | ⬜ | *not described yet* |
| 7 | [`_root_.New.exists_norm_pairWeil_mul_real_le`](07-_root_.New.exists_norm_pairWeil_mul_real_le.md) | theorem | 253–288 | — | — | ⬜ | *not described yet* |
| 8 | [`Space.lift`](08-Space.lift.md) | def | 291–309 | — | — | ⬜ | *not described yet* |
| 9 | [`Space.ModerateWeight`](09-Space.ModerateWeight.md) | structure | 312–324 | — | — | ⬜ | *not described yet* |
| 10 | [`lift_mul_right`](10-lift_mul_right.md) | lemma | 327–331 | — | — | ⬜ | *not described yet* |
| 11 | [`swap`](11-swap.md) | abbrev | 334–346 | — | — | ⬜ | *not described yet* |
| 12 | [`theta_rat_mul`](12-theta_rat_mul.md) | lemma | 349–353 | — | — | ⬜ | *not described yet* |
| 13 | [`isAutomorphic`](13-isAutomorphic.md) | lemma | 356–364 | — | — | ⬜ | *not described yet* |
| 14 | [`moderate_growth`](14-moderate_growth.md) | lemma | 367–389 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `isModerate`, `fixesLeft_lift`](15-isModerate-and-1-more.md) | theorems | 392–405 | — | — | ⬜ | *not described yet* |
| 16 | [`lift_equivariant`](16-lift_equivariant.md) | lemma | 408–420 | — | — | ⬜ | *not described yet* |
| 17 | [`lift_omega_left`](17-lift_omega_left.md) | lemma | 423–433 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_norm_theta_mul_le`](18-exists_norm_theta_mul_le.md) | lemma | 436–453 | — | — | ⬜ | *not described yet* |
| 19 | [`integrable_theta_mul`](19-integrable_theta_mul.md) | lemma | 456–461 | — | — | ⬜ | *not described yet* |
| 20 | [`liftBilin`](20-liftBilin.md) | def | 464–474 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_clm_lift`](21-exists_clm_lift.md) | lemma | 477–483 | — | — | ⬜ | *not described yet* |
| 22 | [`continuous_lift`](22-continuous_lift.md) | lemma | 486–498 | — | — | ⬜ | *not described yet* |
| 23 | [`isModerate_lift`](23-isModerate_lift.md) | lemma | 501–515 | — | — | ⬜ | *not described yet* |
| 24 | [`isLinearMap_petersson_lift`](24-isLinearMap_petersson_lift.md) | lemma | 518–533 | — | — | ⬜ | *not described yet* |
| 25 | [`integrable_prod_weightFn`](25-integrable_prod_weightFn.md) | lemma | 536–559 | — | — | ⬜ | *not described yet* |
| 26 | [`integral_mul_lift_eq_integral_mul_lift_swap`](26-integral_mul_lift_eq_integral_mul_lift_swap.md) | lemma | 562–579 | — | — | ⬜ | *not described yet* |
| 27 | [`petersson_lift_eq_petersson_descent`](27-petersson_lift_eq_petersson_descent.md) | lemma | 582–596 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/RealConvolution.lean`](../../../Adelic/AutomorphicForms/RealConvolution.lean/README.md) · [`src/Lib/DiscreteSeries/CuspKernel.lean`](../../../DiscreteSeries/CuspKernel.lean/README.md) · [`src/Lib/Weil/DualPair/WeilAction.lean`](../WeilAction.lean/README.md)

**Used by files:** [`src/Lib/Weil/DualPair/KernelDecay.lean`](../KernelDecay.lean/README.md) · [`src/Lib/Weil/Lift.lean`](../../Lift.lean/README.md) · [`src/Lib/Weil/Periods/Unfolding.lean`](../../Periods/Unfolding.lean/README.md)
<!-- /frag:index -->
