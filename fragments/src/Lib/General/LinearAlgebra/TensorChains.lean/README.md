<!-- frag:readme file src/Lib/General/LinearAlgebra/TensorChains.lean -->
# `src/Lib/General/LinearAlgebra/TensorChains.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 345 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [TensorChains.lean](../../../../../../src/Lib/General/LinearAlgebra/TensorChains.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–37 | — | — | ⬜ | *not described yet* |
| 2 | [`New.compUpTo`](02-New.compUpTo.md) | def | 40–45 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `New.compUpTo_zero_apply`, `New.compUpTo_succ_apply`](03-New.compUpTo_zero_apply-and-1-more.md) | theorems | 48–60 | — | — | ⬜ | *not described yet* |
| 4 | [`New.exists_GL_smul_single`](04-New.exists_GL_smul_single.md) | lemma | 63–73 | — | — | ⬜ | *not described yet* |
| 5 | [`New.index_stabilizer_GL_vector`](05-New.index_stabilizer_GL_vector.md) | lemma | 76–93 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `New.TensorChain`, `pure`](06-New.TensorChain-and-1-more.md) | definitions | 96–127 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `pure_zero`, `pure_succ`](07-pure_zero-and-1-more.md) | theorems | 130–135 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `liftInPairs`, `lift`](08-liftInPairs-and-1-more.md) | definitions | 138–150 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `lift_zero_apply`, `lift_succ_tmul`, `lift_pure`](09-lift_zero_apply-and-2-more.md) | theorems | 153–169 | — | — | ⬜ | *not described yet* |
| 10 | [`lift_sub`](10-lift_sub.md) | lemma | 172–184 | — | — | ⬜ | *not described yet* |
| 11 | [`map`](11-map.md) | def | 187–191 | — | — | ⬜ | *not described yet* |
| 12 | [`map_pure`](12-map_pure.md) | lemma | 194–198 | — | — | ⬜ | *not described yet* |
| 13 | [`pure_smul`](13-pure_smul.md) | lemma | 201–210 | — | — | ⬜ | *not described yet* |
| 14 | [`pure_congr`](14-pure_congr.md) | lemma | 213–216 | — | — | ⬜ | *not described yet* |
| 15 | [`pure_sum`](15-pure_sum.md) | lemma | 219–240 | — | — | ⬜ | *not described yet* |
| 16 | [`liftInPairs_tmul`](16-liftInPairs_tmul.md) | lemma | 243–247 | — | — | ⬜ | *not described yet* |
| 17 | [`compUpTo_liftInPairs_tmul`](17-compUpTo_liftInPairs_tmul.md) | lemma | 250–262 | — | — | ⬜ | *not described yet* |
| 18 | [`ofPairs`](18-ofPairs.md) | def | 265–270 | — | — | ⬜ | *not described yet* |
| 19 | [`lift_ofPairs`](19-lift_ofPairs.md) | lemma | 273–290 | — | — | ⬜ | *not described yet* |
| 20 | [`map_ofPairs`](20-map_ofPairs.md) | lemma | 293–309 | — | — | ⬜ | *not described yet* |
| 21 | [`New.tensor_eq_zero_of_separating`](21-New.tensor_eq_zero_of_separating.md) | lemma | 312–345 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Limit/TraceLimit.lean`](../../../PadicHodge/Limit/TraceLimit.lean/README.md) · [`src/Lib/Weil/DualPair/TwoEdges.lean`](../../../Weil/DualPair/TwoEdges.lean/README.md) · [`src/New/Spanning/Frames/FixedLines.lean`](../../../../New/Spanning/Frames/FixedLines.lean/README.md) · [`src/New/UpperBound/Objects/LiftLawsModuloN.lean`](../../../../New/UpperBound/Objects/LiftLawsModuloN.lean/README.md) · [`src/New/UpperBound/Seesaw/AdmissibleCombinations.lean`](../../../../New/UpperBound/Seesaw/AdmissibleCombinations.lean/README.md)
<!-- /frag:index -->
