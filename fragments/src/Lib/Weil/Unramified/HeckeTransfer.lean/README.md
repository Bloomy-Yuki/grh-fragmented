<!-- frag:readme file src/Lib/Weil/Unramified/HeckeTransfer.lean -->
# `src/Lib/Weil/Unramified/HeckeTransfer.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 774 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [HeckeTransfer.lean](../../../../../../src/Lib/Weil/Unramified/HeckeTransfer.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–6 | — | — | ⬜ | *not described yet* |
| 2 | [`New.AutChar.frobValue`](02-New.AutChar.frobValue.md) | def | 9–60 | — | — | ⬜ | *not described yet* |
| 3 | [`FinPlace.coe_q_eq_sq_sqrt`](03-FinPlace.coe_q_eq_sq_sqrt.md) | lemma | 63–90 | — | — | ⬜ | *not described yet* |
| 4 | [`CharUnramifiedAt.apply_locFullIdele`](04-CharUnramifiedAt.apply_locFullIdele.md) | lemma | 93–100 | — | — | ⬜ | *not described yet* |
| 5 | [`heckePolyEval_sum_finrank_eq`](05-heckePolyEval_sum_finrank_eq.md) | lemma | 103–117 | — | — | ⬜ | *not described yet* |
| 6 | [`heckePolyOp_eq_sum`](06-heckePolyOp_eq_sum.md) | lemma | 120–143 | — | — | ⬜ | *not described yet* |
| 7 | [`HeckeChar.norm_atUniformizer`](07-HeckeChar.norm_atUniformizer.md) | lemma | 146–148 | — | — | ⬜ | *not described yet* |
| 8 | [`CharUnramifiedAt.det_maxCompactAt_eq_one`](08-CharUnramifiedAt.det_maxCompactAt_eq_one.md) | lemma | 151–164 | — | — | ⬜ | *not described yet* |
| 9 | [`qPochhammer_add`](09-qPochhammer_add.md) | lemma | 167–175 | — | — | ⬜ | *not described yet* |
| 10 | [`sum_heckePolyCoeff_mul_ite_integral_eq`](10-sum_heckePolyCoeff_mul_ite_integral_eq.md) | lemma | 178–208 | — | — | ⬜ | *not described yet* |
| 11 | [`matrixToVec_mem_integralBox_singleton`](11-matrixToVec_mem_integralBox_singleton.md) | lemma | 211–216 | — | — | ⬜ | *not described yet* |
| 12 | [`spaceChar_div_sqrt_ideleAbs_pow`](12-spaceChar_div_sqrt_ideleAbs_pow.md) | lemma | 219–237 | — | — | ⬜ | *not described yet* |
| 13 | [`pairWeil_transposeGL_basicCosetRep`](13-pairWeil_transposeGL_basicCosetRep.md) | lemma | 240–278 | — | — | ⬜ | *not described yet* |
| 14 | [`pairWeil_basicCosetRep_inv`](14-pairWeil_basicCosetRep_inv.md) | lemma | 281–313 | — | — | ⬜ | *not described yet* |
| 15 | [`sum_heckePolyCoeff_smul_pairWeil`](15-sum_heckePolyCoeff_smul_pairWeil.md) | lemma | 316–369 | — | — | ⬜ | *not described yet* |
| 16 | [`sum_heckePolyCoeff_smul_pairWeil_transposeGL`](16-sum_heckePolyCoeff_smul_pairWeil_transposeGL.md) | lemma | 372–388 | — | — | ⬜ | *not described yet* |
| 17 | [`sum_heckePolyCoeff_smul_pairWeil_inv`](17-sum_heckePolyCoeff_smul_pairWeil_inv.md) | lemma | 391–406 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `pairWeilSource`, `pairWeilTarget`](18-pairWeilSource-and-1-more.md) | definitions | 409–422 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `pairWeilSource_apply`, `pairWeilTarget_apply`](19-pairWeilSource_apply-and-1-more.md) | theorems | 425–432 | — | — | ⬜ | *not described yet* |
| 20 | [`heckePolyOp_pairWeilTarget`](20-heckePolyOp_pairWeilTarget.md) | lemma | 435–482 | — | — | ⬜ | *not described yet* |
| 21 | [`hecke_transfer_of_equivariant`](21-hecke_transfer_of_equivariant.md) | lemma | 485–520 | — | — | ⬜ | *not described yet* |
| 22 | [`hecke_transfer_of_pairing`](22-hecke_transfer_of_pairing.md) | lemma | 523–574 | — | — | ⬜ | *not described yet* |
| 23 | [`lift_swap_heckePolyOp`](23-lift_swap_heckePolyOp.md) | lemma | 577–644 | — | — | ⬜ | *not described yet* |
| 24 | [`hasHeckePolynomial_of_pairing`](24-hasHeckePolynomial_of_pairing.md) | lemma | 647–670 | — | — | ⬜ | *not described yet* |
| 25 | [`hasHeckePolynomial_formLift`](25-hasHeckePolynomial_formLift.md) | lemma | 673–695 | — | — | ⬜ | *not described yet* |
| 26 | [`SiegelWeil.hasHeckePolynomial_of_apply_eq_smul_det`](26-SiegelWeil.hasHeckePolynomial_of_apply_eq_smul_det.md) | lemma | 698–741 | — | — | ⬜ | *not described yet* |
| 27 | [`SiegelWeil.hasHeckePolynomial_qPochhammer`](27-SiegelWeil.hasHeckePolynomial_qPochhammer.md) | lemma | 744–753 | — | — | ⬜ | *not described yet* |
| 28 | [`SiegelWeil.maximum_principle`](28-SiegelWeil.maximum_principle.md) | lemma | 756–774 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Avatar/HeckeBaseChange.lean`](../../../ClassField/Avatar/HeckeBaseChange.lean/README.md) · [`src/Lib/General/Combinatorics.lean`](../../../General/Combinatorics.lean/README.md) · [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../../General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/Weil/DualPair/FiniteAction.lean`](../../DualPair/FiniteAction.lean/README.md) · [`src/Lib/Weil/Lift.lean`](../../Lift.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Formula/LagrangianZeroTerms.lean`](../../../SiegelWeil/Formula/LagrangianZeroTerms.lean/README.md) · [`src/New/UpperBound/Objects/AuxiliaryPair.lean`](../../../../New/UpperBound/Objects/AuxiliaryPair.lean/README.md)
<!-- /frag:index -->
