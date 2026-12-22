<!-- frag:readme file src/Lib/DiscreteSeries/Bruhat/FourierKernels.lean -->
# `src/Lib/DiscreteSeries/Bruhat/FourierKernels.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 551 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [FourierKernels.lean](../../../../../../src/Lib/DiscreteSeries/Bruhat/FourierKernels.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–36 | — | — | ⬜ | *not described yet* |
| 2 | [`enorm_integral_sq_le`](02-enorm_integral_sq_le.md) | lemma | 39–52 | — | — | ⬜ | *not described yet* |
| 3 | [`setLIntegral_comp_fst_le`](03-setLIntegral_comp_fst_le.md) | lemma | 55–68 | — | — | ⬜ | *not described yet* |
| 4 | [`lintegral_enorm_integral_kernel_sq_le`](04-lintegral_enorm_integral_kernel_sq_le.md) | lemma | 71–85 | — | — | ⬜ | *not described yet* |
| 5 | [`integrable_integral_kernel`](05-integrable_integral_kernel.md) | lemma | 88–94 | — | — | ⬜ | *not described yet* |
| 6 | [`enorm_integral_prod_compProd_sq_le`](06-enorm_integral_prod_compProd_sq_le.md) | lemma | 97–117 | — | — | ⬜ | *not described yet* |
| 7 | [`FourierSqNormLe`](07-FourierSqNormLe.md) | def | 120–133 | — | — | ⬜ | *not described yet* |
| 8 | [`FourierSqNormLe.mono`](08-FourierSqNormLe.mono.md) | lemma | 136–140 | — | — | ⬜ | *not described yet* |
| 9 | [`FourierSqNormLe.map`](09-FourierSqNormLe.map.md) | lemma | 143–169 | — | — | ⬜ | *not described yet* |
| 10 | [`enorm_psi_mul`](10-enorm_psi_mul.md) | lemma | 172–178 | — | — | ⬜ | *not described yet* |
| 11 | [`lintegral_lintegral_fourier_le`](11-lintegral_lintegral_fourier_le.md) | lemma | 181–196 | — | — | ⬜ | *not described yet* |
| 12 | [`lintegral_lintegral_fourier_integral_kernel_le`](12-lintegral_lintegral_fourier_integral_kernel_le.md) | lemma | 199–217 | — | — | ⬜ | *not described yet* |
| 13 | [`blockChart`](13-blockChart.md) | def | 220–223 | — | — | ⬜ | *not described yet* |
| 14 | [`preimage_blockChart_coordinateBox`](14-preimage_blockChart_coordinateBox.md) | lemma | 226–233 | — | — | ⬜ | *not described yet* |
| 15 | [`measurableSet_coordinateBox`](15-measurableSet_coordinateBox.md) | lemma | 236–240 | — | — | ⬜ | *not described yet* |
| 16 | [`setLIntegral_le_of_le_comp_fst`](16-setLIntegral_le_of_le_comp_fst.md) | lemma | 243–263 | — | — | ⬜ | *not described yet* |
| 17 | [`measurable_enorm_integral_fourier_sq`](17-measurable_enorm_integral_fourier_sq.md) | lemma | 266–272 | — | — | ⬜ | *not described yet* |
| 18 | [`measurable_lintegral_fourier_integral_kernel`](18-measurable_lintegral_fourier_integral_kernel.md) | lemma | 275–293 | — | — | ⬜ | *not described yet* |
| 19 | [`enorm_integral_fourier_sq_le`](19-enorm_integral_fourier_sq_le.md) | lemma | 296–322 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_inl_inl_eq_of_injective`](20-exists_inl_inl_eq_of_injective.md) | lemma | 325–336 | — | — | ⬜ | *not described yet* |
| 21 | [`star_blockChart_dotProduct_mulVec`](21-star_blockChart_dotProduct_mulVec.md) | lemma | 339–372 | — | — | ⬜ | *not described yet* |
| 22 | [`IsSolvedIn.exists_blockChart`](22-IsSolvedIn.exists_blockChart.md) | lemma | 375–427 | — | — | ⬜ | *not described yet* |
| 23 | [`IsSolvedIn.setLIntegral_le`](23-IsSolvedIn.setLIntegral_le.md) | theorem | 430–456 | — | — | ⬜ | *not described yet* |
| 24 | [`IsSolvedIn.fourierSqNormLe`](24-IsSolvedIn.fourierSqNormLe.md) | theorem | 459–551 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean`](../FloorMeasures.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/QuadricBlocks.lean`](../QuadricBlocks.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/QuadricVolumes.lean`](../../../../New/Spanning/Frames/QuadricVolumes.lean/README.md)

**External packages:** `Mathlib`
<!-- /frag:index -->
