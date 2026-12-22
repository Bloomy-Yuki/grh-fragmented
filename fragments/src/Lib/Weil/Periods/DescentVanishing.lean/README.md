<!-- frag:readme file src/Lib/Weil/Periods/DescentVanishing.lean -->
# `src/Lib/Weil/Periods/DescentVanishing.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1052 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [DescentVanishing.lean](../../../../../../src/Lib/Weil/Periods/DescentVanishing.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [`DescentsVanish`](02-DescentsVanish.md) | def | 63–71 | — | — | ⬜ | *not described yet* |
| 3 | [`DescentsVanish.comp_mul_right`](03-DescentsVanish.comp_mul_right.md) | lemma | 74–92 | — | — | ⬜ | *not described yet* |
| 4 | [`DescentsVanish.of_schrodingerOp`](04-DescentsVanish.of_schrodingerOp.md) | lemma | 95–129 | — | — | ⬜ | *not described yet* |
| 5 | [`instance (priority`](05-instance-priority.md) | instance | 132–147 | — | — | ⬜ | *not described yet* |
| 6 | [`_root_.New.U.smul_matrix_eq_mul`](06-_root_.New.U.smul_matrix_eq_mul.md) | lemma | 150–154 | — | — | ⬜ | *not described yet* |
| 7 | [`_root_.New.Space.ratStabilizer`](07-_root_.New.Space.ratStabilizer.md) | def | 157–166 | — | — | ⬜ | *not described yet* |
| 8 | [`_root_.New.Space.mem_ratStabilizer`](08-_root_.New.Space.mem_ratStabilizer.md) | lemma | 169–173 | — | — | ⬜ | *not described yet* |
| 9 | [`instance (x : Matrix m p E) : DiscreteTopology (V.ratStabil…`](09-instance-x-Matrix-m-p-E-DiscreteTopology-V.ratStabil.md) | instance | 176–179 | — | — | ⬜ | *not described yet* |
| 10 | [`_root_.New.Space.gram_eq_iff_mem_orbit`](10-_root_.New.Space.gram_eq_iff_mem_orbit.md) | lemma | 182–193 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `radicalCentre_apply`, `hasSum_thetaTerm`](11-radicalCentre_apply-and-1-more.md) | theorems | 196–212 | — | — | ⬜ | *not described yet* |
| 12 | [`thetaTerm_radicalCentre_mul`](12-thetaTerm_radicalCentre_mul.md) | lemma | 215–235 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `thetaTerm_mul_ratEmbed_mul`, `fixesLeft_thetaTerm_mul`](13-thetaTerm_mul_ratEmbed_mul-and-1-more.md) | theorems | 238–253 | — | — | ⬜ | *not described yet* |
| 14 | [`integral_pairTheta_radicalCentre_mul`](14-integral_pairTheta_radicalCentre_mul.md) | lemma | 256–278 | — | — | ⬜ | *not described yet* |
| 15 | [`centreCoeff_integral_eq_tsum`](15-centreCoeff_integral_eq_tsum.md) | lemma | 281–306 | — | — | ⬜ | *not described yet* |
| 16 | [`centreCoeff_eq_integral_ratStabilizer`](16-centreCoeff_eq_integral_ratStabilizer.md) | lemma | 309–330 | — | — | ⬜ | *not described yet* |
| 17 | [`centreCoeff_eq_integral_stabilizer`](17-centreCoeff_eq_integral_stabilizer.md) | lemma | 333–352 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_continuousMap_comp_eq`](18-exists_continuousMap_comp_eq.md) | lemma | 355–391 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `firstFrame`, `movedFrame`, `secondBlock`, `blockPeriod`, `frameChar`, `frameWeight`](19-firstFrame-and-5-more.md) | definitions | 394–435 | — | — | ⬜ | *not described yet* |
| 20 | [`blockEmb_mul_firstFrame`](20-blockEmb_mul_firstFrame.md) | lemma | 438–443 | — | — | ⬜ | *not described yet* |
| 21 | [`mem_range_secondBlock`](21-mem_range_secondBlock.md) | lemma | 446–475 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `movedFrame_secondBlock_mul`, `comap_Gamma_secondBlock`, `blockEmb_eq_secondBlock_mul`, `inv_blockEmb_mul_secondBlock_mul`, `continuous_movedFrame`, `continuous_frameChar`, `continuous_frameWeight`](22-movedFrame_secondBlock_mul-and-6-more.md) | theorems | 478–521 | — | — | ⬜ | *not described yet* |
| 23 | [`frameWeight_ne_zero_iff`](23-frameWeight_ne_zero_iff.md) | lemma | 524–530 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_movedFrame_eq`](24-exists_movedFrame_eq.md) | lemma | 533–562 | — | — | ⬜ | *not described yet* |
| 25 | [`smul_eq_of_frameChar_eq`](25-smul_eq_of_frameChar_eq.md) | lemma | 565–584 | — | — | ⬜ | *not described yet* |
| 26 | [`blockQuotMeasure`](26-blockQuotMeasure.md) | abbrev | 587–589 | — | — | ⬜ | *not described yet* |
| 27 | [`isClosedEmbedding_secondBlock`](27-isClosedEmbedding_secondBlock.md) | lemma | 592–595 | — | — | ⬜ | *not described yet* |
| 28 | [`continuous_blockPeriod`](28-continuous_blockPeriod.md) | lemma | 598–606 | — | — | ⬜ | *not described yet* |
| 29 | [`blockPeriod_eq_of_movedFrame_eq`](29-blockPeriod_eq_of_movedFrame_eq.md) | lemma | 609–637 | — | — | ⬜ | *not described yet* |
| 30 | [`mem_map_Gamma_secondBlock`](30-mem_map_Gamma_secondBlock.md) | lemma | 640–658 | — | — | ⬜ | *not described yet* |
| 31 | [`movedFrame_inv_blockEmb_mul`](31-movedFrame_inv_blockEmb_mul.md) | lemma | 661–666 | — | — | ⬜ | *not described yet* |
| 32 | [`hasIntegrableTerms_hyperbolicSplitting_of_isRapid`](32-hasIntegrableTerms_hyperbolicSplitting_of_isRapid.md) | lemma | 669–692 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_theta_homSlice_eq_mul_frameChar`](33-exists_theta_homSlice_eq_mul_frameChar.md) | lemma | 695–736 | — | — | ⬜ | *not described yet* |
| 34 | [`DescentsVanish.integral_frameChar_eq_zero`](34-DescentsVanish.integral_frameChar_eq_zero.md) | lemma | 739–813 | — | — | ⬜ | *not described yet* |
| 35 | [`DescentsVanish.integral_frameChar_mul_blockPeriod_eq_zero`](35-DescentsVanish.integral_frameChar_mul_blockPeriod_eq_zero.md) | lemma | 816–864 | — | — | ⬜ | *not described yet* |
| 36 | [`blockPeriod_eq_of_frameChar_eq`](36-blockPeriod_eq_of_frameChar_eq.md) | lemma | 867–893 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_continuousMap_eq_conj_blockPeriod`](37-exists_continuousMap_eq_conj_blockPeriod.md) | lemma | 896–941 | — | — | ⬜ | *not described yet* |
| 38 | [`integral_continuousMap_frameChar_eq_zero`](38-integral_continuousMap_frameChar_eq_zero.md) | lemma | 944–985 | — | — | ⬜ | *not described yet* |
| 39 | [`integral_blockEmb_eq_zero_of_descentsVanish`](39-integral_blockEmb_eq_zero_of_descentsVanish.md) | lemma | 988–1052 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/QuotientMeasure/UnfoldingInStages.lean`](../../../Adelic/QuotientMeasure/UnfoldingInStages.lean/README.md) · [`src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean`](../../../SiegelWeil/SingularForms/UnimodularCoefficients.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaIntegrals.lean`](../../DualPair/ThetaIntegrals.lean/README.md)

**Used by files:** [`src/New/Determinant/Exchange/NegativeIndices.lean`](../../../../New/Determinant/Exchange/NegativeIndices.lean/README.md) · [`src/New/OneLift/FalseLifts/BottomOfTower.lean`](../../../../New/OneLift/FalseLifts/BottomOfTower.lean/README.md)
<!-- /frag:index -->
