<!-- frag:readme file src/New/Appendix/DiscreteSeries/Localization.lean -->
# `src/New/Appendix/DiscreteSeries/Localization.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 779 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [Localization.lean](../../../../../../src/New/Appendix/DiscreteSeries/Localization.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`noncompactPart`](02-noncompactPart.md) | def | 57–62 | — | — | ⬜ | *not described yet* |
| 3 | [`two_mul_re_sub_one_apply`](03-two_mul_re_sub_one_apply.md) | lemma | 65–91 | — | — | ⬜ | *not described yet* |
| 4 | [`norm_sq_add_re_trace_le`](04-norm_sq_add_re_trace_le.md) | lemma | 94–127 | — | — | ⬜ | *not described yet* |
| 5 | [`norm_sub_one_sq`](05-norm_sub_one_sq.md) | lemma | 130–144 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `conjTranspose_signMatrix`, `norm_signMatrix_mul`, `norm_signMatrix_mul_conjTranspose_mul_signMatrix`](06-conjTranspose_signMatrix-and-2-more.md) | theorems | 147–158 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_noncompactPart_inv`](07-norm_noncompactPart_inv.md) | lemma | 161–169 | — | — | ⬜ | *not described yet* |
| 8 | [`norm_sub_one_le_norm_mul_self_sub_one`](08-norm_sub_one_le_norm_mul_self_sub_one.md) | lemma | 172–189 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `offBlockIndicator`, `onBlock`](09-offBlockIndicator-and-1-more.md) | definitions | 192–199 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_onBlock_le`](10-norm_onBlock_le.md) | lemma | 202–205 | — | — | ⬜ | *not described yet* |
| 11 | [`norm_sq_le_rows_add_columns_add_block`](11-norm_sq_le_rows_add_columns_add_block.md) | lemma | 208–224 | — | — | ⬜ | *not described yet* |
| 12 | [`norm_onBlock_gram_sub_one_le`](12-norm_onBlock_gram_sub_one_le.md) | lemma | 227–255 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_unitary_sub_one_eq_inclMatrix`](13-exists_unitary_sub_one_eq_inclMatrix.md) | lemma | 258–284 | — | — | ⬜ | *not described yet* |
| 14 | [`hasSum_trace_geom`](14-hasSum_trace_geom.md) | lemma | 287–303 | — | — | ⬜ | *not described yet* |
| 15 | [`phase_sub`](15-phase_sub.md) | lemma | 306–310 | — | — | ⬜ | *not described yet* |
| 16 | [`IsLaplaceDatum.phase_pow_mul`](16-IsLaplaceDatum.phase_pow_mul.md) | lemma | 313–337 | — | — | ⬜ | *not described yet* |
| 17 | [`IsLaplaceDatum.phase_logOneAdd`](17-IsLaplaceDatum.phase_logOneAdd.md) | lemma | 340–381 | — | — | ⬜ | *not described yet* |
| 18 | [`principalMinor_eq_ite_det`](18-principalMinor_eq_ite_det.md) | lemma | 384–399 | — | — | ⬜ | *not described yet* |
| 19 | [`weightMinors_mul_eq_of_zero_weight_block`](19-weightMinors_mul_eq_of_zero_weight_block.md) | lemma | 402–416 | — | — | ⬜ | *not described yet* |
| 20 | [`inclMatrix_mul_mul_conjTranspose_apply_eq_zero`](20-inclMatrix_mul_mul_conjTranspose_apply_eq_zero.md) | lemma | 419–427 | — | — | ⬜ | *not described yet* |
| 21 | [`apply_eq_zero_of_sub_one_eq_inclMatrix`](21-apply_eq_zero_of_sub_one_eq_inclMatrix.md) | lemma | 430–439 | — | — | ⬜ | *not described yet* |
| 22 | [`mem_blockDiagAlg_of_sub_one_eq_inclMatrix`](22-mem_blockDiagAlg_of_sub_one_eq_inclMatrix.md) | lemma | 442–448 | — | — | ⬜ | *not described yet* |
| 23 | [`sub_one_apply_eq_zero_of_weight_ne_zero`](23-sub_one_apply_eq_zero_of_weight_ne_zero.md) | lemma | 451–459 | — | — | ⬜ | *not described yet* |
| 24 | [`intDiagonal_mul_sub_one_eq_zero`](24-intDiagonal_mul_sub_one_eq_zero.md) | lemma | 462–471 | — | — | ⬜ | *not described yet* |
| 25 | [`dsCoeff_mul_eq_of_sub_one_eq_inclMatrix`](25-dsCoeff_mul_eq_of_sub_one_eq_inclMatrix.md) | lemma | 474–497 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_noncompactPart_mul_of_mem_blockDiagAlg`](26-norm_noncompactPart_mul_of_mem_blockDiagAlg.md) | lemma | 500–510 | — | — | ⬜ | *not described yet* |
| 27 | [`one_add_sum_le_prod_one_add`](27-one_add_sum_le_prod_one_add.md) | lemma | 513–523 | — | — | ⬜ | *not described yet* |
| 28 | [`one_add_norm_sq_le_norm_det_one_add`](28-one_add_norm_sq_le_norm_det_one_add.md) | lemma | 526–546 | — | — | ⬜ | *not described yet* |
| 29 | [`conjTranspose_blockDiagPart_mul_blockDiagPart`](29-conjTranspose_blockDiagPart_mul_blockDiagPart.md) | lemma | 549–563 | — | — | ⬜ | *not described yet* |
| 30 | [`norm_dsCoeff_pow_four_le`](30-norm_dsCoeff_pow_four_le.md) | lemma | 566–585 | — | — | ⬜ | *not described yet* |
| 31 | [`IsLaplaceDatum.norm_intDiagonal_mul_subOnePair_sq_le`](31-IsLaplaceDatum.norm_intDiagonal_mul_subOnePair_sq_le.md) | lemma | 588–627 | — | — | ⬜ | *not described yet* |
| 32 | [`IsLaplaceDatum.norm_subOnePair_mul_intDiagonal_sq_le`](32-IsLaplaceDatum.norm_subOnePair_mul_intDiagonal_sq_le.md) | lemma | 630–653 | — | — | ⬜ | *not described yet* |
| 33 | [`IsLaplaceDatum.exists_laplaceIntegrand_eq_and_onBlock_eq`](33-IsLaplaceDatum.exists_laplaceIntegrand_eq_and_onBlock_eq.md) | lemma | 656–699 | — | — | ⬜ | *not described yet* |
| 34 | [`IsLaplaceDatum.norm_snd_sq`](34-IsLaplaceDatum.norm_snd_sq.md) | lemma | 702–710 | — | — | ⬜ | *not described yet* |
| 35 | [`IsLaplaceDatum.exists_laplaceIntegrand_eq_and_norm_subOnePair_le`](35-IsLaplaceDatum.exists_laplaceIntegrand_eq_and_norm_subOnePai.md) | lemma | 713–779 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/SquareIntegrability.lean`](../../../../Lib/DiscreteSeries/FlenstedJensen/SquareIntegrability.lean/README.md) · [`src/New/Appendix/DiscreteSeries/SteepParameters.lean`](../SteepParameters.lean/README.md)

**Used by files:** [`src/New/Appendix/DiscreteSeries/Periods.lean`](../Periods.lean/README.md)
<!-- /frag:index -->
