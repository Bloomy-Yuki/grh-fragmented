<!-- frag:readme file src/New/Spanning/Frames/Correlations.lean -->
# `src/New/Spanning/Frames/Correlations.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 611 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [Correlations.lean](../../../../../../src/New/Spanning/Frames/Correlations.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `FloorMassLe`, `partialCorrelation`](02-FloorMassLe-and-1-more.md) | definitions | 58–67 | — | — | ⬜ | *not described yet* |
| 3 | [`IsPairingKernel`](03-IsPairingKernel.md) | structure | 70–90 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `invDepthWeight`, `pivotL1Norm`, `weightedSquare`, `weightedSquareSum`, `weightedSquareIntegral`](04-invDepthWeight-and-4-more.md) | definitions | 93–126 | — | — | ⬜ | *not described yet* |
| 5 | [`Gauge`](05-Gauge.md) | structure | 129–181 | — | — | ⬜ | *not described yet* |
| 6 | [`Gauge.one_le_loss`](06-Gauge.one_le_loss.md) | lemma | 184–186 | — | — | ⬜ | *not described yet* |
| 7 | [`Gauge.leadingMinor_mem_ofSize_of_isNear`](07-Gauge.leadingMinor_mem_ofSize_of_isNear.md) | theorem | 189–200 | — | — | ⬜ | *not described yet* |
| 8 | [`Gauge.positionsOfSize`](08-Gauge.positionsOfSize.md) | def | 203–212 | — | — | ⬜ | *not described yet* |
| 9 | [`isNear_mul_iff`](09-isNear_mul_iff.md) | lemma | 215–240 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `IsNear.anti`, `IsNear.of_floorGroup_mul`](10-IsNear.anti-and-1-more.md) | theorems | 243–255 | — | — | ⬜ | *not described yet* |
| 11 | [`measurableSet_isNear`](11-measurableSet_isNear.md) | lemma | 258–278 | — | — | ⬜ | *not described yet* |
| 12 | [`quotientMeasureFrom_isNear_le`](12-quotientMeasureFrom_isNear_le.md) | lemma | 281–322 | — | — | ⬜ | *not described yet* |
| 13 | [`Size.mem_vecsOfSize_of_congrBelow_heisenbergElem`](13-Size.mem_vecsOfSize_of_congrBelow_heisenbergElem.md) | lemma | 325–354 | — | — | ⬜ | *not described yet* |
| 14 | [`isOrthogonalBelow_single_eStar`](14-isOrthogonalBelow_single_eStar.md) | lemma | 357–361 | — | — | ⬜ | *not described yet* |
| 15 | [`congrBelow_sub_one_mulVec`](15-congrBelow_sub_one_mulVec.md) | lemma | 364–379 | — | — | ⬜ | *not described yet* |
| 16 | [`Size.mem_vecsOfSize_and_mem_ofSize_of_heisenbergElem`](16-Size.mem_vecsOfSize_and_mem_ofSize_of_heisenbergElem.md) | lemma | 382–396 | — | — | ⬜ | *not described yet* |
| 17 | [`measurableSet_vecsOfSize`](17-measurableSet_vecsOfSize.md) | lemma | 399–403 | — | — | ⬜ | *not described yet* |
| 18 | [`isBalanced_of_isNear`](18-isBalanced_of_isNear.md) | lemma | 406–427 | — | — | ⬜ | *not described yet* |
| 19 | [`orbitPoint_mem_vecsOfSize`](19-orbitPoint_mem_vecsOfSize.md) | lemma | 430–451 | — | — | ⬜ | *not described yet* |
| 20 | [`measurableSet_positionsOfSize`](20-measurableSet_positionsOfSize.md) | lemma | 454–464 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `stronglyMeasurable_partialCorrelation`, `mono`](21-stronglyMeasurable_partialCorrelation-and-1-more.md) | theorems | 467–489 | — | — | ⬜ | *not described yet* |
| 22 | [`integrable_quotientMeasureFrom`](22-integrable_quotientMeasureFrom.md) | lemma | 492–500 | — | — | ⬜ | *not described yet* |
| 23 | [`integrable_quotientMeasureFrom_mconv_floorMeasure`](23-integrable_quotientMeasureFrom_mconv_floorMeasure.md) | lemma | 503–510 | — | — | ⬜ | *not described yet* |
| 24 | [`integrable_partialCorrelation_succ`](24-integrable_partialCorrelation_succ.md) | lemma | 513–522 | — | — | ⬜ | *not described yet* |
| 25 | [`partialCorrelation_eq_integral_floorMeasure`](25-partialCorrelation_eq_integral_floorMeasure.md) | lemma | 525–546 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `partialCorrelation_eq_integral_succ`, `enorm_partialCorrelation_le`](26-partialCorrelation_eq_integral_succ-and-1-more.md) | theorems | 549–565 | — | — | ⬜ | *not described yet* |
| 27 | [`partialCorrelation_mul_left`](27-partialCorrelation_mul_left.md) | lemma | 568–611 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Frames/Levels.lean`](../Levels.lean/README.md) · [`src/New/Spanning/Frames/TwoGauges.lean`](../TwoGauges.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/QuadricVolumes.lean`](../QuadricVolumes.lean/README.md) · [`src/New/Spanning/Frames/RealPlaceGauge.lean`](../RealPlaceGauge.lean/README.md)
<!-- /frag:index -->
