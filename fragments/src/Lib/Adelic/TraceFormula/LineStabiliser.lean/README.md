<!-- frag:readme file src/Lib/Adelic/TraceFormula/LineStabiliser.lean -->
# `src/Lib/Adelic/TraceFormula/LineStabiliser.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 950 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [LineStabiliser.lean](../../../../../../src/Lib/Adelic/TraceFormula/LineStabiliser.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`doubleCosetSum`](02-doubleCosetSum.md) | def | 52–55 | — | — | ⬜ | *not described yet* |
| 3 | [`doubleCosetSum_eq_sum`](03-doubleCosetSum_eq_sum.md) | lemma | 58–65 | — | — | ⬜ | *not described yet* |
| 4 | [`doubleCosetSum_mem_spanOn`](04-doubleCosetSum_mem_spanOn.md) | lemma | 68–77 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `asAlgebraHom_doubleCosetSum`, `apply_of_mem_levelSpace`, `apply_eq_of_inv_mul_mem`](05-asAlgebraHom_doubleCosetSum-and-2-more.md) | theorems | 80–100 | — | — | ⬜ | *not described yet* |
| 6 | [`mul_mem_doubleCoset_iff_of_mem`](06-mul_mem_doubleCoset_iff_of_mem.md) | lemma | 103–111 | — | — | ⬜ | *not described yet* |
| 7 | [`heckeCoset_eq_sum`](07-heckeCoset_eq_sum.md) | lemma | 114–135 | — | — | ⬜ | *not described yet* |
| 8 | [`inner_sum_of_mem_doubleCoset`](08-inner_sum_of_mem_doubleCoset.md) | lemma | 138–153 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `lineStabilizer`, `hyperplaneStabilizer`, `lineElement`](09-lineStabilizer-and-2-more.md) | definitions | 156–175 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `lineStabilizer_le_localIntGL`, `isOpen_lineStabilizer`](10-lineStabilizer_le_localIntGL-and-1-more.md) | theorems | 178–187 | — | — | ⬜ | *not described yet* |
| 11 | [`instance : CompactSpace (lineStabilizer w i)`](11-instance-CompactSpace-lineStabilizer-w-i.md) | instance | 190–193 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `isHeckeFunction_indicator_doubleCoset`, `coe_lineElement`, `coe_lineElement_inv`, `v_le_one_of_mem_localIntGL`, `reduceGL_mul`, `reduceGL_inv`, `coe_reduceGL`, `reduceGL_apply_eq_zero_iff`, `coe_mem_lineStabilizer`, `coe_mem_hyperplaneStabilizer`](12-isHeckeFunction_indicator_doubleCoset-and-9-more.md) | theorems | 196–254 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `mem_lineStabilizer`, `mem_hyperplaneStabilizer`, `inv_mul_mem_lineStabilizer`, `mul_inv_mem_hyperplaneStabilizer`, `v_mul_uniformizer_lt_one_iff`, `v_uniformizer_lt_one`, `forall_entries`](13-mem_lineStabilizer-and-6-more.md) | theorems | 257–307 | — | — | ⬜ | *not described yet* |
| 14 | [`conj_lineElement_mem_lineStabilizer_iff`](14-conj_lineElement_mem_lineStabilizer_iff.md) | lemma | 310–344 | — | — | ⬜ | *not described yet* |
| 15 | [`liftMatrix`](15-liftMatrix.md) | def | 347–350 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `reduceGL_liftMatrix`, `reduceGL_liftMatrix_val`](16-reduceGL_liftMatrix-and-1-more.md) | theorems | 353–362 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `raiseCosetRep`, `lowerCosetRep`](17-raiseCosetRep-and-1-more.md) | definitions | 365–374 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `reduceGL_liftMatrix_updateRow`, `reduceGL_liftMatrix_updateCol`, `col_reduceGL_liftMatrix_updateCol`](18-reduceGL_liftMatrix_updateRow-and-2-more.md) | theorems | 377–395 | — | — | ⬜ | *not described yet* |
| 19 | [`raiseCosetRep_mem_doubleCoset`](19-raiseCosetRep_mem_doubleCoset.md) | lemma | 398–406 | — | — | ⬜ | *not described yet* |
| 20 | [`lowerCosetRep_mem_doubleCoset`](20-lowerCosetRep_mem_doubleCoset.md) | lemma | 409–419 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_of_eq_smul_of_apply_eq_one`](21-eq_of_eq_smul_of_apply_eq_one.md) | lemma | 422–427 | — | — | ⬜ | *not described yet* |
| 22 | [`raiseCosetRep_inv_mul_mem_lineStabilizer_iff`](22-raiseCosetRep_inv_mul_mem_lineStabilizer_iff.md) | lemma | 430–440 | — | — | ⬜ | *not described yet* |
| 23 | [`lowerCosetRep_inv_mul_mem_lineStabilizer_iff`](23-lowerCosetRep_inv_mul_mem_lineStabilizer_iff.md) | lemma | 443–453 | — | — | ⬜ | *not described yet* |
| 24 | [Short definitions: `lineHecke`, `lineHeckeLower`, `sphericalMeanElement`, `lineRaise`, `lineLower`, `sphericalMean`, `lineTranslate`](24-lineHecke-and-6-more.md) | definitions | 456–498 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `asAlgebraHom_lineHecke`, `asAlgebraHom_lineHeckeLower`, `asAlgebraHom_sphericalMeanElement`, `lineRaise_mem`, `lineLower_mem`](25-asAlgebraHom_lineHecke-and-4-more.md) | theorems | 501–530 | — | — | ⬜ | *not described yet* |
| 26 | [`lineTranslate_eq_apply_of_col_eq_smul`](26-lineTranslate_eq_apply_of_col_eq_smul.md) | lemma | 533–548 | — | — | ⬜ | *not described yet* |
| 27 | [`lineTranslate_eq_self`](27-lineTranslate_eq_self.md) | lemma | 551–560 | — | — | ⬜ | *not described yet* |
| 28 | [`apply_lineTranslate`](28-apply_lineTranslate.md) | lemma | 563–580 | — | — | ⬜ | *not described yet* |
| 29 | [`apply_sum_lineTranslate`](29-apply_sum_lineTranslate.md) | lemma | 583–592 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `apply_liftMatrix_eq`, `sphericalMean_apply`, `sphericalMean_eq_self`](30-apply_liftMatrix_eq-and-2-more.md) | theorems | 595–613 | — | — | ⬜ | *not described yet* |
| 31 | [`sphericalMean_mem`](31-sphericalMean_mem.md) | lemma | 616–631 | — | — | ⬜ | *not described yet* |
| 32 | [`sphericalMean_apply_translate`](32-sphericalMean_apply_translate.md) | lemma | 634–648 | — | — | ⬜ | *not described yet* |
| 33 | [`lineRaise_eq_sum`](33-lineRaise_eq_sum.md) | lemma | 651–678 | — | — | ⬜ | *not described yet* |
| 34 | [`lineLower_eq_sum`](34-lineLower_eq_sum.md) | lemma | 681–712 | — | — | ⬜ | *not described yet* |
| 35 | [`raiseCosetRep_apply_lineLower`](35-raiseCosetRep_apply_lineLower.md) | lemma | 715–746 | — | — | ⬜ | *not described yet* |
| 36 | [`sum_lineTranslate`](36-sum_lineTranslate.md) | lemma | 749–776 | — | — | ⬜ | *not described yet* |
| 37 | [`lineRaise_lineLower`](37-lineRaise_lineLower.md) | theorem | 778–803 | — | — | ⬜ | *not described yet* |
| 38 | [`inner_lineRaise`](38-inner_lineRaise.md) | theorem | 806–833 | — | — | ⬜ | *not described yet* |
| 39 | [`KeepsLineMod`](39-KeepsLineMod.md) | structure | 836–846 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `KeepsLineMod.mul`, `KeepsLineMod.residue_mul_apply_self`, `keepsLineMod_of_mem`](40-KeepsLineMod.mul-and-2-more.md) | theorems | 849–874 | — | — | ⬜ | *not described yet* |
| 41 | [`keepsLineMod_lineElement`](41-keepsLineMod_lineElement.md) | lemma | 877–895 | — | — | ⬜ | *not described yet* |
| 42 | [`keepsLineMod_of_mem_doubleCoset`](42-keepsLineMod_of_mem_doubleCoset.md) | lemma | 898–912 | — | — | ⬜ | *not described yet* |
| 43 | [`spanOn_mono`](43-spanOn_mono.md) | lemma | 915–917 | — | — | ⬜ | *not described yet* |
| 44 | [`lineHecke_pow_mem_spanOn`](44-lineHecke_pow_mem_spanOn.md) | theorem | 920–950 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/TraceFormula/LineCount.lean`](../LineCount.lean/README.md) · [`src/Lib/Adelic/TraceFormula/TestFunction.lean`](../TestFunction.lean/README.md) · [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../../../Shimura/HeckeTower/HeckeData.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/LevelCut.lean`](../LevelCut.lean/README.md)
<!-- /frag:index -->
