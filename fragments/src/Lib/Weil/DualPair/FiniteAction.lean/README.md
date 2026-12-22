<!-- frag:readme file src/Lib/Weil/DualPair/FiniteAction.lean -->
# `src/Lib/Weil/DualPair/FiniteAction.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 570 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [FiniteAction.lean](../../../../../../src/Lib/Weil/DualPair/FiniteAction.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `Exchange.detOn_preimage_star`, `onHom_snd_inv_mulVec`, `G.onHom_atPlace`, `G.onHom_mem_supportedOn`, `G.onHom_atPlace_mem`](02-Exchange.detOn_preimage_star-and-4-more.md) | theorems | 66–102 | — | — | ⬜ | *not described yet* |
| 3 | [`scalarFin`](03-scalarFin.md) | def | 105–111 | — | — | ⬜ | *not described yet* |
| 4 | [`Seesaw.commute_scalarFin`](04-Seesaw.commute_scalarFin.md) | lemma | 114–116 | — | — | ⬜ | *not described yet* |
| 5 | [`G.detFin_of_mem_supportedOn`](05-G.detFin_of_mem_supportedOn.md) | lemma | 119–135 | — | — | ⬜ | *not described yet* |
| 6 | [`G.adeleMatrix_scalarFin`](06-G.adeleMatrix_scalarFin.md) | lemma | 138–142 | — | — | ⬜ | *not described yet* |
| 7 | [`G.onHom_scalarFin`](07-G.onHom_scalarFin.md) | lemma | 145–156 | — | — | ⬜ | *not described yet* |
| 8 | [`finMultiplier_onHom_left`](08-finMultiplier_onHom_left.md) | lemma | 159–186 | — | — | ⬜ | *not described yet* |
| 9 | [`pairWeil_eq_smul_of_projOn_eq`](09-pairWeil_eq_smul_of_projOn_eq.md) | lemma | 189–200 | — | — | ⬜ | *not described yet* |
| 10 | [`SiegelWeil.projOn_pairWeil`](10-SiegelWeil.projOn_pairWeil.md) | lemma | 203–209 | — | — | ⬜ | *not described yet* |
| 11 | [`pairWeil_schrodingerOp_of_mem_supportedOn`](11-pairWeil_schrodingerOp_of_mem_supportedOn.md) | lemma | 212–247 | — | — | ⬜ | *not described yet* |
| 12 | [`Space.omega_schrodingerOp_of_mem`](12-Space.omega_schrodingerOp_of_mem.md) | lemma | 250–267 | — | — | ⬜ | *not described yet* |
| 13 | [`pairWeil_schrodingerOp_of_mem`](13-pairWeil_schrodingerOp_of_mem.md) | lemma | 270–286 | — | — | ⬜ | *not described yet* |
| 14 | [`Space.mem_ratVectors_hom`](14-Space.mem_ratVectors_hom.md) | lemma | 289–317 | — | — | ⬜ | *not described yet* |
| 15 | [`homSigns_sum_target`](15-homSigns_sum_target.md) | lemma | 320–330 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `homSigns_sum_source`, `theta_boxProd_target`, `theta_boxProd_source`](16-homSigns_sum_source-and-2-more.md) | theorems | 333–366 | — | — | ⬜ | *not described yet* |
| 17 | [`pairWeil_boxProd_source`](17-pairWeil_boxProd_source.md) | lemma | 369–384 | — | — | ⬜ | *not described yet* |
| 18 | [`pairWeil_boxProd_target`](18-pairWeil_boxProd_target.md) | lemma | 387–407 | — | — | ⬜ | *not described yet* |
| 19 | [`normNegOne_inv`](19-normNegOne_inv.md) | lemma | 410–412 | — | — | ⬜ | *not described yet* |
| 20 | [`negSource`](20-negSource.md) | def | 415–438 | — | — | ⬜ | *not described yet* |
| 21 | [`G.neg_snd`](21-G.neg_snd.md) | lemma | 441–445 | — | — | ⬜ | *not described yet* |
| 22 | [`conj_weilMultiplier_of_eq_neg`](22-conj_weilMultiplier_of_eq_neg.md) | lemma | 448–477 | — | — | ⬜ | *not described yet* |
| 23 | [`G.det_neg`](23-G.det_neg.md) | lemma | 480–482 | — | — | ⬜ | *not described yet* |
| 24 | [`pairWeil_negSource`](24-pairWeil_negSource.md) | lemma | 485–511 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_theta_negSource`](25-exists_theta_negSource.md) | lemma | 514–532 | — | — | ⬜ | *not described yet* |
| 26 | [`Space.pairTheta_move`](26-Space.pairTheta_move.md) | lemma | 535–570 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Construction/CanonicalTheta.lean`](../../Construction/CanonicalTheta.lean/README.md) · [`src/Lib/Weil/DualPair/WeilAction.lean`](../WeilAction.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/AttachedRepresentations.lean`](../../../GaloisRep/Main/AttachedRepresentations.lean/README.md) · [`src/Lib/Weil/DualPair/GaloisLaw.lean`](../GaloisLaw.lean/README.md) · [`src/Lib/Weil/DualPair/KernelLaws.lean`](../KernelLaws.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaIntegrals.lean`](../ThetaIntegrals.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeTransfer.lean`](../../Unramified/HeckeTransfer.lean/README.md) · [`src/New/UpperBound/Seesaw/Sandwich.lean`](../../../../New/UpperBound/Seesaw/Sandwich.lean/README.md)
<!-- /frag:index -->
