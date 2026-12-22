<!-- frag:readme file src/Lib/PadicHodge/Limit/TraceLimit.lean -->
# `src/Lib/PadicHodge/Limit/TraceLimit.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 963 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [TraceLimit.lean](../../../../../../src/Lib/PadicHodge/Limit/TraceLimit.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–96 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Period.exists_norm_thetaBdR_mul_le`](02-New.Period.exists_norm_thetaBdR_mul_le.md) | lemma | 99–150 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Period.jumpProjector`](03-New.Period.jumpProjector.md) | def | 153–157 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Period.sum_thetaBdR_mul_trace_eq_jump_of_isHodgeFrame`](04-New.Period.sum_thetaBdR_mul_trace_eq_jump_of_isHodgeFrame.md) | lemma | 159–231 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Period.map_mulVec_apply_eq_smul_of_isHodgeFrame`](05-New.Period.map_mulVec_apply_eq_smul_of_isHodgeFrame.md) | lemma | 234–273 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Period.exists_uniform_trace_sum_eq_jump`](06-New.Period.exists_uniform_trace_sum_eq_jump.md) | lemma | 275–340 | — | — | ⬜ | *not described yet* |
| 7 | [`New.GaloisRep.eventually_trace_sub_sum_mem_closedBall`](07-New.GaloisRep.eventually_trace_sub_sum_mem_closedBall.md) | lemma | 343–379 | — | — | ⬜ | *not described yet* |
| 8 | [`New.GaloisRep.matrix_eq_zero_of_relation_of_limit`](08-New.GaloisRep.matrix_eq_zero_of_relation_of_limit.md) | lemma | 382–417 | — | — | ⬜ | *not described yet* |
| 9 | [`New.GaloisRep.exists_periodTensorMap_eq_linearFrob`](09-New.GaloisRep.exists_periodTensorMap_eq_linearFrob.md) | lemma | 420–453 | — | — | ⬜ | *not described yet* |
| 10 | [`tateTwistHom`](10-tateTwistHom.md) | def | 456–467 | — | — | ⬜ | *not described yet* |
| 11 | [`viaGroupRing_tateTwistHom`](11-viaGroupRing_tateTwistHom.md) | lemma | 470–476 | — | — | ⬜ | *not described yet* |
| 12 | [`finite_setOf_jump_ne_zero`](12-finite_setOf_jump_ne_zero.md) | lemma | 479–499 | — | — | ⬜ | *not described yet* |
| 13 | [`isCrystallineUpTo_tateTwistHom`](13-isCrystallineUpTo_tateTwistHom.md) | lemma | 502–516 | — | — | ⬜ | *not described yet* |
| 14 | [`IsTraceLimit`](14-IsTraceLimit.md) | structure | 519–537 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `_root_.New.Period.nonempty_adicBasis_span_natCast`, `eventually_norm_trace_sub_le`](15-_root_.New.Period.nonempty_adicBasis_span_natCast-and-1-more.md) | theorems | 540–559 | — | — | ⬜ | *not described yet* |
| 16 | [`finite_setOf_jump_approx_ne_zero`](16-finite_setOf_jump_approx_ne_zero.md) | lemma | 562–575 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_isCrystallineUpTo_tateTwistHom`](17-exists_isCrystallineUpTo_tateTwistHom.md) | lemma | 578–608 | — | — | ⬜ | *not described yet* |
| 18 | [`isCrystalline`](18-isCrystalline.md) | lemma | 611–622 | — | — | ⬜ | *not described yet* |
| 19 | [`isGoodAt`](19-isGoodAt.md) | theorem | 625–636 | — | — | ⬜ | *not described yet* |
| 20 | [`tendsto_jump`](20-tendsto_jump.md) | theorem | 639–700 | — | — | ⬜ | *not described yet* |
| 21 | [`jumpsRelAt`](21-jumpsRelAt.md) | theorem | 703–715 | — | — | ⬜ | *not described yet* |
| 22 | [`eq_zero_of_relation`](22-eq_zero_of_relation.md) | lemma | 718–736 | — | — | ⬜ | *not described yet* |
| 23 | [`periodTensorMap_sum_lTensor_eq`](23-periodTensorMap_sum_lTensor_eq.md) | lemma | 739–778 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_periodTensorMap_eq_and_lift_eq`](24-exists_periodTensorMap_eq_and_lift_eq.md) | lemma | 781–811 | — | — | ⬜ | *not described yet* |
| 25 | [`isKilledBy`](25-isKilledBy.md) | theorem | 814–914 | — | — | ⬜ | *not described yet* |
| 26 | [`polyKillsAt`](26-polyKillsAt.md) | theorem | 917–933 | — | — | ⬜ | *not described yet* |
| 27 | [`local_clauses_of_trace_limit`](27-local_clauses_of_trace_limit.md) | lemma | 936–963 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Main/LocalConditions.lean`](../../../GaloisRep/Main/LocalConditions.lean/README.md) · [`src/Lib/General/LinearAlgebra/TensorChains.lean`](../../../General/LinearAlgebra/TensorChains.lean/README.md) · [`src/Lib/PadicHodge/Limit/CrystallineLimit.lean`](../CrystallineLimit.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/CuspidalTypes.lean`](../../../GaloisRep/Main/CuspidalTypes.lean/README.md)
<!-- /frag:index -->
