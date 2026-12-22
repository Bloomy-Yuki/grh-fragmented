<!-- frag:readme file src/New/Determinant/Chain/SquareLaw.lean -->
# `src/New/Determinant/Chain/SquareLaw.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 549 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [SquareLaw.lean](../../../../../../src/New/Determinant/Chain/SquareLaw.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`SquareLaw`](02-SquareLaw.md) | structure | 54–69 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `pointDatum`, `nextDatum`, `swapFirstTwo`](03-pointDatum-and-2-more.md) | definitions | 72–90 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `sum_eq_sum_fromRows`, `sum_eq_sum_fromCols`, `sum_eq_sum_fromBlocks`, `inclMatrix_inl`](04-sum_eq_sum_fromRows-and-3-more.md) | theorems | 93–122 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_nextDatum_mul`](05-sum_nextDatum_mul.md) | lemma | 125–135 | — | — | ⬜ | *not described yet* |
| 6 | [`star_nextDatum`](06-star_nextDatum.md) | lemma | 138–142 | — | — | ⬜ | *not described yet* |
| 7 | [`sum_inv_det_mul_eq_card_mul`](07-sum_inv_det_mul_eq_card_mul.md) | lemma | 145–155 | — | — | ⬜ | *not described yet* |
| 8 | [`SquareLaw.card_mul_apply_fromRows_eq`](08-SquareLaw.card_mul_apply_fromRows_eq.md) | lemma | 158–191 | — | — | ⬜ | *not described yet* |
| 9 | [`SquareLaw.sum_eq_nextDatum`](09-SquareLaw.sum_eq_nextDatum.md) | lemma | 194–232 | — | — | ⬜ | *not described yet* |
| 10 | [`blockInlGL`](10-blockInlGL.md) | abbrev | 235–239 | — | — | ⬜ | *not described yet* |
| 11 | [`blockInlGL_sumEmpty`](11-blockInlGL_sumEmpty.md) | lemma | 242–244 | — | — | ⬜ | *not described yet* |
| 12 | [`matchOf`](12-matchOf.md) | def | 247–251 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_firstCols_eq_mul_of_invLastRows_eq`](13-exists_firstCols_eq_mul_of_invLastRows_eq.md) | lemma | 254–277 | — | — | ⬜ | *not described yet* |
| 14 | [`areMatched_matchOf`](14-areMatched_matchOf.md) | lemma | 280–299 | — | — | ⬜ | *not described yet* |
| 15 | [`_root_.New.AreMatched.unique`](15-_root_.New.AreMatched.unique.md) | lemma | 302–313 | — | — | ⬜ | *not described yet* |
| 16 | [`_root_.New.AreMatched.translate`](16-_root_.New.AreMatched.translate.md) | lemma | 316–339 | — | — | ⬜ | *not described yet* |
| 17 | [`hasLeftInv_submatrix_invLastRows`](17-hasLeftInv_submatrix_invLastRows.md) | lemma | 342–358 | — | — | ⬜ | *not described yet* |
| 18 | [`hasLeftInv_toCols_of_hasLeftInv_toRows`](18-hasLeftInv_toCols_of_hasLeftInv_toRows.md) | lemma | 361–381 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_eq_firstCols`](19-exists_eq_firstCols.md) | lemma | 384–401 | — | — | ⬜ | *not described yet* |
| 20 | [`matrixFourier_nextDatum_fromBlocks`](20-matrixFourier_nextDatum_fromBlocks.md) | lemma | 404–447 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_sum_matrixFourier_nextDatum_eq`](21-exists_sum_matrixFourier_nextDatum_eq.md) | lemma | 450–501 | — | — | ⬜ | *not described yet* |
| 22 | [`SquareLaw.exists_sum_matrixFourier_eq_sum_nextDatum`](22-SquareLaw.exists_sum_matrixFourier_eq_sum_nextDatum.md) | lemma | 504–549 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/Exchange/MatchingPartners.lean`](../../Exchange/MatchingPartners.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/PathData.lean`](../../AuxiliaryForms/PathData.lean/README.md) · [`src/New/Determinant/Exchange/OneSquare.lean`](../../Exchange/OneSquare.lean/README.md)
<!-- /frag:index -->
