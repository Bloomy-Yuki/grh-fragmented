<!-- frag:readme file src/New/Derivatives/Sharpness/Cases.lean -->
# `src/New/Derivatives/Sharpness/Cases.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 744 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [Cases.lean](../../../../../../src/New/Derivatives/Sharpness/Cases.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`isIntegralAbove_of_isIntegral_mul`](02-isIntegralAbove_of_isIntegral_mul.md) | lemma | 57–66 | — | — | ⬜ | *not described yet* |
| 3 | [`CMLattice.thetaProd_smul`](03-CMLattice.thetaProd_smul.md) | lemma | 69–78 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `Parameters.resolutionForms`, `resolutionVectors`, `taylorScale`](04-Parameters.resolutionForms-and-2-more.md) | definitions | 81–104 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `piMBar_mul_conj`, `coe_piMBar_ne_zero`, `norm_conj_piMBar_mul_jetScale_sq`, `phi_resolutionVectors`](05-piMBar_mul_conj-and-3-more.md) | theorems | 107–131 | — | — | ⬜ | *not described yet* |
| 6 | [`isResolution_resolutionVectors`](06-isResolution_resolutionVectors.md) | lemma | 134–152 | — | — | ⬜ | *not described yet* |
| 7 | [`resolutionForms_eq_smul`](07-resolutionForms_eq_smul.md) | lemma | 155–165 | — | — | ⬜ | *not described yet* |
| 8 | [`not_dvd_q₁_mul_M`](08-not_dvd_q1_mul_M.md) | lemma | 168–177 | — | — | ⬜ | *not described yet* |
| 9 | [`isIntegralAbove_resolutionVectors`](09-isIntegralAbove_resolutionVectors.md) | lemma | 180–207 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_taylorScale_eq_one_of_not_dvd`](10-norm_taylorScale_eq_one_of_not_dvd.md) | lemma | 210–228 | — | — | ⬜ | *not described yet* |
| 11 | [`norm_taylorScale`](11-norm_taylorScale.md) | lemma | 231–235 | — | — | ⬜ | *not described yet* |
| 12 | [`leastValLE_six_zero_of_inert`](12-leastValLE_six_zero_of_inert.md) | lemma | 238–257 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_hasNormalForm_resolutionForms`](13-exists_hasNormalForm_resolutionForms.md) | lemma | 260–289 | — | — | ⬜ | *not described yet* |
| 14 | [`norm_resolutionForms_le_one`](14-norm_resolutionForms_le_one.md) | lemma | 292–304 | — | — | ⬜ | *not described yet* |
| 15 | [`IsNearWeights`](15-IsNearWeights.md) | structure | 307–330 | — | — | ⬜ | *not described yet* |
| 16 | [`le_two_mul_b`](16-le_two_mul_b.md) | lemma | 333–337 | — | — | ⬜ | *not described yet* |
| 17 | [`div_le_lossFactorCount`](17-div_le_lossFactorCount.md) | lemma | 340–352 | — | — | ⬜ | *not described yet* |
| 18 | [`posPart_le_localPrimeSum`](18-posPart_le_localPrimeSum.md) | lemma | 355–370 | — | — | ⬜ | *not described yet* |
| 19 | [`padicValNat_factorial_sub_min_le`](19-padicValNat_factorial_sub_min_le.md) | lemma | 373–403 | — | — | ⬜ | *not described yet* |
| 20 | [`sum_padicValNat_factorial_le_add`](20-sum_padicValNat_factorial_le_add.md) | lemma | 406–423 | — | — | ⬜ | *not described yet* |
| 21 | [`gammaPrime_mul_degree_sub_le_localPrimeSumTotal_add`](21-gammaPrime_mul_degree_sub_le_localPrimeSumTotal_add.md) | lemma | 426–471 | — | — | ⬜ | *not described yet* |
| 22 | [`isCouplingFamily_of_isNearPair`](22-isCouplingFamily_of_isNearPair.md) | lemma | 474–492 | — | — | ⬜ | *not described yet* |
| 23 | [`powerDegree_add_partnerDegree_le_of_isNearPair`](23-powerDegree_add_partnerDegree_le_of_isNearPair.md) | lemma | 495–533 | — | — | ⬜ | *not described yet* |
| 24 | [`partner_bijective`](24-partner_bijective.md) | lemma | 536–538 | — | — | ⬜ | *not described yet* |
| 25 | [`powerDegree_add_partnerDegree_le_of_k_lt`](25-powerDegree_add_partnerDegree_le_of_k_lt.md) | lemma | 541–563 | — | — | ⬜ | *not described yet* |
| 26 | [`leastValLE_twelve_of_split`](26-leastValLE_twelve_of_split.md) | lemma | 566–583 | — | — | ⬜ | *not described yet* |
| 27 | [`leastValLE_twelve_of_lt`](27-leastValLE_twelve_of_lt.md) | lemma | 586–625 | — | — | ⬜ | *not described yet* |
| 28 | [`_root_.New.chiK_eq_neg_one_of_ne`](28-_root_.New.chiK_eq_neg_one_of_ne.md) | lemma | 628–631 | — | — | ⬜ | *not described yet* |
| 29 | [`leastValLE_six_of_isNearPair`](29-leastValLE_six_of_isNearPair.md) | lemma | 634–662 | — | — | ⬜ | *not described yet* |
| 30 | [`leastValLE_twelve_localPrimeSumTotal_of_le`](30-leastValLE_twelve_localPrimeSumTotal_of_le.md) | lemma | 665–719 | — | — | ⬜ | *not described yet* |
| 31 | [`leastValLE_twelve`](31-leastValLE_twelve.md) | lemma | 722–744 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Derivatives/Sharpness/Couplings.lean`](../Couplings.lean/README.md) · [`src/New/Derivatives/Sharpness/NearPairs.lean`](../NearPairs.lean/README.md) · [`src/New/Derivatives/Vacuum/Scale.lean`](../../Vacuum/Scale.lean/README.md)

**Used by files:** [`src/New/Derivatives/Sharpness/BoundAttained.lean`](../BoundAttained.lean/README.md)
<!-- /frag:index -->
