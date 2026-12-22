<!-- frag:readme file src/Lib/DiscreteSeries/Character/OpenOrbitIntegral.lean -->
# `src/Lib/DiscreteSeries/Character/OpenOrbitIntegral.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 668 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [OpenOrbitIntegral.lean](../../../../../../src/Lib/DiscreteSeries/Character/OpenOrbitIntegral.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [`twoPowDiagConj`](02-twoPowDiagConj.md) | abbrev | 64–68 | — | — | ⬜ | *not described yet* |
| 3 | [`posSemidef_twoPowDiagConj`](03-posSemidef_twoPowDiagConj.md) | lemma | 71–73 | — | — | ⬜ | *not described yet* |
| 4 | [`norm_principalMinor_twoPowDiagConj_mono`](04-norm_principalMinor_twoPowDiagConj_mono.md) | lemma | 76–83 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `det_twoPowDiagConj`, `inv_twoPowDiagConj`, `det_twoPowDiagConj_ne_zero`](05-det_twoPowDiagConj-and-2-more.md) | theorems | 86–99 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_principalMinor_mul_gain_le`](06-norm_principalMinor_mul_gain_le.md) | lemma | 102–159 | — | — | ⬜ | *not described yet* |
| 7 | [`le_norm_weightMinors_twoPowDiagConj`](07-le_norm_weightMinors_twoPowDiagConj.md) | lemma | 162–199 | — | — | ⬜ | *not described yet* |
| 8 | [`offOrbitIntegral`](08-offOrbitIntegral.md) | def | 202–223 | — | — | ⬜ | *not described yet* |
| 9 | [`isKDominant_neg_compactForm_lowestKType`](09-isKDominant_neg_compactForm_lowestKType.md) | lemma | 226–232 | — | — | ⬜ | *not described yet* |
| 10 | [`sign_mul_orbital_eq_integral_weightMinors_div`](10-sign_mul_orbital_eq_integral_weightMinors_div.md) | lemma | 235–288 | — | — | ⬜ | *not described yet* |
| 11 | [`integral_weightMinors_inv_mul_mul_weightMinors`](11-integral_weightMinors_inv_mul_mul_weightMinors.md) | lemma | 291–309 | — | — | ⬜ | *not described yet* |
| 12 | [`kTypeNormSq_mul_kTypeChar_eq_integral`](12-kTypeNormSq_mul_kTypeChar_eq_integral.md) | lemma | 312–369 | — | — | ⬜ | *not described yet* |
| 13 | [`weightMinors_conjTranspose_mul_mul_borel`](13-weightMinors_conjTranspose_mul_mul_borel.md) | lemma | 372–388 | — | — | ⬜ | *not described yet* |
| 14 | [`diagChar_div_diagChar_eq_twoRho`](14-diagChar_div_diagChar_eq_twoRho.md) | lemma | 391–400 | — | — | ⬜ | *not described yet* |
| 15 | [`orbital_eq_char_sub_offOrbitIntegral`](15-orbital_eq_char_sub_offOrbitIntegral.md) | lemma | 403–451 | — | — | ⬜ | *not described yet* |
| 16 | [`analyticAt_offOrbitIntegral`](16-analyticAt_offOrbitIntegral.md) | lemma | 454–465 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_mul_offOrbitIntegral_of_pos`](17-eq_mul_offOrbitIntegral_of_pos.md) | lemma | 468–516 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_entry_large_outside_orbit`](18-exists_entry_large_outside_orbit.md) | lemma | 519–544 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_norm_offOrbitIntegral_le`](19-exists_norm_offOrbitIntegral_le.md) | lemma | 547–598 | — | — | ⬜ | *not described yet* |
| 20 | [`coeff_eq_zero_of_low_level`](20-coeff_eq_zero_of_low_level.md) | lemma | 601–668 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Character/WeylCharacterFormula.lean`](../WeylCharacterFormula.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Character/FormalDegree.lean`](../FormalDegree.lean/README.md)
<!-- /frag:index -->
