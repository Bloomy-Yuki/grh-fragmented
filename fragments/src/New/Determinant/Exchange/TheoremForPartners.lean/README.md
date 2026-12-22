<!-- frag:readme file src/New/Determinant/Exchange/TheoremForPartners.lean -->
# `src/New/Determinant/Exchange/TheoremForPartners.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1157 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [TheoremForPartners.lean](../../../../../../src/New/Determinant/Exchange/TheoremForPartners.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–83 | — | — | ⬜ | *not described yet* |
| 2 | [`adjointCoords`](02-adjointCoords.md) | abbrev | 86–91 | — | — | ⬜ | *not described yet* |
| 3 | [`adjointCoords_finEquiv_apply`](03-adjointCoords_finEquiv_apply.md) | lemma | 94–98 | — | — | ⬜ | *not described yet* |
| 4 | [`adjointDatum`](04-adjointDatum.md) | def | 101–103 | — | — | ⬜ | *not described yet* |
| 5 | [`IsSchwartzVector.adjointDatum`](05-IsSchwartzVector.adjointDatum.md) | lemma | 106–130 | — | — | ⬜ | *not described yet* |
| 6 | [`neg_mem_flipSpace_Gamma_iff`](06-neg_mem_flipSpace_Gamma_iff.md) | lemma | 133–138 | — | — | ⬜ | *not described yet* |
| 7 | [`_root_.New.AreMatched.right_eq_pow_mul_apply_smul`](07-_root_.New.AreMatched.right_eq_pow_mul_apply_smul.md) | lemma | 141–149 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_localDatum_adjointDatum_eq_smul`](08-exists_localDatum_adjointDatum_eq_smul.md) | lemma | 152–201 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_mul_thetaSmall_adjointDatum_eq_mul_integral`](09-exists_mul_thetaSmall_adjointDatum_eq_mul_integral.md) | lemma | 204–245 | — | — | ⬜ | *not described yet* |
| 10 | [`thetaLarge_eq_smul_of_areMatched`](10-thetaLarge_eq_smul_of_areMatched.md) | lemma | 248–287 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_rowColExchangeIdentity_of_even_rank`](11-exists_rowColExchangeIdentity_of_even_rank.md) | lemma | 290–324 | — | — | ⬜ | *not described yet* |
| 12 | [`exchange_of_matches`](12-exchange_of_matches.md) | lemma | 327–384 | — | — | ⬜ | *not described yet* |
| 13 | [`integral_thetaOnRealData_eq_zero`](13-integral_thetaOnRealData_eq_zero.md) | lemma | 387–496 | — | — | ⬜ | *not described yet* |
| 14 | [`isSchwartzVector_realPairWeil`](14-isSchwartzVector_realPairWeil.md) | lemma | 499–509 | — | — | ⬜ | *not described yet* |
| 15 | [`thetaLargeVanishes_of_equalRankThetaRatio_eq_zero`](15-thetaLargeVanishes_of_equalRankThetaRatio_eq_zero.md) | lemma | 512–559 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_equalRankThetaRatio_ne_zero`](16-exists_equalRankThetaRatio_ne_zero.md) | lemma | 562–589 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_mul_of_integral_pairTheta`](17-eq_mul_of_integral_pairTheta.md) | lemma | 592–616 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_thetaLarge_eq_mul_quotMeasure`](18-exists_thetaLarge_eq_mul_quotMeasure.md) | lemma | 619–660 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_quotMeasure_mul_eq_mul_integral_pairTheta`](19-exists_quotMeasure_mul_eq_mul_integral_pairTheta.md) | lemma | 663–710 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_equalRankThetaRatio_sq_eq`](20-exists_equalRankThetaRatio_sq_eq.md) | lemma | 713–748 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_equalRankThetaRatio_const_ne_zero`](21-exists_equalRankThetaRatio_const_ne_zero.md) | lemma | 751–771 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_equalRankThetaRatio_add_plane`](22-exists_equalRankThetaRatio_add_plane.md) | lemma | 774–822 | — | — | ⬜ | *not described yet* |
| 23 | [`equalRankThetaRatio_eq_of_signs_eq`](23-equalRankThetaRatio_eq_of_signs_eq.md) | lemma | 825–842 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_equalRankThetaRatio_eq_const`](24-exists_equalRankThetaRatio_eq_const.md) | lemma | 845–885 | — | — | ⬜ | *not described yet* |
| 25 | [`spaceChar_mul_spaceChar_eq_iff`](25-spaceChar_mul_spaceChar_eq_iff.md) | lemma | 888–912 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_areMatched_modDatum_eq`](26-exists_areMatched_modDatum_eq.md) | lemma | 915–1006 | — | — | ⬜ | *not described yet* |
| 27 | [`exchange_theorem`](27-exchange_theorem.md) | lemma | 1009–1085 | — | — | ⬜ | *not described yet* |
| 28 | [`exchange_identity`](28-exchange_identity.md) | theorem | 1088–1157 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/Flip.lean`](../../../../Lib/Weil/DualPair/Flip.lean/README.md) · [`src/New/Determinant/Exchange/RealVectors.lean`](../RealVectors.lean/README.md) · [`src/New/Determinant/Exchange/VanishingDescends.lean`](../VanishingDescends.lean/README.md)

**Used by files:** [`src/New/Determinant/Exchange/ExplicitMatching.lean`](../ExplicitMatching.lean/README.md) · [`src/New/Determinant/Exchange/OneSquare.lean`](../OneSquare.lean/README.md)
<!-- /frag:index -->
