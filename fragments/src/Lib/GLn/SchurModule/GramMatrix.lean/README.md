<!-- frag:readme file src/Lib/GLn/SchurModule/GramMatrix.lean -->
# `src/Lib/GLn/SchurModule/GramMatrix.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 768 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [GramMatrix.lean](../../../../../../src/Lib/GLn/SchurModule/GramMatrix.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [`fockPairing_toPoly_nablaBasis_eq_mulVec`](02-fockPairing_toPoly_nablaBasis_eq_mulVec.md) | lemma | 64–78 | — | — | ⬜ | *not described yet* |
| 3 | [`fockPairing_weylKernel_permArray_self`](03-fockPairing_weylKernel_permArray_self.md) | lemma | 81–101 | — | — | ⬜ | *not described yet* |
| 4 | [`weylGram_mul_fockPairing`](04-weylGram_mul_fockPairing.md) | lemma | 104–153 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `fockPairing_toPoly_nablaBasis`, `fockPairing_toPoly_toPoly`](05-fockPairing_toPoly_nablaBasis-and-1-more.md) | theorems | 156–181 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_weylGram_mulVec_eq_hookNumber_smul`](06-exists_weylGram_mulVec_eq_hookNumber_smul.md) | lemma | 184–197 | — | — | ⬜ | *not described yet* |
| 7 | [`firstColumnExponent`](07-firstColumnExponent.md) | def | 200–219 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `firstColumnExponent_injective`, `prod_firstColumnExponent`](08-firstColumnExponent_injective-and-1-more.md) | theorems | 222–236 | — | — | ⬜ | *not described yet* |
| 9 | [`multinomialMonomial`](09-multinomialMonomial.md) | def | 239–243 | — | — | ⬜ | *not described yet* |
| 10 | [`prod_tableauPoly_one_row`](10-prod_tableauPoly_one_row.md) | lemma | 246–268 | — | — | ⬜ | *not described yet* |
| 11 | [`hookNumber_one_row`](11-hookNumber_one_row.md) | lemma | 271–281 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_toPoly_eq_sum_multinomialMonomial`](12-exists_toPoly_eq_sum_multinomialMonomial.md) | lemma | 284–335 | — | — | ⬜ | *not described yet* |
| 13 | [`toPoly_mem_span_multinomialMonomial_iff`](13-toPoly_mem_span_multinomialMonomial_iff.md) | lemma | 338–379 | — | — | ⬜ | *not described yet* |
| 14 | [`weylNormSq`](14-weylNormSq.md) | def | 382–404 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `weylNormSq_nonneg`, `weylNormSq_smul`, `weylNormSq_comp_smul`](15-weylNormSq_nonneg-and-2-more.md) | theorems | 407–421 | — | — | ⬜ | *not described yet* |
| 16 | [`posDef_cauchy_schwarz`](16-posDef_cauchy_schwarz.md) | lemma | 424–438 | — | — | ⬜ | *not described yet* |
| 17 | [`coe_weylNormSq`](17-coe_weylNormSq.md) | lemma | 441–444 | — | — | ⬜ | *not described yet* |
| 18 | [`star_weylEval`](18-star_weylEval.md) | lemma | 447–454 | — | — | ⬜ | *not described yet* |
| 19 | [`weylNormSq_weylEval_permArray`](19-weylNormSq_weylEval_permArray.md) | lemma | 457–474 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_tightFrame`](20-exists_tightFrame.md) | lemma | 477–527 | — | — | ⬜ | *not described yet* |
| 21 | [`card_columnFilling_le`](21-card_columnFilling_le.md) | lemma | 530–545 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_toPoly_eq_hookNumber_smul`](22-exists_toPoly_eq_hookNumber_smul.md) | lemma | 548–568 | — | — | ⬜ | *not described yet* |
| 23 | [`comulMatrix`](23-comulMatrix.md) | def | 571–595 | — | — | ⬜ | *not described yet* |
| 24 | [`comulMatrix_mulVec_weylEval`](24-comulMatrix_mulVec_weylEval.md) | lemma | 598–614 | — | — | ⬜ | *not described yet* |
| 25 | [`vecMul_comulMatrix_eq_iff`](25-vecMul_comulMatrix_eq_iff.md) | lemma | 617–638 | — | — | ⬜ | *not described yet* |
| 26 | [`comulMatrix_isometry`](26-comulMatrix_isometry.md) | lemma | 641–654 | — | — | ⬜ | *not described yet* |
| 27 | [`comulMatrix_equivariant`](27-comulMatrix_equivariant.md) | lemma | 657–667 | — | — | ⬜ | *not described yet* |
| 28 | [`comulMatrix_isometry_and_equivariant`](28-comulMatrix_isometry_and_equivariant.md) | lemma | 670–680 | — | — | ⬜ | *not described yet* |
| 29 | [`hasLeftInv_comulMatrix`](29-hasLeftInv_comulMatrix.md) | lemma | 683–703 | — | — | ⬜ | *not described yet* |
| 30 | [`_root_.New.weylNormSq_le_mul_of_toPoly_eq`](30-_root_.New.weylNormSq_le_mul_of_toPoly_eq.md) | lemma | 706–745 | — | — | ⬜ | *not described yet* |
| 31 | [`pairedDetProd`](31-pairedDetProd.md) | def | 748–768 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Witt/WittTheorem.lean`](../../../Adelic/Witt/WittTheorem.lean/README.md) · [`src/Lib/GLn/SchurModule/WeylKernel.lean`](../WeylKernel.lean/README.md)

**Used by files:** [`src/Lib/GLn/SchurModule/LeadingRows.lean`](../LeadingRows.lean/README.md) · [`src/Lib/GLn/SchurModule/SchurOrthogonality.lean`](../SchurOrthogonality.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatrixNormBounds.lean`](../../../General/LinearAlgebra/MatrixNormBounds.lean/README.md)
<!-- /frag:index -->
