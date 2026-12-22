<!-- frag:readme file src/Lib/Weil/DualPair/KernelDecay.lean -->
# `src/Lib/Weil/DualPair/KernelDecay.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 626 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [KernelDecay.lean](../../../../../../src/Lib/Weil/DualPair/KernelDecay.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [`Space.rankOneMaps`](02-Space.rankOneMaps.md) | abbrev | 71–78 | — | — | ⬜ | *not described yet* |
| 3 | [`IsShortPair`](03-IsShortPair.md) | structure | 81–105 | — | — | ⬜ | *not described yet* |
| 4 | [`Space.move_vecAtPoint_col`](04-Space.move_vecAtPoint_col.md) | lemma | 108–121 | — | — | ⬜ | *not described yet* |
| 5 | [`Space.mem_adelicPoints_span_col_iff`](05-Space.mem_adelicPoints_span_col_iff.md) | lemma | 124–140 | — | — | ⬜ | *not described yet* |
| 6 | [`coordMatrix_rankOneMaps`](06-coordMatrix_rankOneMaps.md) | lemma | 143–164 | — | — | ⬜ | *not described yet* |
| 7 | [`col_rankOneMaps_mem_latticeBall`](07-col_rankOneMaps_mem_latticeBall.md) | lemma | 167–206 | — | — | ⬜ | *not described yet* |
| 8 | [`isotropic_span_rankOneMaps`](08-isotropic_span_rankOneMaps.md) | lemma | 209–227 | — | — | ⬜ | *not described yet* |
| 9 | [`mem_span_rankOneMaps_iff`](09-mem_span_rankOneMaps_iff.md) | lemma | 230–244 | — | — | ⬜ | *not described yet* |
| 10 | [`IsShortPair.invariant_span`](10-IsShortPair.invariant_span.md) | lemma | 247–258 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_norm_schrodingerOp_le_of_isShortPair`](11-exists_norm_schrodingerOp_le_of_isShortPair.md) | lemma | 261–318 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_norm_pairWeil_schrodingerOp_mul_pow_le`](12-exists_norm_pairWeil_schrodingerOp_mul_pow_le.md) | lemma | 321–382 | — | — | ⬜ | *not described yet* |
| 13 | [`pairTheta_decay_of_onto`](13-pairTheta_decay_of_onto.md) | lemma | 385–432 | — | — | ⬜ | *not described yet* |
| 14 | [`pairTheta_decay_of_injective`](14-pairTheta_decay_of_injective.md) | lemma | 435–484 | — | — | ⬜ | *not described yet* |
| 15 | [`Rows.modulusResidue`](15-Rows.modulusResidue.md) | def | 487–499 | — | — | ⬜ | *not described yet* |
| 16 | [`Rows.modulusResidue_reduction`](16-Rows.modulusResidue_reduction.md) | lemma | 502–507 | — | — | ⬜ | *not described yet* |
| 17 | [`Rows.isPrimitiveMatrix_of_liftFn_ne_zero`](17-Rows.isPrimitiveMatrix_of_liftFn_ne_zero.md) | lemma | 510–544 | — | — | ⬜ | *not described yet* |
| 18 | [`Space.height_sum_le`](18-Space.height_sum_le.md) | lemma | 547–550 | — | — | ⬜ | *not described yet* |
| 19 | [`modDatum_eq_sum`](19-modDatum_eq_sum.md) | lemma | 553–563 | — | — | ⬜ | *not described yet* |
| 20 | [`pairTheta_modDatum_decay`](20-pairTheta_modDatum_decay.md) | lemma | 566–592 | — | — | ⬜ | *not described yet* |
| 21 | [`pairTheta_modDatum_decay_of_rightInv`](21-pairTheta_modDatum_decay_of_rightInv.md) | lemma | 595–626 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/ShortIsotropicVectors.lean`](../ShortIsotropicVectors.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaLiftConvergence.lean`](../ThetaLiftConvergence.lean/README.md)

**Used by files:** [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/General/Algebra/LevelModulus.lean`](../../../General/Algebra/LevelModulus.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaIntegrals.lean`](../ThetaIntegrals.lean/README.md)
<!-- /frag:index -->
