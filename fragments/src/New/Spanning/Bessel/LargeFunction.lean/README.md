<!-- frag:readme file src/New/Spanning/Bessel/LargeFunction.lean -->
# `src/New/Spanning/Bessel/LargeFunction.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 825 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [LargeFunction.lean](../../../../../../src/New/Spanning/Bessel/LargeFunction.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`New.DiscreteSeries.UnitarySignFrame`](02-New.DiscreteSeries.UnitarySignFrame.md) | class | 54–59 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Filling.IsDiscreteSeriesBessel`](03-New.Filling.IsDiscreteSeriesBessel.md) | structure | 62–91 | — | — | ⬜ | *not described yet* |
| 4 | [`lintegral_unfold_besselGraphMeasure`](04-lintegral_unfold_besselGraphMeasure.md) | lemma | 94–128 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_sub_one_mul_frameCols_eq`](05-exists_sub_one_mul_frameCols_eq.md) | lemma | 131–150 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_sub_one_mul_definiteCols_eq`](06-exists_sub_one_mul_definiteCols_eq.md) | lemma | 153–164 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_besselGraph_fst_eq`](07-exists_besselGraph_fst_eq.md) | lemma | 167–183 | — | — | ⬜ | *not described yet* |
| 8 | [`besselPairHom`](08-besselPairHom.md) | def | 186–192 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `isProperMap_besselPairHom_fst`, `subOnePair_besselPairHom_fst`, `besselPairHom_snd_val`, `subOnePair_besselPairHom_snd`](09-isProperMap_besselPairHom_fst-and-3-more.md) | theorems | 195–221 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_frame_mulVec_le`](10-norm_frame_mulVec_le.md) | lemma | 224–235 | — | — | ⬜ | *not described yet* |
| 11 | [`IsPosition.exists_mul_eq_frameCols_and_besselLength_le`](11-IsPosition.exists_mul_eq_frameCols_and_besselLength_le.md) | lemma | 238–305 | — | — | ⬜ | *not described yet* |
| 12 | [`initCols_eq_of_frame`](12-initCols_eq_of_frame.md) | lemma | 308–323 | — | — | ⬜ | *not described yet* |
| 13 | [`lowersFlag_besselPairHom`](13-lowersFlag_besselPairHom.md) | lemma | 326–336 | — | — | ⬜ | *not described yet* |
| 14 | [`inducesOn_besselPairHom`](14-inducesOn_besselPairHom.md) | lemma | 339–355 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_besselPairHom_fst_eq`](15-exists_besselPairHom_fst_eq.md) | lemma | 358–384 | — | — | ⬜ | *not described yet* |
| 16 | [`mul_sqrt_mul_pow_le_pow`](16-mul_sqrt_mul_pow_le_pow.md) | lemma | 387–400 | — | — | ⬜ | *not described yet* |
| 17 | [`IsSteep.exists_stationary_point`](17-IsSteep.exists_stationary_point.md) | theorem | 403–482 | — | — | ⬜ | *not described yet* |
| 18 | [`measurePreserving_unfold_besselGraphMeasure`](18-measurePreserving_unfold_besselGraphMeasure.md) | lemma | 485–502 | — | — | ⬜ | *not described yet* |
| 19 | [`besselBallVolume`](19-besselBallVolume.md) | def | 505–512 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `besselBallVolume_ne_top`, `besselBallVolume_ne_zero`](20-besselBallVolume_ne_top-and-1-more.md) | theorems | 515–527 | — | — | ⬜ | *not described yet* |
| 21 | [`lintegral_decay_le_besselBallVolume`](21-lintegral_decay_le_besselBallVolume.md) | lemma | 530–546 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_dsCoeffInFrame_le`](22-norm_dsCoeffInFrame_le.md) | lemma | 549–560 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `continuous_besselIntegrand`, `enorm_besselIntegrand`](23-continuous_besselIntegrand-and-1-more.md) | theorems | 563–577 | — | — | ⬜ | *not described yet* |
| 24 | [`lintegral_enorm_besselIntegrand_le`](24-lintegral_enorm_besselIntegrand_le.md) | lemma | 580–589 | — | — | ⬜ | *not described yet* |
| 25 | [`integrable_besselIntegrand`](25-integrable_besselIntegrand.md) | lemma | 592–600 | — | — | ⬜ | *not described yet* |
| 26 | [`besselAverage_mul`](26-besselAverage_mul.md) | lemma | 603–624 | — | — | ⬜ | *not described yet* |
| 27 | [`isBesselFunction_besselAverage`](27-isBesselFunction_besselAverage.md) | lemma | 627–648 | — | — | ⬜ | *not described yet* |
| 28 | [`convolve_besselAverage`](28-convolve_besselAverage.md) | lemma | 651–697 | — | — | ⬜ | *not described yet* |
| 29 | [`enorm_besselAverage_le`](29-enorm_besselAverage_le.md) | lemma | 700–707 | — | — | ⬜ | *not described yet* |
| 30 | [`integrable_besselAverage`](30-integrable_besselAverage.md) | lemma | 710–729 | — | — | ⬜ | *not described yet* |
| 31 | [`formalDegree_mul_integral_norm_sq_besselAverage`](31-formalDegree_mul_integral_norm_sq_besselAverage.md) | lemma | 732–778 | — | — | ⬜ | *not described yet* |
| 32 | [`besselBallVolume_le_of_period`](32-besselBallVolume_le_of_period.md) | lemma | 781–825 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bessel/SchurBound.lean`](../../../../Lib/DiscreteSeries/Bessel/SchurBound.lean/README.md) · [`src/New/Appendix/DiscreteSeries/PositionGroup.lean`](../../../Appendix/DiscreteSeries/PositionGroup.lean/README.md) · [`src/New/Spanning/Bessel/Average.lean`](../Average.lean/README.md) · [`src/New/Spanning/Bessel/Basic.lean`](../Basic.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/CutTailBound.lean`](../CutTailBound.lean/README.md) · [`src/New/Spanning/Bessel/SchurBound.lean`](../SchurBound.lean/README.md) · [`src/New/Spanning/Unfolding/PoincareSeries.lean`](../../Unfolding/PoincareSeries.lean/README.md)
<!-- /frag:index -->
