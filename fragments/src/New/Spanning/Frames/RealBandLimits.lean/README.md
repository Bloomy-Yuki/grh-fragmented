<!-- frag:readme file src/New/Spanning/Frames/RealBandLimits.lean -->
# `src/New/Spanning/Frames/RealBandLimits.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 801 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [RealBandLimits.lean](../../../../../../src/New/Spanning/Frames/RealBandLimits.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`normalizedCellIntegral`](02-normalizedCellIntegral.md) | def | 72–77 | — | — | ⬜ | *not described yet* |
| 3 | [`IsCutBessel.continuous_normalizedCellIntegral`](03-IsCutBessel.continuous_normalizedCellIntegral.md) | lemma | 80–118 | — | — | ⬜ | *not described yet* |
| 4 | [`IsCutBessel.inner_embedH_mul`](04-IsCutBessel.inner_embedH_mul.md) | lemma | 121–127 | — | — | ⬜ | *not described yet* |
| 5 | [`IsCutBessel.inner_normalizedCellIntegral_eq_of_last_entry`](05-IsCutBessel.inner_normalizedCellIntegral_eq_of_last_entry.md) | lemma | 130–163 | — | — | ⬜ | *not described yet* |
| 6 | [`IsCutBessel.partialCorrelationProduct_top_eq`](06-IsCutBessel.partialCorrelationProduct_top_eq.md) | lemma | 166–183 | — | — | ⬜ | *not described yet* |
| 7 | [`IsCutBessel.descent_last_entry_of_norm_le_one`](07-IsCutBessel.descent_last_entry_of_norm_le_one.md) | lemma | 186–262 | — | — | ⬜ | *not described yet* |
| 8 | [`IsCutBessel.integrable_and_integral_wave_mul_inner_normalizedCellIntegral`](08-IsCutBessel.integrable_and_integral_wave_mul_inner_normalize.md) | lemma | 265–278 | — | — | ⬜ | *not described yet* |
| 9 | [`quotientPairing`](09-quotientPairing.md) | def | 281–284 | — | — | ⬜ | *not described yet* |
| 10 | [`sq_lintegral_enorm_inner_le`](10-sq_lintegral_enorm_inner_le.md) | lemma | 287–307 | — | — | ⬜ | *not described yet* |
| 11 | [`isBesselFunction_sub`](11-isBesselFunction_sub.md) | lemma | 310–325 | — | — | ⬜ | *not described yet* |
| 12 | [`IsCutBessel.enorm_quotientPairing_sub_le`](12-IsCutBessel.enorm_quotientPairing_sub_le.md) | lemma | 328–367 | — | — | ⬜ | *not described yet* |
| 13 | [`IsCutBessel.formIntegrandL1Norm_zero_eq`](13-IsCutBessel.formIntegrandL1Norm_zero_eq.md) | lemma | 370–414 | — | — | ⬜ | *not described yet* |
| 14 | [`lintegral_add_sq_le`](14-lintegral_add_sq_le.md) | lemma | 417–428 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `IsCutBessel.rho_le_pow`, `IsCutBessel.r_eq_add`](15-IsCutBessel.rho_le_pow-and-1-more.md) | theorems | 431–442 | — | — | ⬜ | *not described yet* |
| 16 | [`IsCutBessel.norm_le_of_mem_positionBall`](16-IsCutBessel.norm_le_of_mem_positionBall.md) | lemma | 445–477 | — | — | ⬜ | *not described yet* |
| 17 | [`sq_error_mul_ballBound_le`](17-sq_error_mul_ballBound_le.md) | lemma | 480–500 | — | — | ⬜ | *not described yet* |
| 18 | [`IsCutBessel.setLIntegral_quotientPairing_sq_le`](18-IsCutBessel.setLIntegral_quotientPairing_sq_le.md) | lemma | 503–558 | — | — | ⬜ | *not described yet* |
| 19 | [`IsCutBessel.scaledVolumeRatio_mul_pow_div_pow_le`](19-IsCutBessel.scaledVolumeRatio_mul_pow_div_pow_le.md) | lemma | 561–589 | — | — | ⬜ | *not described yet* |
| 20 | [`one_add_inv_pow_twelve_sq_add_le`](20-one_add_inv_pow_twelve_sq_add_le.md) | lemma | 592–602 | — | — | ⬜ | *not described yet* |
| 21 | [`IsCutBessel.enorm_formConst_mul_le_one`](21-IsCutBessel.enorm_formConst_mul_le_one.md) | lemma | 605–614 | — | — | ⬜ | *not described yet* |
| 22 | [`IsCutBessel.norm_floorForm_zero_le`](22-IsCutBessel.norm_floorForm_zero_le.md) | lemma | 617–679 | — | — | ⬜ | *not described yet* |
| 23 | [`IsCutBessel.norm_floorForm_wave_le`](23-IsCutBessel.norm_floorForm_wave_le.md) | theorem | 682–695 | — | — | ⬜ | *not described yet* |
| 24 | [`IsCutBessel.norm_floorForm_heads_le`](24-IsCutBessel.norm_floorForm_heads_le.md) | theorem | 698–710 | — | — | ⬜ | *not described yet* |
| 25 | [`IsCutBessel.integrable_and_integral_wave_mul_floorForm_succ`](25-IsCutBessel.integrable_and_integral_wave_mul_floorForm_succ.md) | lemma | 713–727 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_hasLocalBounds_of_isCutBessel`](26-exists_hasLocalBounds_of_isCutBessel.md) | lemma | 730–801 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/Basic.lean`](../../../../Lib/Cohomology/Etale/Basic.lean/README.md) · [`src/New/Spanning/Frames/RealShells.lean`](../RealShells.lean/README.md)

**Used by files:** [`src/New/Spanning/Bessel/FillingData.lean`](../../Bessel/FillingData.lean/README.md)
<!-- /frag:index -->
