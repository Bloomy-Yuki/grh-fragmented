<!-- frag:readme file src/New/Determinant/Norms/AdjointThetaLift.lean -->
# `src/New/Determinant/Norms/AdjointThetaLift.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1162 · **Fragments:** 50 · **Reviewed:** 0/50 · **Source:** [AdjointThetaLift.lean](../../../../../../src/New/Determinant/Norms/AdjointThetaLift.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–74 | — | — | ⬜ | *not described yet* |
| 2 | [`DescentPair.omega_fockDatum_eq_inv_prod_smul`](02-DescentPair.omega_fockDatum_eq_inv_prod_smul.md) | lemma | 77–101 | — | — | ⬜ | *not described yet* |
| 3 | [`DescentPair.coe_formAction`](03-DescentPair.coe_formAction.md) | lemma | 104–115 | — | — | ⬜ | *not described yet* |
| 4 | [`DescentPair.normalizedDescent_mul_eq_normalizedDescent_formAction`](04-DescentPair.normalizedDescent_mul_eq_normalizedDescent_formA.md) | lemma | 118–144 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `DescentPair.FitsParams.isArrow_fockDatum`, `DescentPair.FitsParams.isArrow_swap_fockDatum`](05-DescentPair.FitsParams.isArrow_fockDatum-and-1-more.md) | theorems | 147–162 | — | — | ⬜ | *not described yet* |
| 6 | [`DescentPair.thetaLift`](06-DescentPair.thetaLift.md) | def | 165–181 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `DescentPair.ofAlgForm_thetaLift`, `DescentPair.coe_thetaLift`](07-DescentPair.ofAlgForm_thetaLift-and-1-more.md) | theorems | 184–201 | — | — | ⬜ | *not described yet* |
| 8 | [`DescentPair.thetaLift_formRep`](08-DescentPair.thetaLift_formRep.md) | lemma | 204–226 | — | — | ⬜ | *not described yet* |
| 9 | [`DescentPair.hasHeckePolynomial_thetaLift`](09-DescentPair.hasHeckePolynomial_thetaLift.md) | lemma | 229–265 | — | — | ⬜ | *not described yet* |
| 10 | [`Data.singleLift`](10-Data.singleLift.md) | def | 268–278 | — | — | ⬜ | *not described yet* |
| 11 | [`Data.singleLift_apply`](11-Data.singleLift_apply.md) | lemma | 281–287 | — | — | ⬜ | *not described yet* |
| 12 | [`DescentPair.inner_thetaLift`](12-DescentPair.inner_thetaLift.md) | lemma | 290–346 | — | — | ⬜ | *not described yet* |
| 13 | [`DescentPair.isForm_normalizedDescent`](13-DescentPair.isForm_normalizedDescent.md) | lemma | 349–363 | — | — | ⬜ | *not described yet* |
| 14 | [`DescentPair.integrable_smul_vectorKernelForm`](14-DescentPair.integrable_smul_vectorKernelForm.md) | lemma | 366–385 | — | — | ⬜ | *not described yet* |
| 15 | [`DescentPair.ofAlgForm_vectorKernelForm`](15-DescentPair.ofAlgForm_vectorKernelForm.md) | lemma | 388–411 | — | — | ⬜ | *not described yet* |
| 16 | [`DescentPair.thetaLift_eq_integral`](16-DescentPair.thetaLift_eq_integral.md) | lemma | 414–437 | — | — | ⬜ | *not described yet* |
| 17 | [`card_isUnit_submatrix`](17-card_isUnit_submatrix.md) | lemma | 440–465 | — | — | ⬜ | *not described yet* |
| 18 | [`DescentPair.blockFn`](18-DescentPair.blockFn.md) | def | 468–474 | — | — | ⬜ | *not described yet* |
| 19 | [`DescentPair.blockDatum_eq_vacuumDatum`](19-DescentPair.blockDatum_eq_vacuumDatum.md) | lemma | 477–484 | — | — | ⬜ | *not described yet* |
| 20 | [`star_mulChar_det_mul_self`](20-star_mulChar_det_mul_self.md) | lemma | 487–495 | — | — | ⬜ | *not described yet* |
| 21 | [`DescentPair.bijective_map_levelResidueAt`](21-DescentPair.bijective_map_levelResidueAt.md) | lemma | 498–510 | — | — | ⬜ | *not described yet* |
| 22 | [`DescentPair.blockFn_normSq`](22-DescentPair.blockFn_normSq.md) | lemma | 513–561 | — | — | ⬜ | *not described yet* |
| 23 | [`DescentPair.exists_reductionGL_eq_submatrix_of_blockFn_ne_zero`](23-DescentPair.exists_reductionGL_eq_submatrix_of_blockFn_ne_ze.md) | lemma | 564–599 | — | — | ⬜ | *not described yet* |
| 24 | [`DescentPair.isSharpFn_blockFn`](24-DescentPair.isSharpFn_blockFn.md) | lemma | 602–628 | — | — | ⬜ | *not described yet* |
| 25 | [`DescentPair.blockMass`](25-DescentPair.blockMass.md) | def | 631–636 | — | — | ⬜ | *not described yet* |
| 26 | [`DescentPair.isSharp_blockDatum`](26-DescentPair.isSharp_blockDatum.md) | lemma | 639–649 | — | — | ⬜ | *not described yet* |
| 27 | [`DescentPair.gramFactor`](27-DescentPair.gramFactor.md) | def | 652–659 | — | — | ⬜ | *not described yet* |
| 28 | [`DescentPair.stdLevelIndex_mul_blockMass`](28-DescentPair.stdLevelIndex_mul_blockMass.md) | lemma | 662–665 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `DescentPair.twistFactor`, `DescentPair.chosenFactor`](29-DescentPair.twistFactor-and-1-more.md) | definitions | 668–683 | — | — | ⬜ | *not described yet* |
| 30 | [`DescentPair.chosenFactor_ne_zero`](30-DescentPair.chosenFactor_ne_zero.md) | lemma | 686–692 | — | — | ⬜ | *not described yet* |
| 31 | [`DescentPair.stdLevelIndex_levelGroup_mul_card`](31-DescentPair.stdLevelIndex_levelGroup_mul_card.md) | lemma | 695–706 | — | — | ⬜ | *not described yet* |
| 32 | [`DescentPair.gramFactor_div_card`](32-DescentPair.gramFactor_div_card.md) | lemma | 709–748 | — | — | ⬜ | *not described yet* |
| 33 | [Short definitions: `rallisTerm`, `liftSeries`](33-rallisTerm-and-1-more.md) | definitions | 751–793 | — | — | ⬜ | *not described yet* |
| 34 | [`two_mul_card_rowIndex_lt`](34-two_mul_card_rowIndex_lt.md) | lemma | 796–798 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_principalForms_eq_liftSeries`](35-exists_principalForms_eq_liftSeries.md) | lemma | 801–814 | — | — | ⬜ | *not described yet* |
| 36 | [`hasSum_cosetTerm_of_eq_liftSeries`](36-hasSum_cosetTerm_of_eq_liftSeries.md) | lemma | 817–841 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_end_eq_liftSeries`](37-exists_end_eq_liftSeries.md) | lemma | 844–873 | — | — | ⬜ | *not described yet* |
| 38 | [`rallisOperator`](38-rallisOperator.md) | def | 876–880 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `coe_rallisOperator_apply`, `hasSum_inner_rallisOperator`, `inner_singleLift`](39-coe_rallisOperator_apply-and-2-more.md) | theorems | 883–907 | — | — | ⬜ | *not described yet* |
| 40 | [`coe_adjoint_singleLift`](40-coe_adjoint_singleLift.md) | theorem | 910–929 | — | — | ⬜ | *not described yet* |
| 41 | [Short theorems: `adjoint_singleLift_apply`, `singleLift_eq_integral`](41-adjoint_singleLift_apply-and-1-more.md) | theorems | 932–949 | — | — | ⬜ | *not described yet* |
| 42 | [`normalizedDescent_eq_zero_iff`](42-normalizedDescent_eq_zero_iff.md) | theorem | 952–962 | — | — | ⬜ | *not described yet* |
| 43 | [`ofAlgForm_singleLift`](43-ofAlgForm_singleLift.md) | lemma | 965–977 | — | — | ⬜ | *not described yet* |
| 44 | [`singleLift_injective`](44-singleLift_injective.md) | theorem | 980–1002 | — | — | ⬜ | *not described yet* |
| 45 | [`exists_hasSum_rallisTerm_inner_singleLift`](45-exists_hasSum_rallisTerm_inner_singleLift.md) | theorem | 1005–1054 | — | — | ⬜ | *not described yet* |
| 46 | [`exists_hasSum_inner_singleLift`](46-exists_hasSum_inner_singleLift.md) | theorem | 1057–1086 | — | — | ⬜ | *not described yet* |
| 47 | [`exists_adjoint_singleLift_comp_eq`](47-exists_adjoint_singleLift_comp_eq.md) | theorem | 1089–1100 | — | — | ⬜ | *not described yet* |
| 48 | [`hasLiftHeckePolynomial_singleLift`](48-hasLiftHeckePolynomial_singleLift.md) | theorem | 1103–1119 | — | — | ⬜ | *not described yet* |
| 49 | [`heckePolyOnForms_liftHeckeRoot_singleLift_eq_zero`](49-heckePolyOnForms_liftHeckeRoot_singleLift_eq_zero.md) | theorem | 1122–1142 | — | — | ⬜ | *not described yet* |
| 50 | [`singleLift_principalRep`](50-singleLift_principalRep.md) | theorem | 1145–1162 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Groups/IndexOfProduct.lean`](../../../../Lib/General/Groups/IndexOfProduct.lean/README.md) · [`src/Lib/SiegelWeil/RallisInner/SharpData.lean`](../../../../Lib/SiegelWeil/RallisInner/SharpData.lean/README.md) · [`src/New/OneLift/HeckeValues/CharacterLift.lean`](../../../OneLift/HeckeValues/CharacterLift.lean/README.md) · [`src/New/Spanning/Multiplicities/HeckeEigensystems.lean`](../../../Spanning/Multiplicities/HeckeEigensystems.lean/README.md)

**Used by files:** [`src/New/OneLift/HeckeValues/CharacterLiftNorm.lean`](../../../OneLift/HeckeValues/CharacterLiftNorm.lean/README.md) · [`src/New/Spanning/Multiplicities/EqualMultiplicities.lean`](../../../Spanning/Multiplicities/EqualMultiplicities.lean/README.md)
<!-- /frag:index -->
