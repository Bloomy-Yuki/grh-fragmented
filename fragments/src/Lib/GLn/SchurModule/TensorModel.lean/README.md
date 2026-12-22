<!-- frag:readme file src/Lib/GLn/SchurModule/TensorModel.lean -->
# `src/Lib/GLn/SchurModule/TensorModel.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 378 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [TensorModel.lean](../../../../../../src/Lib/GLn/SchurModule/TensorModel.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`IncreasingMap`](02-IncreasingMap.md) | abbrev | 54–55 | — | — | ⬜ | *not described yet* |
| 3 | [`det_mul_eq_sum_increasing`](03-det_mul_eq_sum_increasing.md) | lemma | 58–75 | — | — | ⬜ | *not described yet* |
| 4 | [`det_sum_smul_X`](04-det_sum_smul_X.md) | lemma | 78–101 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `ColumnFilling`, `fillingRows`, `fillingPoly`](05-ColumnFilling-and-2-more.md) | definitions | 104–124 | — | — | ⬜ | *not described yet* |
| 6 | [`minorsMatrix`](06-minorsMatrix.md) | def | 127–136 | — | — | ⬜ | *not described yet* |
| 7 | [`minorsMatrix_transpose`](07-minorsMatrix_transpose.md) | lemma | 139–148 | — | — | ⬜ | *not described yet* |
| 8 | [`rowSubst_minor_comp_sigmaMk`](08-rowSubst_minor_comp_sigmaMk.md) | lemma | 151–163 | — | — | ⬜ | *not described yet* |
| 9 | [`rowSubst_prod_tableauPoly`](09-rowSubst_prod_tableauPoly.md) | lemma | 166–178 | — | — | ⬜ | *not described yet* |
| 10 | [`rowSubst_fillingPoly`](10-rowSubst_fillingPoly.md) | lemma | 181–188 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `fillingMatrix`, `fillingMatrixOver`](11-fillingMatrix-and-1-more.md) | definitions | 191–206 | — | — | ⬜ | *not described yet* |
| 12 | [`fillingMatrixOver_int`](12-fillingMatrixOver_int.md) | lemma | 209–211 | — | — | ⬜ | *not described yet* |
| 13 | [`nablaCombination_fillingMatrixOver`](13-nablaCombination_fillingMatrixOver.md) | lemma | 214–229 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `fillingMatrixOver_mulVec_weylEval`, `nablaCombination_transpose_mulVec`, `nablaCombination_schur_row`](14-fillingMatrixOver_mulVec_weylEval-and-2-more.md) | theorems | 232–258 | — | — | ⬜ | *not described yet* |
| 15 | [`fillingMatrixOver_mul_schur`](15-fillingMatrixOver_mul_schur.md) | lemma | 261–276 | — | — | ⬜ | *not described yet* |
| 16 | [`span_fillingPoly`](16-span_fillingPoly.md) | lemma | 279–300 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_fillingMatrix_leftInverse`](17-exists_fillingMatrix_leftInverse.md) | lemma | 303–322 | — | — | ⬜ | *not described yet* |
| 18 | [`range_fillingMatrixOver_eq_span`](18-range_fillingMatrixOver_eq_span.md) | lemma | 325–348 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_fillingMatrix_mulVec_eq_iff_mem_span`](19-exists_fillingMatrix_mulVec_eq_iff_mem_span.md) | lemma | 351–378 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/SchurMatrix.lean`](../SchurMatrix.lean/README.md) · [`src/Lib/General/LinearAlgebra/MinorProducts.lean`](../../../General/LinearAlgebra/MinorProducts.lean/README.md)

**Used by files:** [`src/Lib/GLn/SchurModule/WeylKernel.lean`](../WeylKernel.lean/README.md)
<!-- /frag:index -->
