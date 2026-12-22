<!-- frag:readme file src/Lib/General/Measure/HaarModulus.lean -->
# `src/Lib/General/Measure/HaarModulus.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 533 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [HaarModulus.lean](../../../../../../src/Lib/General/Measure/HaarModulus.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–45 | — | — | ⬜ | *not described yet* |
| 2 | [`New.unitsMapNonUnital`](02-New.unitsMapNonUnital.md) | def | 48–56 | — | — | ⬜ | *not described yet* |
| 3 | [`New.exists_GL_col_mem_of_span`](03-New.exists_GL_col_mem_of_span.md) | lemma | 59–72 | — | — | ⬜ | *not described yet* |
| 4 | [`measure_le_of_div_mem`](04-measure_le_of_div_mem.md) | lemma | 75–96 | — | — | ⬜ | *not described yet* |
| 5 | [`HasStableLifts`](05-HasStableLifts.md) | def | 99–106 | — | — | ⬜ | *not described yet* |
| 6 | [`map_restrict_apply_preimage_mul_mul`](06-map_restrict_apply_preimage_mul_mul.md) | lemma | 109–127 | — | — | ⬜ | *not described yet* |
| 7 | [`isMulLeftInvariant_map_restrict`](07-isMulLeftInvariant_map_restrict.md) | lemma | 130–138 | — | — | ⬜ | *not described yet* |
| 8 | [`measure_smul_map_restrict_eq_smul_inv`](08-measure_smul_map_restrict_eq_smul_inv.md) | lemma | 141–162 | — | — | ⬜ | *not described yet* |
| 9 | [`isMulLeftInvariant_measure_smul_inv`](09-isMulLeftInvariant_measure_smul_inv.md) | lemma | 165–177 | — | — | ⬜ | *not described yet* |
| 10 | [`map_restrict_haar_eq`](10-map_restrict_haar_eq.md) | lemma | 180–195 | — | — | ⬜ | *not described yet* |
| 11 | [`inv_distribHaarChar_eq_relIndex_div`](11-inv_distribHaarChar_eq_relIndex_div.md) | lemma | 198–226 | — | — | ⬜ | *not described yet* |
| 12 | [`map_addHaar_eq_smul_of_semiconj`](12-map_addHaar_eq_smul_of_semiconj.md) | lemma | 229–248 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `map_const_smul_eq_inv_distribHaarChar_smul`, `map_smul_eq_inv_distribHaarChar_smul`](13-map_const_smul_eq_inv_distribHaarChar_smul-and-1-more.md) | theorems | 251–268 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `instance : ContinuousSMul (GL n R) (n → R)`, `instance : ContinuousConstSMul (GL n R) (n → R)`, `genIndex`](14-instance-ContinuousSMul-GL-n-R-n-R-and-2-more.md) | definitions | 271–289 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `genIndex_eq_inv_distribHaarChar`, `genIndex_pos`, `genIndex_eq_relIndex_div`](15-genIndex_eq_inv_distribHaarChar-and-2-more.md) | theorems | 292–305 | — | — | ⬜ | *not described yet* |
| 16 | [`genIndex_eq_card`](16-genIndex_eq_card.md) | lemma | 308–334 | — | — | ⬜ | *not described yet* |
| 17 | [`genIndex_det_eq_one`](17-genIndex_det_eq_one.md) | lemma | 337–347 | — | — | ⬜ | *not described yet* |
| 18 | [`distribHaarChar_eq_one_of_mem_intGL`](18-distribHaarChar_eq_one_of_mem_intGL.md) | lemma | 350–364 | — | — | ⬜ | *not described yet* |
| 19 | [`distribHaarChar_diagGL`](19-distribHaarChar_diagGL.md) | lemma | 367–385 | — | — | ⬜ | *not described yet* |
| 20 | [`inv_distribHaarChar_GL_eq_genIndex_det`](20-inv_distribHaarChar_GL_eq_genIndex_det.md) | lemma | 388–410 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `IsIntMatrix.det_mem`, `IsIntMatrix.adjugate`](21-IsIntMatrix.det_mem-and-1-more.md) | theorems | 413–446 | — | — | ⬜ | *not described yet* |
| 22 | [`one_le_genIndex`](22-one_le_genIndex.md) | lemma | 449–463 | — | — | ⬜ | *not described yet* |
| 23 | [`genIndex_star`](23-genIndex_star.md) | lemma | 466–490 | — | — | ⬜ | *not described yet* |
| 24 | [`toAddSubgroup_colLattice`](24-toAddSubgroup_colLattice.md) | lemma | 493–500 | — | — | ⬜ | *not described yet* |
| 25 | [`submoduleIndex_colLattice_div`](25-submoduleIndex_colLattice_div.md) | lemma | 503–516 | — | — | ⬜ | *not described yet* |
| 26 | [`submoduleIndex_colLattice_intVectors`](26-submoduleIndex_colLattice_intVectors.md) | lemma | 519–533 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/IntegralLattices.lean`](../../LinearAlgebra/IntegralLattices.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Places/Ideles.lean`](../../../ClassField/Places/Ideles.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../../Shimura/Uniformisation/AdelicFrames.lean/README.md) · [`src/Lib/Weil/Fock/Basic.lean`](../../../Weil/Fock/Basic.lean/README.md)
<!-- /frag:index -->
