<!-- frag:readme file src/Lib/Weil/Unramified/HeckeGL.lean -->
# `src/Lib/Weil/Unramified/HeckeGL.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 727 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [HeckeGL.lean](../../../../../../src/Lib/Weil/Unramified/HeckeGL.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance : CompactSpace 𝒪[LocField w]`, `instance : CompactSpace (localIntGL n w)`, `localCongruence`](02-instance-CompactSpace-O-LocField-w-and-2-more.md) | definitions | 68–83 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_localCongruence`](03-mem_localCongruence.md) | lemma | 86–101 | — | — | ⬜ | *not described yet* |
| 4 | [`isOpen_localCongruence`](04-isOpen_localCongruence.md) | lemma | 104–115 | — | — | ⬜ | *not described yet* |
| 5 | [`mem_localCongruence_zero`](05-mem_localCongruence_zero.md) | lemma | 118–131 | — | — | ⬜ | *not described yet* |
| 6 | [`eventually_localCongruence_subset`](06-eventually_localCongruence_subset.md) | lemma | 134–146 | — | — | ⬜ | *not described yet* |
| 7 | [`pow_pow_mem_localCongruence`](07-pow_pow_mem_localCongruence.md) | lemma | 149–177 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `residueOrZero`, `residueKer`](08-residueOrZero-and-1-more.md) | definitions | 180–191 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `residueOrZero_coe`, `residueOrZero_eq_zero`, `residueOrZero_eq_zero_iff_lt`](09-residueOrZero_coe-and-2-more.md) | theorems | 194–209 | — | — | ⬜ | *not described yet* |
| 10 | [`map_residueOrZero_mul`](10-map_residueOrZero_mul.md) | lemma | 212–221 | — | — | ⬜ | *not described yet* |
| 11 | [`card_sub_rank_eq_finrank_ker`](11-card_sub_rank_eq_finrank_ker.md) | lemma | 224–229 | — | — | ⬜ | *not described yet* |
| 12 | [`index_stabilizer_line`](12-index_stabilizer_line.md) | lemma | 232–248 | — | — | ⬜ | *not described yet* |
| 13 | [`diagGL_ite_mem_basicDoubleCoset`](13-diagGL_ite_mem_basicDoubleCoset.md) | lemma | 251–261 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `finrank_residueKer_diagGL`, `diagGL_mem_basicDoubleCoset`](14-finrank_residueKer_diagGL-and-1-more.md) | theorems | 264–280 | — | — | ⬜ | *not described yet* |
| 15 | [`mul_mul_mem_basicDoubleCoset`](15-mul_mul_mem_basicDoubleCoset.md) | lemma | 283–292 | — | — | ⬜ | *not described yet* |
| 16 | [`v_mul_inv_le_one_iff`](16-v_mul_inv_le_one_iff.md) | lemma | 295–333 | — | — | ⬜ | *not described yet* |
| 17 | [`mul_inv_mem_localIntGL_iff`](17-mul_inv_mem_localIntGL_iff.md) | lemma | 336–353 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_residueKer_eq_and_inv_mul_mem_localIntGL`](18-exists_residueKer_eq_and_inv_mul_mem_localIntGL.md) | lemma | 356–387 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_card_eq_finrank`](19-exists_card_eq_finrank.md) | lemma | 390–393 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_mem_basicDoubleCoset_residueKer_eq`](20-exists_mem_basicDoubleCoset_residueKer_eq.md) | lemma | 396–411 | — | — | ⬜ | *not described yet* |
| 21 | [`basicCosetRep`](21-basicCosetRep.md) | def | 414–419 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `basicCosetRep_mem_basicDoubleCoset`, `residueKer_basicCosetRep`, `basicCosetRep_mem_and_residueKer_eq`](22-basicCosetRep_mem_basicDoubleCoset-and-2-more.md) | theorems | 422–436 | — | — | ⬜ | *not described yet* |
| 23 | [`finrank_residueKer`](23-finrank_residueKer.md) | lemma | 439–455 | — | — | ⬜ | *not described yet* |
| 24 | [`basicDoubleCoset_eq`](24-basicDoubleCoset_eq.md) | lemma | 458–473 | — | — | ⬜ | *not described yet* |
| 25 | [`le_card_of_mem_basicDoubleCoset`](25-le_card_of_mem_basicDoubleCoset.md) | lemma | 476–478 | — | — | ⬜ | *not described yet* |
| 26 | [`instance : Fintype (Submodule (ResField w) (n → ResField w))`](26-instance-Fintype-Submodule-ResField-w-n-ResField-w.md) | instance | 481–482 | — | — | ⬜ | *not described yet* |
| 27 | [`transposeGL_mem_basicDoubleCoset`](27-transposeGL_mem_basicDoubleCoset.md) | lemma | 485–490 | — | — | ⬜ | *not described yet* |
| 28 | [`isHeckeFunction_basicDoubleCoset`](28-isHeckeFunction_basicDoubleCoset.md) | lemma | 493–504 | — | — | ⬜ | *not described yet* |
| 29 | [`indicator_basicDoubleCoset_mul_inv`](29-indicator_basicDoubleCoset_mul_inv.md) | lemma | 507–512 | — | — | ⬜ | *not described yet* |
| 30 | [`heckeFun_basicDoubleCoset_inv`](30-heckeFun_basicDoubleCoset_inv.md) | lemma | 515–556 | — | — | ⬜ | *not described yet* |
| 31 | [`heckeGL_eq_sum`](31-heckeGL_eq_sum.md) | lemma | 559–590 | — | — | ⬜ | *not described yet* |
| 32 | [`scalar_mul_mem_basicDoubleCoset_iff`](32-scalar_mul_mem_basicDoubleCoset_iff.md) | lemma | 593–611 | — | — | ⬜ | *not described yet* |
| 33 | [`heckeGL_dual`](33-heckeGL_dual.md) | lemma | 614–644 | — | — | ⬜ | *not described yet* |
| 34 | [`heckeGL_zero`](34-heckeGL_zero.md) | lemma | 647–663 | — | — | ⬜ | *not described yet* |
| 35 | [`sub_one_mem_span_iff_atPlace`](35-sub_one_mem_span_iff_atPlace.md) | lemma | 666–690 | — | — | ⬜ | *not described yet* |
| 36 | [`inf_supportedOn_le_principalLevel`](36-inf_supportedOn_le_principalLevel.md) | lemma | 693–706 | — | — | ⬜ | *not described yet* |
| 37 | [`block_embFin`](37-block_embFin.md) | lemma | 709–727 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/CongruenceLevels.lean`](../../../Adelic/Unitary/CongruenceLevels.lean/README.md) · [`src/Lib/LocalGL/Iwahori/ParahoricStructure.lean`](../../../LocalGL/Iwahori/ParahoricStructure.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/Cuspidality.lean`](../../../Adelic/AutomorphicForms/Cuspidality.lean/README.md) · [`src/Lib/Adelic/TraceFormula/TestFunction.lean`](../../../Adelic/TraceFormula/TestFunction.lean/README.md) · [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../../General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/LocalGL/Iwahori/HeckeDegrees.lean`](../../../LocalGL/Iwahori/HeckeDegrees.lean/README.md) · [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../../../Shimura/HeckeTower/HeckeData.lean/README.md) · [`src/Lib/SiegelWeil/NeighbourLattices.lean`](../../../SiegelWeil/NeighbourLattices.lean/README.md) · [`src/Lib/Weil/Unramified/SplitHecke.lean`](../SplitHecke.lean/README.md) · [`src/New/Congruences/FirstOrder/OnePrime.lean`](../../../../New/Congruences/FirstOrder/OnePrime.lean/README.md)
<!-- /frag:index -->
