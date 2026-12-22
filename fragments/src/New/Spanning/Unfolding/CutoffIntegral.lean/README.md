<!-- frag:readme file src/New/Spanning/Unfolding/CutoffIntegral.lean -->
# `src/New/Spanning/Unfolding/CutoffIntegral.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 806 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [CutoffIntegral.lean](../../../../../../src/New/Spanning/Unfolding/CutoffIntegral.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `continuous_besselFn`, `continuous_besselKernel`](02-continuous_besselFn-and-1-more.md) | theorems | 61–70 | — | — | ⬜ | *not described yet* |
| 3 | [`enorm_besselKernel`](03-enorm_besselKernel.md) | lemma | 73–87 | — | — | ⬜ | *not described yet* |
| 4 | [`enorm_amplitude_le`](04-enorm_amplitude_le.md) | lemma | 90–99 | — | — | ⬜ | *not described yet* |
| 5 | [`besselU_mul_apply_eq_add`](05-besselU_mul_apply_eq_add.md) | lemma | 102–185 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_classBasis_eq_fromBlocks`](06-exists_classBasis_eq_fromBlocks.md) | lemma | 188–213 | — | — | ⬜ | *not described yet* |
| 7 | [`classUnipotent_sub_one_div_M_row_integral`](07-classUnipotent_sub_one_div_M_row_integral.md) | lemma | 216–238 | — | — | ⬜ | *not described yet* |
| 8 | [`det_toSquareBlockProp_isFreeEntry`](08-det_toSquareBlockProp_isFreeEntry.md) | lemma | 241–262 | — | — | ⬜ | *not described yet* |
| 9 | [`transpose_toSquareBlockProp_mulVec`](09-transpose_toSquareBlockProp_mulVec.md) | lemma | 265–277 | — | — | ⬜ | *not described yet* |
| 10 | [`classUnipotentToInf`](10-classUnipotentToInf.md) | def | 280–288 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `coe_classUnipotentToInf_apply`, `classUnipotentToInf_injective`](11-coe_classUnipotentToInf_apply-and-1-more.md) | theorems | 291–298 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `freeRowCoords`, `imRowCoords`, `rowCoords`](12-freeRowCoords-and-2-more.md) | definitions | 301–321 | — | — | ⬜ | *not described yet* |
| 13 | [`measurePreserving_rowCoords`](13-measurePreserving_rowCoords.md) | lemma | 324–339 | — | — | ⬜ | *not described yet* |
| 14 | [`lintegral_classCutoff_eq_measure`](14-lintegral_classCutoff_eq_measure.md) | lemma | 342–378 | — | — | ⬜ | *not described yet* |
| 15 | [`star_inv_mul_apply_eStar_eq_neg`](15-star_inv_mul_apply_eStar_eq_neg.md) | lemma | 381–402 | — | — | ⬜ | *not described yet* |
| 16 | [`isIntegral_inv_mul_apply_eStar`](16-isIntegral_inv_mul_apply_eStar.md) | lemma | 405–415 | — | — | ⬜ | *not described yet* |
| 17 | [`prod_norm_basisScale_sq_div_eq`](17-prod_norm_basisScale_sq_div_eq.md) | lemma | 418–436 | — | — | ⬜ | *not described yet* |
| 18 | [`unipotentCovolume_eq_prod`](18-unipotentCovolume_eq_prod.md) | lemma | 439–455 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `inl_ne_coe_isFreeEntry`, `coe_isFreeEntry_ne_eStar`, `rowCoords_one`](19-inl_ne_coe_isFreeEntry-and-2-more.md) | theorems | 458–468 | — | — | ⬜ | *not described yet* |
| 20 | [`rowCoords_injective`](20-rowCoords_injective.md) | lemma | 471–477 | — | — | ⬜ | *not described yet* |
| 21 | [`rowCoords_mul_fst`](21-rowCoords_mul_fst.md) | lemma | 480–493 | — | — | ⬜ | *not described yet* |
| 22 | [`mul_apply_eStar_of_rowCoords`](22-mul_apply_eStar_of_rowCoords.md) | lemma | 496–509 | — | — | ⬜ | *not described yet* |
| 23 | [`freeBlock`](23-freeBlock.md) | def | 512–526 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `freeBlock_mulVec`, `genIndex_det_freeBlock`](24-freeBlock_mulVec-and-1-more.md) | theorems | 529–541 | — | — | ⬜ | *not described yet* |
| 25 | [`isUnit_basisScale_ratio`](25-isUnit_basisScale_ratio.md) | lemma | 544–552 | — | — | ⬜ | *not described yet* |
| 26 | [`freeLattice`](26-freeLattice.md) | def | 555–562 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_fundamental_domain_freeLattice`](27-exists_fundamental_domain_freeLattice.md) | lemma | 565–580 | — | — | ⬜ | *not described yet* |
| 28 | [`rowCoords_fst_mem_freeLattice`](28-rowCoords_fst_mem_freeLattice.md) | lemma | 583–598 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_rowCoords_fst_eq`](29-exists_rowCoords_fst_eq.md) | lemma | 601–637 | — | — | ⬜ | *not described yet* |
| 30 | [`rowCoords_snd_mem_imSkewLattice`](30-rowCoords_snd_mem_imSkewLattice.md) | lemma | 640–660 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_rowCoords_snd_eq`](31-exists_rowCoords_snd_eq.md) | lemma | 663–688 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_box_existsUnique_rowCoords_mem`](32-exists_box_existsUnique_rowCoords_mem.md) | lemma | 691–774 | — | — | ⬜ | *not described yet* |
| 33 | [`lintegral_classCutoff_eq_unipotentCovolume`](33-lintegral_classCutoff_eq_unipotentCovolume.md) | lemma | 777–806 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bessel/UnipotentHaarMeasure.lean`](../../../../Lib/DiscreteSeries/Bessel/UnipotentHaarMeasure.lean/README.md) · [`src/New/Spanning/Unfolding/Packing.lean`](../Packing.lean/README.md)

**Used by files:** [`src/New/Spanning/Unfolding/AmplitudeSums.lean`](../AmplitudeSums.lean/README.md)
<!-- /frag:index -->
