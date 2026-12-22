<!-- frag:readme file src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean -->
# `src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 946 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [JetConjugatesAndBounds.lean](../../../../../../src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Parameters.IsJetConjugation`](02-New.Parameters.IsJetConjugation.md) | structure | 73–91 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Space.map_selfDualAddChar_of_isJetConjugate`](03-New.Space.map_selfDualAddChar_of_isJetConjugate.md) | lemma | 94–141 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Parameters.exists_isJetConjugation`](04-New.Parameters.exists_isJetConjugation.md) | theorem | 144–213 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Parameters.norm_multiplierRatio`](05-New.Parameters.norm_multiplierRatio.md) | lemma | 216–223 | — | — | ⬜ | *not described yet* |
| 6 | [`eq_zero_of_map_eq_zero`](06-eq_zero_of_map_eq_zero.md) | lemma | 226–238 | — | — | ⬜ | *not described yet* |
| 7 | [`map_apply_finVec`](07-map_apply_finVec.md) | lemma | 241–260 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_map_schrodingerOp`](08-exists_map_schrodingerOp.md) | theorem | 263–287 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Parameters.norm_vacuumFn_vecAtPoint_le`](09-New.Parameters.norm_vacuumFn_vecAtPoint_le.md) | lemma | 290–310 | — | — | ⬜ | *not described yet* |
| 10 | [`New.Parameters.exists_intCast_eq_norm_archCoords_sq`](10-New.Parameters.exists_intCast_eq_norm_archCoords_sq.md) | lemma | 313–353 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Parameters.one_le_norm_archCoords_sub`](11-New.Parameters.one_le_norm_archCoords_sub.md) | lemma | 356–377 | — | — | ⬜ | *not described yet* |
| 12 | [`New.exp_neg_pi_div_mul_sq_le`](12-New.exp_neg_pi_div_mul_sq_le.md) | lemma | 380–386 | — | — | ⬜ | *not described yet* |
| 13 | [`New.sqrt_mul_sq_add_le_of_le`](13-New.sqrt_mul_sq_add_le_of_le.md) | lemma | 389–400 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Parameters.norm_omega_vac_le`](14-New.Parameters.norm_omega_vac_le.md) | lemma | 403–457 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_map_intVacuum_le`](15-norm_map_intVacuum_le.md) | theorem | 460–518 | — | — | ⬜ | *not described yet* |
| 16 | [`FitsRanks.sum_diagramWeight_eq_boxes`](16-FitsRanks.sum_diagramWeight_eq_boxes.md) | lemma | 521–552 | — | — | ⬜ | *not described yet* |
| 17 | [`HasConjugateGrowth`](17-HasConjugateGrowth.md) | def | 555–565 | — | — | ⬜ | *not described yet* |
| 18 | [`integral_exp_neg_inv_mul_normalizedVolume`](18-integral_exp_neg_inv_mul_normalizedVolume.md) | lemma | 568–575 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_integral_normalizedVolume_le`](19-norm_integral_normalizedVolume_le.md) | lemma | 578–588 | — | — | ⬜ | *not described yet* |
| 20 | [`norm_realVac`](20-norm_realVac.md) | lemma | 591–595 | — | — | ⬜ | *not described yet* |
| 21 | [`Parameters.jet_jetSeries_mul`](21-Parameters.jet_jetSeries_mul.md) | lemma | 598–609 | — | — | ⬜ | *not described yet* |
| 22 | [`Parameters.map_jet_eq_integral`](22-Parameters.map_jet_eq_integral.md) | lemma | 612–641 | — | — | ⬜ | *not described yet* |
| 23 | [`Parameters.norm_jet_translate_le`](23-Parameters.norm_jet_translate_le.md) | lemma | 644–697 | — | — | ⬜ | *not described yet* |
| 24 | [`Parameters.IsVacuumCombination`](24-Parameters.IsVacuumCombination.md) | def | 700–707 | — | — | ⬜ | *not described yet* |
| 25 | [`Parameters.isVacuumCombination_of_isAdmissibleCombination`](25-Parameters.isVacuumCombination_of_isAdmissibleCombination.md) | lemma | 710–721 | — | — | ⬜ | *not described yet* |
| 26 | [`Parameters.isVacuumCombination_finHeisenbergOp`](26-Parameters.isVacuumCombination_finHeisenbergOp.md) | lemma | 724–729 | — | — | ⬜ | *not described yet* |
| 27 | [`Parameters.jetSizeBound`](27-Parameters.jetSizeBound.md) | def | 732–739 | — | — | ⬜ | *not described yet* |
| 28 | [`Parameters.jetSizeBound_eq`](28-Parameters.jetSizeBound_eq.md) | lemma | 742–750 | — | — | ⬜ | *not described yet* |
| 29 | [`Parameters.norm_map_pairChar`](29-Parameters.norm_map_pairChar.md) | lemma | 753–762 | — | — | ⬜ | *not described yet* |
| 30 | [`Parameters.norm_jet_le_of_isVacuumCombination`](30-Parameters.norm_jet_le_of_isVacuumCombination.md) | lemma | 765–821 | — | — | ⬜ | *not described yet* |
| 31 | [`sqrt_prod_pow_le_exp`](31-sqrt_prod_pow_le_exp.md) | lemma | 824–852 | — | — | ⬜ | *not described yet* |
| 32 | [`schurGrowthExponent`](32-schurGrowthExponent.md) | def | 855–865 | — | — | ⬜ | *not described yet* |
| 33 | [`Parameters.hasConjugateGrowth_schurCoeffPoly`](33-Parameters.hasConjugateGrowth_schurCoeffPoly.md) | lemma | 868–903 | — | — | ⬜ | *not described yet* |
| 34 | [`Parameters.sqrt_weylNormSq_schurJet_le_of_isVacuumCombination`](34-Parameters.sqrt_weylNormSq_schurJet_le_of_isVacuumCombinatio.md) | lemma | 906–946 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`](../../../../Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean/README.md) · [`src/Lib/Weil/CompactLift/ThetaKernelDefs.lean`](../../../../Lib/Weil/CompactLift/ThetaKernelDefs.lean/README.md) · [`src/Lib/Weil/DualPair/GaloisLaw.lean`](../../../../Lib/Weil/DualPair/GaloisLaw.lean/README.md) · [`src/New/Derivatives/Vacuum/ShortVectors.lean`](../../../Derivatives/Vacuum/ShortVectors.lean/README.md) · [`src/New/UpperBound/Seesaw/AdmissibleCombinations.lean`](../../Seesaw/AdmissibleCombinations.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/RegularParameters.lean`](../../../Determinant/AuxiliaryForms/RegularParameters.lean/README.md) · [`src/New/OneLift/HeckeValues/CharacterLift.lean`](../../../OneLift/HeckeValues/CharacterLift.lean/README.md) · [`src/New/UpperBound/Kernels/ThetaLiftGauge.lean`](../ThetaLiftGauge.lean/README.md) · [`src/New/UpperBound/Size/ShortColumns.lean`](../../Size/ShortColumns.lean/README.md)
<!-- /frag:index -->
