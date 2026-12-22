<!-- frag:readme file src/New/UpperBound/Divisibility/ValuationAtNonSplitPrimes.lean -->
# `src/New/UpperBound/Divisibility/ValuationAtNonSplitPrimes.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1086 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [ValuationAtNonSplitPrimes.lean](../../../../../../src/New/UpperBound/Divisibility/ValuationAtNonSplitPrimes.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`liftLoss`](02-liftLoss.md) | def | 58–63 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_raises_neg_divisibilityBound`](03-mem_raises_neg_divisibilityBound.md) | lemma | 66–78 | — | — | ⬜ | *not described yet* |
| 4 | [`markedIndices`](04-markedIndices.md) | def | 81–86 | — | — | ⬜ | *not described yet* |
| 5 | [`neighborExponent`](05-neighborExponent.md) | def | 89–96 | — | — | ⬜ | *not described yet* |
| 6 | [`neighborCharge`](06-neighborCharge.md) | def | 99–106 | — | — | ⬜ | *not described yet* |
| 7 | [`neighborDiagonal`](07-neighborDiagonal.md) | def | 109–114 | — | — | ⬜ | *not described yet* |
| 8 | [`sum_card_boxes_le`](08-sum_card_boxes_le.md) | lemma | 117–145 | — | — | ⬜ | *not described yet* |
| 9 | [`IsMarked.neighborCharge_ne_zero_or_partner`](09-IsMarked.neighborCharge_ne_zero_or_partner.md) | lemma | 148–185 | — | — | ⬜ | *not described yet* |
| 10 | [`IsMarked.exists_eq_mul_neighborDiagonal_mul`](10-IsMarked.exists_eq_mul_neighborDiagonal_mul.md) | lemma | 188–219 | — | — | ⬜ | *not described yet* |
| 11 | [`IsMarked.map_ofSplitPlaces_neighborDiagonal`](11-IsMarked.map_ofSplitPlaces_neighborDiagonal.md) | lemma | 222–251 | — | — | ⬜ | *not described yet* |
| 12 | [`IsMarked.sum_neighborExponent_mul_lastEntry_eq_zero`](12-IsMarked.sum_neighborExponent_mul_lastEntry_eq_zero.md) | lemma | 254–267 | — | — | ⬜ | *not described yet* |
| 13 | [`IsMarked.sum_neighborExponent_add_neighborCharge_le`](13-IsMarked.sum_neighborExponent_add_neighborCharge_le.md) | lemma | 270–310 | — | — | ⬜ | *not described yet* |
| 14 | [`IsMarked.ω_ofSplitPlaces_mem_raises`](14-IsMarked.-_ofSplitPlaces_mem_raises.md) | lemma | 313–381 | — | — | ⬜ | *not described yet* |
| 15 | [`IsMarked.notMem_asIdeal`](15-IsMarked.notMem_asIdeal.md) | lemma | 384–406 | — | — | ⬜ | *not described yet* |
| 16 | [`IsMarked.charUnramifiedAt_rankTwist`](16-IsMarked.charUnramifiedAt_rankTwist.md) | lemma | 409–422 | — | — | ⬜ | *not described yet* |
| 17 | [`IsWeakChainDatum.projOn_translateDatum_eq_self`](17-IsWeakChainDatum.projOn_translateDatum_eq_self.md) | lemma | 425–439 | — | — | ⬜ | *not described yet* |
| 18 | [`IsMarked.norm_baseChange_atUniformizer`](18-IsMarked.norm_baseChange_atUniformizer.md) | lemma | 442–482 | — | — | ⬜ | *not described yet* |
| 19 | [`IsMarked.exists_q_eq_sq`](19-IsMarked.exists_q_eq_sq.md) | lemma | 485–492 | — | — | ⬜ | *not described yet* |
| 20 | [`IsWeakChainDatum.exists_heckePolyOp_lift`](20-IsWeakChainDatum.exists_heckePolyOp_lift.md) | lemma | 495–556 | — | — | ⬜ | *not described yet* |
| 21 | [`heckePolyOp_mul_apply`](21-heckePolyOp_mul_apply.md) | lemma | 559–568 | — | — | ⬜ | *not described yet* |
| 22 | [`IsWeakChainDatum.exists_sum_heckeSplit_lift_eq_smul`](22-IsWeakChainDatum.exists_sum_heckeSplit_lift_eq_smul.md) | lemma | 571–637 | — | — | ⬜ | *not described yet* |
| 23 | [`pow_mul_pow_choose_two_dvd`](23-pow_mul_pow_choose_two_dvd.md) | lemma | 640–659 | — | — | ⬜ | *not described yet* |
| 24 | [`IsWeakChainDatum.exists_sum_heckeSplit_lift_eq_pow_smul`](24-IsWeakChainDatum.exists_sum_heckeSplit_lift_eq_pow_smul.md) | lemma | 662–706 | — | — | ⬜ | *not described yet* |
| 25 | [`IsWeakChainDatum.exists_sum_heckeSplit_chain_eq_pow_smul`](25-IsWeakChainDatum.exists_sum_heckeSplit_chain_eq_pow_smul.md) | lemma | 709–765 | — | — | ⬜ | *not described yet* |
| 26 | [`mul_le_transferExponent`](26-mul_le_transferExponent.md) | lemma | 768–775 | — | — | ⬜ | *not described yet* |
| 27 | [`IsWeakChainDatum.liftKernel_omega_translateDatum_of_mem_maxCompactAt`](27-IsWeakChainDatum.liftKernel_omega_translateDatum_of_mem_maxC.md) | lemma | 778–801 | — | — | ⬜ | *not described yet* |
| 28 | [`IsWeakChainDatum.exists_hecke_transfer`](28-IsWeakChainDatum.exists_hecke_transfer.md) | lemma | 804–844 | — | — | ⬜ | *not described yet* |
| 29 | [`liftTargetRep`](29-liftTargetRep.md) | abbrev | 847–853 | — | — | ⬜ | *not described yet* |
| 30 | [`liftKernel_omega_heckeSplit`](30-liftKernel_omega_heckeSplit.md) | lemma | 856–876 | — | — | ⬜ | *not described yet* |
| 31 | [`liftKernel_lift_heckeSplit`](31-liftKernel_lift_heckeSplit.md) | lemma | 879–886 | — | — | ⬜ | *not described yet* |
| 32 | [`IsMarked.ω_heckeSplit_mem_raises`](32-IsMarked.-_heckeSplit_mem_raises.md) | lemma | 889–918 | — | — | ⬜ | *not described yet* |
| 33 | [`IsWeakChainDatum.exists_lift_eq_chain_scaledHeckeOperator`](33-IsWeakChainDatum.exists_lift_eq_chain_scaledHeckeOperator.md) | lemma | 921–1028 | — | — | ⬜ | *not described yet* |
| 34 | [`IsWeakChainDatum.gaugeLe_scaledHeckeOperator_pow`](34-IsWeakChainDatum.gaugeLe_scaledHeckeOperator_pow.md) | theorem | 1031–1086 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/Divisibility/ChainValuation.lean`](../ChainValuation.lean/README.md) · [`src/New/UpperBound/Objects/CharactersAtLevel.lean`](../../Objects/CharactersAtLevel.lean/README.md)

**Used by files:** [`src/New/UpperBound/Divisibility/LocalDivisibility.lean`](../LocalDivisibility.lean/README.md)
<!-- /frag:index -->
