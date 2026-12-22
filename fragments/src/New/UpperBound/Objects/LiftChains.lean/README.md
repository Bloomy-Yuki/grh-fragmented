<!-- frag:readme file src/New/UpperBound/Objects/LiftChains.lean -->
# `src/New/UpperBound/Objects/LiftChains.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 683 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [LiftChains.lean](../../../../../../src/New/UpperBound/Objects/LiftChains.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`chain`](02-chain.md) | def | 66–71 | — | — | ⬜ | *not described yet* |
| 3 | [`TensorChain.lift_kernelLift_map_omega`](03-TensorChain.lift_kernelLift_map_omega.md) | theorem | 74–107 | — | — | ⬜ | *not described yet* |
| 4 | [`TensorChain.lift_algFormRep_of_map_eq`](04-TensorChain.lift_algFormRep_of_map_eq.md) | theorem | 110–138 | — | — | ⬜ | *not described yet* |
| 5 | [`chain_equivariant`](05-chain_equivariant.md) | lemma | 141–150 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `doubleLiftChain`, `twoKernelAction`](06-doubleLiftChain-and-1-more.md) | definitions | 153–165 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_linearMap_chain_eq_apply_pure`](07-exists_linearMap_chain_eq_apply_pure.md) | lemma | 168–175 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `IsJointlyInvariant`, `classPoints`](08-IsJointlyInvariant-and-1-more.md) | definitions | 178–192 | — | — | ⬜ | *not described yet* |
| 9 | [`classPoints_of_le`](09-classPoints_of_le.md) | lemma | 195–197 | — | — | ⬜ | *not described yet* |
| 10 | [`kernelProduct`](10-kernelProduct.md) | def | 200–205 | — | — | ⬜ | *not described yet* |
| 11 | [`kernelProduct_succ`](11-kernelProduct_succ.md) | lemma | 208–213 | — | — | ⬜ | *not described yet* |
| 12 | [`sum_classPoints_succ`](12-sum_classPoints_succ.md) | lemma | 216–234 | — | — | ⬜ | *not described yet* |
| 13 | [`IsJointlyInvariant.sum_chain_eq_sum_kernelProduct`](13-IsJointlyInvariant.sum_chain_eq_sum_kernelProduct.md) | theorem | 237–297 | — | — | ⬜ | *not described yet* |
| 14 | [`kernelProduct_induction`](14-kernelProduct_induction.md) | lemma | 300–314 | — | — | ⬜ | *not described yet* |
| 15 | [`apply_kernelProduct_le_prod_mul`](15-apply_kernelProduct_le_prod_mul.md) | lemma | 317–334 | — | — | ⬜ | *not described yet* |
| 16 | [`IsJointlyInvariant.sum_chain_mem_nsmul`](16-IsJointlyInvariant.sum_chain_mem_nsmul.md) | lemma | 337–375 | — | — | ⬜ | *not described yet* |
| 17 | [`nonempty_infinitePlace_equiv_chosenPlace`](17-nonempty_infinitePlace_equiv_chosenPlace.md) | lemma | 378–404 | — | — | ⬜ | *not described yet* |
| 18 | [`chosenEquiv`](18-chosenEquiv.md) | def | 407–408 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `card_chosenPlace`, `v_N_eq_exp_neg_one`, `piN_mul_star_eq_N_mul_one`, `intValuation_piN`](19-card_chosenPlace-and-3-more.md) | theorems | 411–434 | — | — | ⬜ | *not described yet* |
| 20 | [`intValuation_piM`](20-intValuation_piM.md) | lemma | 437–448 | — | — | ⬜ | *not described yet* |
| 21 | [`chosenGroupOrder`](21-chosenGroupOrder.md) | def | 451–457 | — | — | ⬜ | *not described yet* |
| 22 | [`prod_q_chosenPlace`](22-prod_q_chosenPlace.md) | lemma | 460–467 | — | — | ⬜ | *not described yet* |
| 23 | [`card_GL_resField_eq_card_GL_zmod`](23-card_GL_resField_eq_card_GL_zmod.md) | lemma | 470–482 | — | — | ⬜ | *not described yet* |
| 24 | [`card_pi_GL_chosenPlace`](24-card_pi_GL_chosenPlace.md) | lemma | 485–496 | — | — | ⬜ | *not described yet* |
| 25 | [`chosenLevel`](25-chosenLevel.md) | abbrev | 499–503 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `isChosen_star_iff`, `card_GL_dvd_chosenGroupOrder`](26-isChosen_star_iff-and-1-more.md) | theorems | 506–523 | — | — | ⬜ | *not described yet* |
| 27 | [`isConjApart_chosenPlace`](27-isConjApart_chosenPlace.md) | instance | 526–538 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `range_chosenPlace`, `principalLevel_le_chosenLevel`](28-range_chosenPlace-and-1-more.md) | theorems | 541–555 | — | — | ⬜ | *not described yet* |
| 29 | [`classAut_eq_bot_of_le_levelOf_chosenPlace`](29-classAut_eq_bot_of_le_levelOf_chosenPlace.md) | theorem | 558–576 | — | — | ⬜ | *not described yet* |
| 30 | [`classAut_eq_bot_of_le_chosenLevel`](30-classAut_eq_bot_of_le_chosenLevel.md) | lemma | 579–587 | — | — | ⬜ | *not described yet* |
| 31 | [`card_classAut_dvd_chosenGroupOrder`](31-card_classAut_dvd_chosenGroupOrder.md) | lemma | 590–613 | — | — | ⬜ | *not described yet* |
| 32 | [`IsChosen.not_star`](32-IsChosen.not_star.md) | lemma | 616–620 | — | — | ⬜ | *not described yet* |
| 33 | [`chiMLocal_zpow_ne_one_iff_isChosen`](33-chiMLocal_zpow_ne_one_iff_isChosen.md) | lemma | 623–639 | — | — | ⬜ | *not described yet* |
| 34 | [`instance : D.HasLogUpper (P.q₂ D.towerExp) (D.logB / 9)`](34-instance-D.HasLogUpper-P.q2-D.towerExp-D.logB-9.md) | instance | 642–652 | — | — | ⬜ | *not described yet* |
| 35 | [`log_chosenGroupOrder_le`](35-log_chosenGroupOrder_le.md) | lemma | 655–673 | — | — | ⬜ | *not described yet* |
| 36 | [`instance : D.HasLogUpper (log D.chosenGroupOrder) (32 * D.l…`](36-instance-D.HasLogUpper-log-D.chosenGroupOrder-32-D.l.md) | instance | 676–683 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../../../Lib/General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../../../../Lib/Shimura/HeckeTower/HeckeData.lean/README.md) · [`src/Lib/Weil/CompactLift/ThetaKernelDefs.lean`](../../../../Lib/Weil/CompactLift/ThetaKernelDefs.lean/README.md) · [`src/New/Reduction/Data/Sizes.lean`](../../../Reduction/Data/Sizes.lean/README.md) · [`src/New/UpperBound/Objects/LabelsAndIndexTypes.lean`](../LabelsAndIndexTypes.lean/README.md) · [`src/New/UpperBound/Objects/LiftLawsModuloN.lean`](../LiftLawsModuloN.lean/README.md)

**Used by files:** [`src/New/UpperBound/Objects/Columns.lean`](../Columns.lean/README.md)
<!-- /frag:index -->
