<!-- frag:readme file src/Lib/Weil/Periods/PointLattice.lean -->
# `src/Lib/Weil/Periods/PointLattice.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 521 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [PointLattice.lean](../../../../../../src/Lib/Weil/Periods/PointLattice.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [`smul_le_iff_forall`](02-smul_le_iff_forall.md) | lemma | 49–54 | — | — | ⬜ | *not described yet* |
| 3 | [`isPrimitiveMatrix_of_mulVec_mem_iff`](03-isPrimitiveMatrix_of_mulVec_mem_iff.md) | lemma | 57–76 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `lattice`, `formFin`](04-lattice-and-1-more.md) | definitions | 79–90 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `mem_lattice`, `mulVec_mem_lattice`, `gram_xFin_mul_eq_one`, `gram_frame_inv`, `formFin_eq_dotProduct`, `star_formFin`, `formFin_star_smul`](05-mem_lattice-and-6-more.md) | theorems | 93–131 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_lattice_iff_formFin`](06-mem_lattice_iff_formFin.md) | lemma | 134–142 | — | — | ⬜ | *not described yet* |
| 7 | [`mulVec_mem_lattice_mul`](07-mulVec_mem_lattice_mul.md) | lemma | 145–151 | — | — | ⬜ | *not described yet* |
| 8 | [`lattice_le_iff`](08-lattice_le_iff.md) | lemma | 154–168 | — | — | ⬜ | *not described yet* |
| 9 | [`lattice_eq_iff`](09-lattice_eq_iff.md) | lemma | 171–174 | — | — | ⬜ | *not described yet* |
| 10 | [`conj_mem_stdLevel_iff`](10-conj_mem_stdLevel_iff.md) | lemma | 177–186 | — | — | ⬜ | *not described yet* |
| 11 | [`ratCoordMatrixFin_isometry`](11-ratCoordMatrixFin_isometry.md) | lemma | 189–199 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `gradeProj`, `stringProj`, `IsGraded`, `latticeMinus`, `latticePlus`, `HasLatticeBounds`, `HasBoundedOrbit`, `stringMapFin`](12-gradeProj-and-7-more.md) | definitions | 202–254 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `stringProj_apply_inl`, `stringProj_apply_inr`, `stringProj_eq_self_iff`, `stringProj_stringProj`, `mem_latticeMinus`, `mem_latticePlus`, `stringProj_eq_of_mem_latticePlus`, `stringProj_smul_of_mem_latticePlus`, `latticeMinus_le_lattice`, `latticeMinus_le_latticePlus`](13-stringProj_apply_inl-and-9-more.md) | theorems | 257–304 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `formFin_stringProj`, `mem_latticeMinus_iff_formFin`](14-formFin_stringProj-and-1-more.md) | theorems | 307–322 | — | — | ⬜ | *not described yet* |
| 15 | [`stringProj_eq_of_formFin_eq`](15-stringProj_eq_of_formFin_eq.md) | lemma | 325–337 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_isPrimitiveMatrix_basis`](16-exists_isPrimitiveMatrix_basis.md) | lemma | 340–367 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_latticePlus_iff_formFin`](17-mem_latticePlus_iff_formFin.md) | lemma | 370–406 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `formFin_star_smul_mem`, `star_smul_latticePlus_le`, `star_smul_latticePlus_le_latticeMinus`](18-formFin_star_smul_mem-and-2-more.md) | theorems | 409–432 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_inclXFin_eq_of_mulVec_eq`](19-exists_inclXFin_eq_of_mulVec_eq.md) | lemma | 435–475 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_lattice_inclXFin_mul_eq`](20-exists_lattice_inclXFin_mul_eq.md) | lemma | 478–521 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Periods/Grading.lean`](../Grading.lean/README.md)

**Used by files:** [`src/Lib/Weil/Periods/GradedLattice.lean`](../GradedLattice.lean/README.md) · [`src/Lib/Weil/Periods/LatticeBounds.lean`](../LatticeBounds.lean/README.md) · [`src/Lib/Weil/Periods/StringPowers.lean`](../StringPowers.lean/README.md) · [`src/New/UpperBound/Seesaw/Frequency.lean`](../../../../New/UpperBound/Seesaw/Frequency.lean/README.md)
<!-- /frag:index -->
