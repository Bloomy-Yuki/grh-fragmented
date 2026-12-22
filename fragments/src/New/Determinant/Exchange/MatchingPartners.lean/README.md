<!-- frag:readme file src/New/Determinant/Exchange/MatchingPartners.lean -->
# `src/New/Determinant/Exchange/MatchingPartners.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 684 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [MatchingPartners.lean](../../../../../../src/New/Determinant/Exchange/MatchingPartners.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `New.Rows.blockRowDatum`, `New.Rows.blockColDatum`](02-New.Rows.blockRowDatum-and-1-more.md) | definitions | 58–71 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Rows.areMatched_block`](03-New.Rows.areMatched_block.md) | lemma | 74–129 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_linearMap_eq_sum`](04-exists_linearMap_eq_sum.md) | lemma | 132–150 | — | — | ⬜ | *not described yet* |
| 5 | [`IsCommonCosetRep`](05-IsCommonCosetRep.md) | structure | 153–166 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_isCommonCosetRep`](06-exists_isCommonCosetRep.md) | lemma | 169–205 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_linearMap_eq_sum_and_isCommonCosetRep`](07-exists_linearMap_eq_sum_and_isCommonCosetRep.md) | lemma | 208–219 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `commonCosetSum`, `commonCosetRep`](08-commonCosetSum-and-1-more.md) | definitions | 222–235 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `commonCosetSum_eq_sum`, `isCommonCosetRep_commonCosetRep`, `existsUnique_isPrimitiveMatrix_mul_commonCosetRep`, `existsUnique_isPrimitiveMatrix_mul_inv_commonCosetRep`](09-commonCosetSum_eq_sum-and-3-more.md) | theorems | 238–265 | — | — | ⬜ | *not described yet* |
| 10 | [`localSection`](10-localSection.md) | def | 268–274 | — | — | ⬜ | *not described yet* |
| 11 | [`localSection_eq_sum`](11-localSection_eq_sum.md) | lemma | 277–286 | — | — | ⬜ | *not described yet* |
| 12 | [`sameSectionPairs`](12-sameSectionPairs.md) | def | 289–299 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_sameSectionPairs_iff`](13-mem_sameSectionPairs_iff.md) | lemma | 302–314 | — | — | ⬜ | *not described yet* |
| 14 | [`mul_firstCols`](14-mul_firstCols.md) | lemma | 317–320 | — | — | ⬜ | *not described yet* |
| 15 | [`sameSectionPairs.translate_mem`](15-sameSectionPairs.translate_mem.md) | lemma | 323–349 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_isPrimitiveMatrix_localSection_eq`](16-exists_isPrimitiveMatrix_localSection_eq.md) | lemma | 352–363 | — | — | ⬜ | *not described yet* |
| 17 | [`isIntegralUnit_one_sub_uniformizer_mul`](17-isIntegralUnit_one_sub_uniformizer_mul.md) | lemma | 366–389 | — | — | ⬜ | *not described yet* |
| 18 | [`isOpen_setOf_isIntegralUnit`](18-isOpen_setOf_isIntegralUnit.md) | lemma | 392–403 | — | — | ⬜ | *not described yet* |
| 19 | [`isClopen_setOf_isPrimitiveMatrix`](19-isClopen_setOf_isPrimitiveMatrix.md) | lemma | 406–428 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_eq_invLastRows_iff_isPrimitiveMatrix`](20-exists_eq_invLastRows_iff_isPrimitiveMatrix.md) | lemma | 431–435 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_finset_isPrimitiveMatrix_mul_inv_commonCosetRep`](21-exists_finset_isPrimitiveMatrix_mul_inv_commonCosetRep.md) | lemma | 438–456 | — | — | ⬜ | *not described yet* |
| 22 | [`sameSectionPairs.exists_linear_factor`](22-sameSectionPairs.exists_linear_factor.md) | lemma | 459–530 | — | — | ⬜ | *not described yet* |
| 23 | [`apply_invLastRows_eq_of_isPrimitiveMatrix`](23-apply_invLastRows_eq_of_isPrimitiveMatrix.md) | lemma | 533–577 | — | — | ⬜ | *not described yet* |
| 24 | [`isPrimitiveMatrix_of_apply_transpose_ne_zero`](24-isPrimitiveMatrix_of_apply_transpose_ne_zero.md) | lemma | 580–588 | — | — | ⬜ | *not described yet* |
| 25 | [`isLocallyConstant_comp_transpose`](25-isLocallyConstant_comp_transpose.md) | lemma | 591–636 | — | — | ⬜ | *not described yet* |
| 26 | [`mem_sameSectionPairs`](26-mem_sameSectionPairs.md) | lemma | 639–684 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Tower/LineGaussSums.lean`](../../../../Lib/SiegelWeil/Tower/LineGaussSums.lean/README.md)

**Used by files:** [`src/New/Determinant/Chain/SquareLaw.lean`](../../Chain/SquareLaw.lean/README.md) · [`src/New/Determinant/Exchange/EquivariantDifference.lean`](../EquivariantDifference.lean/README.md) · [`src/New/Determinant/Exchange/StableSpacesStandardData.lean`](../StableSpacesStandardData.lean/README.md) · [`src/New/OneLift/ComparisonOperator/OneExchange.lean`](../../../OneLift/ComparisonOperator/OneExchange.lean/README.md)
<!-- /frag:index -->
