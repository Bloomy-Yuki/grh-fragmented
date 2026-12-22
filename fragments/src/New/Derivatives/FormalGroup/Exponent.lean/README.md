<!-- frag:readme file src/New/Derivatives/FormalGroup/Exponent.lean -->
# `src/New/Derivatives/FormalGroup/Exponent.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 807 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [Exponent.lean](../../../../../../src/New/Derivatives/FormalGroup/Exponent.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [`leastFlatDegree`](02-leastFlatDegree.md) | def | 53–55 | — | — | ⬜ | *not described yet* |
| 3 | [`leastFlatDegree_pos`](03-leastFlatDegree_pos.md) | lemma | 58–59 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_congruencePart_eq_smul_X_pow_add`](04-exists_congruencePart_eq_smul_X_pow_add.md) | lemma | 62–84 | — | — | ⬜ | *not described yet* |
| 5 | [`ne_zero_of_norm_eq_rpow`](05-ne_zero_of_norm_eq_rpow.md) | lemma | 87–91 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_seriesToCp_eq_and_C_dvd_sub`](06-exists_seriesToCp_eq_and_C_dvd_sub.md) | lemma | 94–107 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `chiK_eq_zero_of_ramified`, `ramified_or_inert`, `leastFlatDegree_lt`](07-chiK_eq_zero_of_ramified-and-2-more.md) | theorems | 110–136 | — | — | ⬜ | *not described yet* |
| 8 | [`add_one_modEq_leastFlatDegree`](08-add_one_modEq_leastFlatDegree.md) | lemma | 139–147 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_piPrime_mul_pow_leastFlatDegree_div`](09-norm_piPrime_mul_pow_leastFlatDegree_div.md) | lemma | 150–172 | — | — | ⬜ | *not described yet* |
| 10 | [`piPrime_sq_of_ramified`](10-piPrime_sq_of_ramified.md) | lemma | 175–177 | — | — | ⬜ | *not described yet* |
| 11 | [`norm_piPrime_pow_div_le`](11-norm_piPrime_pow_div_le.md) | lemma | 180–199 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `negLogThetaPart`, `exponentSeries`](12-negLogThetaPart-and-1-more.md) | definitions | 202–217 | — | — | ⬜ | *not described yet* |
| 13 | [`constantCoeff_negLogThetaPart`](13-constantCoeff_negLogThetaPart.md) | lemma | 220–222 | — | — | ⬜ | *not described yet* |
| 14 | [`expSubst_negLogThetaPart_sub_mem`](14-expSubst_negLogThetaPart_sub_mem.md) | lemma | 225–251 | — | — | ⬜ | *not described yet* |
| 15 | [`smul_exponentSeries`](15-smul_exponentSeries.md) | lemma | 254–258 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_rescale_theta_eq_mul_expSubst`](16-exists_rescale_theta_eq_mul_expSubst.md) | lemma | 261–278 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_congruencePart_eq_smul_formalParam_pow_add`](17-exists_congruencePart_eq_smul_formalParam_pow_add.md) | lemma | 281–301 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_smul_negLogThetaPart_sub_rescale_eq`](18-exists_smul_negLogThetaPart_sub_rescale_eq.md) | lemma | 304–337 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_smul_rescale_negLogThetaPart_sub_rescale_eq`](19-exists_smul_rescale_negLogThetaPart_sub_rescale_eq.md) | lemma | 340–374 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_functional_equation_exponentSeries`](20-exists_functional_equation_exponentSeries.md) | lemma | 377–419 | — | — | ⬜ | *not described yet* |
| 21 | [`coeff_exponentSeries_eq_zero_of_lt`](21-coeff_exponentSeries_eq_zero_of_lt.md) | lemma | 422–435 | — | — | ⬜ | *not described yet* |
| 22 | [`norm_coeff_exponentSeries_sub_le`](22-norm_coeff_exponentSeries_sub_le.md) | lemma | 438–450 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_seriesToCp_eq_exponentSeries_of_inert`](23-exists_seriesToCp_eq_exponentSeries_of_inert.md) | lemma | 453–477 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_seriesToCp_eq_exponentSeries_of_ramified`](24-exists_seriesToCp_eq_exponentSeries_of_ramified.md) | lemma | 480–529 | — | — | ⬜ | *not described yet* |
| 25 | [`reducePiPrime`](25-reducePiPrime.md) | abbrev | 532–538 | — | — | ⬜ | *not described yet* |
| 26 | [`reducePiPrime_eq_iff`](26-reducePiPrime_eq_iff.md) | lemma | 541–543 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `instance : Nontrivial (valRingCp p ⧸ Ideal.span {(piPrimeIn…`, `instance : CharP (valRingCp p ⧸ Ideal.span {(piPrimeInt d :…`](27-instance-Nontrivial-valRingCp-p-Ideal.span-piPrime-and-1-more.md) | definitions | 546–557 | — | — | ⬜ | *not described yet* |
| 28 | [`map_reducePiPrime_eq_iff`](28-map_reducePiPrime_eq_iff.md) | lemma | 560–562 | — | — | ⬜ | *not described yet* |
| 29 | [`map_reducePiPrime_eq_primePowerSeries`](29-map_reducePiPrime_eq_primePowerSeries.md) | lemma | 565–575 | — | — | ⬜ | *not described yet* |
| 30 | [`C_dvd_pow_sub_primePowerSeries_odd_mul_even`](30-C_dvd_pow_sub_primePowerSeries_odd_mul_even.md) | lemma | 578–591 | — | — | ⬜ | *not described yet* |
| 31 | [`C_dvd_sq_sub_primePowerSeries_univ_sq`](31-C_dvd_sq_sub_primePowerSeries_univ_sq.md) | lemma | 594–602 | — | — | ⬜ | *not described yet* |
| 32 | [`CMLattice.norm_coeff_exponentSeries_eq_one`](32-CMLattice.norm_coeff_exponentSeries_eq_one.md) | lemma | 605–638 | — | — | ⬜ | *not described yet* |
| 33 | [`isUnit_of_piPrimeInt_dvd_sub`](33-isUnit_of_piPrimeInt_dvd_sub.md) | lemma | 641–648 | — | — | ⬜ | *not described yet* |
| 34 | [`summable_smul_X_pow_mul_X_pow`](34-summable_smul_X_pow_mul_X_pow.md) | lemma | 651–665 | — | — | ⬜ | *not described yet* |
| 35 | [`CMLattice.exists_eq_exponentSeries_dvd_sub_tsum_of_inert`](35-CMLattice.exists_eq_exponentSeries_dvd_sub_tsum_of_inert.md) | lemma | 668–708 | — | — | ⬜ | *not described yet* |
| 36 | [`CMLattice.exists_exponentSeries_tsum_of_ramified`](36-CMLattice.exists_exponentSeries_tsum_of_ramified.md) | lemma | 711–747 | — | — | ⬜ | *not described yet* |
| 37 | [`CMLattice.exists_exponent_tsum`](37-CMLattice.exists_exponent_tsum.md) | theorem | 750–807 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/SeriesCongruences.lean`](../../../../Lib/General/Algebra/SeriesCongruences.lean/README.md) · [`src/New/Derivatives/FormalGroup/FrobeniusCongruence.lean`](../FrobeniusCongruence.lean/README.md)

**Used by files:** [`src/New/Derivatives/FormalGroup/ThetaProducts.lean`](../ThetaProducts.lean/README.md)
<!-- /frag:index -->
