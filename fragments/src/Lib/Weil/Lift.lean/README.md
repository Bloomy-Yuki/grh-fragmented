<!-- frag:readme file src/Lib/Weil/Lift.lean -->
# `src/Lib/Weil/Lift.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1036 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [Lift.lean](../../../../../src/Lib/Weil/Lift.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `New.staircaseWeight`, `New.staircaseBlock`](02-New.staircaseWeight-and-1-more.md) | definitions | 73–91 | — | — | ⬜ | *not described yet* |
| 3 | [`New.sum_sigma_filter_eq_sum_mul_sum_Ioo`](03-New.sum_sigma_filter_eq_sum_mul_sum_Ioo.md) | theorem | 94–105 | — | — | ⬜ | *not described yet* |
| 4 | [`New.exists_equiv_fin_eq_card_filter_lt`](04-New.exists_equiv_fin_eq_card_filter_lt.md) | theorem | 108–119 | — | — | ⬜ | *not described yet* |
| 5 | [`New.exists_equiv_decreasingPosition_smul`](05-New.exists_equiv_decreasingPosition_smul.md) | theorem | 122–129 | — | — | ⬜ | *not described yet* |
| 6 | [`New.sign_eq_of_ne_zero_of_lt`](06-New.sign_eq_of_ne_zero_of_lt.md) | theorem | 132–142 | — | — | ⬜ | *not described yet* |
| 7 | [`New.isJointHighest_prod_det_pow_staircaseWeight`](07-New.isJointHighest_prod_det_pow_staircaseWeight.md) | theorem | 145–235 | — | — | ⬜ | *not described yet* |
| 8 | [`negIf`](08-negIf.md) | abbrev | 238–266 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `negIf_true`, `negIf_false`](09-negIf_true-and-1-more.md) | theorems | 269–272 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `ParamsCorrespond`, `jointHarmonicAt`, `jointHarmonic`](10-ParamsCorrespond-and-2-more.md) | definitions | 275–294 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `ParamsCorrespond.isMatch`, `ParamsCorrespond.symm`, `ParamsCorrespond.neg`, `isJointHarmonic_jointHarmonicAt`](11-ParamsCorrespond.isMatch-and-3-more.md) | theorems | 297–338 | — | — | ⬜ | *not described yet* |
| 12 | [`ParamsCorrespond.prod_eq_smul_jointHarmonic`](12-ParamsCorrespond.prod_eq_smul_jointHarmonic.md) | theorem | 341–357 | — | — | ⬜ | *not described yet* |
| 13 | [`ThetaKernel.HasRealPart`](13-ThetaKernel.HasRealPart.md) | def | 360–366 | — | — | ⬜ | *not described yet* |
| 14 | [`IsHalfEdge`](14-IsHalfEdge.md) | structure | 369–391 | — | — | ⬜ | *not described yet* |
| 15 | [`IsHalfEdge.lift_isForm_and_eq_realConv`](15-IsHalfEdge.lift_isForm_and_eq_realConv.md) | theorem | 394–412 | — | — | ⬜ | *not described yet* |
| 16 | [`IsEdge`](16-IsEdge.md) | structure | 415–419 | — | — | ⬜ | *not described yet* |
| 17 | [`integral_piTensor_eq_integratedRep`](17-integral_piTensor_eq_integratedRep.md) | theorem | 422–471 | — | — | ⬜ | *not described yet* |
| 18 | [`integral_typeKernel_smul_piTensor`](18-integral_typeKernel_smul_piTensor.md) | theorem | 474–496 | — | — | ⬜ | *not described yet* |
| 19 | [`isCuspKernel_typeKernel_neg_of_isJointHarmonic`](19-isCuspKernel_typeKernel_neg_of_isJointHarmonic.md) | theorem | 499–507 | — | — | ⬜ | *not described yet* |
| 20 | [`lift_piTensor_integratedRep`](20-lift_piTensor_integratedRep.md) | theorem | 510–568 | — | — | ⬜ | *not described yet* |
| 21 | [`integral_mul_lift_eq_lift_piTensor`](21-integral_mul_lift_eq_lift_piTensor.md) | theorem | 571–623 | — | — | ⬜ | *not described yet* |
| 22 | [`integral_fockInner_mul_typeKernel_ne_zero`](22-integral_fockInner_mul_typeKernel_ne_zero.md) | theorem | 626–655 | — | — | ⬜ | *not described yet* |
| 23 | [`isHalfEdge_of_oscillatorPair`](23-isHalfEdge_of_oscillatorPair.md) | theorem | 658–727 | — | — | ⬜ | *not described yet* |
| 24 | [`isEdge_of_isJointHarmonic`](24-isEdge_of_isJointHarmonic.md) | theorem | 730–770 | — | — | ⬜ | *not described yet* |
| 25 | [`ParamsCorrespond.isEdge_jointHarmonic`](25-ParamsCorrespond.isEdge_jointHarmonic.md) | theorem | 773–784 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `formLift`, `IsArrow`, `conjForm`](26-formLift-and-2-more.md) | definitions | 787–828 | — | — | ⬜ | *not described yet* |
| 27 | [`coe_conjForm`](27-coe_conjForm.md) | lemma | 831–834 | — | — | ⬜ | *not described yet* |
| 28 | [`IsEdge.isArrow`](28-IsEdge.isArrow.md) | lemma | 837–869 | — | — | ⬜ | *not described yet* |
| 29 | [`IsEdge.isForm_star_lift_swap`](29-IsEdge.isForm_star_lift_swap.md) | lemma | 872–891 | — | — | ⬜ | *not described yet* |
| 30 | [`IsEdge.exists_petersson_lift_eq_mul`](30-IsEdge.exists_petersson_lift_eq_mul.md) | lemma | 894–958 | — | — | ⬜ | *not described yet* |
| 31 | [`eq_formLift_of_coe_eq`](31-eq_formLift_of_coe_eq.md) | lemma | 961–974 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `coe_formLift`, `formRep_formLift`, `formRep_formLift_of_eq_smul`, `integral_mul_formLift_swap`](32-coe_formLift-and-3-more.md) | theorems | 977–1013 | — | — | ⬜ | *not described yet* |
| 33 | [`inner_formLift_adjoint`](33-inner_formLift_adjoint.md) | lemma | 1016–1036 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/Cuspidality.lean`](../../Adelic/AutomorphicForms/Cuspidality.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/BlockRule.lean`](../../DiscreteSeries/Theta/BlockRule.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/LocalCorrespondence.lean`](../../DiscreteSeries/Theta/LocalCorrespondence.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaLiftConvergence.lean`](../DualPair/ThetaLiftConvergence.lean/README.md)

**Used by files:** [`src/Lib/Weil/CompactLift/DefiniteThetaLift.lean`](../CompactLift/DefiniteThetaLift.lean/README.md) · [`src/Lib/Weil/Seesaw.lean`](../Seesaw.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeTransfer.lean`](../Unramified/HeckeTransfer.lean/README.md) · [`src/New/UpperBound/Objects/Parameters.lean`](../../../New/UpperBound/Objects/Parameters.lean/README.md)
<!-- /frag:index -->
