<!-- frag:readme file src/Lib/Adelic/TraceFormula/CoprimeFactors.lean -->
# `src/Lib/Adelic/TraceFormula/CoprimeFactors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 886 · **Fragments:** 48 · **Reviewed:** 0/48 · **Source:** [CoprimeFactors.lean](../../../../../../src/Lib/Adelic/TraceFormula/CoprimeFactors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`blockDiagonalGroup`](02-blockDiagonalGroup.md) | def | 59–66 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `mem_blockDiagonalGroup`, `mem_range_radicalHom`](03-mem_blockDiagonalGroup-and-1-more.md) | theorems | 69–79 | — | — | ⬜ | *not described yet* |
| 4 | [`conj_mem_range_radicalHom`](04-conj_mem_range_radicalHom.md) | lemma | 82–91 | — | — | ⬜ | *not described yet* |
| 5 | [`diagonal_blocks_mul_radical`](05-diagonal_blocks_mul_radical.md) | lemma | 94–108 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_intGL_of_mul_radical`](06-mem_intGL_of_mul_radical.md) | lemma | 111–126 | — | — | ⬜ | *not described yet* |
| 7 | [`iwasawaSet`](07-iwasawaSet.md) | def | 129–131 | — | — | ⬜ | *not described yet* |
| 8 | [`mul_radical_mem_iwasawaSet_iff`](08-mul_radical_mem_iwasawaSet_iff.md) | lemma | 134–141 | — | — | ⬜ | *not described yet* |
| 9 | [`mul_mem_iwasawaSet_iff`](09-mul_mem_iwasawaSet_iff.md) | lemma | 144–158 | — | — | ⬜ | *not described yet* |
| 10 | [`semiconjBy_radicalHom_sub`](10-semiconjBy_radicalHom_sub.md) | lemma | 161–171 | — | — | ⬜ | *not described yet* |
| 11 | [`radicalHom_sub_eq`](11-radicalHom_sub_eq.md) | lemma | 174–187 | — | — | ⬜ | *not described yet* |
| 12 | [`columnSpace`](12-columnSpace.md) | def | 190–198 | — | — | ⬜ | *not described yet* |
| 13 | [`columnSpace_eq_smul`](13-columnSpace_eq_smul.md) | lemma | 201–209 | — | — | ⬜ | *not described yet* |
| 14 | [`mul_eq_of_columnSpace_eq`](14-mul_eq_of_columnSpace_eq.md) | lemma | 212–216 | — | — | ⬜ | *not described yet* |
| 15 | [`columnSpace_coordProjector_map`](15-columnSpace_coordProjector_map.md) | lemma | 219–230 | — | — | ⬜ | *not described yet* |
| 16 | [`isConj_mul_self_of_mem_range_radicalHom`](16-isConj_mul_self_of_mem_range_radicalHom.md) | lemma | 233–251 | — | — | ⬜ | *not described yet* |
| 17 | [`columnSpace_diagonal`](17-columnSpace_diagonal.md) | lemma | 254–264 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_columnSpace_eq_smul_coordProjector`](18-exists_columnSpace_eq_smul_coordProjector.md) | lemma | 267–290 | — | — | ⬜ | *not described yet* |
| 19 | [`rank_coordProjector`](19-rank_coordProjector.md) | lemma | 293–295 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_mem_iwasawaSet_semiconjBy`](20-exists_mem_iwasawaSet_semiconjBy.md) | lemma | 298–318 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_mul_mem_iwasawaSet`](21-exists_mul_mem_iwasawaSet.md) | lemma | 321–337 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `trace_aeval_eq_sum_roots`, `isIdempotentElem_aeval_of_charpoly_eq`](22-trace_aeval_eq_sum_roots-and-1-more.md) | theorems | 340–359 | — | — | ⬜ | *not described yet* |
| 23 | [`trace_aeval_eq_natDegree`](23-trace_aeval_eq_natDegree.md) | lemma | 362–382 | — | — | ⬜ | *not described yet* |
| 24 | [`rank_aeval_eq_natDegree`](24-rank_aeval_eq_natDegree.md) | lemma | 385–390 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_finset_card_eq_natDegree`](25-exists_finset_card_eq_natDegree.md) | lemma | 393–408 | — | — | ⬜ | *not described yet* |
| 26 | [`isClosed_setOf_charpoly_eq`](26-isClosed_setOf_charpoly_eq.md) | lemma | 411–430 | — | — | ⬜ | *not described yet* |
| 27 | [`isOpenEmbedding_coe_generalLinearGroup`](27-isOpenEmbedding_coe_generalLinearGroup.md) | lemma | 433–442 | — | — | ⬜ | *not described yet* |
| 28 | [`eventually_exists_semiconjBy_of_isIdempotentElem`](28-eventually_exists_semiconjBy_of_isIdempotentElem.md) | lemma | 445–465 | — | — | ⬜ | *not described yet* |
| 29 | [`atSplitContinuous`](29-atSplitContinuous.md) | def | 468–478 | — | — | ⬜ | *not described yet* |
| 30 | [`atSplitContinuous_apply`](30-atSplitContinuous_apply.md) | lemma | 481–482 | — | — | ⬜ | *not described yet* |
| 31 | [`ofSplitPlace_conj_eq_mul`](31-ofSplitPlace_conj_eq_mul.md) | lemma | 485–501 | — | — | ⬜ | *not described yet* |
| 32 | [`charpolyLocus`](32-charpolyLocus.md) | def | 504–507 | — | — | ⬜ | *not described yet* |
| 33 | [`mem_charpolyLocus`](33-mem_charpolyLocus.md) | lemma | 510–514 | — | — | ⬜ | *not described yet* |
| 34 | [`blockLocus`](34-blockLocus.md) | def | 517–523 | — | — | ⬜ | *not described yet* |
| 35 | [`semiconjBy_aeval_atPlace_conj`](35-semiconjBy_aeval_atPlace_conj.md) | lemma | 526–531 | — | — | ⬜ | *not described yet* |
| 36 | [`conj_mem_blockLocus_iff`](36-conj_mem_blockLocus_iff.md) | lemma | 534–542 | — | — | ⬜ | *not described yet* |
| 37 | [`continuous_aeval_atPlace`](37-continuous_aeval_atPlace.md) | lemma | 545–547 | — | — | ⬜ | *not described yet* |
| 38 | [`isSlice_blockLocus`](38-isSlice_blockLocus.md) | lemma | 550–580 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_testFunction_eq_indicator_of_isCompact`](39-exists_testFunction_eq_indicator_of_isCompact.md) | lemma | 583–604 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_testFunction_eq_indicator`](40-exists_testFunction_eq_indicator.md) | lemma | 607–650 | — | — | ⬜ | *not described yet* |
| 41 | [`integral_indicator_iwasawaSet_mul`](41-integral_indicator_iwasawaSet_mul.md) | lemma | 653–675 | — | — | ⬜ | *not described yet* |
| 42 | [`isImage_blockLocus_smul`](42-isImage_blockLocus_smul.md) | lemma | 678–701 | — | — | ⬜ | *not described yet* |
| 43 | [`measureReal_subgroupOf_localIntGL_ne_zero`](43-measureReal_subgroupOf_localIntGL_ne_zero.md) | lemma | 704–712 | — | — | ⬜ | *not described yet* |
| 44 | [`map_mul_right_eq_self_of_mem_range_radicalHom`](44-map_mul_right_eq_self_of_mem_range_radicalHom.md) | lemma | 715–729 | — | — | ⬜ | *not described yet* |
| 45 | [`exists_conj_eq_mul_radicalHom`](45-exists_conj_eq_mul_radicalHom.md) | lemma | 732–743 | — | — | ⬜ | *not described yet* |
| 46 | [`sum_indicator_iwasawaSet_mul_eq_zero`](46-sum_indicator_iwasawaSet_mul_eq_zero.md) | lemma | 746–785 | — | — | ⬜ | *not described yet* |
| 47 | [`integral_indicator_iwasawaSet_eq_zero`](47-integral_indicator_iwasawaSet_eq_zero.md) | lemma | 788–823 | — | — | ⬜ | *not described yet* |
| 48 | [`eq_zero_of_coprime_factors`](48-eq_zero_of_coprime_factors.md) | theorem | 826–886 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/TraceFormula/FibreIntegral.lean`](../FibreIntegral.lean/README.md) · [`src/Lib/General/LinearAlgebra/Eigenvalues.lean`](../../../General/LinearAlgebra/Eigenvalues.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/ReduciblePolynomials.lean`](../ReduciblePolynomials.lean/README.md)
<!-- /frag:index -->
