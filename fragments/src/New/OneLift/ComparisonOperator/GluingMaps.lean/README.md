<!-- frag:readme file src/New/OneLift/ComparisonOperator/GluingMaps.lean -->
# `src/New/OneLift/ComparisonOperator/GluingMaps.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1191 · **Fragments:** 57 · **Reviewed:** 0/57 · **Source:** [GluingMaps.lean](../../../../../../src/New/OneLift/ComparisonOperator/GluingMaps.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `hookNumberMinus`, `SecondFactorFormValues`, `instance : NormedAddCommGroup (SecondFactorFormValues j)`, `instance : InnerProductSpace ℂ (SecondFactorFormValues j)`, `instance : Module.Finite ℂ (SecondFactorFormValues j)`, `_root_.New.Data.FormTuples`](02-hookNumberMinus-and-5-more.md) | definitions | 58–84 | — | — | ⬜ | *not described yet* |
| 3 | [`IsIntegralFormTuple`](03-IsIntegralFormTuple.md) | def | 87–93 | — | — | ⬜ | *not described yet* |
| 4 | [`formTupleNormSq`](04-formTupleNormSq.md) | def | 96–99 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `card_firstFactorIndex_le_two_mul_n`, `card_rowIndex_sum_fin_le_two_mul_n`](05-card_firstFactorIndex_le_two_mul_n-and-1-more.md) | theorems | 102–112 | — | — | ⬜ | *not described yet* |
| 6 | [`nonempty_carrierIndex_embedding_firstFactorIndex`](06-nonempty_carrierIndex_embedding_firstFactorIndex.md) | lemma | 115–123 | — | — | ⬜ | *not described yet* |
| 7 | [`hasColumnsBelow_of_eq_zero`](07-hasColumnsBelow_of_eq_zero.md) | lemma | 126–132 | — | — | ⬜ | *not described yet* |
| 8 | [`card_padIndex_sum_flatIndex_sum_secondFactorIndex`](08-card_padIndex_sum_flatIndex_sum_secondFactorIndex.md) | lemma | 135–143 | — | — | ⬜ | *not described yet* |
| 9 | [`hasColumnsBelow_colsPlus`](09-hasColumnsBelow_colsPlus.md) | lemma | 146–170 | — | — | ⬜ | *not described yet* |
| 10 | [`hasColumnsBelow_colsMinus`](10-hasColumnsBelow_colsMinus.md) | lemma | 173–187 | — | — | ⬜ | *not described yet* |
| 11 | [`splittingV`](11-splittingV.md) | def | 190–204 | — | — | ⬜ | *not described yet* |
| 12 | [`gluingLevel`](12-gluingLevel.md) | abbrev | 207–216 | — | — | ⬜ | *not described yet* |
| 13 | [`classAut_gluingLevel_eq_bot`](13-classAut_gluingLevel_eq_bot.md) | lemma | 219–226 | — | — | ⬜ | *not described yet* |
| 14 | [`glueLattice`](14-glueLattice.md) | def | 229–236 | — | — | ⬜ | *not described yet* |
| 15 | [`isGlued_splittingV_of_isGlued`](15-isGlued_splittingV_of_isGlued.md) | lemma | 239–246 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `isGlued_glueLattice`, `weilScalar_glueLattice`](16-isGlued_glueLattice-and-1-more.md) | theorems | 249–258 | — | — | ⬜ | *not described yet* |
| 17 | [`firstFactorScale`](17-firstFactorScale.md) | def | 261–266 | — | — | ⬜ | *not described yet* |
| 18 | [`firstFactorScale_ne_zero`](18-firstFactorScale_ne_zero.md) | lemma | 269–270 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `firstFactor`, `firstFactorPairing`](19-firstFactor-and-1-more.md) | definitions | 273–286 | — | — | ⬜ | *not described yet* |
| 20 | [`firstFactorPairing_eq_mul_thirdExchangeLeftSide`](20-firstFactorPairing_eq_mul_thirdExchangeLeftSide.md) | lemma | 289–302 | — | — | ⬜ | *not described yet* |
| 21 | [`mul_firstFactorPairing_mem_rapidFunctions`](21-mul_firstFactorPairing_mem_rapidFunctions.md) | lemma | 305–321 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_mul_firstFactorPairing_eq`](22-exists_mul_firstFactorPairing_eq.md) | lemma | 324–341 | — | — | ⬜ | *not described yet* |
| 23 | [`twistFactor`](23-twistFactor.md) | def | 344–345 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `exists_norm_twistFactor_sq_eq`, `twistFactor_mul_firstFactorPairing`, `isIntegralAndSmall_firstFactor`, `weylGauge_firstFactor_le_one`, `weylNormSq_firstFactor_le`](24-exists_norm_twistFactor_sq_eq-and-4-more.md) | theorems | 348–383 | — | — | ⬜ | *not described yet* |
| 25 | [`glue`](25-glue.md) | def | 386–403 | — | — | ⬜ | *not described yet* |
| 26 | [`inner_adjoint_glue`](26-inner_adjoint_glue.md) | lemma | 406–428 | — | — | ⬜ | *not described yet* |
| 27 | [`firstFactorChar_mul_upsilonU1_zpow`](27-firstFactorChar_mul_upsilonU1_zpow.md) | lemma | 431–444 | — | — | ⬜ | *not described yet* |
| 28 | [`goodForm_mul_liftMod_congruenceGroup`](28-goodForm_mul_liftMod_congruenceGroup.md) | lemma | 447–457 | — | — | ⬜ | *not described yet* |
| 29 | [`conj_normalizedDescent_glue`](29-conj_normalizedDescent_glue.md) | lemma | 460–504 | — | — | ⬜ | *not described yet* |
| 30 | [`inner_adjoint_glue_goodLift_eq_integral`](30-inner_adjoint_glue_goodLift_eq_integral.md) | lemma | 507–529 | — | — | ⬜ | *not described yet* |
| 31 | [`mul_mul_thetaKernelPairing_mem_rapidFunctions`](31-mul_mul_thetaKernelPairing_mem_rapidFunctions.md) | lemma | 532–542 | — | — | ⬜ | *not described yet* |
| 32 | [`inner_adjoint_glue_goodLift_eq_sum_integral`](32-inner_adjoint_glue_goodLift_eq_sum_integral.md) | lemma | 545–600 | — | — | ⬜ | *not described yet* |
| 33 | [`glue_mem_integralForms`](33-glue_mem_integralForms.md) | lemma | 603–628 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `colsMinus_le`, `card_secondFactorIndex_le`](34-colsMinus_le-and-1-more.md) | theorems | 631–642 | — | — | ⬜ | *not described yet* |
| 35 | [`sum_mul_colsMinus_le`](35-sum_mul_colsMinus_le.md) | lemma | 645–657 | — | — | ⬜ | *not described yet* |
| 36 | [`hookNumberMinus_le`](36-hookNumberMinus_le.md) | lemma | 660–671 | — | — | ⬜ | *not described yet* |
| 37 | [`card_columnFilling_colsMinus_le`](37-card_columnFilling_colsMinus_le.md) | lemma | 674–690 | — | — | ⬜ | *not described yet* |
| 38 | [`card_stdClasses_le_exp_of_le`](38-card_stdClasses_le_exp_of_le.md) | lemma | 693–701 | — | — | ⬜ | *not described yet* |
| 39 | [`principalLevel_le_gluingLevel`](39-principalLevel_le_gluingLevel.md) | lemma | 704–710 | — | — | ⬜ | *not described yet* |
| 40 | [`M_pow_denominatorExponent_sq_mul_le_exp`](40-M_pow_denominatorExponent_sq_mul_le_exp.md) | lemma | 713–772 | — | — | ⬜ | *not described yet* |
| 41 | [`weylNormSq_evalForm_productForm_le`](41-weylNormSq_evalForm_productForm_le.md) | lemma | 775–812 | — | — | ⬜ | *not described yet* |
| 42 | [`piM_sq_mem_placeAt_descentPair_one`](42-piM_sq_mem_placeAt_descentPair_one.md) | lemma | 815–822 | — | — | ⬜ | *not described yet* |
| 43 | [`normSqAt_glue_le`](43-normSqAt_glue_le.md) | lemma | 825–864 | — | — | ⬜ | *not described yet* |
| 44 | [`hyperplaneSum_apply_eq_zero`](44-hyperplaneSum_apply_eq_zero.md) | lemma | 867–900 | — | — | ⬜ | *not described yet* |
| 45 | [`normalizedDescent_eq_zero_of_mem_orthogonal`](45-normalizedDescent_eq_zero_of_mem_orthogonal.md) | lemma | 903–921 | — | — | ⬜ | *not described yet* |
| 46 | [`tamePart_twistPlace_ne_one`](46-tamePart_twistPlace_ne_one.md) | lemma | 924–928 | — | — | ⬜ | *not described yet* |
| 47 | [`stdClassSum_gramForm_eq_zero_of_mem_falseLiftsAt`](47-stdClassSum_gramForm_eq_zero_of_mem_falseLiftsAt.md) | theorem | 931–982 | — | — | ⬜ | *not described yet* |
| 48 | [`sum_slice_eq_zero_of_mem_falseLiftsAt`](48-sum_slice_eq_zero_of_mem_falseLiftsAt.md) | lemma | 985–1032 | — | — | ⬜ | *not described yet* |
| 49 | [`thetaKernelPairing_adjoint_glue_eq_zero`](49-thetaKernelPairing_adjoint_glue_eq_zero.md) | lemma | 1035–1081 | — | — | ⬜ | *not described yet* |
| 50 | [`glueFactor`](50-glueFactor.md) | def | 1084–1090 | — | — | ⬜ | *not described yet* |
| 51 | [`glueFactor_ne_zero`](51-glueFactor_ne_zero.md) | lemma | 1093–1094 | — | — | ⬜ | *not described yet* |
| 52 | [`twistFactor_mul_inner_adjoint_glue`](52-twistFactor_mul_inner_adjoint_glue.md) | lemma | 1097–1120 | — | — | ⬜ | *not described yet* |
| 53 | [`periodLift`](53-periodLift.md) | def | 1123–1127 | — | — | ⬜ | *not described yet* |
| 54 | [Short theorems: `inner_periodLift`, `twistFactor_smul_adjoint_glue_comp`](54-inner_periodLift-and-1-more.md) | theorems | 1130–1146 | — | — | ⬜ | *not described yet* |
| 55 | [`isOrthogonalToFalseLifts_glue_periodLift`](55-isOrthogonalToFalseLifts_glue_periodLift.md) | theorem | 1149–1159 | — | — | ⬜ | *not described yet* |
| 56 | [`periodLift_injective`](56-periodLift_injective.md) | theorem | 1162–1178 | — | — | ⬜ | *not described yet* |
| 57 | [`twistFactor_ne_zero`](57-twistFactor_ne_zero.md) | theorem | 1181–1191 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/Chain/NormOfChain.lean`](../../../Determinant/Chain/NormOfChain.lean/README.md) · [`src/New/OneLift/ComparisonOperator/GluedForms.lean`](../GluedForms.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ProductsSpan.lean`](../ProductsSpan.lean/README.md) · [`src/New/OneLift/FalseLifts/PeriodsOfFalseLifts.lean`](../../FalseLifts/PeriodsOfFalseLifts.lean/README.md) · [`src/New/Spanning/SecondMoment/SpanningTheorem.lean`](../../../Spanning/SecondMoment/SpanningTheorem.lean/README.md)

**Used by files:** [`src/New/OneLift/LiftVolumeHeight.lean`](../../LiftVolumeHeight.lean/README.md)
<!-- /frag:index -->
