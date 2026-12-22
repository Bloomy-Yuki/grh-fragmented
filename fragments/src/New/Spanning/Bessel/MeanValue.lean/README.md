<!-- frag:readme file src/New/Spanning/Bessel/MeanValue.lean -->
# `src/New/Spanning/Bessel/MeanValue.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 670 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [MeanValue.lean](../../../../../../src/New/Spanning/Bessel/MeanValue.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `lintegral_fixerHaar`, `lintegral_fixerHaar_eq_unipotentOf`](02-lintegral_fixerHaar-and-1-more.md) | theorems | 63–82 | — | — | ⬜ | *not described yet* |
| 3 | [`lintegral_fixerHaar_eq_inv`](03-lintegral_fixerHaar_eq_inv.md) | theorem | 85–99 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `re_hermOfReal_apply_self`, `submatrix_hermOfReal`](04-re_hermOfReal_apply_self-and-1-more.md) | theorems | 102–112 | — | — | ⬜ | *not described yet* |
| 5 | [`splitLast`](05-splitLast.md) | def | 115–118 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `joinCol_castSucc`, `joinCol_last`](06-joinCol_castSucc-and-1-more.md) | theorems | 121–135 | — | — | ⬜ | *not described yet* |
| 7 | [`dualFrameOfGram`](07-dualFrameOfGram.md) | def | 138–148 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `continuous_dualFrameOfGram`, `dualFrameOfGram_apply_inl`, `dualFrameOfGram_apply_eStar`, `dualFrameOfGram_apply_z`, `dualFrameOfGram_apply_indexX₀`](08-continuous_dualFrameOfGram-and-4-more.md) | theorems | 151–188 | — | — | ⬜ | *not described yet* |
| 9 | [`gram_dualFrameOfGram`](09-gram_dualFrameOfGram.md) | theorem | 191–213 | — | — | ⬜ | *not described yet* |
| 10 | [`sphereMass`](10-sphereMass.md) | def | 216–220 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `sphereMass_of_pos`, `measurable_sphereMass`, `continuousAt_sphereMass`](11-sphereMass_of_pos-and-2-more.md) | theorems | 223–238 | — | — | ⬜ | *not described yet* |
| 12 | [`lintegral_neg_single_add_freeCols_mulVec_eq`](12-lintegral_neg_single_add_freeCols_mulVec_eq.md) | theorem | 241–283 | — | — | ⬜ | *not described yet* |
| 13 | [`lintegral_eq_lintegral_sphereMass_mul_dualFrameOfGram`](13-lintegral_eq_lintegral_sphereMass_mul_dualFrameOfGram.md) | theorem | 286–359 | — | — | ⬜ | *not described yet* |
| 14 | [`lintegral_eq_dualFrameOfGram_mul`](14-lintegral_eq_dualFrameOfGram_mul.md) | theorem | 362–401 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `inv_frameGram_inv_apply`, `one_add_inv_frameGram_inv_top`](15-inv_frameGram_inv_apply-and-1-more.md) | theorems | 404–418 | — | — | ⬜ | *not described yet* |
| 16 | [`sectionCoeff_conjTranspose_castSucc_apply`](16-sectionCoeff_conjTranspose_castSucc_apply.md) | theorem | 421–438 | — | — | ⬜ | *not described yet* |
| 17 | [`sectionCoeff_conjTranspose_top_apply`](17-sectionCoeff_conjTranspose_top_apply.md) | theorem | 441–447 | — | — | ⬜ | *not described yet* |
| 18 | [`dualFrameOfGram_mul_eq_gramSection_mul`](18-dualFrameOfGram_mul_eq_gramSection_mul.md) | theorem | 450–481 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `gramSectionMeasure`, `instance : SFinite (gramSectionMeasure 𝔰)`](19-gramSectionMeasure-and-1-more.md) | definitions | 484–496 | — | — | ⬜ | *not described yet* |
| 20 | [`gramCoords_dualFrameOfGram_mul`](20-gramCoords_dualFrameOfGram_mul.md) | theorem | 499–508 | — | — | ⬜ | *not described yet* |
| 21 | [`det_ne_zero_of_mem_openCell`](21-det_ne_zero_of_mem_openCell.md) | theorem | 511–513 | — | — | ⬜ | *not described yet* |
| 22 | [`enorm_det_pow_mul_sphereMass`](22-enorm_det_pow_mul_sphereMass.md) | theorem | 516–533 | — | — | ⬜ | *not described yet* |
| 23 | [`setLIntegral_openCell_frame_coords_le`](23-setLIntegral_openCell_frame_coords_le.md) | theorem | 536–550 | — | — | ⬜ | *not described yet* |
| 24 | [`leGramFibre_gramSectionMeasure`](24-leGramFibre_gramSectionMeasure.md) | theorem | 553–626 | — | — | ⬜ | *not described yet* |
| 25 | [`lintegral_gramSection_le`](25-lintegral_gramSection_le.md) | theorem | 629–670 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bessel/FrameFibre.lean`](../../../../Lib/DiscreteSeries/Bessel/FrameFibre.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean`](../../../../Lib/DiscreteSeries/Bruhat/ComplexPlace.lean/README.md) · [`src/New/Spanning/Bessel/GramSection.lean`](../GramSection.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/SobolevBound.lean`](../SobolevBound.lean/README.md)
<!-- /frag:index -->
