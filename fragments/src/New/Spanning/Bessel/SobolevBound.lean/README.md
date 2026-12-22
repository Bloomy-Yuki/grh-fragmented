<!-- frag:readme file src/New/Spanning/Bessel/SobolevBound.lean -->
# `src/New/Spanning/Bessel/SobolevBound.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 696 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [SobolevBound.lean](../../../../../../src/New/Spanning/Bessel/SobolevBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`New.volume_upperEntries_closedBall_le`](02-New.volume_upperEntries_closedBall_le.md) | lemma | 57–70 | — | — | ⬜ | *not described yet* |
| 3 | [`New.lintegral_mul_le_of_frameMatrix_le`](03-New.lintegral_mul_le_of_frameMatrix_le.md) | lemma | 73–124 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `New.Shape.FrameCoord`, `New.Shape.EntryIndex`, `New.Shape.fixerMeasure`, `instance (𝔰 : New.Shape) (c : ℝ) : SFinite (𝔰.fixerMeasure…`, `New.Shape.fixerBall`](04-New.Shape.FrameCoord-and-4-more.md) | definitions | 127–159 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `New.Shape.mem_fixerBall`, `New.Shape.measurableSet_fixerBall`](05-New.Shape.mem_fixerBall-and-1-more.md) | theorems | 162–169 | — | — | ⬜ | *not described yet* |
| 6 | [`New.RealPlace.exists_real_coordinates`](06-New.RealPlace.exists_real_coordinates.md) | lemma | 172–195 | — | — | ⬜ | *not described yet* |
| 7 | [`New.RealPlace.exists_hasDerivAt_gramSection_mul_norm_le`](07-New.RealPlace.exists_hasDerivAt_gramSection_mul_norm_le.md) | lemma | 198–231 | — | — | ⬜ | *not described yet* |
| 8 | [`New.RealPlace.norm_frameMatrix_le_of_isBoundedInCell`](08-New.RealPlace.norm_frameMatrix_le_of_isBoundedInCell.md) | lemma | 234–249 | — | — | ⬜ | *not described yet* |
| 9 | [`New.RealPlace.lintegral_lintegral_gramSection_le`](09-New.RealPlace.lintegral_lintegral_gramSection_le.md) | lemma | 252–317 | — | — | ⬜ | *not described yet* |
| 10 | [`New.RealPlace.HasDerivWords`](10-New.RealPlace.HasDerivWords.md) | def | 320–331 | — | — | ⬜ | *not described yet* |
| 11 | [`New.RealPlace.HasDerivWords.exists_hasDerivAt_gramSection_mul`](11-New.RealPlace.HasDerivWords.exists_hasDerivAt_gramSection_mu.md) | lemma | 334–361 | — | — | ⬜ | *not described yet* |
| 12 | [`New.RealPlace.sobolev_const_mul_le_pow`](12-New.RealPlace.sobolev_const_mul_le_pow.md) | lemma | 364–378 | — | — | ⬜ | *not described yet* |
| 13 | [`New.RealPlace.exists_real_coordinates_mapsTo_ball`](13-New.RealPlace.exists_real_coordinates_mapsTo_ball.md) | lemma | 381–410 | — | — | ⬜ | *not described yet* |
| 14 | [`New.RealPlace.lintegral_gramSection_le_of_hasDerivWords`](14-New.RealPlace.lintegral_gramSection_le_of_hasDerivWords.md) | theorem | 413–490 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `New.Shape.ConvolutionDerivIndex`, `New.RealPlace.convolutionWeight`](15-New.Shape.ConvolutionDerivIndex-and-1-more.md) | definitions | 493–506 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `New.RealPlace.convolutionWeight_nil`, `New.RealPlace.convolutionWeight_cons`, `New.RealPlace.measurable_convolutionWeight`](16-New.RealPlace.convolutionWeight_nil-and-2-more.md) | theorems | 509–526 | — | — | ⬜ | *not described yet* |
| 17 | [`New.RealPlace.norm_convolutionWeight_le`](17-New.RealPlace.norm_convolutionWeight_le.md) | lemma | 529–549 | — | — | ⬜ | *not described yet* |
| 18 | [`New.RealPlace.hasDerivWords_integral`](18-New.RealPlace.hasDerivWords_integral.md) | lemma | 552–617 | — | — | ⬜ | *not described yet* |
| 19 | [`New.RealPlace.lintegral_gramSection_integral_le`](19-New.RealPlace.lintegral_gramSection_integral_le.md) | theorem | 620–696 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bessel/SchurBound.lean`](../../../../Lib/DiscreteSeries/Bessel/SchurBound.lean/README.md) · [`src/New/Spanning/Bessel/MeanValue.lean`](../MeanValue.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/OpenCellBound.lean`](../OpenCellBound.lean/README.md)
<!-- /frag:index -->
