<!-- frag:readme file src/New/Congruences/Lifting/CupOrthogonalityBounds.lean -->
# `src/New/Congruences/Lifting/CupOrthogonalityBounds.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 636 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [CupOrthogonalityBounds.lean](../../../../../../src/New/Congruences/Lifting/CupOrthogonalityBounds.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–71 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsTameType`, `KummerChart.letterJumps`](02-IsTameType-and-1-more.md) | definitions | 74–87 | — | — | ⬜ | *not described yet* |
| 3 | [`KummerChart.universalSide`](03-KummerChart.universalSide.md) | abbrev | 90–107 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `KummerChart.mem_letterJumps`, `KummerChart.fitsWindows_letterJumps`](04-KummerChart.mem_letterJumps-and-1-more.md) | theorems | 110–123 | — | — | ⬜ | *not described yet* |
| 5 | [`FitsWindows.neg_add_sub_one_le`](05-FitsWindows.neg_add_sub_one_le.md) | lemma | 126–136 | — | — | ⬜ | *not described yet* |
| 6 | [`KummerChart.le_of_mem_jumpSet_tateDualSide`](06-KummerChart.le_of_mem_jumpSet_tateDualSide.md) | lemma | 139–147 | — | — | ⬜ | *not described yet* |
| 7 | [`KummerChart.sum_card_algHom_le_finrank`](07-KummerChart.sum_card_algHom_le_finrank.md) | lemma | 150–168 | — | — | ⬜ | *not described yet* |
| 8 | [`length_quotient_mul_length_residueField`](08-length_quotient_mul_length_residueField.md) | lemma | 171–185 | — | — | ⬜ | *not described yet* |
| 9 | [`InClass.sum_jump_le_finrank`](09-InClass.sum_jump_le_finrank.md) | lemma | 188–196 | — | — | ⬜ | *not described yet* |
| 10 | [`lcm_pow_sub_one_le`](10-lcm_pow_sub_one_le.md) | lemma | 199–208 | — | — | ⬜ | *not described yet* |
| 11 | [`KummerChart.sum_jumpMultiplicity_le`](11-KummerChart.sum_jumpMultiplicity_le.md) | lemma | 211–223 | — | — | ⬜ | *not described yet* |
| 12 | [`KummerChart.pow_smul_mem_cupOrthogonal_of_isScaledCupCoboundary`](12-KummerChart.pow_smul_mem_cupOrthogonal_of_isScaledCupCobound.md) | lemma | 226–241 | — | — | ⬜ | *not described yet* |
| 13 | [`KummerChart.crysCocycles_le_cupOrthogonal_of_no_small_neg_jump`](13-KummerChart.crysCocycles_le_cupOrthogonal_of_no_small_neg_ju.md) | lemma | 244–296 | — | — | ⬜ | *not described yet* |
| 14 | [`KummerChart.dualDefect_le_of_few_low_weights`](14-KummerChart.dualDefect_le_of_few_low_weights.md) | lemma | 299–359 | — | — | ⬜ | *not described yet* |
| 15 | [`KummerChart.dualDefect_eq_zero_and_dualDefect_le`](15-KummerChart.dualDefect_eq_zero_and_dualDefect_le.md) | lemma | 362–392 | — | — | ⬜ | *not described yet* |
| 16 | [`KummerChart.hasCupExponent_any_pattern`](16-KummerChart.hasCupExponent_any_pattern.md) | lemma | 395–414 | — | — | ⬜ | *not described yet* |
| 17 | [`KummerChart.hasCupExponent_sparse_thick`](17-KummerChart.hasCupExponent_sparse_thick.md) | lemma | 417–447 | — | — | ⬜ | *not described yet* |
| 18 | [`KummerChart.linearFrob_comp_subtype`](18-KummerChart.linearFrob_comp_subtype.md) | lemma | 450–459 | — | — | ⬜ | *not described yet* |
| 19 | [`TameChart.linearFrob_eq_one`](19-TameChart.linearFrob_eq_one.md) | lemma | 462–491 | — | — | ⬜ | *not described yet* |
| 20 | [`TameChart.inClass_of_pow_sub_one`](20-TameChart.inClass_of_pow_sub_one.md) | lemma | 494–516 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `exists_tameChart_e_eq_lcm`, `TameChart.differentBound_le_one`, `noMultipleNear_of_add_lt`, `FitsWindows.le_add_add`](21-exists_tameChart_e_eq_lcm-and-3-more.md) | theorems | 519–542 | — | — | ⬜ | *not described yet* |
| 22 | [`FitsWindows.neg_add_le_of_opposite`](22-FitsWindows.neg_add_le_of_opposite.md) | lemma | 545–554 | — | — | ⬜ | *not described yet* |
| 23 | [`hasCupExponent_of_isTameType`](23-hasCupExponent_of_isTameType.md) | lemma | 557–636 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/IntegralPowerSeries.lean`](../../../../Lib/General/Algebra/IntegralPowerSeries.lean/README.md) · [`src/New/Congruences/Lifting/CutExponentBounds.lean`](../CutExponentBounds.lean/README.md) · [`src/New/Congruences/Lifting/FewLowJumps.lean`](../FewLowJumps.lean/README.md) · [`src/New/Congruences/Lifting/TameCharts.lean`](../TameCharts.lean/README.md)

**Used by files:** [`src/New/Congruences/LocalLoss/CrystallineCocycles.lean`](../../LocalLoss/CrystallineCocycles.lean/README.md)
<!-- /frag:index -->
