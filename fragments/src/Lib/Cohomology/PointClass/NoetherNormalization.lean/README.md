<!-- frag:readme file src/Lib/Cohomology/PointClass/NoetherNormalization.lean -->
# `src/Lib/Cohomology/PointClass/NoetherNormalization.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 868 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [NoetherNormalization.lean](../../../../../../src/Lib/Cohomology/PointClass/NoetherNormalization.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsHomogeneousSolution`, `evalForms`](02-IsHomogeneousSolution-and-1-more.md) | definitions | 64–74 | — | — | ⬜ | *not described yet* |
| 3 | [`aeval_smul_of_isHomogeneous`](03-aeval_smul_of_isHomogeneous.md) | lemma | 77–81 | — | — | ⬜ | *not described yet* |
| 4 | [`IsHomogeneousSolution.of_ker`](04-IsHomogeneousSolution.of_ker.md) | lemma | 84–96 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `IsHomogeneousSolution.map`, `IsHomogeneousSolution.smul`, `evalForms_map`, `evalForms_smul`](05-IsHomogeneousSolution.map-and-3-more.md) | theorems | 99–117 | — | — | ⬜ | *not described yet* |
| 6 | [`IsHomogeneousSolution.aeval_eq_zero_of_transcendental`](06-IsHomogeneousSolution.aeval_eq_zero_of_transcendental.md) | lemma | 120–140 | — | — | ⬜ | *not described yet* |
| 7 | [`IsHomogeneousSolution.refl`](07-IsHomogeneousSolution.refl.md) | lemma | 143–143 | — | — | ⬜ | *not described yet* |
| 8 | [`isIntegralElem_of_valuationSubring`](08-isIntegralElem_of_valuationSubring.md) | lemma | 146–154 | — | — | ⬜ | *not described yet* |
| 9 | [`IsNoetherNormalization`](09-IsNoetherNormalization.md) | def | 157–170 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_algHom_comp_eq_of_integral`](10-exists_algHom_comp_eq_of_integral.md) | lemma | 173–194 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_galois_hull`](11-exists_galois_hull.md) | lemma | 197–222 | — | — | ⬜ | *not described yet* |
| 12 | [`aeval_eq_zero_of_eliminated_forms`](12-aeval_eq_zero_of_eliminated_forms.md) | lemma | 225–248 | — | — | ⬜ | *not described yet* |
| 13 | [`isIntegralElem_of_no_common_zero`](13-isIntegralElem_of_no_common_zero.md) | lemma | 251–307 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_isNoetherNormalization`](14-exists_isNoetherNormalization.md) | lemma | 310–352 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_algEquiv_of_comp_eq`](15-exists_algEquiv_of_comp_eq.md) | lemma | 355–385 | — | — | ⬜ | *not described yet* |
| 16 | [`ker_aeval_le_ker_aeval_smul_of_transcendental`](16-ker_aeval_le_ker_aeval_smul_of_transcendental.md) | lemma | 388–408 | — | — | ⬜ | *not described yet* |
| 17 | [`isIntegral_aeval_of_evalForms_eq`](17-isIntegral_aeval_of_evalForms_eq.md) | lemma | 411–428 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_algHom_comp_eq_smul`](18-exists_algHom_comp_eq_smul.md) | lemma | 431–455 | — | — | ⬜ | *not described yet* |
| 19 | [`IsNoetherNormalization.GaloisClosure`](19-IsNoetherNormalization.GaloisClosure.md) | structure | 458–486 | — | — | ⬜ | *not described yet* |
| 20 | [`IsNoetherNormalization.nonempty_galoisClosure`](20-IsNoetherNormalization.nonempty_galoisClosure.md) | lemma | 489–556 | — | — | ⬜ | *not described yet* |
| 21 | [`IsNoetherNormalization.exists_galois_closure`](21-IsNoetherNormalization.exists_galois_closure.md) | lemma | 559–582 | — | — | ⬜ | *not described yet* |
| 22 | [`IsCoordsWithUnit`](22-IsCoordsWithUnit.md) | abbrev | 585–605 | — | — | ⬜ | *not described yet* |
| 23 | [`IsCoordsWithUnit.exists_chart_coords`](23-IsCoordsWithUnit.exists_chart_coords.md) | lemma | 608–632 | — | — | ⬜ | *not described yet* |
| 24 | [`IsCoordsWithUnit.exists_unit_smul_eq`](24-IsCoordsWithUnit.exists_unit_smul_eq.md) | lemma | 635–654 | — | — | ⬜ | *not described yet* |
| 25 | [`IsCoordsWithUnit.map_unit_smul`](25-IsCoordsWithUnit.map_unit_smul.md) | lemma | 657–666 | — | — | ⬜ | *not described yet* |
| 26 | [`IsCoordsWithUnit.comp`](26-IsCoordsWithUnit.comp.md) | lemma | 669–671 | — | — | ⬜ | *not described yet* |
| 27 | [`IsCoordsWithUnit.ext`](27-IsCoordsWithUnit.ext.md) | lemma | 674–686 | — | — | ⬜ | *not described yet* |
| 28 | [`IsCoordsWithUnit.exists_descend_of_injective`](28-IsCoordsWithUnit.exists_descend_of_injective.md) | lemma | 689–740 | — | — | ⬜ | *not described yet* |
| 29 | [`IsCoordsWithUnit.exists_universal_chart`](29-IsCoordsWithUnit.exists_universal_chart.md) | lemma | 743–793 | — | — | ⬜ | *not described yet* |
| 30 | [`IsCoordsWithUnit.exists_app_eq_algebraMap_of_isHomogeneousSolution`](30-IsCoordsWithUnit.exists_app_eq_algebraMap_of_isHomogeneousSo.md) | lemma | 796–836 | — | — | ⬜ | *not described yet* |
| 31 | [`IsCoordsWithUnit.exists_mem_open_of_isUnit`](31-IsCoordsWithUnit.exists_mem_open_of_isUnit.md) | lemma | 839–868 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/MultivariatePolynomials.lean`](../../../General/Algebra/MultivariatePolynomials.lean/README.md) · [`src/Lib/General/Geometry/PointsOfProperSchemes.lean`](../../../General/Geometry/PointsOfProperSchemes.lean/README.md) · [`src/Lib/General/Geometry/ProjectiveSpace.lean`](../../../General/Geometry/ProjectiveSpace.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/ProjectiveSpace.lean`](../ProjectiveSpace.lean/README.md)
<!-- /frag:index -->
