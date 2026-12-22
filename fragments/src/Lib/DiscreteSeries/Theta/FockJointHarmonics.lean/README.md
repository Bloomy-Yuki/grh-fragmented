<!-- frag:readme file src/Lib/DiscreteSeries/Theta/FockJointHarmonics.lean -->
# `src/Lib/DiscreteSeries/Theta/FockJointHarmonics.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 714 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [FockJointHarmonics.lean](../../../../../../src/Lib/DiscreteSeries/Theta/FockJointHarmonics.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`DiscreteSeries.int_unit_val_eq_one_or_neg_one`](02-DiscreteSeries.int_unit_val_eq_one_or_neg_one.md) | theorem | 61–63 | — | — | ⬜ | *not described yet* |
| 3 | [`HCParam.HasGap.two_mul_relWeight`](03-HCParam.HasGap.two_mul_relWeight.md) | theorem | 66–92 | — | — | ⬜ | *not described yet* |
| 4 | [`IsMatch.hasLargeGap`](04-IsMatch.hasLargeGap.md) | theorem | 95–109 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `IsMatch.col_eq_of_isMatchedPair`, `IsMatch.row_eq_of_isMatchedPair`](05-IsMatch.col_eq_of_isMatchedPair-and-1-more.md) | theorems | 112–121 | — | — | ⬜ | *not described yet* |
| 6 | [`IsMatch.sum_cols_le_sum_rows`](06-IsMatch.sum_cols_le_sum_rows.md) | theorem | 124–151 | — | — | ⬜ | *not described yet* |
| 7 | [`IsMatch.relWeight_eq_neg`](07-IsMatch.relWeight_eq_neg.md) | theorem | 154–182 | — | — | ⬜ | *not described yet* |
| 8 | [`IsMatch.sign_mul_relWeight_nonneg`](08-IsMatch.sign_mul_relWeight_nonneg.md) | theorem | 185–226 | — | — | ⬜ | *not described yet* |
| 9 | [`DiscreteSeries.polarisation_one_eq_of_lt`](09-DiscreteSeries.polarisation_one_eq_of_lt.md) | theorem | 229–246 | — | — | ⬜ | *not described yet* |
| 10 | [`DiscreteSeries.inner_polarisation_eq_zero`](10-DiscreteSeries.inner_polarisation_eq_zero.md) | theorem | 249–317 | — | — | ⬜ | *not described yet* |
| 11 | [`DiscreteSeries.polarisation_eq_zero_of_isCompactPrimitive`](11-DiscreteSeries.polarisation_eq_zero_of_isCompactPrimitive.md) | theorem | 320–336 | — | — | ⬜ | *not described yet* |
| 12 | [`DiscreteSeries.polarisation_self_eq_smul_of_isCompactPrimitive`](12-DiscreteSeries.polarisation_self_eq_smul_of_isCompactPrimiti.md) | theorem | 339–375 | — | — | ⬜ | *not described yet* |
| 13 | [`DiscreteSeries.polarisation_eq_of_isCompactPrimitive`](13-DiscreteSeries.polarisation_eq_of_isCompactPrimitive.md) | theorem | 378–393 | — | — | ⬜ | *not described yet* |
| 14 | [`FockDualPair.IsTermwiseHarmonic.isLaplaceHarmonic`](14-FockDualPair.IsTermwiseHarmonic.isLaplaceHarmonic.md) | theorem | 396–408 | — | — | ⬜ | *not described yet* |
| 15 | [`FockDualPair.IsJointHighest.isPreJointHarmonic`](15-FockDualPair.IsJointHighest.isPreJointHarmonic.md) | lemma | 411–420 | — | — | ⬜ | *not described yet* |
| 16 | [`FockDualPair.IsPreJointHarmonic.sub_smul`](16-FockDualPair.IsPreJointHarmonic.sub_smul.md) | theorem | 423–439 | — | — | ⬜ | *not described yet* |
| 17 | [`FockDualPair.matchingPoint`](17-FockDualPair.matchingPoint.md) | def | 442–448 | — | — | ⬜ | *not described yet* |
| 18 | [`FockDualPair.matchingPoint_ne_zero_iff`](18-FockDualPair.matchingPoint_ne_zero_iff.md) | theorem | 451–455 | — | — | ⬜ | *not described yet* |
| 19 | [`DiscreteSeries.IsEigenDirection`](19-DiscreteSeries.IsEigenDirection.md) | inductive | 458–467 | — | — | ⬜ | *not described yet* |
| 20 | [`DiscreteSeries.bind₁_X_add_C_pderiv`](20-DiscreteSeries.bind1_X_add_C_pderiv.md) | theorem | 470–478 | — | — | ⬜ | *not described yet* |
| 21 | [`DiscreteSeries.coeff_zero_bind₁_X_add_C`](21-DiscreteSeries.coeff_zero_bind1_X_add_C.md) | theorem | 481–488 | — | — | ⬜ | *not described yet* |
| 22 | [`DiscreteSeries.exists_not_isEigenDirection`](22-DiscreteSeries.exists_not_isEigenDirection.md) | theorem | 491–539 | — | — | ⬜ | *not described yet* |
| 23 | [`IsMatch.lt_or_exists_isMatchedPair`](23-IsMatch.lt_or_exists_isMatchedPair.md) | theorem | 542–573 | — | — | ⬜ | *not described yet* |
| 24 | [`IsMatch.isEigenDirection_of_polarisation`](24-IsMatch.isEigenDirection_of_polarisation.md) | theorem | 576–589 | — | — | ⬜ | *not described yet* |
| 25 | [`IsMatch.isEigenDirection_of_swap_polarisation`](25-IsMatch.isEigenDirection_of_swap_polarisation.md) | theorem | 592–604 | — | — | ⬜ | *not described yet* |
| 26 | [`IsMatch.eval_matchingPoint_ne_zero`](26-IsMatch.eval_matchingPoint_ne_zero.md) | theorem | 607–651 | — | — | ⬜ | *not described yet* |
| 27 | [`IsMatch.unique`](27-IsMatch.unique.md) | theorem | 654–670 | — | — | ⬜ | *not described yet* |
| 28 | [`IsJointHarmonic.exists_eq_smul_of_row_weight`](28-IsJointHarmonic.exists_eq_smul_of_row_weight.md) | theorem | 673–690 | — | — | ⬜ | *not described yet* |
| 29 | [`IsJointHarmonic.exists_eq_smul_of_column_weight`](29-IsJointHarmonic.exists_eq_smul_of_column_weight.md) | theorem | 693–714 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Theta/FockDualPair.lean`](../FockDualPair.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Theta/LocalCorrespondence.lean`](../LocalCorrespondence.lean/README.md)
<!-- /frag:index -->
