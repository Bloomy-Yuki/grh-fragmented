<!-- frag:readme file src/New/Spanning/Bessel/Basic.lean -->
# `src/New/Spanning/Bessel/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1157 · **Fragments:** 59 · **Reviewed:** 0/59 · **Source:** [Basic.lean](../../../../../../src/New/Spanning/Bessel/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`besselLength`](02-besselLength.md) | def | 68–69 | — | — | ⬜ | *not described yet* |
| 3 | [`besselLength_nonneg`](03-besselLength_nonneg.md) | lemma | 72–73 | — | — | ⬜ | *not described yet* |
| 4 | [`frameBox`](04-frameBox.md) | def | 76–78 | — | — | ⬜ | *not described yet* |
| 5 | [`continuous_frameVector`](05-continuous_frameVector.md) | lemma | 81–83 | — | — | ⬜ | *not described yet* |
| 6 | [`frameVector_mul_of_mem_besselFixer`](06-frameVector_mul_of_mem_besselFixer.md) | lemma | 86–94 | — | — | ⬜ | *not described yet* |
| 7 | [`frameVector_eq_sum`](07-frameVector_eq_sum.md) | lemma | 97–106 | — | — | ⬜ | *not described yet* |
| 8 | [`norm_frameVector_le`](08-norm_frameVector_le.md) | lemma | 109–120 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_sum_le_mul_norm_sum_frameVector`](09-norm_sum_le_mul_norm_sum_frameVector.md) | lemma | 123–131 | — | — | ⬜ | *not described yet* |
| 10 | [`besselLength_le_norm_mul_add_one`](10-besselLength_le_norm_mul_add_one.md) | lemma | 134–136 | — | — | ⬜ | *not described yet* |
| 11 | [`RealPlace.exists_norm_le_of_besselLength_le`](11-RealPlace.exists_norm_le_of_besselLength_le.md) | lemma | 139–154 | — | — | ⬜ | *not described yet* |
| 12 | [`besselLength_besselS_mul`](12-besselLength_besselS_mul.md) | lemma | 157–158 | — | — | ⬜ | *not described yet* |
| 13 | [`besselLength_le_norm_inv_mul_mul_besselLength`](13-besselLength_le_norm_inv_mul_mul_besselLength.md) | lemma | 161–171 | — | — | ⬜ | *not described yet* |
| 14 | [`continuous_besselLength`](14-continuous_besselLength.md) | lemma | 174–192 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `norm_J₁`, `norm_sum_rankOne_col`](15-norm_J1-and-1-more.md) | theorems | 195–222 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_add_one_le_of_mem_frameBox`](16-norm_add_one_le_of_mem_frameBox.md) | theorem | 225–265 | — | — | ⬜ | *not described yet* |
| 17 | [`norm_inner_J₁_le`](17-norm_inner_J1_le.md) | lemma | 268–274 | — | — | ⬜ | *not described yet* |
| 18 | [`realFrameGram_eq_inner`](18-realFrameGram_eq_inner.md) | theorem | 277–291 | — | — | ⬜ | *not described yet* |
| 19 | [`realFrameGram_mul_of_mem_besselFixer`](19-realFrameGram_mul_of_mem_besselFixer.md) | theorem | 294–305 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `realFrameGram_eq_frameMatrix_mul`, `norm_realFrameGram_le_mul`](20-realFrameGram_eq_frameMatrix_mul-and-1-more.md) | theorems | 308–322 | — | — | ⬜ | *not described yet* |
| 21 | [`gramSchmidt_eq_of_sub_mem_span`](21-gramSchmidt_eq_of_sub_mem_span.md) | lemma | 325–357 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `orthoFrame`, `gramSchmidtMatrix`](22-orthoFrame-and-1-more.md) | definitions | 360–369 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `inner_orthoFrame_eq_zero_of_ne`, `frameVector_eq_sum_orthoFrame`](23-inner_orthoFrame_eq_zero_of_ne-and-1-more.md) | theorems | 372–381 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_frameVector_mul_eq_orthoFrame`](24-exists_frameVector_mul_eq_orthoFrame.md) | lemma | 384–399 | — | — | ⬜ | *not described yet* |
| 25 | [`orthoFrame_besselS_mul`](25-orthoFrame_besselS_mul.md) | theorem | 402–422 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_orthoFrame_le`](26-norm_orthoFrame_le.md) | lemma | 425–436 | — | — | ⬜ | *not described yet* |
| 27 | [`one_le_norm_mul_norm_orthoFrame`](27-one_le_norm_mul_norm_orthoFrame.md) | lemma | 439–453 | — | — | ⬜ | *not described yet* |
| 28 | [`orthoFrame_ne_zero`](28-orthoFrame_ne_zero.md) | lemma | 456–457 | — | — | ⬜ | *not described yet* |
| 29 | [`norm_orthoFrame_mem_Icc`](29-norm_orthoFrame_mem_Icc.md) | theorem | 460–472 | — | — | ⬜ | *not described yet* |
| 30 | [`linearIndependent_orthoFrame`](30-linearIndependent_orthoFrame.md) | lemma | 475–477 | — | — | ⬜ | *not described yet* |
| 31 | [`gramSchmidtMatrix_besselS_mul`](31-gramSchmidtMatrix_besselS_mul.md) | theorem | 480–507 | — | — | ⬜ | *not described yet* |
| 32 | [`continuous_orthoFrame`](32-continuous_orthoFrame.md) | lemma | 510–522 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `continuous_gramSchmidtMatrix`, `measurable_gramSchmidtMatrix`](33-continuous_gramSchmidtMatrix-and-1-more.md) | theorems | 525–532 | — | — | ⬜ | *not described yet* |
| 34 | [`besselLength_le_of_norm_orthoFrame`](34-besselLength_le_of_norm_orthoFrame.md) | theorem | 535–598 | — | — | ⬜ | *not described yet* |
| 35 | [`besselLength_le_of_dual`](35-besselLength_le_of_dual.md) | theorem | 601–635 | — | — | ⬜ | *not described yet* |
| 36 | [Short definitions: `latticeMiddleGram`, `middleInclusionMatrix`](36-latticeMiddleGram-and-1-more.md) | definitions | 638–668 | — | — | ⬜ | *not described yet* |
| 37 | [`fromCols_middleInclusionMatrix`](37-fromCols_middleInclusionMatrix.md) | lemma | 671–679 | — | — | ⬜ | *not described yet* |
| 38 | [`fromBlocks_scaleAt_mul_eq_one`](38-fromBlocks_scaleAt_mul_eq_one.md) | lemma | 682–692 | — | — | ⬜ | *not described yet* |
| 39 | [`fromBlocks_one_mul_eq_one`](39-fromBlocks_one_mul_eq_one.md) | lemma | 695–701 | — | — | ⬜ | *not described yet* |
| 40 | [`besselLatticeBasis`](40-besselLatticeBasis.md) | def | 704–724 | — | — | ⬜ | *not described yet* |
| 41 | [`frameDisc`](41-frameDisc.md) | def | 727–733 | — | — | ⬜ | *not described yet* |
| 42 | [`gram_besselLatticeBasis`](42-gram_besselLatticeBasis.md) | lemma | 736–762 | — | — | ⬜ | *not described yet* |
| 43 | [Short definitions: `framePair`, `isotropicFramePair`](43-framePair-and-1-more.md) | definitions | 765–773 | — | — | ⬜ | *not described yet* |
| 44 | [`det_eq_add_of_row_eq_add`](44-det_eq_add_of_row_eq_add.md) | lemma | 776–786 | — | — | ⬜ | *not described yet* |
| 45 | [`det_fromBlocks_single`](45-det_fromBlocks_single.md) | lemma | 789–825 | — | — | ⬜ | *not described yet* |
| 46 | [`gram_framePair`](46-gram_framePair.md) | lemma | 828–852 | — | — | ⬜ | *not described yet* |
| 47 | [`det_gram_framePair`](47-det_gram_framePair.md) | theorem | 855–881 | — | — | ⬜ | *not described yet* |
| 48 | [Short definitions: `linkMatrix`, `link`, `Shape.openCellConst`](48-linkMatrix-and-2-more.md) | definitions | 884–922 | — | — | ⬜ | *not described yet* |
| 49 | [`Shape.openCellConst_pos`](49-Shape.openCellConst_pos.md) | lemma | 925–928 | — | — | ⬜ | *not described yet* |
| 50 | [Short definitions: `Shape.scaledVolumeRatio`, `scaledBesselLength`](50-Shape.scaledVolumeRatio-and-1-more.md) | definitions | 931–940 | — | — | ⬜ | *not described yet* |
| 51 | [Short theorems: `one_le_scaledBesselLength`, `le_scaledBesselLength`](51-one_le_scaledBesselLength-and-1-more.md) | theorems | 943–953 | — | — | ⬜ | *not described yet* |
| 52 | [Short definitions: `InCut`, `RealPlace.gramDiscReal`, `pairingBoundSq`, `besselOrbitalIntegral`, `SchurLe`](52-InCut-and-4-more.md) | definitions | 956–987 | — | — | ⬜ | *not described yet* |
| 53 | [`RealPlace.HasSchurBound`](53-RealPlace.HasSchurBound.md) | def | 990–1010 | — | — | ⬜ | *not described yet* |
| 54 | [`normalizedOrbitalIntegral`](54-normalizedOrbitalIntegral.md) | def | 1013–1020 | — | — | ⬜ | *not described yet* |
| 55 | [`HasLocalBounds`](55-HasLocalBounds.md) | def | 1023–1043 | — | — | ⬜ | *not described yet* |
| 56 | [Short definitions: `FullOrCut`, `FullOrCut.select`](56-FullOrCut-and-1-more.md) | definitions | 1046–1057 | — | — | ⬜ | *not described yet* |
| 57 | [`IsDecayMajorant`](57-IsDecayMajorant.md) | structure | 1060–1079 | — | — | ⬜ | *not described yet* |
| 58 | [`IsCutPair`](58-IsCutPair.md) | structure | 1082–1105 | — | — | ⬜ | *not described yet* |
| 59 | [`BesselSystem`](59-BesselSystem.md) | structure | 1108–1157 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bessel/Basic.lean`](../../../../Lib/DiscreteSeries/Bessel/Basic.lean/README.md) · [`src/New/Spanning/MainTerm/SieveSystem.lean`](../../MainTerm/SieveSystem.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/GramSection.lean`](../GramSection.lean/README.md) · [`src/New/Spanning/Bessel/LargeFunction.lean`](../LargeFunction.lean/README.md) · [`src/New/Spanning/Bessel/Orthonormality.lean`](../Orthonormality.lean/README.md) · [`src/New/Spanning/Frames/Densities.lean`](../../Frames/Densities.lean/README.md) · [`src/New/Spanning/Frames/RealPlaceGauge.lean`](../../Frames/RealPlaceGauge.lean/README.md) · [`src/New/Spanning/Unfolding/Setup.lean`](../../Unfolding/Setup.lean/README.md)
<!-- /frag:index -->
