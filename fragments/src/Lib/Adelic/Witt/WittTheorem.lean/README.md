<!-- frag:readme file src/Lib/Adelic/Witt/WittTheorem.lean -->
# `src/Lib/Adelic/Witt/WittTheorem.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 870 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [WittTheorem.lean](../../../../../../src/Lib/Adelic/Witt/WittTheorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `HasLeftInv`, `colSpan`, `IsPrimitiveMatrix`, `instance [IsLocalRing R] : StarRing (ResidueField R)`](02-HasLeftInv-and-3-more.md) | definitions | 67–84 | — | — | ⬜ | *not described yet* |
| 3 | [`star_dotProduct_mulVec_comm`](03-star_dotProduct_mulVec_comm.md) | lemma | 87–92 | — | — | ⬜ | *not described yet* |
| 4 | [`quasiReflection`](04-quasiReflection.md) | def | 95–109 | — | — | ⬜ | *not described yet* |
| 5 | [`quasiReflection_mulVec`](05-quasiReflection_mulVec.md) | lemma | 112–120 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `HasLeftInv.injective_mulVec`, `HasLeftInv.of_ker_le_bot`, `HasLeftInv.of_ne_zero`](06-HasLeftInv.injective_mulVec-and-2-more.md) | theorems | 123–159 | — | — | ⬜ | *not described yet* |
| 7 | [`HasLeftInv.exists_dotProduct_mulVec_col_eq_ite`](07-HasLeftInv.exists_dotProduct_mulVec_col_eq_ite.md) | lemma | 162–173 | — | — | ⬜ | *not described yet* |
| 8 | [`Filling.exists_hasLeftInv_colSpan_eq`](08-Filling.exists_hasLeftInv_colSpan_eq.md) | lemma | 176–185 | — | — | ⬜ | *not described yet* |
| 9 | [`HasLeftInv.of_isUnit_gram`](09-HasLeftInv.of_isUnit_gram.md) | lemma | 188–192 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_units_add_star_eq`](10-exists_units_add_star_eq.md) | lemma | 195–208 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_quasiReflection_mulVec_eq`](11-exists_quasiReflection_mulVec_eq.md) | lemma | 211–226 | — | — | ⬜ | *not described yet* |
| 12 | [`witt_of_quasiReflection_mem`](12-witt_of_quasiReflection_mem.md) | lemma | 229–296 | — | — | ⬜ | *not described yet* |
| 13 | [`witt`](13-witt.md) | lemma | 299–312 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_isUnit_sub_star_Ô`](14-exists_isUnit_sub_star_O.md) | lemma | 315–345 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_orthonormal_frame_Ô`](15-exists_orthonormal_frame_O.md) | lemma | 348–362 | — | — | ⬜ | *not described yet* |
| 16 | [`New.exists_orthonormal_Ô`](16-New.exists_orthonormal_O.md) | lemma | 365–392 | — | — | ⬜ | *not described yet* |
| 17 | [`New.exists_unit_star_mul_self_eq`](17-New.exists_unit_star_mul_self_eq.md) | lemma | 395–418 | — | — | ⬜ | *not described yet* |
| 18 | [`IsPrimitiveMatrix.exists_map_subtype_eq`](18-IsPrimitiveMatrix.exists_map_subtype_eq.md) | lemma | 421–456 | — | — | ⬜ | *not described yet* |
| 19 | [`isPrimitiveMatrix_iff`](19-isPrimitiveMatrix_iff.md) | lemma | 459–470 | — | — | ⬜ | *not described yet* |
| 20 | [`isUnit_of_forall_isUnit_reduceAt`](20-isUnit_of_forall_isUnit_reduceAt.md) | lemma | 473–482 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_isUnit_add_Ô`](21-exists_isUnit_add_O.md) | lemma | 485–519 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_isUnit_mul_eq_and_conjTranspose_mul_eq`](22-exists_isUnit_mul_eq_and_conjTranspose_mul_eq.md) | lemma | 522–539 | — | — | ⬜ | *not described yet* |
| 23 | [`witt_Ô`](23-witt_O.md) | lemma | 542–569 | — | — | ⬜ | *not described yet* |
| 24 | [`witt_Ô_of_orthonormal`](24-witt_O-_of_orthonormal.md) | lemma | 572–590 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `besselFrame_castSucc`, `besselFrame_top`, `level_besselFrame`, `besselFrame_injective`, `le_level_inr`, `frameMatrix_unitriangular`](25-besselFrame_castSucc-and-5-more.md) | theorems | 593–648 | — | — | ⬜ | *not described yet* |
| 26 | [`mem_besselU0_iff`](26-mem_besselU0_iff.md) | lemma | 651–671 | — | — | ⬜ | *not described yet* |
| 27 | [`apply_inr_of_mem_besselU`](27-apply_inr_of_mem_besselU.md) | lemma | 674–685 | — | — | ⬜ | *not described yet* |
| 28 | [`eq_one_of_mem_besselU_of_fix`](28-eq_one_of_mem_besselU_of_fix.md) | lemma | 688–723 | — | — | ⬜ | *not described yet* |
| 29 | [`submatrix_mul_besselFrame`](29-submatrix_mul_besselFrame.md) | lemma | 726–737 | — | — | ⬜ | *not described yet* |
| 30 | [`frameMatrix_mul`](30-frameMatrix_mul.md) | lemma | 740–745 | — | — | ⬜ | *not described yet* |
| 31 | [`frameGram_inv_mul_mul`](31-frameGram_inv_mul_mul.md) | lemma | 748–768 | — | — | ⬜ | *not described yet* |
| 32 | [`eichlerMap`](32-eichlerMap.md) | def | 771–794 | — | — | ⬜ | *not described yet* |
| 33 | [`eichlerMap_mulVec`](33-eichlerMap_mulVec.md) | lemma | 797–799 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_unitary_eq_eichlerMap`](34-exists_unitary_eq_eichlerMap.md) | lemma | 802–831 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `Filling.frameGram_eq_frameImage`, `Filling.frameGram_inv`](35-Filling.frameGram_eq_frameImage-and-1-more.md) | theorems | 834–851 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_mulVec_eq_single_det`](36-exists_mulVec_eq_single_det.md) | lemma | 854–870 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/IdeleModulus.lean`](../../Adeles/IdeleModulus.lean/README.md) · [`src/Lib/GaloisRep/Hilbert90/UnitaryGroups.lean`](../../../GaloisRep/Hilbert90/UnitaryGroups.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Unitary/ComponentsAndBlockSums.lean`](../../Unitary/ComponentsAndBlockSums.lean/README.md) · [`src/Lib/Adelic/Witt/SmoothWitt.lean`](../SmoothWitt.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean`](../../../DiscreteSeries/Bruhat/FloorGroups.lean/README.md) · [`src/Lib/DiscreteSeries/Haar/TotalMass.lean`](../../../DiscreteSeries/Haar/TotalMass.lean/README.md) · [`src/Lib/GLn/SchurModule/GramMatrix.lean`](../../../GLn/SchurModule/GramMatrix.lean/README.md) · [`src/Lib/General/LinearAlgebra/HermiteForm.lean`](../../../General/LinearAlgebra/HermiteForm.lean/README.md) · [`src/Lib/General/Measure/QuadricDisintegration.lean`](../../../General/Measure/QuadricDisintegration.lean/README.md) · [`src/New/Appendix/DiscreteSeries/Positions.lean`](../../../../New/Appendix/DiscreteSeries/Positions.lean/README.md)
<!-- /frag:index -->
