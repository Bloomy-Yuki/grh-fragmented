<!-- frag:readme file src/Lib/General/LinearAlgebra/PartnerAlgebra.lean -->
# `src/Lib/General/LinearAlgebra/PartnerAlgebra.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 408 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [PartnerAlgebra.lean](../../../../../../src/Lib/General/LinearAlgebra/PartnerAlgebra.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–44 | — | — | ⬜ | *not described yet* |
| 2 | [`New.isUnit_of_mapMatrix`](02-New.isUnit_of_mapMatrix.md) | lemma | 47–54 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `invLastRows`, `firstCols`](03-invLastRows-and-1-more.md) | definitions | 57–75 | — | — | ⬜ | *not described yet* |
| 4 | [`AreMatched`](04-AreMatched.md) | structure | 78–90 | — | — | ⬜ | *not described yet* |
| 5 | [`invFirstRows`](05-invFirstRows.md) | abbrev | 93–98 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `invFirstRows_mul_firstCols`, `invLastRows_invTransposeGL`, `transpose_invLastRows`, `hasLeftInv_invLastRows_transpose`](06-invFirstRows_mul_firstCols-and-3-more.md) | theorems | 101–121 | — | — | ⬜ | *not described yet* |
| 7 | [`IsPrimitiveMatrix.mul_iff`](07-IsPrimitiveMatrix.mul_iff.md) | lemma | 124–137 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `isPrimitiveMatrix_iff_mem_intGL`, `isPrimitiveMatrix_firstCols`](08-isPrimitiveMatrix_iff_mem_intGL-and-1-more.md) | theorems | 140–150 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_invLastRows_iff_transpose`](09-exists_invLastRows_iff_transpose.md) | lemma | 153–163 | — | — | ⬜ | *not described yet* |
| 10 | [`invLastRows_mul_firstCols`](10-invLastRows_mul_firstCols.md) | lemma | 166–168 | — | — | ⬜ | *not described yet* |
| 11 | [`det_fromRows_invLastRows`](11-det_fromRows_invLastRows.md) | lemma | 171–190 | — | — | ⬜ | *not described yet* |
| 12 | [`firstCols_mul_invFirstRows_mul`](12-firstCols_mul_invFirstRows_mul.md) | lemma | 193–204 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_firstCols_eq_mul`](13-exists_firstCols_eq_mul.md) | lemma | 207–221 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_mul_eq_invLastRows_iff`](14-exists_mul_eq_invLastRows_iff.md) | lemma | 224–233 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_mul_eq_firstCols_iff`](15-exists_mul_eq_firstCols_iff.md) | lemma | 236–245 | — | — | ⬜ | *not described yet* |
| 16 | [`_root_.New.IsValuationPair.exists_firstCols_iff`](16-_root_.New.IsValuationPair.exists_firstCols_iff.md) | lemma | 248–266 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `liftIntegralFn_map_coe`, `exists_map_coe_eq_of_liftIntegralFn_ne_zero`](17-liftIntegralFn_map_coe-and-1-more.md) | theorems | 269–289 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_map_coe_eq_firstCols`](18-exists_map_coe_eq_firstCols.md) | lemma | 292–313 | — | — | ⬜ | *not described yet* |
| 19 | [`lift_of_reduction`](19-lift_of_reduction.md) | lemma | 316–353 | — | — | ⬜ | *not described yet* |
| 20 | [`left_mul`](20-left_mul.md) | lemma | 356–379 | — | — | ⬜ | *not described yet* |
| 21 | [`right_mul`](21-right_mul.md) | lemma | 382–408 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/ComponentsAndBlockSums.lean`](../../../Adelic/Unitary/ComponentsAndBlockSums.lean/README.md) · [`src/Lib/General/LinearAlgebra/HermiteForm.lean`](../HermiteForm.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Unitary/GramMatrix.lean`](../../../Adelic/Unitary/GramMatrix.lean/README.md)
<!-- /frag:index -->
