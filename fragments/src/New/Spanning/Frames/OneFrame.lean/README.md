<!-- frag:readme file src/New/Spanning/Frames/OneFrame.lean -->
# `src/New/Spanning/Frames/OneFrame.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 837 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [OneFrame.lean](../../../../../../src/New/Spanning/Frames/OneFrame.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–44 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_ne_zero_of_pivotL1Norm_ne_zero`](02-exists_ne_zero_of_pivotL1Norm_ne_zero.md) | lemma | 47–64 | — | — | ⬜ | *not described yet* |
| 3 | [`lintegral_partialCorrelation_sq_le`](03-lintegral_partialCorrelation_sq_le.md) | lemma | 67–85 | — | — | ⬜ | *not described yet* |
| 4 | [`measurable_weightedSquareSum`](04-measurable_weightedSquareSum.md) | lemma | 88–108 | — | — | ⬜ | *not described yet* |
| 5 | [`fixesLeft_weightedSquare_and_eq_zero`](05-fixesLeft_weightedSquare_and_eq_zero.md) | lemma | 111–136 | — | — | ⬜ | *not described yet* |
| 6 | [`fixesLeft_weightedSquareSum_and_eq_zero`](06-fixesLeft_weightedSquareSum_and_eq_zero.md) | lemma | 139–177 | — | — | ⬜ | *not described yet* |
| 7 | [`pivotL1Norm_sq_le`](07-pivotL1Norm_sq_le.md) | lemma | 180–212 | — | — | ⬜ | *not described yet* |
| 8 | [`pivotL1Norm_sq_le_of_floorMassLe_one`](08-pivotL1Norm_sq_le_of_floorMassLe_one.md) | lemma | 215–223 | — | — | ⬜ | *not described yet* |
| 9 | [`weightedSquareIntegral_eq_add_succ`](09-weightedSquareIntegral_eq_add_succ.md) | lemma | 226–238 | — | — | ⬜ | *not described yet* |
| 10 | [`weightedSquareIntegral_le_weightedSquareIntegral_zero`](10-weightedSquareIntegral_le_weightedSquareIntegral_zero.md) | lemma | 241–254 | — | — | ⬜ | *not described yet* |
| 11 | [`Gauge.lintegral_invDepthWeight_floorMeasure_le`](11-Gauge.lintegral_invDepthWeight_floorMeasure_le.md) | lemma | 257–297 | — | — | ⬜ | *not described yet* |
| 12 | [`Gauge.lintegral_invDepthWeight_descConv_le`](12-Gauge.lintegral_invDepthWeight_descConv_le.md) | lemma | 300–324 | — | — | ⬜ | *not described yet* |
| 13 | [`PlaceData.IsPairingKernel.lintegral_weightedSquare_le_weightedSquareSum`](13-PlaceData.IsPairingKernel.lintegral_weightedSquare_le_weight.md) | lemma | 327–351 | — | — | ⬜ | *not described yet* |
| 14 | [`lintegral_weightedSquareIntegral_le_of_lintegral_le`](14-lintegral_weightedSquareIntegral_le_of_lintegral_le.md) | theorem | 354–379 | — | — | ⬜ | *not described yet* |
| 15 | [`PlaceData.IsPairingKernel.enorm_partialCorrelation_mul_of_mem_unipotentBelow`](15-PlaceData.IsPairingKernel.enorm_partialCorrelation_mul_of_me.md) | lemma | 382–398 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `Gauge.closeMass`, `Gauge.cutSquare`, `Gauge.climbConst`](16-Gauge.closeMass-and-2-more.md) | definitions | 401–417 | — | — | ⬜ | *not described yet* |
| 17 | [`Gauge.closeMass_mul_mul`](17-Gauge.closeMass_mul_mul.md) | lemma | 420–433 | — | — | ⬜ | *not described yet* |
| 18 | [`Gauge.measurable_cutSquare`](18-Gauge.measurable_cutSquare.md) | lemma | 436–443 | — | — | ⬜ | *not described yet* |
| 19 | [`Gauge.exists_centre_of_isNear`](19-Gauge.exists_centre_of_isNear.md) | lemma | 446–491 | — | — | ⬜ | *not described yet* |
| 20 | [`Gauge.lintegral_cutSquare_le`](20-Gauge.lintegral_cutSquare_le.md) | lemma | 494–586 | — | — | ⬜ | *not described yet* |
| 21 | [`Gauge.exists_factor_cutSquare_le`](21-Gauge.exists_factor_cutSquare_le.md) | lemma | 589–652 | — | — | ⬜ | *not described yet* |
| 22 | [`Gauge.lintegral_weightedSquare_le`](22-Gauge.lintegral_weightedSquare_le.md) | theorem | 655–701 | — | — | ⬜ | *not described yet* |
| 23 | [`Gauge.lintegral_weightedSquareIntegral_le`](23-Gauge.lintegral_weightedSquareIntegral_le.md) | theorem | 704–714 | — | — | ⬜ | *not described yet* |
| 24 | [`PlaceData.headDensity_sq_mul_eq_modulus`](24-PlaceData.headDensity_sq_mul_eq_modulus.md) | lemma | 717–740 | — | — | ⬜ | *not described yet* |
| 25 | [`Gauge.headDensity_mul_lintegral_le_mul_pairingNormSq`](25-Gauge.headDensity_mul_lintegral_le_mul_pairingNormSq.md) | theorem | 743–837 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Frames/Densities.lean`](../Densities.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/FiniteDepth.lean`](../FiniteDepth.lean/README.md) · [`src/New/Spanning/Frames/Gains.lean`](../Gains.lean/README.md)
<!-- /frag:index -->
