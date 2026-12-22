<!-- frag:readme file src/Lib/GLn/SchurModule/WeylKernel.lean -->
# `src/Lib/GLn/SchurModule/WeylKernel.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 750 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [WeylKernel.lean](../../../../../../src/Lib/GLn/SchurModule/WeylKernel.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`hookNumber_pos`](02-hookNumber_pos.md) | lemma | 58–70 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `hookNumber_ne_zero`, `prod_factorial_le_factorial_sum`](03-hookNumber_ne_zero-and-1-more.md) | theorems | 73–79 | — | — | ⬜ | *not described yet* |
| 4 | [`fockPairing_monomial_monomial_le`](04-fockPairing_monomial_monomial_le.md) | lemma | 82–91 | — | — | ⬜ | *not described yet* |
| 5 | [`fockPairing_tableauPoly_le`](05-fockPairing_tableauPoly_le.md) | lemma | 94–132 | — | — | ⬜ | *not described yet* |
| 6 | [`hookNumber_le`](06-hookNumber_le.md) | lemma | 135–148 | — | — | ⬜ | *not described yet* |
| 7 | [`squarePart`](07-squarePart.md) | def | 151–178 | — | — | ⬜ | *not described yet* |
| 8 | [`schur_squarePart_mulVec`](08-schur_squarePart_mulVec.md) | lemma | 181–201 | — | — | ⬜ | *not described yet* |
| 9 | [`ext_weylEval`](09-ext_weylEval.md) | lemma | 204–230 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `map_weylKernel`, `rowSubst_highestPoly`](10-map_weylKernel-and-1-more.md) | theorems | 233–246 | — | — | ⬜ | *not described yet* |
| 11 | [`weylKernel_symm`](11-weylKernel_symm.md) | lemma | 249–260 | — | — | ⬜ | *not described yet* |
| 12 | [`weylKernel_borelMul`](12-weylKernel_borelMul.md) | lemma | 263–282 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `eval_toPoly`, `nablaCombination_weylGramOver_mulVec`](13-eval_toPoly-and-1-more.md) | theorems | 285–296 | — | — | ⬜ | *not described yet* |
| 14 | [`blockScalar`](14-blockScalar.md) | def | 299–302 | — | — | ⬜ | *not described yet* |
| 15 | [`diagramWeight_eq_succ_add`](15-diagramWeight_eq_succ_add.md) | lemma | 305–312 | — | — | ⬜ | *not described yet* |
| 16 | [`rowSubst_weylKernel_permArray`](16-rowSubst_weylKernel_permArray.md) | lemma | 315–344 | — | — | ⬜ | *not described yet* |
| 17 | [`rankAt_eq_succ`](17-rankAt_eq_succ.md) | lemma | 347–351 | — | — | ⬜ | *not described yet* |
| 18 | [`toPoly_weylEval`](18-toPoly_weylEval.md) | lemma | 354–383 | — | — | ⬜ | *not described yet* |
| 19 | [`GL.weylGram_eq_submatrix`](19-GL.weylGram_eq_submatrix.md) | lemma | 386–404 | — | — | ⬜ | *not described yet* |
| 20 | [`map_toPoly`](20-map_toPoly.md) | lemma | 407–409 | — | — | ⬜ | *not described yet* |
| 21 | [`weylKernel_eq_sum_fillingPoly`](21-weylKernel_eq_sum_fillingPoly.md) | lemma | 412–432 | — | — | ⬜ | *not described yet* |
| 22 | [`fillingMatrix_transpose_mul_self`](22-fillingMatrix_transpose_mul_self.md) | lemma | 435–450 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `weylGramOver_eq_transpose_mul`, `toPoly_eq_sum_fillingPoly`, `weylGram_isSymm`](23-weylGramOver_eq_transpose_mul-and-2-more.md) | theorems | 453–474 | — | — | ⬜ | *not described yet* |
| 24 | [`weylGramOver_posDef`](24-weylGramOver_posDef.md) | lemma | 477–493 | — | — | ⬜ | *not described yet* |
| 25 | [`weylGramOver_mul_schur`](25-weylGramOver_mul_schur.md) | lemma | 496–513 | — | — | ⬜ | *not described yet* |
| 26 | [`GL.vecMul_schur_eq_iff`](26-GL.vecMul_schur_eq_iff.md) | lemma | 516–529 | — | — | ⬜ | *not described yet* |
| 27 | [`toPoly_schur`](27-toPoly_schur.md) | lemma | 532–573 | — | — | ⬜ | *not described yet* |
| 28 | [`toPoly_injective`](28-toPoly_injective.md) | lemma | 576–589 | — | — | ⬜ | *not described yet* |
| 29 | [`range_toPoly`](29-range_toPoly.md) | lemma | 592–604 | — | — | ⬜ | *not described yet* |
| 30 | [`GL.analyticOnNhd_evalMatrix`](30-GL.analyticOnNhd_evalMatrix.md) | lemma | 607–631 | — | — | ⬜ | *not described yet* |
| 31 | [`GL.zariski_dense_unitary`](31-GL.zariski_dense_unitary.md) | lemma | 634–664 | — | — | ⬜ | *not described yet* |
| 32 | [`GL.ext_schur_weylEval`](32-GL.ext_schur_weylEval.md) | lemma | 667–695 | — | — | ⬜ | *not described yet* |
| 33 | [`mem_range_scalar_of_commute_schur`](33-mem_range_scalar_of_commute_schur.md) | lemma | 698–750 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/Defs.lean`](../../../Adelic/Unitary/Defs.lean/README.md) · [`src/Lib/GLn/SchurModule/TensorModel.lean`](../TensorModel.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean`](../../../Shimura/ComplexTheta/AppellHumbertData.lean/README.md)

**Used by files:** [`src/Lib/GLn/SchurModule/GramMatrix.lean`](../GramMatrix.lean/README.md)
<!-- /frag:index -->
