<!-- frag:readme file src/New/OneLift/ComparisonOperator/ExchangeData.lean -->
# `src/New/OneLift/ComparisonOperator/ExchangeData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 902 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [ExchangeData.lean](../../../../../../src/New/OneLift/ComparisonOperator/ExchangeData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Rows.span_piM`](02-New.Rows.span_piM.md) | lemma | 78–96 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `stackedDet`, `unitModulus`](03-stackedDet-and-1-more.md) | definitions | 99–119 | — | — | ⬜ | *not described yet* |
| 4 | [`carrierForm`](04-carrierForm.md) | def | 122–133 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `carrierCoeff`, `untwistedModulus`](05-carrierCoeff-and-1-more.md) | definitions | 136–166 | — | — | ⬜ | *not described yet* |
| 6 | [`ideal_untwistedModulus_eq_span`](06-ideal_untwistedModulus_eq_span.md) | lemma | 169–172 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `instance : NeZero D.m`, `CarrierIndex`, `FlatIndex`, `SecondFactorIndex`, `SecondFactorClasses`, `rowIndexOfNumber`, `RowChoice`, `shortRows`, `twistedChiMPow`](07-instance-NeZero-D.m-and-8-more.md) | definitions | 175–225 | — | — | ⬜ | *not described yet* |
| 8 | [`twistedChiMPow_hasWeight`](08-twistedChiMPow_hasWeight.md) | lemma | 228–232 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `PadIndex`, `FirstFactorIndex`, `padSigns`, `negIndex`, `posRowIndex`, `untwistedDescentPair`, `DetIndex`, `paddedMinorProd`, `firstFactorCharExp`, `carrierChar`](09-PadIndex-and-9-more.md) | definitions | 235–302 | — | — | ⬜ | *not described yet* |
| 10 | [`carrierChar_hasWeight`](10-carrierChar_hasWeight.md) | lemma | 305–318 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `firstFactorChar`, `ChoiceIndex`](11-firstFactorChar-and-1-more.md) | definitions | 321–329 | — | — | ⬜ | *not described yet* |
| 12 | [`choiceFn`](12-choiceFn.md) | def | 332–355 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Data.card_detIndex_add_firstFactorCharExp`](13-New.Data.card_detIndex_add_firstFactorCharExp.md) | lemma | 358–387 | — | — | ⬜ | *not described yet* |
| 14 | [`nStar`](14-nStar.md) | abbrev | 390–407 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `two_mul_r_le_b`, `mul_nStar_add_t_le_halfGap`, `nStar_pos`, `_root_.New.staircaseWeight_of_eq_one`, `_root_.New.staircaseWeight_of_eq_neg_one`](15-two_mul_r_le_b-and-4-more.md) | theorems | 410–439 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `orderW`, `conjHolomorphicWeight`, `kernelWeight`](16-orderW-and-2-more.md) | definitions | 442–465 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `kernelWeight_of_eq_one`, `kernelWeight_of_eq_neg_one`, `six_mul_r_le_n`, `hundred_mul_m_add_nine_lt_k`, `t_eq_five_mul_r`, `card_firstFactorIndex`](17-kernelWeight_of_eq_one-and-5-more.md) | theorems | 468–502 | — | — | ⬜ | *not described yet* |
| 18 | [`two_mul_card_detIndex_add_le`](18-two_mul_card_detIndex_add_le.md) | lemma | 505–515 | — | — | ⬜ | *not described yet* |
| 19 | [`conjHolomorphicWeight_eq_add_kernelWeight`](19-conjHolomorphicWeight_eq_add_kernelWeight.md) | lemma | 518–569 | — | — | ⬜ | *not described yet* |
| 20 | [`conjHolomorphicWeight_of_eq_one`](20-conjHolomorphicWeight_of_eq_one.md) | lemma | 572–583 | — | — | ⬜ | *not described yet* |
| 21 | [`conjHolomorphicWeight_of_eq_neg_one`](21-conjHolomorphicWeight_of_eq_neg_one.md) | lemma | 586–593 | — | — | ⬜ | *not described yet* |
| 22 | [`mul_nStar_le_sum_colsMinus`](22-mul_nStar_le_sum_colsMinus.md) | lemma | 596–606 | — | — | ⬜ | *not described yet* |
| 23 | [`abs_conjHolomorphicWeight_le`](23-abs_conjHolomorphicWeight_le.md) | lemma | 609–621 | — | — | ⬜ | *not described yet* |
| 24 | [`isKDominant_kernelWeight`](24-isKDominant_kernelWeight.md) | lemma | 624–638 | — | — | ⬜ | *not described yet* |
| 25 | [`isKDominant_conjHolomorphicWeight`](25-isKDominant_conjHolomorphicWeight.md) | lemma | 641–662 | — | — | ⬜ | *not described yet* |
| 26 | [`hasHolGap_kernelWeight`](26-hasHolGap_kernelWeight.md) | lemma | 665–673 | — | — | ⬜ | *not described yet* |
| 27 | [`hasHolGap_conjHolomorphicWeight`](27-hasHolGap_conjHolomorphicWeight.md) | lemma | 676–690 | — | — | ⬜ | *not described yet* |
| 28 | [`isPosFirstOrder_orderW`](28-isPosFirstOrder_orderW.md) | lemma | 693–699 | — | — | ⬜ | *not described yet* |
| 29 | [`paramW_lt_of_orderW_lt`](29-paramW_lt_of_orderW_lt.md) | lemma | 702–712 | — | — | ⬜ | *not described yet* |
| 30 | [`fact_piM_pow_ne_zero`](30-fact_piM_pow_ne_zero.md) | instance | 715–727 | — | — | ⬜ | *not described yet* |
| 31 | [`places_twistModulus`](31-places_twistModulus.md) | lemma | 730–735 | — | — | ⬜ | *not described yet* |
| 32 | [`isTameFor_of_hasWeight`](32-isTameFor_of_hasWeight.md) | lemma | 738–758 | — | — | ⬜ | *not described yet* |
| 33 | [`isTameFor_twistedChiMPow`](33-isTameFor_twistedChiMPow.md) | lemma | 761–778 | — | — | ⬜ | *not described yet* |
| 34 | [`New.toPoly_coeff_nablaBasis`](34-New.toPoly_coeff_nablaBasis.md) | lemma | 781–814 | — | — | ⬜ | *not described yet* |
| 35 | [`New.schur_mulVec_coeff_nablaBasis`](35-New.schur_mulVec_coeff_nablaBasis.md) | lemma | 817–836 | — | — | ⬜ | *not described yet* |
| 36 | [`New.Rows.exists_int_weylRep_invariant_fockPoly_eq_smul_monomial`](36-New.Rows.exists_int_weylRep_invariant_fockPoly_eq_smul_monom.md) | theorem | 839–902 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/HolomorphicData.lean`](../../../../Lib/Weil/DualPair/HolomorphicData.lean/README.md) · [`src/New/OneLift/HeckeValues/CharacterLift.lean`](../../HeckeValues/CharacterLift.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../../../UpperBound/Objects/Rows.lean/README.md)

**Used by files:** [`src/New/Congruences/GaloisRepresentations/RowsFromEigensystems.lean`](../../../Congruences/GaloisRepresentations/RowsFromEigensystems.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/PathData.lean`](../../../Determinant/AuxiliaryForms/PathData.lean/README.md) · [`src/New/Determinant/Chain/Moduli.lean`](../../../Determinant/Chain/Moduli.lean/README.md) · [`src/New/OneLift/ComparisonOperator/DeterminantProducts.lean`](../DeterminantProducts.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ThetaKernelEstimates.lean`](../ThetaKernelEstimates.lean/README.md) · [`src/New/UpperBound/Seesaw/LevelIdeles.lean`](../../../UpperBound/Seesaw/LevelIdeles.lean/README.md)
<!-- /frag:index -->
