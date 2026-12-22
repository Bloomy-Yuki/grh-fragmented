<!-- frag:readme file src/Lib/DiscreteSeries/Bessel/Basic.lean -->
# `src/Lib/DiscreteSeries/Bessel/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 744 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [Basic.lean](../../../../../../src/Lib/DiscreteSeries/Bessel/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`toBesselH`](02-toBesselH.md) | def | 67–78 | — | — | ⬜ | *not described yet* |
| 3 | [`toBesselH_mem`](03-toBesselH_mem.md) | lemma | 81–87 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_eq_toBesselH`](04-exists_eq_toBesselH.md) | lemma | 90–114 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_besselU_mul_toBesselH`](05-exists_besselU_mul_toBesselH.md) | lemma | 117–128 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_mem_besselU_frameMatrix_eq_one_add_row`](06-exists_mem_besselU_frameMatrix_eq_one_add_row.md) | lemma | 131–173 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_mem_besselU_frameMatrix_eq`](07-exists_mem_besselU_frameMatrix_eq.md) | lemma | 176–222 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `G₁`, `FrameMatrix`, `J₁`, `frameCols`, `dualFrameCols`, `isotropicCols`, `definiteCols`, `dualCols`, `zCol`, `UnipotentParams`](08-G1-and-9-more.md) | definitions | 225–292 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `frameVector`, `realFrameGram`](09-frameVector-and-1-more.md) | definitions | 295–306 | — | — | ⬜ | *not described yet* |
| 10 | [`freeEntries`](10-freeEntries.md) | def | 309–320 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `IsFreeEntry₀`, `IsFreeEntry`](11-IsFreeEntry0-and-1-more.md) | definitions | 323–336 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `actOnCols`, `UpperEntries`, `unitriangularMatrix`](12-actOnCols-and-2-more.md) | definitions | 339–359 | — | — | ⬜ | *not described yet* |
| 13 | [`continuous_unitriangularMatrix`](13-continuous_unitriangularMatrix.md) | lemma | 362–366 | — | — | ⬜ | *not described yet* |
| 14 | [`isHermitianInvolution_J₁`](14-isHermitianInvolution_J1.md) | instance | 369–372 | — | — | ⬜ | *not described yet* |
| 15 | [`instance : Floors.IsHermitianUnit 𝔰.J₁`](15-instance-Floors.IsHermitianUnit-s.J1.md) | instance | 375–384 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `inclMatrix_gram_eq_zero`, `inclMatrix_gram_eq_one`, `mul_mul_eq_of_mul_eq`, `inclMatrix_gram_mul_eq_zero`, `inclMatrix_gram_mul_eq_self`, `norm_inclMatrix_le_one`, `J₁_eq`](16-inclMatrix_gram_eq_zero-and-6-more.md) | theorems | 387–457 | — | — | ⬜ | *not described yet* |
| 17 | [`unipotentOf`](17-unipotentOf.md) | def | 460–472 | — | — | ⬜ | *not described yet* |
| 18 | [`embedH`](18-embedH.md) | abbrev | 475–477 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_embedH_mul`](19-norm_embedH_mul.md) | lemma | 480–486 | — | — | ⬜ | *not described yet* |
| 20 | [`liftUnitriangular`](20-liftUnitriangular.md) | def | 489–509 | — | — | ⬜ | *not described yet* |
| 21 | [`coe_embedH`](21-coe_embedH.md) | theorem | 512–522 | — | — | ⬜ | *not described yet* |
| 22 | [`unipotentOf_mem_besselU0`](22-unipotentOf_mem_besselU0.md) | lemma | 525–537 | — | — | ⬜ | *not described yet* |
| 23 | [`mul_embedH_mem_besselFixer`](23-mul_embedH_mem_besselFixer.md) | lemma | 540–543 | — | — | ⬜ | *not described yet* |
| 24 | [`frameMatrix_liftUnitriangular`](24-frameMatrix_liftUnitriangular.md) | theorem | 546–554 | — | — | ⬜ | *not described yet* |
| 25 | [`liftUnitriangular_mem_besselU`](25-liftUnitriangular_mem_besselU.md) | theorem | 557–589 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_mul_unipotentOf_dualCols_eq`](26-exists_mul_unipotentOf_dualCols_eq.md) | theorem | 592–620 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_embedH_eq_of_fix_frameCols`](27-exists_embedH_eq_of_fix_frameCols.md) | theorem | 623–642 | — | — | ⬜ | *not described yet* |
| 28 | [`embedH_eq_one_of_mem_besselU0`](28-embedH_eq_one_of_mem_besselU0.md) | lemma | 645–654 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_besselU0_iff_unipotentOf`](29-mem_besselU0_iff_unipotentOf.md) | theorem | 657–673 | — | — | ⬜ | *not described yet* |
| 30 | [Short definitions: `_root_.New.Shape.besselHaar₀`, `_root_.New.Shape.besselHaar`, `_root_.New.besselQuotMeasure`, `convolve`](30-_root_.New.Shape.besselHaar0-and-3-more.md) | definitions | 676–713 | — | — | ⬜ | *not described yet* |
| 31 | [`IsBesselFunction`](31-IsBesselFunction.md) | structure | 716–732 | — | — | ⬜ | *not described yet* |
| 32 | [`DiscreteSeries.besselValueRep`](32-DiscreteSeries.besselValueRep.md) | def | 735–744 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean`](../../Bruhat/FloorMeasures.lean/README.md) · [`src/Lib/DiscreteSeries/Haar/CayleyChart.lean`](../../Haar/CayleyChart.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Bessel/SchurBound.lean`](../SchurBound.lean/README.md) · [`src/Lib/DiscreteSeries/Bessel/UnipotentHaarMeasure.lean`](../UnipotentHaarMeasure.lean/README.md) · [`src/New/Spanning/Bessel/Basic.lean`](../../../../New/Spanning/Bessel/Basic.lean/README.md)
<!-- /frag:index -->
