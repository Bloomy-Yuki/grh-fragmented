<!-- frag:readme file src/Lib/General/LinearAlgebra/BlockEmbeddings.lean -->
# `src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 447 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [BlockEmbeddings.lean](../../../../../../src/Lib/General/LinearAlgebra/BlockEmbeddings.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`inclMatrix_mulVecLin_injective`](02-inclMatrix_mulVecLin_injective.md) | lemma | 51–53 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_GL_mul_inclMatrix`](03-exists_GL_mul_inclMatrix.md) | lemma | 56–74 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `map_inclMatrix`, `inclMatrix_transpose_mul`, `inclMatrix_transpose_mul_self`, `inclMatrix_transpose_mul_cancel_left`](04-map_inclMatrix-and-3-more.md) | theorems | 77–117 | — | — | ⬜ | *not described yet* |
| 5 | [`residueDatum`](05-residueDatum.md) | def | 120–128 | — | — | ⬜ | *not described yet* |
| 6 | [`extendGL`](06-extendGL.md) | def | 131–143 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `extendGL_mul_inclMatrix`, `submatrix_extendGL`, `extendGL_apply_of_notMem_range`, `submatrix_extendGL_and_apply_of_notMem_range`, `extendGL_injective`, `mem_stabilizer_col_iff`](07-extendGL_mul_inclMatrix-and-5-more.md) | theorems | 146–189 | — | — | ⬜ | *not described yet* |
| 8 | [`eq_inclMatrix_mul_iff`](08-eq_inclMatrix_mul_iff.md) | lemma | 192–205 | — | — | ⬜ | *not described yet* |
| 9 | [`notMem_lt_notMem_iff`](09-notMem_lt_notMem_iff.md) | lemma | 208–212 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_parabolic_iff_mul_inclMatrix`](10-mem_parabolic_iff_mul_inclMatrix.md) | lemma | 215–228 | — | — | ⬜ | *not described yet* |
| 11 | [`rangeParabolic`](11-rangeParabolic.md) | def | 231–234 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_rangeParabolic_iff`](12-mem_rangeParabolic_iff.md) | lemma | 237–251 | — | — | ⬜ | *not described yet* |
| 13 | [`submatrix_mul_of_mem_rangeParabolic`](13-submatrix_mul_of_mem_rangeParabolic.md) | lemma | 254–264 | — | — | ⬜ | *not described yet* |
| 14 | [`index_rangeParabolic`](14-index_rangeParabolic.md) | lemma | 267–272 | — | — | ⬜ | *not described yet* |
| 15 | [`index_rangeParabolic_mul_card_GL`](15-index_rangeParabolic_mul_card_GL.md) | lemma | 275–311 | — | — | ⬜ | *not described yet* |
| 16 | [`orbit_col_inclMatrix`](16-orbit_col_inclMatrix.md) | lemma | 314–328 | — | — | ⬜ | *not described yet* |
| 17 | [`index_stabilizer_inclMatrix`](17-index_stabilizer_inclMatrix.md) | lemma | 331–350 | — | — | ⬜ | *not described yet* |
| 18 | [`cast_index_stabilizer_inclMatrix`](18-cast_index_stabilizer_inclMatrix.md) | lemma | 353–381 | — | — | ⬜ | *not described yet* |
| 19 | [`New.U.inl`](19-New.U.inl.md) | def | 384–398 | — | — | ⬜ | *not described yet* |
| 20 | [`New.norm_fromBlocks_zero_zero`](20-New.norm_fromBlocks_zero_zero.md) | theorem | 401–427 | — | — | ⬜ | *not described yet* |
| 21 | [`New.DiscreteSeries.isProperMap_inl`](21-New.DiscreteSeries.isProperMap_inl.md) | theorem | 430–447 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/Defs.lean`](../../../Weil/DualPair/Defs.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../../Weil/Unramified/HeckeGL.lean/README.md)

**Used by files:** [`src/Lib/GLn/Dual.lean`](../../../GLn/Dual.lean/README.md) · [`src/Lib/GaloisRep/LocalGlobal/LocalFormTypes.lean`](../../../GaloisRep/LocalGlobal/LocalFormTypes.lean/README.md) · [`src/Lib/General/Algebra/LevelModulus.lean`](../../Algebra/LevelModulus.lean/README.md) · [`src/Lib/Weil/Periods/ConstantTerm.lean`](../../../Weil/Periods/ConstantTerm.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeTransfer.lean`](../../../Weil/Unramified/HeckeTransfer.lean/README.md) · [`src/New/Appendix/DiscreteSeries/Periods.lean`](../../../../New/Appendix/DiscreteSeries/Periods.lean/README.md) · [`src/New/OneLift/ComparisonOperator/OneExchange.lean`](../../../../New/OneLift/ComparisonOperator/OneExchange.lean/README.md) · [`src/New/Spanning/Frames/FixedLines.lean`](../../../../New/Spanning/Frames/FixedLines.lean/README.md) · [`src/New/UpperBound/Objects/LiftChains.lean`](../../../../New/UpperBound/Objects/LiftChains.lean/README.md)

**External packages:** `Mathlib`
<!-- /frag:index -->
