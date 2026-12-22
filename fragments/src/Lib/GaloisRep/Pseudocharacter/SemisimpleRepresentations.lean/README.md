<!-- frag:readme file src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean -->
# `src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 695 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [SemisimpleRepresentations.lean](../../../../../../src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`PiMatrix`](02-PiMatrix.md) | abbrev | 66–70 | — | — | ⬜ | *not described yet* |
| 3 | [`blockDiagonalAlgHom`](03-blockDiagonalAlgHom.md) | def | 73–85 | — | — | ⬜ | *not described yet* |
| 4 | [`piMatrixUnit`](04-piMatrixUnit.md) | abbrev | 88–91 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_piMatrixUnit`](05-sum_piMatrixUnit.md) | lemma | 94–97 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_mul_mul_eq_of_rank_le`](06-exists_mul_mul_eq_of_rank_le.md) | lemma | 100–119 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `eq_zero_iff_trace_eq_zero_of_isIdempotentElem`, `trace_of_idempotent`](07-eq_zero_iff_trace_eq_zero_of_isIdempotentElem-and-1-more.md) | theorems | 122–138 | — | — | ⬜ | *not described yet* |
| 8 | [`isIdempotentElem_map_piMatrixUnit`](08-isIdempotentElem_map_piMatrixUnit.md) | lemma | 141–147 | — | — | ⬜ | *not described yet* |
| 9 | [`IsTraceNondeg.of_span_piMatrix`](09-IsTraceNondeg.of_span_piMatrix.md) | lemma | 150–174 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_rep_of_trace`](10-exists_rep_of_trace.md) | lemma | 177–218 | — | — | ⬜ | *not described yet* |
| 11 | [`intertwiner`](11-intertwiner.md) | def | 221–226 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `intertwiner_mul_map_piMatrixUnit`, `map_piMatrixUnit_mul_intertwiner`, `intertwiner_mul_piMatrixUnit`, `mul_intertwiner`](12-intertwiner_mul_map_piMatrixUnit-and-3-more.md) | theorems | 229–265 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_piMatrix_retract`](13-exists_piMatrix_retract.md) | lemma | 268–290 | — | — | ⬜ | *not described yet* |
| 14 | [`HasSemiprimeSpan`](14-HasSemiprimeSpan.md) | def | 293–297 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_wedderburn`](15-exists_wedderburn.md) | lemma | 300–354 | — | — | ⬜ | *not described yet* |
| 16 | [`IsTraceNondeg.hasSemiprimeSpan`](16-IsTraceNondeg.hasSemiprimeSpan.md) | lemma | 357–367 | — | — | ⬜ | *not described yet* |
| 17 | [`IsTraceNondeg.comp`](17-IsTraceNondeg.comp.md) | lemma | 370–378 | — | — | ⬜ | *not described yet* |
| 18 | [`IsTraceNondeg.exists_conj_of_trace_eq`](18-IsTraceNondeg.exists_conj_of_trace_eq.md) | lemma | 381–418 | — | — | ⬜ | *not described yet* |
| 19 | [`IsTraceNondeg.continuous_of_trace`](19-IsTraceNondeg.continuous_of_trace.md) | lemma | 421–452 | — | — | ⬜ | *not described yet* |
| 20 | [`New.twistByChar`](20-New.twistByChar.md) | abbrev | 455–475 | — | — | ⬜ | *not described yet* |
| 21 | [`New.IsTraceNondeg.twist`](21-New.IsTraceNondeg.twist.md) | lemma | 478–489 | — | — | ⬜ | *not described yet* |
| 22 | [`New.IsTraceNondeg.exists_cancel_chars`](22-New.IsTraceNondeg.exists_cancel_chars.md) | lemma | 492–564 | — | — | ⬜ | *not described yet* |
| 23 | [`Selmer.IsLatticeIn`](23-Selmer.IsLatticeIn.md) | def | 567–588 | — | — | ⬜ | *not described yet* |
| 24 | [`Selmer.IsLatticeIn.charpoly_eq_map`](24-Selmer.IsLatticeIn.charpoly_eq_map.md) | lemma | 591–604 | — | — | ⬜ | *not described yet* |
| 25 | [`eventually_exists_isLatticeIn`](25-eventually_exists_isLatticeIn.md) | lemma | 607–695 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/DecompositionCompletion.lean`](../../../ClassField/Places/DecompositionCompletion.lean/README.md) · [`src/Lib/General/LinearAlgebra/Eigenvalues.lean`](../../../General/LinearAlgebra/Eigenvalues.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatrixNormBounds.lean`](../../../General/LinearAlgebra/MatrixNormBounds.lean/README.md) · [`src/Lib/General/NumberTheory/CoefficientRings.lean`](../../../General/NumberTheory/CoefficientRings.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Pseudocharacter/Pseudorepresentations.lean`](../Pseudorepresentations.lean/README.md) · [`src/Lib/PadicHodge/Limit/CrystallineLimit.lean`](../../../PadicHodge/Limit/CrystallineLimit.lean/README.md)
<!-- /frag:index -->
