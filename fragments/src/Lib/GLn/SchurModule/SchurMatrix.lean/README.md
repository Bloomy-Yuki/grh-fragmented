<!-- frag:readme file src/Lib/GLn/SchurModule/SchurMatrix.lean -->
# `src/Lib/GLn/SchurModule/SchurMatrix.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1084 · **Fragments:** 42 · **Reviewed:** 0/42 · **Source:** [SchurMatrix.lean](../../../../../../src/Lib/GLn/SchurModule/SchurMatrix.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [`prod_tableauPoly_mem_nabla`](02-prod_tableauPoly_mem_nabla.md) | lemma | 77–93 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_isTableauBasis`](03-exists_isTableauBasis.md) | lemma | 96–132 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `isTableauBasis_epsilon`, `linearIndependent_basisTableau`, `exists_sum_basisTableau_smul_eq`](04-isTableauBasis_epsilon-and-2-more.md) | theorems | 135–164 | — | — | ⬜ | *not described yet* |
| 5 | [`sum_basisTableau_mul_alternant`](05-sum_basisTableau_mul_alternant.md) | lemma | 167–183 | — | — | ⬜ | *not described yet* |
| 6 | [`linearIndependent_nablaBasis`](06-linearIndependent_nablaBasis.md) | lemma | 186–225 | — | — | ⬜ | *not described yet* |
| 7 | [`isRegular_detPow`](07-isRegular_detPow.md) | lemma | 228–246 | — | — | ⬜ | *not described yet* |
| 8 | [`GL.rowSubst_minor`](08-GL.rowSubst_minor.md) | lemma | 249–273 | — | — | ⬜ | *not described yet* |
| 9 | [`rowSubst_detPow`](09-rowSubst_detPow.md) | lemma | 276–280 | — | — | ⬜ | *not described yet* |
| 10 | [`nabla_le_span_nablaBasis_mul_detPow`](10-nabla_le_span_nablaBasis_mul_detPow.md) | lemma | 283–357 | — | — | ⬜ | *not described yet* |
| 11 | [`GL.nablaCombination_injective`](11-GL.nablaCombination_injective.md) | lemma | 360–363 | — | — | ⬜ | *not described yet* |
| 12 | [`range_nablaCombination`](12-range_nablaCombination.md) | lemma | 366–380 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `sum_coords_nablaBasis`, `GL.linearIndependent_nablaBasis_mul_detPow`](13-sum_coords_nablaBasis-and-1-more.md) | theorems | 383–395 | — | — | ⬜ | *not described yet* |
| 14 | [`GL.coord_mem_of_coeff_mem`](14-GL.coord_mem_of_coeff_mem.md) | lemma | 398–427 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `FitsRanks.refl`, `schurDetExp_self`](15-FitsRanks.refl-and-1-more.md) | theorems | 430–441 | — | — | ⬜ | *not described yet* |
| 16 | [`GL.schur_eq_of_expansion`](16-GL.schur_eq_of_expansion.md) | lemma | 444–457 | — | — | ⬜ | *not described yet* |
| 17 | [`schur_diagonal_eq_prod`](17-schur_diagonal_eq_prod.md) | lemma | 460–471 | — | — | ⬜ | *not described yet* |
| 18 | [`weyl_character`](18-weyl_character.md) | lemma | 474–503 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `schur_one`, `schur_diagonal`](19-schur_one-and-1-more.md) | theorems | 506–521 | — | — | ⬜ | *not described yet* |
| 20 | [`GL.diagramWeight_eq_of_fitsRanks`](20-GL.diagramWeight_eq_of_fitsRanks.md) | lemma | 524–541 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_schur_smul_nablaBasis`](21-sum_schur_smul_nablaBasis.md) | lemma | 544–563 | — | — | ⬜ | *not described yet* |
| 22 | [`schur_map`](22-schur_map.md) | lemma | 566–578 | — | — | ⬜ | *not described yet* |
| 23 | [`map_schur`](23-map_schur.md) | lemma | 581–588 | — | — | ⬜ | *not described yet* |
| 24 | [`schur_mul_left`](24-schur_mul_left.md) | lemma | 591–617 | — | — | ⬜ | *not described yet* |
| 25 | [`schur_mul_right`](25-schur_mul_right.md) | lemma | 620–641 | — | — | ⬜ | *not described yet* |
| 26 | [`schurDetExp_unit_eq`](26-schurDetExp_unit_eq.md) | lemma | 644–649 | — | — | ⬜ | *not described yet* |
| 27 | [`schur_apply_eq_prod`](27-schur_apply_eq_prod.md) | lemma | 652–689 | — | — | ⬜ | *not described yet* |
| 28 | [`schur_smul`](28-schur_smul.md) | lemma | 692–700 | — | — | ⬜ | *not described yet* |
| 29 | [`New.weylRep`](29-New.weylRep.md) | def | 703–717 | — | — | ⬜ | *not described yet* |
| 30 | [`tableau_col_injective`](30-tableau_col_injective.md) | lemma | 720–757 | — | — | ⬜ | *not described yet* |
| 31 | [`sum_tableauWeight`](31-sum_tableauWeight.md) | lemma | 760–766 | — | — | ⬜ | *not described yet* |
| 32 | [`sum_tableauWeight_le`](32-sum_tableauWeight_le.md) | lemma | 769–807 | — | — | ⬜ | *not described yet* |
| 33 | [`GL.eval_rowSubst`](33-GL.eval_rowSubst.md) | lemma | 810–822 | — | — | ⬜ | *not described yet* |
| 34 | [`schur_mulVec_weylEval`](34-schur_mulVec_weylEval.md) | lemma | 825–842 | — | — | ⬜ | *not described yet* |
| 35 | [`schur_mulVec_weylEval_of_schurDetExp_eq_zero`](35-schur_mulVec_weylEval_of_schurDetExp_eq_zero.md) | lemma | 845–854 | — | — | ⬜ | *not described yet* |
| 36 | [`weylKernel_mem_nablaFamily`](36-weylKernel_mem_nablaFamily.md) | lemma | 857–864 | — | — | ⬜ | *not described yet* |
| 37 | [`GL.eval_weylKernel_permArray`](37-GL.eval_weylKernel_permArray.md) | lemma | 867–876 | — | — | ⬜ | *not described yet* |
| 38 | [`nablaBasis_eq_weylEval_smul_weylKernel_of_lt`](38-nablaBasis_eq_weylEval_smul_weylKernel_of_lt.md) | lemma | 879–909 | — | — | ⬜ | *not described yet* |
| 39 | [`weylEval_permArray_eq_zero_of_le`](39-weylEval_permArray_eq_zero_of_le.md) | lemma | 912–931 | — | — | ⬜ | *not described yet* |
| 40 | [`map_nablaBasis_eq_map_weylKernel_mul_weylEval`](40-map_nablaBasis_eq_map_weylKernel_mul_weylEval.md) | lemma | 934–965 | — | — | ⬜ | *not described yet* |
| 41 | [`exists_equiv_schur_one_row_eq_symPowMatrix`](41-exists_equiv_schur_one_row_eq_symPowMatrix.md) | lemma | 968–1062 | — | — | ⬜ | *not described yet* |
| 42 | [`New.continuous_schur`](42-New.continuous_schur.md) | lemma | 1065–1084 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/MinorBasis.lean`](../MinorBasis.lean/README.md) · [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../../../General/Groups/CongruenceSubgroups.lean/README.md)

**Used by files:** [`src/Lib/GLn/SchurModule/TensorModel.lean`](../TensorModel.lean/README.md)
<!-- /frag:index -->
