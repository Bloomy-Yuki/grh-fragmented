<!-- frag:readme file src/New/Determinant/AuxiliaryForms/DeepLevelPoincarePeriod.lean -->
# `src/New/Determinant/AuxiliaryForms/DeepLevelPoincarePeriod.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 804 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [DeepLevelPoincarePeriod.lean](../../../../../../src/New/Determinant/AuxiliaryForms/DeepLevelPoincarePeriod.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Data.abs_targetParameter_sub_lowestKType_le_and_eq`](02-New.Data.abs_targetParameter_sub_lowestKType_le_and_eq.md) | lemma | 58–105 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Data.exists_isSteep`](03-New.Data.exists_isSteep.md) | lemma | 108–160 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Space.hasSum_integral_translates`](04-New.Space.hasSum_integral_translates.md) | lemma | 163–190 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `New.Exchange.translatedCoeff`, `New.Exchange.sliceConst`](05-New.Exchange.translatedCoeff-and-1-more.md) | definitions | 193–211 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Exchange.norm_dsCoeff_translate_le`](06-New.Exchange.norm_dsCoeff_translate_le.md) | lemma | 214–240 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Exchange.integrable_translatedCoeff_and_integral_norm_le`](07-New.Exchange.integrable_translatedCoeff_and_integral_norm_le.md) | lemma | 243–297 | — | — | ⬜ | *not described yet* |
| 8 | [`New.G.inlLine`](08-New.G.inlLine.md) | def | 300–304 | — | — | ⬜ | *not described yet* |
| 9 | [`New.G.inlLine_snd_mem_principalLevel_iff`](09-New.G.inlLine_snd_mem_principalLevel_iff.md) | lemma | 307–313 | — | — | ⬜ | *not described yet* |
| 10 | [`New.Space.IsLastColumn`](10-New.Space.IsLastColumn.md) | def | 316–324 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Space.exists_isLastColumn`](11-New.Space.exists_isLastColumn.md) | lemma | 327–342 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Space.IsLastColumn.inv_mul_mem_range`](12-New.Space.IsLastColumn.inv_mul_mem_range.md) | lemma | 345–367 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Space.IsLastColumn.le_norm_archCoords_sub`](13-New.Space.IsLastColumn.le_norm_archCoords_sub.md) | lemma | 370–420 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Space.IsLastColumn.norm_archCoords_one_le`](14-New.Space.IsLastColumn.norm_archCoords_one_le.md) | lemma | 423–434 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Space.IsLastColumn.norm_archCoords_le`](15-New.Space.IsLastColumn.norm_archCoords_le.md) | lemma | 437–457 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Space.tsum_eq_tsum_cosets`](16-New.Space.tsum_eq_tsum_cosets.md) | lemma | 460–490 | — | — | ⬜ | *not described yet* |
| 17 | [`New.Space.hasSum_integral_of_summable_integral_norm`](17-New.Space.hasSum_integral_of_summable_integral_norm.md) | lemma | 493–517 | — | — | ⬜ | *not described yet* |
| 18 | [`New.Exchange.integrable_mul_indicator`](18-New.Exchange.integrable_mul_indicator.md) | lemma | 520–529 | — | — | ⬜ | *not described yet* |
| 19 | [`New.Exchange.integral_norm_mul_indicator`](19-New.Exchange.integral_norm_mul_indicator.md) | lemma | 532–540 | — | — | ⬜ | *not described yet* |
| 20 | [`New.Exchange.integral_mul_indicator_mul_eq_smul_realConv`](20-New.Exchange.integral_mul_indicator_mul_eq_smul_realConv.md) | lemma | 543–561 | — | — | ⬜ | *not described yet* |
| 21 | [`New.Exchange.poincareKernel`](21-New.Exchange.poincareKernel.md) | def | 564–568 | — | — | ⬜ | *not described yet* |
| 22 | [`New.Exchange.poincareKernel_mul_inlLine`](22-New.Exchange.poincareKernel_mul_inlLine.md) | lemma | 571–584 | — | — | ⬜ | *not described yet* |
| 23 | [`New.Exchange.integral_norm_poincareKernel_le`](23-New.Exchange.integral_norm_poincareKernel_le.md) | lemma | 587–632 | — | — | ⬜ | *not described yet* |
| 24 | [`New.Exchange.tsum_div_norm_pow_le_of_separated`](24-New.Exchange.tsum_div_norm_pow_le_of_separated.md) | lemma | 635–661 | — | — | ⬜ | *not described yet* |
| 25 | [`New.Exchange.norm_poincare_period_sub_le`](25-New.Exchange.norm_poincare_period_sub_le.md) | lemma | 664–804 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Appendix/DiscreteSeries/SteepParameters.lean`](../../../Appendix/DiscreteSeries/SteepParameters.lean/README.md) · [`src/New/UpperBound/Objects/Columns.lean`](../../../UpperBound/Objects/Columns.lean/README.md) · [`src/New/UpperBound/Objects/Parameters.lean`](../../../UpperBound/Objects/Parameters.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/DeepLevelVanishing.lean`](../DeepLevelVanishing.lean/README.md) · [`src/New/Spanning/Bessel/FillingData.lean`](../../../Spanning/Bessel/FillingData.lean/README.md)
<!-- /frag:index -->
