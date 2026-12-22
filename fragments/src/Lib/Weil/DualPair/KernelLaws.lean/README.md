<!-- frag:readme file src/Lib/Weil/DualPair/KernelLaws.lean -->
# `src/Lib/Weil/DualPair/KernelLaws.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 600 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [KernelLaws.lean](../../../../../../src/Lib/Weil/DualPair/KernelLaws.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`Modulus.reductionGL`](02-Modulus.reductionGL.md) | def | 60–63 | — | — | ⬜ | *not described yet* |
| 3 | [`Modulus.factor_reductionGL`](03-Modulus.factor_reductionGL.md) | lemma | 66–70 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `modKernelStdSpace`, `vacuumDatum`, `renameRowsCols`](04-modKernelStdSpace-and-2-more.md) | definitions | 73–91 | — | — | ⬜ | *not described yet* |
| 5 | [`modKernelBilin`](05-modKernelBilin.md) | def | 94–104 | — | — | ⬜ | *not described yet* |
| 6 | [`modKernelBilin_apply`](06-modKernelBilin_apply.md) | lemma | 107–111 | — | — | ⬜ | *not described yet* |
| 7 | [`pairWeil_twist`](07-pairWeil_twist.md) | lemma | 114–123 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `pairTheta_twist`, `modKernel_twist`](08-pairTheta_twist-and-1-more.md) | theorems | 126–142 | — | — | ⬜ | *not described yet* |
| 9 | [`pairWeil_modDatum_stdLevel`](09-pairWeil_modDatum_stdLevel.md) | lemma | 145–175 | — | — | ⬜ | *not described yet* |
| 10 | [`modKernel_mul_stdLevel_left`](10-modKernel_mul_stdLevel_left.md) | lemma | 178–196 | — | — | ⬜ | *not described yet* |
| 11 | [`modKernel_mul_stdLevel_right`](11-modKernel_mul_stdLevel_right.md) | lemma | 199–217 | — | — | ⬜ | *not described yet* |
| 12 | [`Modulus.liftFn_mul_blocks`](12-Modulus.liftFn_mul_blocks.md) | lemma | 220–235 | — | — | ⬜ | *not described yet* |
| 13 | [`boxProd_integrated_schrodingerOp_liftFn`](13-boxProd_integrated_schrodingerOp_liftFn.md) | lemma | 238–259 | — | — | ⬜ | *not described yet* |
| 14 | [`modKernel_block_right`](14-modKernel_block_right.md) | lemma | 262–292 | — | — | ⬜ | *not described yet* |
| 15 | [`modKernel_sum_right`](15-modKernel_sum_right.md) | lemma | 295–306 | — | — | ⬜ | *not described yet* |
| 16 | [`modKernel_sum_left`](16-modKernel_sum_left.md) | lemma | 309–334 | — | — | ⬜ | *not described yet* |
| 17 | [`stdKernel_sum_right`](17-stdKernel_sum_right.md) | lemma | 337–346 | — | — | ⬜ | *not described yet* |
| 18 | [`stdKernel_sum_left`](18-stdKernel_sum_left.md) | lemma | 349–358 | — | — | ⬜ | *not described yet* |
| 19 | [`Modulus.normNegOne`](19-Modulus.normNegOne.md) | def | 361–364 | — | — | ⬜ | *not described yet* |
| 20 | [`map_negSource_modDatum`](20-map_negSource_modDatum.md) | lemma | 367–411 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_conj_modKernel_eq_mul_modKernel_neg`](21-exists_conj_modKernel_eq_mul_modKernel_neg.md) | lemma | 414–434 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_stdKernel_neg_left`](22-exists_stdKernel_neg_left.md) | lemma | 437–467 | — | — | ⬜ | *not described yet* |
| 23 | [`modDatum_factor`](23-modDatum_factor.md) | lemma | 470–511 | — | — | ⬜ | *not described yet* |
| 24 | [`modKernel_factor`](24-modKernel_factor.md) | lemma | 514–522 | — | — | ⬜ | *not described yet* |
| 25 | [`modKernel_reindex`](25-modKernel_reindex.md) | lemma | 525–570 | — | — | ⬜ | *not described yet* |
| 26 | [`Rows.modKernelStdSpace_block`](26-Rows.modKernelStdSpace_block.md) | lemma | 573–600 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/FiniteAction.lean`](../FiniteAction.lean/README.md)

**Used by files:** [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/General/Algebra/LevelModulus.lean`](../../../General/Algebra/LevelModulus.lean/README.md) · [`src/Lib/Weil/DualPair/Flip.lean`](../Flip.lean/README.md) · [`src/Lib/Weil/Seesaw.lean`](../../Seesaw.lean/README.md) · [`src/New/UpperBound/Kernels/ThetaLiftGauge.lean`](../../../../New/UpperBound/Kernels/ThetaLiftGauge.lean/README.md)
<!-- /frag:index -->
