<!-- frag:readme file src/New/Spanning/RemainingTerms/SchurOrbit.lean -->
# `src/New/Spanning/RemainingTerms/SchurOrbit.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1058 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [SchurOrbit.lean](../../../../../../src/New/Spanning/RemainingTerms/SchurOrbit.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`HasCellRank.of_mem_doubleCoset`](02-HasCellRank.of_mem_doubleCoset.md) | lemma | 52–62 | — | — | ⬜ | *not described yet* |
| 3 | [`frameProducts_eq_of_mem_doubleCoset`](03-frameProducts_eq_of_mem_doubleCoset.md) | lemma | 65–79 | — | — | ⬜ | *not described yet* |
| 4 | [`termsOver.of_mem_doubleCoset`](04-termsOver.of_mem_doubleCoset.md) | lemma | 82–90 | — | — | ⬜ | *not described yet* |
| 5 | [`col_frameMiddle_sub_mem`](05-col_frameMiddle_sub_mem.md) | lemma | 93–135 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `realFrameGram_ratToInf_congr`, `realFrameGram_inv_mul_ratToInf`](06-realFrameGram_ratToInf_congr-and-1-more.md) | theorems | 138–159 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_det_submatrix_realFrameGram`](07-norm_det_submatrix_realFrameGram.md) | lemma | 162–179 | — | — | ⬜ | *not described yet* |
| 8 | [`HasCellRank.norm_det_subframeBlock`](08-HasCellRank.norm_det_subframeBlock.md) | lemma | 182–192 | — | — | ⬜ | *not described yet* |
| 9 | [`col_conjTranspose_mul_mem`](09-col_conjTranspose_mul_mem.md) | lemma | 195–202 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `initialIsotropicIndex`, `shiftScaling`, `eichlerShift`, `kernelBound`](10-initialIsotropicIndex-and-3-more.md) | definitions | 205–234 | — | — | ⬜ | *not described yet* |
| 11 | [`IsLatticeTranslate`](11-IsLatticeTranslate.md) | def | 237–248 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `measurable_eichlerShift`, `eichlerShift_mem`](12-measurable_eichlerShift-and-1-more.md) | theorems | 251–261 | — | — | ⬜ | *not described yet* |
| 13 | [`IsLatticeTranslate.frameX₀Part_eq`](13-IsLatticeTranslate.frameX0Part_eq.md) | lemma | 264–300 | — | — | ⬜ | *not described yet* |
| 14 | [`frameX₀Part_eichlerShift_inv_mul`](14-frameX0Part_eichlerShift_inv_mul.md) | lemma | 303–340 | — | — | ⬜ | *not described yet* |
| 15 | [`frameMiddle_translateByClassReps_sub`](15-frameMiddle_translateByClassReps_sub.md) | lemma | 343–361 | — | — | ⬜ | *not described yet* |
| 16 | [`HasCellRank.det_subframeBlock_ne_zero`](16-HasCellRank.det_subframeBlock_ne_zero.md) | lemma | 364–374 | — | — | ⬜ | *not described yet* |
| 17 | [`HasCellRank.exists_isLatticeTranslate`](17-HasCellRank.exists_isLatticeTranslate.md) | lemma | 377–433 | — | — | ⬜ | *not described yet* |
| 18 | [`tsum_orbit_le_of_isLatticeTranslate`](18-tsum_orbit_le_of_isLatticeTranslate.md) | lemma | 436–504 | — | — | ⬜ | *not described yet* |
| 19 | [`tsum_schurWeight_fibre_le`](19-tsum_schurWeight_fibre_le.md) | lemma | 507–560 | — | — | ⬜ | *not described yet* |
| 20 | [`HasCellRank.exists_majorant_lintegral_le_kernelBound`](20-HasCellRank.exists_majorant_lintegral_le_kernelBound.md) | lemma | 563–608 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_tsum_schurWeight_le`](21-exists_tsum_schurWeight_le.md) | lemma | 611–669 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_det_shiftScaling`](22-norm_det_shiftScaling.md) | lemma | 672–694 | — | — | ⬜ | *not described yet* |
| 23 | [`kernelBound_le`](23-kernelBound_le.md) | lemma | 697–756 | — | — | ⬜ | *not described yet* |
| 24 | [`kernelBound_nonneg`](24-kernelBound_nonneg.md) | lemma | 759–763 | — | — | ⬜ | *not described yet* |
| 25 | [`prod_kernelBound_le`](25-prod_kernelBound_le.md) | lemma | 766–822 | — | — | ⬜ | *not described yet* |
| 26 | [`tsum_schurWeight_ratToInf_mul`](26-tsum_schurWeight_ratToInf_mul.md) | lemma | 825–838 | — | — | ⬜ | *not described yet* |
| 27 | [`tsum_schurIntegral_le`](27-tsum_schurIntegral_le.md) | lemma | 841–913 | — | — | ⬜ | *not described yet* |
| 28 | [`sq_tsum_amplitudeMajorant_doubleCoset_le`](28-sq_tsum_amplitudeMajorant_doubleCoset_le.md) | theorem | 916–963 | — | — | ⬜ | *not described yet* |
| 29 | [`div_tailScale_pow_mul_identitySecondMoment_le_cellRankSecondMoment`](29-div_tailScale_pow_mul_identitySecondMoment_le_cellRankSecond.md) | lemma | 966–996 | — | — | ⬜ | *not described yet* |
| 30 | [`b_pow_div_M_sq_le`](30-b_pow_div_M_sq_le.md) | lemma | 999–1007 | — | — | ⬜ | *not described yet* |
| 31 | [`tsum_amplitudeMajorant_orbit_le`](31-tsum_amplitudeMajorant_orbit_le.md) | lemma | 1010–1058 | — | — | ⬜ | *not described yet* |

**Uses files:** [ColumnLattice.lean](../ColumnLattice.lean/README.md) · [FrameParts.lean](../FrameParts.lean/README.md) · [LinkLattice.lean](../LinkLattice.lean/README.md) · [SchurTest.lean](../SchurTest.lean/README.md)

**Used by files:** [Size.lean](../Size.lean/README.md)
<!-- /frag:index -->
