<!-- frag:readme file src/New/Derivatives/Vacuum/ShortVectors.lean -->
# `src/New/Derivatives/Vacuum/ShortVectors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 883 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [ShortVectors.lean](../../../../../../src/New/Derivatives/Vacuum/ShortVectors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `finiteImage_add_mem`, `finiteImage_mul_mem`, `sum_mul_conj_eq_ofReal_iff`, `IsTightFrame.sumElim`](02-finiteImage_add_mem-and-3-more.md) | theorems | 53–82 | — | — | ⬜ | *not described yet* |
| 3 | [`IsTightFrame.join_family`](03-IsTightFrame.join_family.md) | lemma | 85–93 | — | — | ⬜ | *not described yet* |
| 4 | [`IsTightFrame.replace_pairs`](04-IsTightFrame.replace_pairs.md) | lemma | 96–137 | — | — | ⬜ | *not described yet* |
| 5 | [`QuadField.exists_algebraMap_eq_of_star_eq`](05-QuadField.exists_algebraMap_eq_of_star_eq.md) | lemma | 140–156 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_eq_intCast_of_mem_quadInt_of_conj_eq`](06-exists_eq_intCast_of_mem_quadInt_of_conj_eq.md) | lemma | 159–174 | — | — | ⬜ | *not described yet* |
| 7 | [`finiteImage_mem_iff`](07-finiteImage_mem_iff.md) | lemma | 177–190 | — | — | ⬜ | *not described yet* |
| 8 | [`valuation_galOfPlace`](08-valuation_galOfPlace.md) | lemma | 193–201 | — | — | ⬜ | *not described yet* |
| 9 | [`finiteImage_galOfPlace_mem`](09-finiteImage_galOfPlace_mem.md) | lemma | 204–223 | — | — | ⬜ | *not described yet* |
| 10 | [`phi_betaKInE`](10-phi_betaKInE.md) | lemma | 226–228 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_natCast_eq_sum_norm_sq`](11-exists_natCast_eq_sum_norm_sq.md) | lemma | 231–246 | — | — | ⬜ | *not described yet* |
| 12 | [`orbit`](12-orbit.md) | def | 249–252 | — | — | ⬜ | *not described yet* |
| 13 | [`isTightFrame_orbit`](13-isTightFrame_orbit.md) | lemma | 255–281 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `ceilLogQ₁`, `cyclotomicQuotient`, `dualVector`](14-ceilLogQ1-and-2-more.md) | definitions | 284–300 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `X_sub_C_mul_cyclotomicQuotient`, `natDegree_cyclotomicQuotient`, `monic_cyclotomicQuotient`](15-X_sub_C_mul_cyclotomicQuotient-and-2-more.md) | theorems | 303–317 | — | — | ⬜ | *not described yet* |
| 16 | [`trace_coeff_cyclotomicQuotient_div_mul_pow`](16-trace_coeff_cyclotomicQuotient_div_mul_pow.md) | lemma | 320–347 | — | — | ⬜ | *not described yet* |
| 17 | [`sum_dualVector_mul_conj`](17-sum_dualVector_mul_conj.md) | lemma | 350–378 | — | — | ⬜ | *not described yet* |
| 18 | [`sum_mul_conj_dualVector`](18-sum_mul_conj_dualVector.md) | lemma | 381–387 | — | — | ⬜ | *not described yet* |
| 19 | [`q₁_dvd_pow_ceilLogQ₁`](19-q1_dvd_pow_ceilLogQ1.md) | lemma | 390–403 | — | — | ⬜ | *not described yet* |
| 20 | [`finiteImage_dualVector_mem`](20-finiteImage_dualVector_mem.md) | lemma | 406–435 | — | — | ⬜ | *not described yet* |
| 21 | [`isCoprime_of_pow_add_conj_pow_eq`](21-isCoprime_of_pow_add_conj_pow_eq.md) | lemma | 438–467 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `exists_pow_add_conj_pow_eq_intCast`, `one_lt_q₁`](22-exists_pow_add_conj_pow_eq_intCast-and-1-more.md) | theorems | 470–477 | — | — | ⬜ | *not described yet* |
| 23 | [`dualResolutionFactor`](23-dualResolutionFactor.md) | def | 480–486 | — | — | ⬜ | *not described yet* |
| 24 | [`isTightFrame_sumElim_inv_pow_orbit`](24-isTightFrame_sumElim_inv_pow_orbit.md) | lemma | 489–502 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_isTightFrame_factor_eq_add`](25-exists_isTightFrame_factor_eq_add.md) | lemma | 505–544 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_isTightFrame_coprime`](26-exists_isTightFrame_coprime.md) | lemma | 547–574 | — | — | ⬜ | *not described yet* |
| 27 | [`norm_map_zeta_mul_dualVector`](27-norm_map_zeta_mul_dualVector.md) | lemma | 577–594 | — | — | ⬜ | *not described yet* |
| 28 | [`HasUnitLinearForm`](28-HasUnitLinearForm.md) | def | 597–602 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_hasUnitLinearForm`](29-exists_hasUnitLinearForm.md) | lemma | 605–632 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_isTightFrame_of_coprime`](30-exists_isTightFrame_of_coprime.md) | lemma | 635–656 | — | — | ⬜ | *not described yet* |
| 31 | [`norm_coeff_cyclotomic_le`](31-norm_coeff_cyclotomic_le.md) | lemma | 659–678 | — | — | ⬜ | *not described yet* |
| 32 | [`norm_phi_coeff_cyclotomicQuotient_le`](32-norm_phi_coeff_cyclotomicQuotient_le.md) | lemma | 681–702 | — | — | ⬜ | *not described yet* |
| 33 | [`norm_quadGen_le`](33-norm_quadGen_le.md) | lemma | 705–715 | — | — | ⬜ | *not described yet* |
| 34 | [`norm_phi_dualVector_le`](34-norm_phi_dualVector_le.md) | lemma | 718–733 | — | — | ⬜ | *not described yet* |
| 35 | [`ceilLogQ₁_le`](35-ceilLogQ1_le.md) | lemma | 736–751 | — | — | ⬜ | *not described yet* |
| 36 | [`one_le_norm_phi_relDifferentGen`](36-one_le_norm_phi_relDifferentGen.md) | lemma | 754–769 | — | — | ⬜ | *not described yet* |
| 37 | [`hasLogUpper_pow_ceilLogQ₁`](37-hasLogUpper_pow_ceilLogQ1.md) | lemma | 772–786 | — | — | ⬜ | *not described yet* |
| 38 | [`le_b_of_eq_dualResolutionFactor`](38-le_b_of_eq_dualResolutionFactor.md) | lemma | 789–816 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_short_isTightFrame_coprime`](39-exists_short_isTightFrame_coprime.md) | theorem | 819–850 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_isTightFrame`](40-exists_isTightFrame.md) | theorem | 853–883 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Derivatives/Field/ChosenPlaces.lean`](../../Field/ChosenPlaces.lean/README.md)

**Used by files:** [`src/New/Derivatives/Vacuum/StandardDataProducts.lean`](../StandardDataProducts.lean/README.md) · [`src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean`](../../../UpperBound/Kernels/JetConjugatesAndBounds.lean/README.md)
<!-- /frag:index -->
