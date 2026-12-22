<!-- frag:readme file src/Lib/DiscreteSeries/Rigidity/RepresentationsAndCasimirs.lean -->
# `src/Lib/DiscreteSeries/Rigidity/RepresentationsAndCasimirs.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 507 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [RepresentationsAndCasimirs.lean](../../../../../../src/Lib/DiscreteSeries/Rigidity/RepresentationsAndCasimirs.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`GlModule`](02-GlModule.md) | structure | 57–63 | — | — | ⬜ | *not described yet* |
| 3 | [`IsUnitaryRep`](03-IsUnitaryRep.md) | structure | 66–83 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `instance : CoeFun (GlModule n M) fun _ : GlModule n M ↦ Mat…`, `GlModule.E`](04-instance-CoeFun-GlModule-n-M-fun-_-GlModule-n-M-Ma-and-1-more.md) | definitions | 86–92 | — | — | ⬜ | *not described yet* |
| 5 | [`GlModule.restrictTo`](05-GlModule.restrictTo.md) | def | 95–103 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `IsDerivedAction`, `GlModule.IsCompactPrimitive`, `HCParam.IsKHighest`, `HCParam.rootCone`, `GlModule.IsCoeffMap`, `GlModule.casimir`](06-IsDerivedAction-and-5-more.md) | definitions | 106–144 | — | — | ⬜ | *not described yet* |
| 7 | [`GlModule.casimirK`](07-GlModule.casimirK.md) | abbrev | 147–154 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `IsUnitaryCasimirGe`, `HCParam.casimirKValue`, `adTwist`, `word`](08-IsUnitaryCasimirGe-and-3-more.md) | definitions | 157–195 | — | — | ⬜ | *not described yet* |
| 9 | [`filtration`](09-filtration.md) | def | 198–208 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `map_single_mul_single`, `apply_eq_sum`, `apply_apply_eq_swap_add_bracket`, `E_apply_E_apply`](10-map_single_mul_single-and-3-more.md) | theorems | 211–245 | — | — | ⬜ | *not described yet* |
| 11 | [`commute_E_sum_E_mul_mul_E`](11-commute_E_sum_E_mul_mul_E.md) | theorem | 248–266 | — | — | ⬜ | *not described yet* |
| 12 | [`commute_E_casimirK`](12-commute_E_casimirK.md) | theorem | 269–272 | — | — | ⬜ | *not described yet* |
| 13 | [`casimirK_one_adTwist`](13-casimirK_one_adTwist.md) | theorem | 275–296 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `filtration_mono`, `self_mem_filtration`, `E_mem_filtration_succ`](14-filtration_mono-and-2-more.md) | theorems | 299–312 | — | — | ⬜ | *not described yet* |
| 15 | [`E_mem_filtration`](15-E_mem_filtration.md) | theorem | 315–330 | — | — | ⬜ | *not described yet* |
| 16 | [`casimirK_eq_smul_of_mem_filtration`](16-casimirK_eq_smul_of_mem_filtration.md) | theorem | 333–343 | — | — | ⬜ | *not described yet* |
| 17 | [`generatedModule`](17-generatedModule.md) | def | 346–352 | — | — | ⬜ | *not described yet* |
| 18 | [`casimirK_generatedModule`](18-casimirK_generatedModule.md) | theorem | 355–365 | — | — | ⬜ | *not described yet* |
| 19 | [`HCParam.IsKHighest.of_E_eq_smul`](19-HCParam.IsKHighest.of_E_eq_smul.md) | theorem | 368–389 | — | — | ⬜ | *not described yet* |
| 20 | [`GlModule.casimir_eq_diag_add_twoRho_add`](20-GlModule.casimir_eq_diag_add_twoRho_add.md) | theorem | 392–426 | — | — | ⬜ | *not described yet* |
| 21 | [`HCParam.IsKHighest.casimirK_eq_smul`](21-HCParam.IsKHighest.casimirK_eq_smul.md) | theorem | 429–444 | — | — | ⬜ | *not described yet* |
| 22 | [`IsUnitaryCasimirGe.inner_casimir`](22-IsUnitaryCasimirGe.inner_casimir.md) | theorem | 447–452 | — | — | ⬜ | *not described yet* |
| 23 | [`HCParam.IsKHighest.sum_card_sq_add_mul_nonneg`](23-HCParam.IsKHighest.sum_card_sq_add_mul_nonneg.md) | theorem | 455–507 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/FlenstedJensen/Defs.lean`](../../FlenstedJensen/Defs.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean`](../../FlenstedJensen/RightDerivatives.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/FockDualPair.lean`](../../Theta/FockDualPair.lean/README.md)
<!-- /frag:index -->
