<!-- frag:readme file src/New/Spanning/RemainingTerms/SiegelLemma.lean -->
# `src/New/Spanning/RemainingTerms/SiegelLemma.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 730 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [SiegelLemma.lean](../../../../../../src/New/Spanning/RemainingTerms/SiegelLemma.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`finAdeleMatrix`](02-finAdeleMatrix.md) | abbrev | 57–59 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `finAdeleMatrix_conjTranspose`, `map_conjTranspose`, `finAdeleMatrix_smul`, `mul_eq_zero_of_colSpan_le_ker`](03-finAdeleMatrix_conjTranspose-and-3-more.md) | theorems | 62–83 | — | — | ⬜ | *not described yet* |
| 4 | [`IsKernelExtension`](04-IsKernelExtension.md) | structure | 86–102 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_isKernelExtension`](05-exists_isKernelExtension.md) | lemma | 105–142 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_isPrimitiveMatrix_mul_finAdeleMatrix`](06-exists_isPrimitiveMatrix_mul_finAdeleMatrix.md) | lemma | 145–164 | — | — | ⬜ | *not described yet* |
| 7 | [`sublatticeBasis`](07-sublatticeBasis.md) | def | 167–179 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `isPrimitiveMatrix_mul_sublatticeBasis`, `exists_sublatticeBasis_eq_finAdeleMatrix_mul`](08-isPrimitiveMatrix_mul_sublatticeBasis-and-1-more.md) | theorems | 182–192 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `sublatticeDiscriminant`, `sublatticeIndex`](09-sublatticeDiscriminant-and-1-more.md) | definitions | 195–208 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_finAdeleMatrix_mul_eq_sublatticeBasis_mul`](10-exists_finAdeleMatrix_mul_eq_sublatticeBasis_mul.md) | lemma | 211–234 | — | — | ⬜ | *not described yet* |
| 11 | [`sublatticeDiscriminant_sq_mul_genIndex_sq`](11-sublatticeDiscriminant_sq_mul_genIndex_sq.md) | lemma | 237–260 | — | — | ⬜ | *not described yet* |
| 12 | [`sublatticeDiscriminant_pos`](12-sublatticeDiscriminant_pos.md) | lemma | 263–275 | — | — | ⬜ | *not described yet* |
| 13 | [`sublatticeDiscriminant_mul_index_sq_le`](13-sublatticeDiscriminant_mul_index_sq_le.md) | lemma | 278–323 | — | — | ⬜ | *not described yet* |
| 14 | [`finrank_ker_conjTranspose`](14-finrank_ker_conjTranspose.md) | lemma | 326–354 | — | — | ⬜ | *not described yet* |
| 15 | [`ker_conjTranspose_mul_transpose`](15-ker_conjTranspose_mul_transpose.md) | lemma | 357–375 | — | — | ⬜ | *not described yet* |
| 16 | [`genIndex_sq_mul_abs_norm_eq`](16-genIndex_sq_mul_abs_norm_eq.md) | lemma | 378–431 | — | — | ⬜ | *not described yet* |
| 17 | [`one_le_ideleAbs_det_mul_sqrt`](17-one_le_ideleAbs_det_mul_sqrt.md) | lemma | 434–463 | — | — | ⬜ | *not described yet* |
| 18 | [`norm_archCoords_mulVec`](18-norm_archCoords_mulVec.md) | lemma | 466–485 | — | — | ⬜ | *not described yet* |
| 19 | [`frameLength_mkAdelicGL`](19-frameLength_mkAdelicGL.md) | lemma | 488–499 | — | — | ⬜ | *not described yet* |
| 20 | [`mulVec_mem_baseLattice`](20-mulVec_mem_baseLattice.md) | lemma | 502–514 | — | — | ⬜ | *not described yet* |
| 21 | [`one_le_norm_archCoords`](21-one_le_norm_archCoords.md) | lemma | 517–523 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_det_ne_zero_prod_frameLength_le`](22-exists_det_ne_zero_prod_frameLength_le.md) | lemma | 526–549 | — | — | ⬜ | *not described yet* |
| 23 | [`siegel_lemma`](23-siegel_lemma.md) | lemma | 552–621 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_inv_sublatticeDiscriminant_pow_le_prod`](24-exists_inv_sublatticeDiscriminant_pow_le_prod.md) | lemma | 624–667 | — | — | ⬜ | *not described yet* |
| 25 | [`tsum_sublatticeDiscriminant_inv_le`](25-tsum_sublatticeDiscriminant_inv_le.md) | lemma | 670–730 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/LocalFactors.lean`](../../../../Lib/Adelic/Adeles/LocalFactors.lean/README.md) · [`src/Lib/General/NumberTheory/LatticeCovolumes.lean`](../../../../Lib/General/NumberTheory/LatticeCovolumes.lean/README.md) · [`src/New/Spanning/Unfolding/Setup.lean`](../../Unfolding/Setup.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Discriminants.lean`](../Discriminants.lean/README.md) · [`src/New/Spanning/Unfolding/Terms.lean`](../../Unfolding/Terms.lean/README.md)
<!-- /frag:index -->
