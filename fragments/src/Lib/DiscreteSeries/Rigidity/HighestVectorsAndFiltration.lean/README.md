<!-- frag:readme file src/Lib/DiscreteSeries/Rigidity/HighestVectorsAndFiltration.lean -->
# `src/Lib/DiscreteSeries/Rigidity/HighestVectorsAndFiltration.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 983 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [HighestVectorsAndFiltration.lean](../../../../../../src/Lib/DiscreteSeries/Rigidity/HighestVectorsAndFiltration.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [`wordWeight`](02-wordWeight.md) | def | 78–81 | — | — | ⬜ | *not described yet* |
| 3 | [`GlModule.E_self_E_apply_eq_smul`](03-GlModule.E_self_E_apply_eq_smul.md) | theorem | 84–92 | — | — | ⬜ | *not described yet* |
| 4 | [`HCParam.exists_highest_vector`](04-HCParam.exists_highest_vector.md) | theorem | 95–125 | — | — | ⬜ | *not described yet* |
| 5 | [`abs_wordWeight_sub_le`](05-abs_wordWeight_sub_le.md) | theorem | 128–144 | — | — | ⬜ | *not described yet* |
| 6 | [`HCParam.IsKHighest.E_self_word_eq_smul`](06-HCParam.IsKHighest.E_self_word_eq_smul.md) | theorem | 147–161 | — | — | ⬜ | *not described yet* |
| 7 | [`HCParam.IsKHighest.filtration_le_of_word_mem`](07-HCParam.IsKHighest.filtration_le_of_word_mem.md) | theorem | 164–215 | — | — | ⬜ | *not described yet* |
| 8 | [`HCParam.IsKHighest.finite_filtration`](08-HCParam.IsKHighest.finite_filtration.md) | theorem | 218–270 | — | — | ⬜ | *not described yet* |
| 9 | [`IsKInvariantForm`](09-IsKInvariantForm.md) | def | 273–295 | — | — | ⬜ | *not described yet* |
| 10 | [`IsKInvariantForm.mul_E`](10-IsKInvariantForm.mul_E.md) | theorem | 298–311 | — | — | ⬜ | *not described yet* |
| 11 | [`IsKInvariantForm.sum_inner_casimirK`](11-IsKInvariantForm.sum_inner_casimirK.md) | theorem | 314–331 | — | — | ⬜ | *not described yet* |
| 12 | [`HCParam.IsKHighest.casimirK_bound_of_highest`](12-HCParam.IsKHighest.casimirK_bound_of_highest.md) | theorem | 334–406 | — | — | ⬜ | *not described yet* |
| 13 | [`GlModule.apply_mem_filtration_succ`](13-GlModule.apply_mem_filtration_succ.md) | theorem | 409–413 | — | — | ⬜ | *not described yet* |
| 14 | [`HCParam.IsKHighest.norm_apply_le_mul_norm`](14-HCParam.IsKHighest.norm_apply_le_mul_norm.md) | theorem | 416–481 | — | — | ⬜ | *not described yet* |
| 15 | [`HCParam.IsKHighest.norm_apply_le_of_mem_filtration`](15-HCParam.IsKHighest.norm_apply_le_of_mem_filtration.md) | theorem | 484–497 | — | — | ⬜ | *not described yet* |
| 16 | [`New.casimirKValue_lowestKType_add_le`](16-New.casimirKValue_lowestKType_add_le.md) | theorem | 500–555 | — | — | ⬜ | *not described yet* |
| 17 | [`New.map_mem_orthogonal_filtration`](17-New.map_mem_orthogonal_filtration.md) | theorem | 558–570 | — | — | ⬜ | *not described yet* |
| 18 | [`New.sum_norm_sq_le_sum_re_inner_lie`](18-New.sum_norm_sq_le_sum_re_inner_lie.md) | theorem | 573–651 | — | — | ⬜ | *not described yet* |
| 19 | [`New.IsDetectingFamily`](19-New.IsDetectingFamily.md) | structure | 654–678 | — | — | ⬜ | *not described yet* |
| 20 | [`New.IsDetectingFamily.mul_E`](20-New.IsDetectingFamily.mul_E.md) | theorem | 681–736 | — | — | ⬜ | *not described yet* |
| 21 | [`New.exists_detecting_family`](21-New.exists_detecting_family.md) | theorem | 739–778 | — | — | ⬜ | *not described yet* |
| 22 | [`New.mem_orthogonal_filtration_of_casimirK`](22-New.mem_orthogonal_filtration_of_casimirK.md) | theorem | 781–813 | — | — | ⬜ | *not described yet* |
| 23 | [`HCParam.IsKHighest.coeffMap_eq_zero`](23-HCParam.IsKHighest.coeffMap_eq_zero.md) | theorem | 816–903 | — | — | ⬜ | *not described yet* |
| 24 | [`IsDerivedAction.isCoeffMap`](24-IsDerivedAction.isCoeffMap.md) | theorem | 906–920 | — | — | ⬜ | *not described yet* |
| 25 | [`IsUnitaryRep.exists_innerProductSpace`](25-IsUnitaryRep.exists_innerProductSpace.md) | theorem | 923–942 | — | — | ⬜ | *not described yet* |
| 26 | [`IsUnitaryRep.form_apply_eq_form_inv_apply`](26-IsUnitaryRep.form_apply_eq_form_inv_apply.md) | theorem | 945–949 | — | — | ⬜ | *not described yet* |
| 27 | [`IsDerivedAction.form_E_eq_sign_mul`](27-IsDerivedAction.form_E_eq_sign_mul.md) | theorem | 952–983 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Holomorphic/HighestVectorExtension.lean`](../../Holomorphic/HighestVectorExtension.lean/README.md) · [`src/Lib/General/LinearAlgebra/Eigenvalues.lean`](../../../General/LinearAlgebra/Eigenvalues.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/FlenstedJensen/SquareIntegrability.lean`](../../FlenstedJensen/SquareIntegrability.lean/README.md)
<!-- /frag:index -->
