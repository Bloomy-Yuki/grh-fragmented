<!-- frag:readme file src/New/Spanning/RemainingTerms/LinkLattice.lean -->
# `src/New/Spanning/RemainingTerms/LinkLattice.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 889 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [LinkLattice.lean](../../../../../../src/New/Spanning/RemainingTerms/LinkLattice.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | — | — | ⬜ | *not described yet* |
| 2 | [`IsOrthogonalLift.exists_basis_orthogonal`](02-IsOrthogonalLift.exists_basis_orthogonal.md) | lemma | 45–82 | — | — | ⬜ | *not described yet* |
| 3 | [`classOf`](03-classOf.md) | abbrev | 85–97 | — | — | ⬜ | *not described yet* |
| 4 | [`classCoord_orthogonal`](04-classCoord_orthogonal.md) | lemma | 100–109 | — | — | ⬜ | *not described yet* |
| 5 | [`gram_classOf`](05-gram_classOf.md) | lemma | 112–128 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsOrthogonalLift.toCols₁_mul_toCols₂`, `IsOrthogonalLift.toCols₁_mul_isotropicFramePair`, `IsOrthogonalLift.toCols₁_mul_lastPair`, `classCoord_mul_listPair`](06-IsOrthogonalLift.toCols1_mul_toCols2-and-3-more.md) | theorems | 131–157 | — | — | ⬜ | *not described yet* |
| 7 | [`IsOrthogonalLift.exists_mul_classOf_eq_and_linkMatrix_mul_eq`](07-IsOrthogonalLift.exists_mul_classOf_eq_and_linkMatrix_mul_eq.md) | lemma | 160–184 | — | — | ⬜ | *not described yet* |
| 8 | [`IsOrthogonalLift.col_mem_colLattice_isotropicFramePair`](08-IsOrthogonalLift.col_mem_colLattice_isotropicFramePair.md) | lemma | 187–218 | — | — | ⬜ | *not described yet* |
| 9 | [`IsOrthogonalLift.gram_classOf_add_border`](09-IsOrthogonalLift.gram_classOf_add_border.md) | lemma | 221–247 | — | — | ⬜ | *not described yet* |
| 10 | [`IsOrthogonalLift.linkDiscSq_mul_sq_eq`](10-IsOrthogonalLift.linkDiscSq_mul_sq_eq.md) | lemma | 250–346 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_lifts_linkDiscSq_le`](11-exists_lifts_linkDiscSq_le.md) | lemma | 349–460 | — | — | ⬜ | *not described yet* |
| 12 | [`isotropicRowsIndex_mul_torsionIndex_ne_zero`](12-isotropicRowsIndex_mul_torsionIndex_ne_zero.md) | lemma | 463–475 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `isotropicRowsIndex_pos`, `isotropicRowsIndex_inv_pos`, `torsionIndex_pos`](13-isotropicRowsIndex_pos-and-2-more.md) | theorems | 478–499 | — | — | ⬜ | *not described yet* |
| 14 | [`maxGauge_pos`](14-maxGauge_pos.md) | lemma | 502–517 | — | — | ⬜ | *not described yet* |
| 15 | [`HasLevelLifts`](15-HasLevelLifts.md) | def | 520–532 | — | — | ⬜ | *not described yet* |
| 16 | [`HasLevelLifts.hasIntegralLifts`](16-HasLevelLifts.hasIntegralLifts.md) | lemma | 535–543 | — | — | ⬜ | *not described yet* |
| 17 | [`HasLevelLifts.mul`](17-HasLevelLifts.mul.md) | lemma | 546–561 | — | — | ⬜ | *not described yet* |
| 18 | [`HasLevelLifts.submatrix`](18-HasLevelLifts.submatrix.md) | lemma | 564–574 | — | — | ⬜ | *not described yet* |
| 19 | [`submoduleIndex_ideleM_smul_eq`](19-submoduleIndex_ideleM_smul_eq.md) | lemma | 577–604 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `submoduleIndex_inf`, `submoduleIndex_inf_of_le`](20-submoduleIndex_inf-and-1-more.md) | theorems | 607–617 | — | — | ⬜ | *not described yet* |
| 21 | [`submoduleIndex_inf_comap`](21-submoduleIndex_inf_comap.md) | lemma | 620–628 | — | — | ⬜ | *not described yet* |
| 22 | [`submoduleIndex_ideleM_smul_isotropicRows_dvd`](22-submoduleIndex_ideleM_smul_isotropicRows_dvd.md) | lemma | 631–668 | — | — | ⬜ | *not described yet* |
| 23 | [`IsOrthogonalLift.eq_mul_of_isotropicRows_mul_eq_zero`](23-IsOrthogonalLift.eq_mul_of_isotropicRows_mul_eq_zero.md) | lemma | 671–721 | — | — | ⬜ | *not described yet* |
| 24 | [`hasLevelLifts_of_col_mem`](24-hasLevelLifts_of_col_mem.md) | lemma | 724–784 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_basis_mulVec_mem_ideleM_smul`](25-exists_basis_mulVec_mem_ideleM_smul.md) | lemma | 787–830 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_hasLevelLifts_linkDiscSq_le`](26-exists_hasLevelLifts_linkDiscSq_le.md) | theorem | 833–889 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/RemainingTerms/Discriminants.lean`](../Discriminants.lean/README.md) · [`src/New/Spanning/RemainingTerms/OrthogonalLifts.lean`](../OrthogonalLifts.lean/README.md) · [`src/New/Spanning/Unfolding/ReducedPoints.lean`](../../Unfolding/ReducedPoints.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Cut.lean`](../Cut.lean/README.md) · [`src/New/Spanning/RemainingTerms/SchurOrbit.lean`](../SchurOrbit.lean/README.md)
<!-- /frag:index -->
