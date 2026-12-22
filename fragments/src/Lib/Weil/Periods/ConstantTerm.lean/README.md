<!-- frag:readme file src/Lib/Weil/Periods/ConstantTerm.lean -->
# `src/Lib/Weil/Periods/ConstantTerm.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 976 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [ConstantTerm.lean](../../../../../../src/Lib/Weil/Periods/ConstantTerm.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `New.Seesaw.x_inv_mulVec_matrixToVec`, `ratCoordMatrix_onHom`](02-New.Seesaw.x_inv_mulVec_matrixToVec-and-1-more.md) | theorems | 60–104 | — | — | ⬜ | *not described yet* |
| 3 | [`pairWeil_homHeisenbergOp`](03-pairWeil_homHeisenbergOp.md) | lemma | 107–116 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `det_ratCoordMatrix`, `det_eq_one_of_hasDegreeGe_one`, `det_inclX`](04-det_ratCoordMatrix-and-2-more.md) | theorems | 119–137 | — | — | ⬜ | *not described yet* |
| 5 | [`kAdelic_mul_submatrix`](05-kAdelic_mul_submatrix.md) | lemma | 140–151 | — | — | ⬜ | *not described yet* |
| 6 | [`kAdelic_mulVec`](06-kAdelic_mulVec.md) | lemma | 154–163 | — | — | ⬜ | *not described yet* |
| 7 | [`actsOnFrame_submatrix_ratCoordMatrix`](07-actsOnFrame_submatrix_ratCoordMatrix.md) | lemma | 166–177 | — | — | ⬜ | *not described yet* |
| 8 | [`zeroTerm_omega_of_inclMatrix`](08-zeroTerm_omega_of_inclMatrix.md) | lemma | 180–236 | — | — | ⬜ | *not described yet* |
| 9 | [`Space.ratCoordMatrix_mem_ratMatrices`](09-Space.ratCoordMatrix_mem_ratMatrices.md) | lemma | 239–263 | — | — | ⬜ | *not described yet* |
| 10 | [`Space.mul_mem_ratMatrices`](10-Space.mul_mem_ratMatrices.md) | lemma | 266–275 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `Space.ratParabolic`, `constTerm`, `constTermAtStringMap`, `unfoldStep`, `instance : Countable (ratMatrices E ι' ι ⧸ Y.nonnegMaps d)`](11-Space.ratParabolic-and-4-more.md) | definitions | 278–312 | — | — | ⬜ | *not described yet* |
| 12 | [`gradedGram_apply_eq_zero`](12-gradedGram_apply_eq_zero.md) | lemma | 315–320 | — | — | ⬜ | *not described yet* |
| 13 | [`hom_J_eq_zero_of_mapDegree_ne_neg`](13-hom_J_eq_zero_of_mapDegree_ne_neg.md) | lemma | 323–341 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_splitting_k_eq_inclMatrix`](14-exists_splitting_k_eq_inclMatrix.md) | lemma | 344–357 | — | — | ⬜ | *not described yet* |
| 15 | [`J_inv_mul_k_mul_eq_diagonal`](15-J_inv_mul_k_mul_eq_diagonal.md) | lemma | 360–393 | — | — | ⬜ | *not described yet* |
| 16 | [`constTerm_eq_theta_zeroTerm`](16-constTerm_eq_theta_zeroTerm.md) | lemma | 396–423 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_splitting_constTerm`](17-exists_splitting_constTerm.md) | lemma | 426–445 | — | — | ⬜ | *not described yet* |
| 18 | [`constTerm_congr_rat`](18-constTerm_congr_rat.md) | lemma | 448–478 | — | — | ⬜ | *not described yet* |
| 19 | [`constTerm_out`](19-constTerm_out.md) | lemma | 481–485 | — | — | ⬜ | *not described yet* |
| 20 | [`agreesWithStringMap_congr_rat`](20-agreesWithStringMap_congr_rat.md) | lemma | 488–497 | — | — | ⬜ | *not described yet* |
| 21 | [`constTerm_eq_homBicharacter_mul`](21-constTerm_eq_homBicharacter_mul.md) | lemma | 500–517 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_equiv_constTerm_eq_theta_slice`](22-exists_equiv_constTerm_eq_theta_slice.md) | lemma | 520–572 | — | — | ⬜ | *not described yet* |
| 23 | [`hasSum_constTerm_out`](23-hasSum_constTerm_out.md) | lemma | 575–583 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_tsum_enorm_constTerm_le`](24-exists_tsum_enorm_constTerm_le.md) | lemma | 586–602 | — | — | ⬜ | *not described yet* |
| 25 | [`hasSum_constTerm`](25-hasSum_constTerm.md) | lemma | 605–617 | — | — | ⬜ | *not described yet* |
| 26 | [`agreeingClasses`](26-agreeingClasses.md) | def | 620–626 | — | — | ⬜ | *not described yet* |
| 27 | [`tsum_constTerm_agreesWithStringMap`](27-tsum_constTerm_agreesWithStringMap.md) | lemma | 629–697 | — | — | ⬜ | *not described yet* |
| 28 | [`constTerm_mul_of_zeroTerm_eq`](28-constTerm_mul_of_zeroTerm_eq.md) | lemma | 700–724 | — | — | ⬜ | *not described yet* |
| 29 | [`constTerm_mul_of_mem_ratBessel`](29-constTerm_mul_of_mem_ratBessel.md) | lemma | 727–762 | — | — | ⬜ | *not described yet* |
| 30 | [`hasDegreeGe_ratCoordMatrix_onHom_sub_one`](30-hasDegreeGe_ratCoordMatrix_onHom_sub_one.md) | lemma | 765–792 | — | — | ⬜ | *not described yet* |
| 31 | [`constTerm_mul_of_mem_unipotent`](31-constTerm_mul_of_mem_unipotent.md) | lemma | 795–829 | — | — | ⬜ | *not described yet* |
| 32 | [`constTerm_mul`](32-constTerm_mul.md) | lemma | 832–847 | — | — | ⬜ | *not described yet* |
| 33 | [`IsEquivariant.unipotent_mul_constTerm`](33-IsEquivariant.unipotent_mul_constTerm.md) | lemma | 850–879 | — | — | ⬜ | *not described yet* |
| 34 | [`constTermAtStringMap_rat_mul`](34-constTermAtStringMap_rat_mul.md) | lemma | 882–902 | — | — | ⬜ | *not described yet* |
| 35 | [`continuous_unfoldStep`](35-continuous_unfoldStep.md) | lemma | 905–931 | — | — | ⬜ | *not described yet* |
| 36 | [`unfoldStep_rat_mul`](36-unfoldStep_rat_mul.md) | lemma | 934–938 | — | — | ⬜ | *not described yet* |
| 37 | [`isEquivariant_unfoldStep`](37-isEquivariant_unfoldStep.md) | lemma | 941–976 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/BlockPeriods.lean`](../../../Adelic/AutomorphicForms/BlockPeriods.lean/README.md) · [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../../General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/Weil/DualPair/MixedModel.lean`](../../DualPair/MixedModel.lean/README.md) · [`src/Lib/Weil/Periods/BesselIntegral.lean`](../BesselIntegral.lean/README.md) · [`src/Lib/Weil/Periods/Equivariant.lean`](../Equivariant.lean/README.md)

**Used by files:** [`src/Lib/Weil/Periods/Unfolding.lean`](../Unfolding.lean/README.md) · [`src/New/UpperBound/Seesaw/EdgePairEvaluation.lean`](../../../../New/UpperBound/Seesaw/EdgePairEvaluation.lean/README.md)
<!-- /frag:index -->
