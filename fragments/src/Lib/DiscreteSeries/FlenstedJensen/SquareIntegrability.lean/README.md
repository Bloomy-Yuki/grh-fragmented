<!-- frag:readme file src/Lib/DiscreteSeries/FlenstedJensen/SquareIntegrability.lean -->
# `src/Lib/DiscreteSeries/FlenstedJensen/SquareIntegrability.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1032 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [SquareIntegrability.lean](../../../../../../src/Lib/DiscreteSeries/FlenstedJensen/SquareIntegrability.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [`New.rightRegularL2`](02-New.rightRegularL2.md) | def | 64–72 | — | — | ⬜ | *not described yet* |
| 3 | [`New.isUnitaryRep_rightRegularL2`](03-New.isUnitaryRep_rightRegularL2.md) | theorem | 75–93 | — | — | ⬜ | *not described yet* |
| 4 | [`norm_det_blockDiagPart`](04-norm_det_blockDiagPart.md) | theorem | 96–131 | — | — | ⬜ | *not described yet* |
| 5 | [`U.principalMinor_sign_ne_zero`](05-U.principalMinor_sign_ne_zero.md) | theorem | 134–138 | — | — | ⬜ | *not described yet* |
| 6 | [`sq_le_norm_det_blockDiagPart`](06-sq_le_norm_det_blockDiagPart.md) | theorem | 141–183 | — | — | ⬜ | *not described yet* |
| 7 | [`weightMinors_pos`](07-weightMinors_pos.md) | theorem | 186–204 | — | — | ⬜ | *not described yet* |
| 8 | [`norm_principalMinor_blockDiagPart_le`](08-norm_principalMinor_blockDiagPart_le.md) | theorem | 207–229 | — | — | ⬜ | *not described yet* |
| 9 | [`norm_det_blockDiagPart_pow_le`](09-norm_det_blockDiagPart_pow_le.md) | theorem | 232–271 | — | — | ⬜ | *not described yet* |
| 10 | [`norm_dsCoeff_sq_mul_det_pow_le_one`](10-norm_dsCoeff_sq_mul_det_pow_le_one.md) | theorem | 274–312 | — | — | ⬜ | *not described yet* |
| 11 | [`DiscreteSeries.norm_dsCoeff_le_pow`](11-DiscreteSeries.norm_dsCoeff_le_pow.md) | theorem | 315–327 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `HCParam.DsModule`, `HCParam.dsAction`, `HCParam.dsGenerator`](12-HCParam.DsModule-and-2-more.md) | definitions | 330–361 | — | — | ⬜ | *not described yet* |
| 13 | [`dsCoeff_neg_mul_borel_inv`](13-dsCoeff_neg_mul_borel_inv.md) | theorem | 364–382 | — | — | ⬜ | *not described yet* |
| 14 | [`isKHighest_dsGenerator`](14-isKHighest_dsGenerator.md) | theorem | 385–412 | — | — | ⬜ | *not described yet* |
| 15 | [`DiscreteSeries.norm_dsCoeff_le_one`](15-DiscreteSeries.norm_dsCoeff_le_one.md) | theorem | 415–420 | — | — | ⬜ | *not described yet* |
| 16 | [`integral_mul_dsCoeff_translate`](16-integral_mul_dsCoeff_translate.md) | theorem | 423–454 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_smear_dsCoeffSmooth_eq`](17-exists_smear_dsCoeffSmooth_eq.md) | theorem | 457–515 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_decay_bound`](18-exists_decay_bound.md) | theorem | 518–539 | — | — | ⬜ | *not described yet* |
| 19 | [`_root_.New.integrable_two_div_norm_pow`](19-_root_.New.integrable_two_div_norm_pow.md) | theorem | 542–546 | — | — | ⬜ | *not described yet* |
| 20 | [`integrable_mul_norm_pow`](20-integrable_mul_norm_pow.md) | theorem | 549–564 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `integrable`, `memLp`, `_root_.New.formalDegree_pos`, `integrable_dsKernel_mul_norm_pow`](21-integrable-and-3-more.md) | theorems | 567–599 | — | — | ⬜ | *not described yet* |
| 22 | [`_root_.New.dsCoeff_schur_orthogonality`](22-_root_.New.dsCoeff_schur_orthogonality.md) | theorem | 602–622 | — | — | ⬜ | *not described yet* |
| 23 | [`toL2`](23-toL2.md) | def | 625–630 | — | — | ⬜ | *not described yet* |
| 24 | [`_root_.New.inner_toLp_rightRegularL2_toLp`](24-_root_.New.inner_toLp_rightRegularL2_toLp.md) | theorem | 633–639 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `inner_toL2_rightRegularL2`, `continuous_rightRegularL2_toL2_dsGenerator`](25-inner_toL2_rightRegularL2-and-1-more.md) | theorems | 642–655 | — | — | ⬜ | *not described yet* |
| 26 | [`inner_smear_rightRegularL2_toL2_dsGenerator`](26-inner_smear_rightRegularL2_toL2_dsGenerator.md) | theorem | 658–666 | — | — | ⬜ | *not described yet* |
| 27 | [`rightRegularL2_toL2_eq_smear`](27-rightRegularL2_toL2_eq_smear.md) | theorem | 669–690 | — | — | ⬜ | *not described yet* |
| 28 | [`isDerivedAction_toL2`](28-isDerivedAction_toL2.md) | theorem | 693–704 | — | — | ⬜ | *not described yet* |
| 29 | [`inner_toL2_dsGenerator_rightRegularL2`](29-inner_toL2_dsGenerator_rightRegularL2.md) | theorem | 707–722 | — | — | ⬜ | *not described yet* |
| 30 | [`isDerivedAction_toL2_and_inner_toL2`](30-isDerivedAction_toL2_and_inner_toL2.md) | theorem | 725–737 | — | — | ⬜ | *not described yet* |
| 31 | [`toL2_injective`](31-toL2_injective.md) | theorem | 740–745 | — | — | ⬜ | *not described yet* |
| 32 | [Short definitions: `instance : NormedAddCommGroup l.DsModule`, `instance : InnerProductSpace ℂ l.DsModule`](32-instance-NormedAddCommGroup-l.DsModule-and-1-more.md) | definitions | 748–759 | — | — | ⬜ | *not described yet* |
| 33 | [`norm_dsGenerator`](33-norm_dsGenerator.md) | theorem | 762–767 | — | — | ⬜ | *not described yet* |
| 34 | [`norm_apply_le_norm`](34-norm_apply_le_norm.md) | theorem | 770–781 | — | — | ⬜ | *not described yet* |
| 35 | [`isUnitaryCasimirGe`](35-isUnitaryCasimirGe.md) | theorem | 784–790 | — | — | ⬜ | *not described yet* |
| 36 | [`isUnitaryCasimirGe_dsAction`](36-isUnitaryCasimirGe_dsAction.md) | theorem | 793–811 | — | — | ⬜ | *not described yet* |
| 37 | [`norm_rightDeriv_dsCoeffSmooth_le`](37-norm_rightDeriv_dsCoeffSmooth_le.md) | theorem | 814–844 | — | — | ⬜ | *not described yet* |
| 38 | [`conjTranspose_mul_signMatrix_mul_curve`](38-conjTranspose_mul_signMatrix_mul_curve.md) | theorem | 847–864 | — | — | ⬜ | *not described yet* |
| 39 | [`norm_dsCoeff_sub_le`](39-norm_dsCoeff_sub_le.md) | theorem | 867–928 | — | — | ⬜ | *not described yet* |
| 40 | [`half_le_norm_dsCoeff`](40-half_le_norm_dsCoeff.md) | theorem | 931–943 | — | — | ⬜ | *not described yet* |
| 41 | [`measure_ball_le_integral_dsCoeff`](41-measure_ball_le_integral_dsCoeff.md) | theorem | 946–972 | — | — | ⬜ | *not described yet* |
| 42 | [`integrable_formalDegree_mul_two_div_norm_pow`](42-integrable_formalDegree_mul_two_div_norm_pow.md) | theorem | 975–980 | — | — | ⬜ | *not described yet* |
| 43 | [`integral_formalDegree_mul_two_div_norm_pow_le`](43-integral_formalDegree_mul_two_div_norm_pow_le.md) | theorem | 983–1016 | — | — | ⬜ | *not described yet* |
| 44 | [`integral_tail_le`](44-integral_tail_le.md) | theorem | 1019–1032 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/PsiKTypes.lean`](../PsiKTypes.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/HighestVectorsAndFiltration.lean`](../../Rigidity/HighestVectorsAndFiltration.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Holomorphic/ModelFunction.lean`](../../Holomorphic/ModelFunction.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/KernelFixes.lean`](../../Rigidity/KernelFixes.lean/README.md) · [`src/New/Appendix/DiscreteSeries/GaussianShape.lean`](../../../../New/Appendix/DiscreteSeries/GaussianShape.lean/README.md) · [`src/New/Appendix/DiscreteSeries/Localization.lean`](../../../../New/Appendix/DiscreteSeries/Localization.lean/README.md)
<!-- /frag:index -->
