<!-- frag:readme file src/Lib/Shimura/ThetaModuli/FlatClosure.lean -->
# `src/Lib/Shimura/ThetaModuli/FlatClosure.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1000 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [FlatClosure.lean](../../../../../../src/Lib/Shimura/ThetaModuli/FlatClosure.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance : Fintype (degree ⁻¹' {d} : Set (J →₀ ℕ))`, `IsCutDegree`, `thetaRanks`](02-instance-Fintype-degree-1-d-Set-J-0-N-and-2-more.md) | definitions | 72–90 | — | — | ⬜ | *not described yet* |
| 3 | [`eventually_isCutDegree`](03-eventually_isCutDegree.md) | lemma | 93–124 | — | — | ⬜ | *not described yet* |
| 4 | [`imageMod`](04-imageMod.md) | abbrev | 127–131 | — | — | ⬜ | *not described yet* |
| 5 | [`IsCutOut`](05-IsCutOut.md) | structure | 134–147 | — | — | ⬜ | *not described yet* |
| 6 | [`restrictSupport_le_homogeneousSubmodule`](06-restrictSupport_le_homogeneousSubmodule.md) | lemma | 150–154 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : Module.Finite A (homogeneousSubmodule J A d)`](07-instance-Module.Finite-A-homogeneousSubmodule-J-A-d.md) | instance | 157–159 | — | — | ⬜ | *not described yet* |
| 8 | [`imageMod_homogeneousSubmodule_eq`](08-imageMod_homogeneousSubmodule_eq.md) | lemma | 162–215 | — | — | ⬜ | *not described yet* |
| 9 | [`eq_zero_of_ncard_le_finrank`](09-eq_zero_of_ncard_le_finrank.md) | lemma | 218–227 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_independent_monomials`](10-exists_independent_monomials.md) | lemma | 230–247 | — | — | ⬜ | *not described yet* |
| 11 | [`IsCutOut.minors_eq_zero_iff`](11-IsCutOut.minors_eq_zero_iff.md) | lemma | 250–270 | — | — | ⬜ | *not described yet* |
| 12 | [`cofactorForm`](12-cofactorForm.md) | def | 273–278 | — | — | ⬜ | *not described yet* |
| 13 | [`IsCutOut.map_cofactorForm_mem`](13-IsCutOut.map_cofactorForm_mem.md) | lemma | 281–316 | — | — | ⬜ | *not described yet* |
| 14 | [`leadingExponents`](14-leadingExponents.md) | def | 319–336 | — | — | ⬜ | *not described yet* |
| 15 | [`IsCutOut.ncard_diff_leadingExponents_le`](15-IsCutOut.ncard_diff_leadingExponents_le.md) | lemma | 339–397 | — | — | ⬜ | *not described yet* |
| 16 | [`flat_of_exists_restrictSupport_of_eq_zero`](16-flat_of_exists_restrictSupport_of_eq_zero.md) | lemma | 400–422 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_map_and_flat_of_isCutOut`](17-eq_map_and_flat_of_isCutOut.md) | lemma | 425–513 | — | — | ⬜ | *not described yet* |
| 18 | [`IsCutOutAt`](18-IsCutOutAt.md) | def | 516–543 | — | — | ⬜ | *not described yet* |
| 19 | [`isCutOut_of_isCutOutAt`](19-isCutOut_of_isCutOutAt.md) | lemma | 546–564 | — | — | ⬜ | *not described yet* |
| 20 | [`IsFlatClosure`](20-IsFlatClosure.md) | structure | 567–586 | — | — | ⬜ | *not described yet* |
| 21 | [`IsChartPresentation`](21-IsChartPresentation.md) | structure | 589–604 | — | — | ⬜ | *not described yet* |
| 22 | [`flat_of_isChartPresentation`](22-flat_of_isChartPresentation.md) | lemma | 607–624 | — | — | ⬜ | *not described yet* |
| 23 | [`isReduced_of_isChartPresentation`](23-isReduced_of_isChartPresentation.md) | lemma | 627–637 | — | — | ⬜ | *not described yet* |
| 24 | [`isDenseFamily_of_isChartPresentation`](24-isDenseFamily_of_isChartPresentation.md) | lemma | 640–676 | — | — | ⬜ | *not described yet* |
| 25 | [`IsChartPresentation.ker_le_ker_iff`](25-IsChartPresentation.ker_le_ker_iff.md) | lemma | 679–709 | — | — | ⬜ | *not described yet* |
| 26 | [`IsChartPresentation.mem_ker_stalk_iff`](26-IsChartPresentation.mem_ker_stalk_iff.md) | lemma | 712–777 | — | — | ⬜ | *not described yet* |
| 27 | [`flat_stalkMap_of_flat_snd`](27-flat_stalkMap_of_flat_snd.md) | lemma | 780–797 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_reduced_projective_closure`](28-exists_reduced_projective_closure.md) | lemma | 800–820 | — | — | ⬜ | *not described yet* |
| 29 | [`flat_snd_and_iInf_ker_eq_of_isCutOutAt`](29-flat_snd_and_iInf_ker_eq_of_isCutOutAt.md) | lemma | 823–879 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_isHomogeneousCoords_of_ker_le_ker`](30-exists_isHomogeneousCoords_of_ker_le_ker.md) | lemma | 882–904 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_isFlatClosure`](31-exists_isFlatClosure.md) | lemma | 907–1000 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/MultivariatePolynomials.lean`](../../../General/Algebra/MultivariatePolynomials.lean/README.md) · [`src/Lib/General/Geometry/GeometricPoints.lean`](../../../General/Geometry/GeometricPoints.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatrixPolynomials.lean`](../../../General/LinearAlgebra/MatrixPolynomials.lean/README.md)

**Used by files:** [`src/Lib/Shimura/ThetaModuli/PELThetaTori.lean`](../PELThetaTori.lean/README.md)
<!-- /frag:index -->
