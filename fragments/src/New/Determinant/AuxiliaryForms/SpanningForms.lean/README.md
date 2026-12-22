<!-- frag:readme file src/New/Determinant/AuxiliaryForms/SpanningForms.lean -->
# `src/New/Determinant/AuxiliaryForms/SpanningForms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 846 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [SpanningForms.lean](../../../../../../src/New/Determinant/AuxiliaryForms/SpanningForms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`lastPathBound`](02-lastPathBound.md) | abbrev | 61–67 | — | — | ⬜ | *not described yet* |
| 3 | [`liftDenominator`](03-liftDenominator.md) | def | 70–78 | — | — | ⬜ | *not described yet* |
| 4 | [`liftDenominator_smul_lastPathEdgeDatum_mem_raises`](04-liftDenominator_smul_lastPathEdgeDatum_mem_raises.md) | lemma | 81–108 | — | — | ⬜ | *not described yet* |
| 5 | [`generator_inv_mul_normQ_mul_star_mem`](05-generator_inv_mul_normQ_mul_star_mem.md) | lemma | 111–131 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_mul_det_flipScalar_zpow_le_one`](06-norm_mul_det_flipScalar_zpow_le_one.md) | lemma | 134–164 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_norm_mul_lastPathPairing_le_one`](07-exists_norm_mul_lastPathPairing_le_one.md) | lemma | 167–228 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_mul_lastPathPeriod_mem_embValRing`](08-exists_mul_lastPathPeriod_mem_embValRing.md) | lemma | 231–285 | — | — | ⬜ | *not described yet* |
| 9 | [`card_stdClasses_lastPathLevel_le`](09-card_stdClasses_lastPathLevel_le.md) | lemma | 288–301 | — | — | ⬜ | *not described yet* |
| 10 | [`sqrt_weylNormSq_lastPathKernel_le`](10-sqrt_weylNormSq_lastPathKernel_le.md) | lemma | 304–337 | — | — | ⬜ | *not described yet* |
| 11 | [`norm_lastPathPeriod_le`](11-norm_lastPathPeriod_le.md) | lemma | 340–405 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_integral_lowerChainUpTo_eq_lastPathPeriod`](12-exists_integral_lowerChainUpTo_eq_lastPathPeriod.md) | lemma | 408–447 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `DualVector`, `dualPairing`](13-DualVector-and-1-more.md) | definitions | 450–461 | — | — | ⬜ | *not described yet* |
| 14 | [`isDualPairing_dualPairing`](14-isDualPairing_dualPairing.md) | lemma | 464–470 | — | — | ⬜ | *not described yet* |
| 15 | [`dualHook`](15-dualHook.md) | abbrev | 473–475 | — | — | ⬜ | *not described yet* |
| 16 | [`dualHook_mul_exp_le`](16-dualHook_mul_exp_le.md) | lemma | 478–486 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_embValRing_of_dualPairing_eq_dualHook_mul`](17-mem_embValRing_of_dualPairing_eq_dualHook_mul.md) | lemma | 489–506 | — | — | ⬜ | *not described yet* |
| 18 | [`weylNormSq_le_of_dualPairing`](18-weylNormSq_le_of_dualPairing.md) | lemma | 510–535 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `lastPathDelta`, `lastPathConjDelta`](19-lastPathDelta-and-1-more.md) | definitions | 538–552 | — | — | ⬜ | *not described yet* |
| 20 | [`lastPathToAlgForm_lastPathConjDelta`](20-lastPathToAlgForm_lastPathConjDelta.md) | lemma | 555–557 | — | — | ⬜ | *not described yet* |
| 21 | [`fixedByOuterLevels_lastPathConjDelta`](21-fixedByOuterLevels_lastPathConjDelta.md) | lemma | 560–586 | — | — | ⬜ | *not described yet* |
| 22 | [`integral_lastPathConjDelta_mul`](22-integral_lastPathConjDelta_mul.md) | lemma | 589–643 | — | — | ⬜ | *not described yet* |
| 23 | [`weylGauge_lastPathConjDelta_le_one`](23-weylGauge_lastPathConjDelta_le_one.md) | lemma | 646–655 | — | — | ⬜ | *not described yet* |
| 24 | [`weylNormSq_lastPathConjDelta_le`](24-weylNormSq_lastPathConjDelta_le.md) | lemma | 658–668 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_dualPairing_eq_mul_lastPathPeriod`](25-exists_dualPairing_eq_mul_lastPathPeriod.md) | lemma | 671–699 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_lowerChain_integral_and_weylNormSq_le`](26-exists_lowerChain_integral_and_weylNormSq_le.md) | lemma | 702–782 | — | — | ⬜ | *not described yet* |
| 27 | [`span_isShort_eq_top_gridLevelForms`](27-span_isShort_eq_top_gridLevelForms.md) | lemma | 785–811 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_span_short_lifts_eq_top`](28-exists_span_short_lifts_eq_top.md) | lemma | 814–846 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/DiagonalTurns.lean`](../DiagonalTurns.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/FirstPath.lean`](../FirstPath.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/LastPath.lean`](../LastPath.lean/README.md) · [`src/New/OneLift/ComparisonOperator/FirstFactors.lean`](../../../OneLift/ComparisonOperator/FirstFactors.lean/README.md)

**Used by files:** [`src/New/Determinant/Twist/LongForms.lean`](../../Twist/LongForms.lean/README.md)
<!-- /frag:index -->
