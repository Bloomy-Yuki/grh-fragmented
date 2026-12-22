<!-- frag:readme file src/Lib/General/Algebra/IntegralPowerSeries.lean -->
# `src/Lib/General/Algebra/IntegralPowerSeries.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 310 · **Fragments:** 17 · **Reviewed:** 0/17 · **Source:** [IntegralPowerSeries.lean](../../../../../../src/Lib/General/Algebra/IntegralPowerSeries.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [`New.seriesToCp`](02-New.seriesToCp.md) | abbrev | 45–48 | — | — | ⬜ | *not described yet* |
| 3 | [`New.seriesToCp_smul`](03-New.seriesToCp_smul.md) | lemma | 51–56 | — | — | ⬜ | *not described yet* |
| 4 | [`mem_range_seriesToCp`](04-mem_range_seriesToCp.md) | lemma | 59–81 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `map_pderiv`, `isUnit_integer_iff_norm_eq_one`](05-map_pderiv-and-1-more.md) | theorems | 84–92 | — | — | ⬜ | *not described yet* |
| 6 | [`constantCoeff_linearSeries`](06-constantCoeff_linearSeries.md) | lemma | 95–102 | — | — | ⬜ | *not described yet* |
| 7 | [`New.continuous_pderiv_of_continuousMul`](07-New.continuous_pderiv_of_continuousMul.md) | lemma | 105–118 | — | — | ⬜ | *not described yet* |
| 8 | [`New.pderiv_subst`](08-New.pderiv_subst.md) | lemma | 121–143 | — | — | ⬜ | *not described yet* |
| 9 | [`New.jet_subst_linearSeries`](09-New.jet_subst_linearSeries.md) | lemma | 146–179 | — | — | ⬜ | *not described yet* |
| 10 | [`expSubst`](10-expSubst.md) | abbrev | 182–195 | — | — | ⬜ | *not described yet* |
| 11 | [`constantCoeff_subst_of_constantCoeff_eq_zero`](11-constantCoeff_subst_of_constantCoeff_eq_zero.md) | lemma | 198–205 | — | — | ⬜ | *not described yet* |
| 12 | [`expSubst_add`](12-expSubst_add.md) | lemma | 208–230 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `expSubst_sum`, `norm_natCast_eq_inv_pow_padicValNat`](13-expSubst_sum-and-1-more.md) | theorems | 233–246 | — | — | ⬜ | *not described yet* |
| 14 | [`padicValNat_factorial_mem_Icc`](14-padicValNat_factorial_mem_Icc.md) | lemma | 249–269 | — | — | ⬜ | *not described yet* |
| 15 | [`rpow_le_norm_factorial`](15-rpow_le_norm_factorial.md) | lemma | 272–279 | — | — | ⬜ | *not described yet* |
| 16 | [`subst_rescale_eq_subst_smul`](16-subst_rescale_eq_subst_smul.md) | lemma | 282–291 | — | — | ⬜ | *not described yet* |
| 17 | [`New.jet_rename`](17-New.jet_rename.md) | lemma | 294–310 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/Sigma/Basic.lean`](../../../CM/Sigma/Basic.lean/README.md) · [`src/Lib/GLn/SchurModule/Basic.lean`](../../../GLn/SchurModule/Basic.lean/README.md) · [`src/Lib/General/Algebra/AdicCompletion.lean`](../AdicCompletion.lean/README.md)

**Used by files:** [`src/Lib/CM/Integrality/Doubling.lean`](../../../CM/Integrality/Doubling.lean/README.md) · [`src/New/Congruences/Lifting/CupOrthogonalityBounds.lean`](../../../../New/Congruences/Lifting/CupOrthogonalityBounds.lean/README.md)
<!-- /frag:index -->
