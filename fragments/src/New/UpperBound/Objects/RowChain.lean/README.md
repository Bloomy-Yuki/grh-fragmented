<!-- frag:readme file src/New/UpperBound/Objects/RowChain.lean -->
# `src/New/UpperBound/Objects/RowChain.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 493 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [RowChain.lean](../../../../../../src/New/UpperBound/Objects/RowChain.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–38 | — | — | ⬜ | *not described yet* |
| 2 | [`New.blockNumber`](02-New.blockNumber.md) | def | 41–45 | — | — | ⬜ | *not described yet* |
| 3 | [`New.blockNumber_eq_zero_iff`](03-New.blockNumber_eq_zero_iff.md) | lemma | 48–58 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `instance (j : ℕ) : Nonempty (D.Y j)`, `FormY`](04-instance-j-N-Nonempty-D.Y-j-and-1-more.md) | definitions | 61–70 | — | — | ⬜ | *not described yet* |
| 5 | [`harmonicY`](05-harmonicY.md) | abbrev | 73–79 | — | — | ⬜ | *not described yet* |
| 6 | [`datumY`](06-datumY.md) | abbrev | 82–86 | — | — | ⬜ | *not described yet* |
| 7 | [`paramsCorrespond_paramY`](07-paramsCorrespond_paramY.md) | lemma | 89–96 | — | — | ⬜ | *not described yet* |
| 8 | [`isArrow_datumY`](08-isArrow_datumY.md) | lemma | 99–112 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `isArrow_thetaKernelY_datumY`, `isArrow_swap_thetaKernelY_datumY`](09-isArrow_thetaKernelY_datumY-and-1-more.md) | theorems | 115–129 | — | — | ⬜ | *not described yet* |
| 10 | [`liftY`](10-liftY.md) | def | 132–137 | — | — | ⬜ | *not described yet* |
| 11 | [`lastResidueLevel`](11-lastResidueLevel.md) | def | 140–149 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `mem_lastResidueLevel`, `eq_one_of_mem_lastResidueLevel`](12-mem_lastResidueLevel-and-1-more.md) | theorems | 152–166 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_parabolic_of_mem_lastResidueLevel`](13-mem_parabolic_of_mem_lastResidueLevel.md) | lemma | 169–181 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `lastLevel`, `lowerChainUpTo`, `lowerChain`](14-lastLevel-and-2-more.md) | definitions | 184–201 | — | — | ⬜ | *not described yet* |
| 15 | [`det_toSquareBlock_toBlocks₁₁`](15-det_toSquareBlock_toBlocks11.md) | lemma | 204–213 | — | — | ⬜ | *not described yet* |
| 16 | [`det_eq_det_toBlocks₁₁_mul`](16-det_eq_det_toBlocks11_mul.md) | lemma | 216–223 | — | — | ⬜ | *not described yet* |
| 17 | [`formRep_liftY`](17-formRep_liftY.md) | lemma | 226–258 | — | — | ⬜ | *not described yet* |
| 18 | [`formRep_lowerChainUpTo_eq_lowerChainUpTo_smul`](18-formRep_lowerChainUpTo_eq_lowerChainUpTo_smul.md) | lemma | 261–342 | — | — | ⬜ | *not described yet* |
| 19 | [`algFormRep_lowerChain`](19-algFormRep_lowerChain.md) | lemma | 345–379 | — | — | ⬜ | *not described yet* |
| 20 | [`lastLevelChar`](20-lastLevelChar.md) | def | 382–394 | — | — | ⬜ | *not described yet* |
| 21 | [`lowerChain_mem_levelSpace`](21-lowerChain_mem_levelSpace.md) | lemma | 397–431 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `lowerChainAtLevel`, `firstBlockLift`](22-lowerChainAtLevel-and-1-more.md) | definitions | 434–447 | — | — | ⬜ | *not described yet* |
| 23 | [`lowerChain_principalRep`](23-lowerChain_principalRep.md) | lemma | 450–493 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/Objects/Rows.lean`](../Rows.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/DeepLevelVanishing.lean`](../../../Determinant/AuxiliaryForms/DeepLevelVanishing.lean/README.md) · [`src/New/Determinant/Chain/TriangleNorms.lean`](../../../Determinant/Chain/TriangleNorms.lean/README.md) · [`src/New/UpperBound/Seesaw/UnfoldingStages.lean`](../../Seesaw/UnfoldingStages.lean/README.md) · [`src/New/UpperBound/Size/ArchimedeanSize.lean`](../../Size/ArchimedeanSize.lean/README.md)
<!-- /frag:index -->
