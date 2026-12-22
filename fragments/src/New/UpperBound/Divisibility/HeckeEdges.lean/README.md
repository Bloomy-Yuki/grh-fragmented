<!-- frag:readme file src/New/UpperBound/Divisibility/HeckeEdges.lean -->
# `src/New/UpperBound/Divisibility/HeckeEdges.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 922 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [HeckeEdges.lean](../../../../../../src/New/UpperBound/Divisibility/HeckeEdges.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `valuationRingAt`, `localGL`](02-valuationRingAt-and-1-more.md) | definitions | 62–68 | — | — | ⬜ | *not described yet* |
| 3 | [`localGL_mem_localIntGL_iff`](03-localGL_mem_localIntGL_iff.md) | lemma | 71–80 | — | — | ⬜ | *not described yet* |
| 4 | [`atPlace_embFin`](04-atPlace_embFin.md) | lemma | 83–87 | — | — | ⬜ | *not described yet* |
| 5 | [`latticeGL`](05-latticeGL.md) | def | 90–93 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `latticeGL_apply`, `localGL_mem_localIntGL_iff_mem_range`, `localGL_latticeGL_mem_localIntGL`](06-latticeGL_apply-and-2-more.md) | theorems | 96–114 | — | — | ⬜ | *not described yet* |
| 7 | [`blockScaling`](07-blockScaling.md) | def | 117–121 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `coe_blockScaling`, `coe_blockScaling_inv`](08-coe_blockScaling-and-1-more.md) | theorems | 124–133 | — | — | ⬜ | *not described yet* |
| 9 | [`blockScaling_mem_basicDoubleCoset`](09-blockScaling_mem_basicDoubleCoset.md) | lemma | 136–150 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_parahoric_twoBlock_iff`](10-mem_parahoric_twoBlock_iff.md) | lemma | 153–161 | — | — | ⬜ | *not described yet* |
| 11 | [`conj_blockScaling_mem_localIntGL_iff`](11-conj_blockScaling_mem_localIntGL_iff.md) | lemma | 164–198 | — | — | ⬜ | *not described yet* |
| 12 | [`conj_mem_localIntGL_of_transposeGL_mem_parahoric`](12-conj_mem_localIntGL_of_transposeGL_mem_parahoric.md) | lemma | 201–223 | — | — | ⬜ | *not described yet* |
| 13 | [`edgeStep`](13-edgeStep.md) | def | 226–236 | — | — | ⬜ | *not described yet* |
| 14 | [`natCast_mem_of_valuation_eq`](14-natCast_mem_of_valuation_eq.md) | lemma | 239–243 | — | — | ⬜ | *not described yet* |
| 15 | [`edgeStep_mem_basicDoubleCoset`](15-edgeStep_mem_basicDoubleCoset.md) | lemma | 246–258 | — | — | ⬜ | *not described yet* |
| 16 | [`edgeStep_inv_mul_mem_localIntGL_iff`](16-edgeStep_inv_mul_mem_localIntGL_iff.md) | lemma | 261–269 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_edgeStep_eq`](17-exists_edgeStep_eq.md) | lemma | 272–302 | — | — | ⬜ | *not described yet* |
| 18 | [`ClassEdges`](18-ClassEdges.md) | abbrev | 305–309 | — | — | ⬜ | *not described yet* |
| 19 | [`HeckeEdges`](19-HeckeEdges.md) | structure | 312–344 | — | — | ⬜ | *not described yet* |
| 20 | [`atPlace_mem_localIntGL_of_isLevel`](20-atPlace_mem_localIntGL_of_isLevel.md) | lemma | 347–352 | — | — | ⬜ | *not described yet* |
| 21 | [`nonempty_heckeEdges`](21-nonempty_heckeEdges.md) | lemma | 355–389 | — | — | ⬜ | *not described yet* |
| 22 | [`embFin_rationalPart`](22-embFin_rationalPart.md) | lemma | 392–404 | — | — | ⬜ | *not described yet* |
| 23 | [`rationalPart_eq`](23-rationalPart_eq.md) | lemma | 407–413 | — | — | ⬜ | *not described yet* |
| 24 | [`localGL_rationalPart_mem_localIntGL`](24-localGL_rationalPart_mem_localIntGL.md) | lemma | 416–428 | — | — | ⬜ | *not described yet* |
| 25 | [`eq_of_origin_eq_of_mem_parahoric`](25-eq_of_origin_eq_of_mem_parahoric.md) | lemma | 431–486 | — | — | ⬜ | *not described yet* |
| 26 | [`heckeSplit_apply_rep`](26-heckeSplit_apply_rep.md) | lemma | 489–531 | — | — | ⬜ | *not described yet* |
| 27 | [`smul_transpose_map_eq_letterMatrix`](27-smul_transpose_map_eq_letterMatrix.md) | lemma | 534–600 | — | — | ⬜ | *not described yet* |
| 28 | [`kroneckerPi_symPowMatrix_eq_letterRep`](28-kroneckerPi_symPowMatrix_eq_letterRep.md) | lemma | 603–623 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_schur_eq_symPowMatrix`](29-exists_schur_eq_symPowMatrix.md) | lemma | 626–645 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_weylIndex_equiv`](30-exists_weylIndex_equiv.md) | lemma | 648–689 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_schur_eq_map`](31-exists_schur_eq_map.md) | lemma | 692–736 | — | — | ⬜ | *not described yet* |
| 32 | [`weightRep_column_apply`](32-weightRep_column_apply.md) | lemma | 739–751 | — | — | ⬜ | *not described yet* |
| 33 | [`sourceFormOfValues`](33-sourceFormOfValues.md) | def | 754–762 | — | — | ⬜ | *not described yet* |
| 34 | [`sourceFormOfValues_apply_rep`](34-sourceFormOfValues_apply_rep.md) | lemma | 765–773 | — | — | ⬜ | *not described yet* |
| 35 | [`range_sourceFormOfValues`](35-range_sourceFormOfValues.md) | lemma | 776–804 | — | — | ⬜ | *not described yet* |
| 36 | [`isOntoUpToColength_scaledHeckeOperator_of_frobeniusCycle`](36-isOntoUpToColength_scaledHeckeOperator_of_frobeniusCycle.md) | lemma | 807–922 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/Divisibility/MarkedPrimes.lean`](../MarkedPrimes.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/ElementaryDivisorTheorem.lean`](../../ElementaryDivisors/ElementaryDivisorTheorem.lean/README.md)

**Used by files:** [`src/New/UpperBound/Divisibility/MarkOperator.lean`](../MarkOperator.lean/README.md)
<!-- /frag:index -->
