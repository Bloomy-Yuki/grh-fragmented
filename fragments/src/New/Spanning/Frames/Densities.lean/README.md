<!-- frag:readme file src/New/Spanning/Frames/Densities.lean -->
# `src/New/Spanning/Frames/Densities.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 759 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [Densities.lean](../../../../../../src/New/Spanning/Frames/Densities.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `PlaceData.headDensity`, `frameCorrelation`, `Place.IsBessel`, `PlaceData.IsCut`, `PlaceData.pairingNormSq`, `PlaceData.partialCorrelationProduct`, `PlaceData.formIntegrand`, `PlaceData.floorForm`, `PlaceData.formIntegrandL1Norm`, `PlaceData.formMajorant`](02-PlaceData.headDensity-and-9-more.md) | definitions | 63–136 | — | — | ⬜ | *not described yet* |
| 3 | [`Gauge.weightedSquareProduct`](03-Gauge.weightedSquareProduct.md) | def | 139–146 | — | — | ⬜ | *not described yet* |
| 4 | [`PlaceData.IsActive`](04-PlaceData.IsActive.md) | structure | 149–157 | — | — | ⬜ | *not described yet* |
| 5 | [`PlaceData.HasDeepVector`](05-PlaceData.HasDeepVector.md) | def | 160–163 | — | — | ⬜ | *not described yet* |
| 6 | [`PlaceData.hasDeepVector_inv_iff`](06-PlaceData.hasDeepVector_inv_iff.md) | lemma | 166–174 | — | — | ⬜ | *not described yet* |
| 7 | [`frameGram_diag_mul`](07-frameGram_diag_mul.md) | theorem | 177–207 | — | — | ⬜ | *not described yet* |
| 8 | [`PlaceData.enorm_floorForm_le`](08-PlaceData.enorm_floorForm_le.md) | theorem | 210–227 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `PlaceData.partialGroupMeasure_top`, `Gauge.isCompact_hasMatrixSize`](09-PlaceData.partialGroupMeasure_top-and-1-more.md) | theorems | 230–242 | — | — | ⬜ | *not described yet* |
| 10 | [`Place.IsBessel.besselOrbitalIntegral_besselU_mul`](10-Place.IsBessel.besselOrbitalIntegral_besselU_mul.md) | theorem | 245–273 | — | — | ⬜ | *not described yet* |
| 11 | [`PlaceData.IsCut.isNear_of_ne_zero`](11-PlaceData.IsCut.isNear_of_ne_zero.md) | theorem | 276–280 | — | — | ⬜ | *not described yet* |
| 12 | [`Gauge.leadingMinor_mem_ofSize_of_besselOrbitalIntegral_ne_zero`](12-Gauge.leadingMinor_mem_ofSize_of_besselOrbitalIntegral_ne_ze.md) | theorem | 283–300 | — | — | ⬜ | *not described yet* |
| 13 | [`PlaceData.IsCut.formIntegrandL1Norm_le_formMajorant`](13-PlaceData.IsCut.formIntegrandL1Norm_le_formMajorant.md) | theorem | 303–340 | — | — | ⬜ | *not described yet* |
| 14 | [`Gauge.hasMatrixSize_of_ne_zero`](14-Gauge.hasMatrixSize_of_ne_zero.md) | theorem | 343–364 | — | — | ⬜ | *not described yet* |
| 15 | [`Gauge.inner_besselOrbitalIntegral`](15-Gauge.inner_besselOrbitalIntegral.md) | theorem | 367–414 | — | — | ⬜ | *not described yet* |
| 16 | [`Gauge.isPairingKernel_frameCorrelation`](16-Gauge.isPairingKernel_frameCorrelation.md) | lemma | 417–497 | — | — | ⬜ | *not described yet* |
| 17 | [`Gauge.isPairingKernel_frameCorrelation_one`](17-Gauge.isPairingKernel_frameCorrelation_one.md) | theorem | 500–505 | — | — | ⬜ | *not described yet* |
| 18 | [`PlaceData.partialCorrelationProduct_eq`](18-PlaceData.partialCorrelationProduct_eq.md) | lemma | 508–528 | — | — | ⬜ | *not described yet* |
| 19 | [`PlaceData.floorForm_zero_eq_integral`](19-PlaceData.floorForm_zero_eq_integral.md) | theorem | 531–548 | — | — | ⬜ | *not described yet* |
| 20 | [`PlaceData.integrable_and_integral_succ_eq_mul_floorForm`](20-PlaceData.integrable_and_integral_succ_eq_mul_floorForm.md) | lemma | 551–683 | — | — | ⬜ | *not described yet* |
| 21 | [`Gauge.integral_weight_mul_floorForm_succ`](21-Gauge.integral_weight_mul_floorForm_succ.md) | theorem | 686–737 | — | — | ⬜ | *not described yet* |
| 22 | [`Gauge.integral_psi_mul_floorForm_succ`](22-Gauge.integral_psi_mul_floorForm_succ.md) | theorem | 740–759 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Bessel/Basic.lean`](../../Bessel/Basic.lean/README.md) · [`src/New/Spanning/Frames/Depth.lean`](../Depth.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/BesselVector.lean`](../BesselVector.lean/README.md) · [`src/New/Spanning/Frames/OneFrame.lean`](../OneFrame.lean/README.md)
<!-- /frag:index -->
