<!-- frag:readme file src/Lib/General/Measure/QuadricDisintegration.lean -->
# `src/Lib/General/Measure/QuadricDisintegration.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 714 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [QuadricDisintegration.lean](../../../../../../src/Lib/General/Measure/QuadricDisintegration.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–30 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `TraceOne`, `instance {A : Type*} [Field A] [CharZero A] [StarRing A] :…`](02-TraceOne-and-1-more.md) | definitions | 33–43 | — | — | ⬜ | *not described yet* |
| 3 | [`Place`](03-Place.md) | class | 46–100 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `skewPart`, `hermitianMul`, `isClosed_skewAdjoint`, `instance : PolishSpace (skewAdjoint A)`, `instance [LocallyCompactSpace A] : LocallyCompactSpace (ske…`](04-skewPart-and-4-more.md) | definitions | 103–132 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `measurableEmbedding_units_val`, `measurable_inverse`, `lintegral_eq_mul_lintegral_map`, `lintegral_congr_of_ae_imp`, `lintegral_le_of_ae_imp`, `lintegral_lt_top_of_hasCompactSupport`](05-measurableEmbedding_units_val-and-5-more.md) | theorems | 135–178 | — | — | ⬜ | *not described yet* |
| 6 | [`continuous_lintegral_of_compact_support`](06-continuous_lintegral_of_compact_support.md) | lemma | 181–195 | — | — | ⬜ | *not described yet* |
| 7 | [`continuous_lintegral_and_lt_top`](07-continuous_lintegral_and_lt_top.md) | lemma | 198–210 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `measurePreserving_sumElim`, `measurable_sumElim_pair`](08-measurePreserving_sumElim-and-1-more.md) | theorems | 213–225 | — | — | ⬜ | *not described yet* |
| 9 | [`measurePreserving_pair_sumElim`](09-measurePreserving_pair_sumElim.md) | lemma | 228–236 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `planeSumGram`, `instance : BorelSpace (U T)`](10-planeSumGram-and-1-more.md) | definitions | 239–245 | — | — | ⬜ | *not described yet* |
| 11 | [`instance : SigmaFinite P.skewMeasure`](11-instance-SigmaFinite-P.skewMeasure.md) | instance | 248–253 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `flatChart`, `quadricMeasure`](12-flatChart-and-1-more.md) | definitions | 256–279 | — | — | ⬜ | *not described yet* |
| 13 | [`IsDisintegration`](13-IsDisintegration.md) | structure | 282–296 | — | — | ⬜ | *not described yet* |
| 14 | [`modulus_star`](14-modulus_star.md) | lemma | 299–299 | — | — | ⬜ | *not described yet* |
| 15 | [`measurePreserving_mulVec`](15-measurePreserving_mulVec.md) | lemma | 302–309 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `modulus_inv`, `modulus_ne_zero_and_ne_top`, `modulus_ne_zero`, `modulus_ne_top`](16-modulus_inv-and-3-more.md) | theorems | 312–327 | — | — | ⬜ | *not described yet* |
| 17 | [`map_mul_volume`](17-map_mul_volume.md) | lemma | 330–341 | — | — | ⬜ | *not described yet* |
| 18 | [`star_skewUnit_inv`](18-star_skewUnit_inv.md) | lemma | 344–347 | — | — | ⬜ | *not described yet* |
| 19 | [`map_skewMeasure_hermitianMul`](19-map_skewMeasure_hermitianMul.md) | lemma | 350–386 | — | — | ⬜ | *not described yet* |
| 20 | [`map_skewMeasure_mul_unit`](20-map_skewMeasure_mul_unit.md) | lemma | 389–404 | — | — | ⬜ | *not described yet* |
| 21 | [`measurable_flatChart`](21-measurable_flatChart.md) | lemma | 407–416 | — | — | ⬜ | *not described yet* |
| 22 | [`skewUnitMul`](22-skewUnitMul.md) | def | 419–424 | — | — | ⬜ | *not described yet* |
| 23 | [`form_flatChart`](23-form_flatChart.md) | lemma | 427–445 | — | — | ⬜ | *not described yet* |
| 24 | [`skewMeasure_le_of_sub_mem`](24-skewMeasure_le_of_sub_mem.md) | lemma | 448–465 | — | — | ⬜ | *not described yet* |
| 25 | [`IsDisintegration.isFiniteMeasureOnCompacts`](25-IsDisintegration.isFiniteMeasureOnCompacts.md) | lemma | 468–478 | — | — | ⬜ | *not described yet* |
| 26 | [`IsDisintegration.unique`](26-IsDisintegration.unique.md) | lemma | 481–513 | — | — | ⬜ | *not described yet* |
| 27 | [`IsDisintegration.map`](27-IsDisintegration.map.md) | lemma | 516–533 | — | — | ⬜ | *not described yet* |
| 28 | [`lintegral_iSup_fibre_lt_top`](28-lintegral_iSup_fibre_lt_top.md) | lemma | 536–582 | — | — | ⬜ | *not described yet* |
| 29 | [`lintegral_form_eq_lintegral_flatChart`](29-lintegral_form_eq_lintegral_flatChart.md) | lemma | 585–625 | — | — | ⬜ | *not described yet* |
| 30 | [`continuous_lintegral_flatChart`](30-continuous_lintegral_flatChart.md) | lemma | 628–656 | — | — | ⬜ | *not described yet* |
| 31 | [`lintegral_flatChart_le`](31-lintegral_flatChart_le.md) | lemma | 659–673 | — | — | ⬜ | *not described yet* |
| 32 | [`isDisintegration_quadricMeasure`](32-isDisintegration_quadricMeasure.md) | lemma | 676–714 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Witt/WittTheorem.lean`](../../../Adelic/Witt/WittTheorem.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean`](../../../DiscreteSeries/Bruhat/FloorMeasures.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/QuadricBlocks.lean`](../../../DiscreteSeries/Bruhat/QuadricBlocks.lean/README.md)
<!-- /frag:index -->
