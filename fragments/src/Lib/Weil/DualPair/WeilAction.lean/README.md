<!-- frag:readme file src/Lib/Weil/DualPair/WeilAction.lean -->
# `src/Lib/Weil/DualPair/WeilAction.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 886 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [WeilAction.lean](../../../../../../src/Lib/Weil/DualPair/WeilAction.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–81 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `vecToMatrix_matrixToVec`, `matrixToVec_vecToMatrix`, `matrixToVec_add`, `matrixToVec_zero`, `matrixToVec_smul`](02-vecToMatrix_matrixToVec-and-4-more.md) | theorems | 84–105 | — | — | ⬜ | *not described yet* |
| 3 | [`star_matrixToVec_dotProduct_matrixToVec`](03-star_matrixToVec_dotProduct_matrixToVec.md) | lemma | 108–117 | — | — | ⬜ | *not described yet* |
| 4 | [`matrixToVec_eq_vec_transpose`](04-matrixToVec_eq_vec_transpose.md) | lemma | 120–120 | — | — | ⬜ | *not described yet* |
| 5 | [`kronecker_mulVec_eq_matrixToVec`](05-kronecker_mulVec_eq_matrixToVec.md) | lemma | 123–135 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `G.adeleMatrix_onHom`, `G.onHom_mulVec`, `G.continuous_onHom`, `G.onHom_eq`, `G.onHom_snd`, `G.coe_det`, `G.onHom_fin`, `G.det_snd`, `G.continuous_det`, `G.det_onHom`](06-G.adeleMatrix_onHom-and-9-more.md) | theorems | 138–205 | — | — | ⬜ | *not described yet* |
| 7 | [`det_fst`](07-det_fst.md) | lemma | 208–213 | — | — | ⬜ | *not described yet* |
| 8 | [`det_atPlace`](08-det_atPlace.md) | lemma | 216–226 | — | — | ⬜ | *not described yet* |
| 9 | [`Space.vecAtPoint_hom`](09-Space.vecAtPoint_hom.md) | lemma | 229–235 | — | — | ⬜ | *not described yet* |
| 10 | [`G.onHom_mem_Gamma`](10-G.onHom_mem_Gamma.md) | lemma | 238–247 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `pairChar_apply`, `AutChar.apply_det_ratEmbed`, `pairWeil_apply`](11-pairChar_apply-and-2-more.md) | theorems | 250–272 | — | — | ⬜ | *not described yet* |
| 12 | [`continuous_pairWeil`](12-continuous_pairWeil.md) | lemma | 275–281 | — | — | ⬜ | *not described yet* |
| 13 | [`dataInner_pairWeil`](13-dataInner_pairWeil.md) | lemma | 284–291 | — | — | ⬜ | *not described yet* |
| 14 | [`pairWeil_of_mem_Gamma`](14-pairWeil_of_mem_Gamma.md) | lemma | 294–309 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `pairTheta_mul`, `continuous_pairTheta`](15-pairTheta_mul-and-1-more.md) | theorems | 312–327 | — | — | ⬜ | *not described yet* |
| 16 | [`PairFock`](16-PairFock.md) | abbrev | 330–355 | — | — | ⬜ | *not described yet* |
| 17 | [`pairHomInf`](17-pairHomInf.md) | def | 358–367 | — | — | ⬜ | *not described yet* |
| 18 | [`realPairWeil`](18-realPairWeil.md) | def | 370–380 | — | — | ⬜ | *not described yet* |
| 19 | [`continuous_realPairWeil`](19-continuous_realPairWeil.md) | lemma | 383–393 | — | — | ⬜ | *not described yet* |
| 20 | [`principalMinor_eq_det_toSquareBlock`](20-principalMinor_eq_det_toSquareBlock.md) | lemma | 396–400 | — | — | ⬜ | *not described yet* |
| 21 | [`det_eq_prod_principalMinor`](21-det_eq_prod_principalMinor.md) | lemma | 403–413 | — | — | ⬜ | *not described yet* |
| 22 | [`Fock.realMultiplier_of_mem_blockDiagAlg`](22-Fock.realMultiplier_of_mem_blockDiagAlg.md) | lemma | 416–431 | — | — | ⬜ | *not described yet* |
| 23 | [`Fock.realVac_mulVec_of_mem_blockDiagAlg`](23-Fock.realVac_mulVec_of_mem_blockDiagAlg.md) | lemma | 434–441 | — | — | ⬜ | *not described yet* |
| 24 | [`vacuumFn_mulVec_of_mem_maxCompact`](24-vacuumFn_mulVec_of_mem_maxCompact.md) | lemma | 444–466 | — | — | ⬜ | *not described yet* |
| 25 | [`weilMultiplier_mul_of_mem_maxCompact`](25-weilMultiplier_mul_of_mem_maxCompact.md) | lemma | 469–498 | — | — | ⬜ | *not described yet* |
| 26 | [`Space.dataInner_omega_of_mem_maxCompact`](26-Space.dataInner_omega_of_mem_maxCompact.md) | lemma | 501–509 | — | — | ⬜ | *not described yet* |
| 27 | [`Fock.realWeil_polyVector_of_mem_blockDiagAlg`](27-Fock.realWeil_polyVector_of_mem_blockDiagAlg.md) | lemma | 512–553 | — | — | ⬜ | *not described yet* |
| 28 | [`kronecker_mem_blockDiagAlg`](28-kronecker_mem_blockDiagAlg.md) | lemma | 556–565 | — | — | ⬜ | *not described yet* |
| 29 | [`realPairWeil_polyVector`](29-realPairWeil_polyVector.md) | lemma | 568–643 | — | — | ⬜ | *not described yet* |
| 30 | [`realPairWeil_vacVector`](30-realPairWeil_vacVector.md) | lemma | 646–660 | — | — | ⬜ | *not described yet* |
| 31 | [`pairThetaKer`](31-pairThetaKer.md) | abbrev | 663–678 | — | — | ⬜ | *not described yet* |
| 32 | [`pairWeil_integrated`](32-pairWeil_integrated.md) | lemma | 681–694 | — | — | ⬜ | *not described yet* |
| 33 | [`pairWeil_integrated_fin`](33-pairWeil_integrated_fin.md) | lemma | 697–704 | — | — | ⬜ | *not described yet* |
| 34 | [`pairWeil_integrated_right`](34-pairWeil_integrated_right.md) | lemma | 707–718 | — | — | ⬜ | *not described yet* |
| 35 | [`pairWeil_integrated_all`](35-pairWeil_integrated_all.md) | lemma | 721–734 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_level_pairWeil`](36-exists_level_pairWeil.md) | lemma | 737–785 | — | — | ⬜ | *not described yet* |
| 37 | [Short definitions: `homAtPoint`, `homBicharacter`, `twistedPairWeil`](37-homAtPoint-and-2-more.md) | definitions | 788–833 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `homBicharacter_eq`, `finCoord_homAtPoint`](38-homBicharacter_eq-and-1-more.md) | theorems | 836–855 | — | — | ⬜ | *not described yet* |
| 39 | [`homHeisenbergOp`](39-homHeisenbergOp.md) | abbrev | 858–860 | — | — | ⬜ | *not described yet* |
| 40 | [`IsThetaLift`](40-IsThetaLift.md) | def | 863–886 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/Basic.lean`](../../../Adelic/AutomorphicForms/Basic.lean/README.md) · [`src/Lib/Adelic/AutomorphicForms/SmoothAlgebraicForms.lean`](../../../Adelic/AutomorphicForms/SmoothAlgebraicForms.lean/README.md) · [`src/Lib/Adelic/Witt/IwasawaDecomposition.lean`](../../../Adelic/Witt/IwasawaDecomposition.lean/README.md) · [`src/Lib/Weil/Fock/OscillatorPair.lean`](../../Fock/OscillatorPair.lean/README.md) · [`src/Lib/Weil/MixedModel/ThetaInvariance.lean`](../../MixedModel/ThetaInvariance.lean/README.md) · [`src/Lib/Weil/Periods/Grading.lean`](../../Periods/Grading.lean/README.md)

**Used by files:** [`src/Lib/Weil/CompactLift/ThetaKernelDefs.lean`](../../CompactLift/ThetaKernelDefs.lean/README.md) · [`src/Lib/Weil/DualPair/FiniteAction.lean`](../FiniteAction.lean/README.md) · [`src/Lib/Weil/DualPair/MixedModel.lean`](../MixedModel.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaLiftConvergence.lean`](../ThetaLiftConvergence.lean/README.md) · [`src/Lib/Weil/Periods/BesselIntegral.lean`](../../Periods/BesselIntegral.lean/README.md) · [`src/New/UpperBound/Seesaw/AdmissibleCombinations.lean`](../../../../New/UpperBound/Seesaw/AdmissibleCombinations.lean/README.md)
<!-- /frag:index -->
