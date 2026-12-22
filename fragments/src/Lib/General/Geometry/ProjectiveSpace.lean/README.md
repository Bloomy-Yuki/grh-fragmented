<!-- frag:readme file src/Lib/General/Geometry/ProjectiveSpace.lean -->
# `src/Lib/General/Geometry/ProjectiveSpace.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 948 · **Fragments:** 49 · **Reviewed:** 0/49 · **Source:** [ProjectiveSpace.lean](../../../../../../src/Lib/General/Geometry/ProjectiveSpace.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [`eval₂_mul_of_isHomogeneous`](02-eval2_mul_of_isHomogeneous.md) | lemma | 64–74 | — | — | ⬜ | *not described yet* |
| 3 | [`ProjSpace.X_mem_homogeneousSubmodule`](03-ProjSpace.X_mem_homogeneousSubmodule.md) | lemma | 77–80 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `ProjSpace`, `ProjSpace.coordFraction`, `ProjSpace.coordSection`, `ProjSpace.coordRatio`](04-ProjSpace-and-3-more.md) | definitions | 83–105 | — | — | ⬜ | *not described yet* |
| 5 | [`ProjSpace.map_coordSection_mul`](05-ProjSpace.map_coordSection_mul.md) | lemma | 108–121 | — | — | ⬜ | *not described yet* |
| 6 | [`ProjSpace.coordRatio_mul`](06-ProjSpace.coordRatio_mul.md) | lemma | 124–138 | — | — | ⬜ | *not described yet* |
| 7 | [`ProjSpace.hyperplaneBundle`](07-ProjSpace.hyperplaneBundle.md) | def | 141–154 | — | — | ⬜ | *not described yet* |
| 8 | [`ProjSpace.isAffineOpen_chart`](08-ProjSpace.isAffineOpen_chart.md) | lemma | 157–159 | — | — | ⬜ | *not described yet* |
| 9 | [`ProjSpace.landsIn_chart_iff_isUnit`](09-ProjSpace.landsIn_chart_iff_isUnit.md) | lemma | 162–178 | — | — | ⬜ | *not described yet* |
| 10 | [`IsHomogeneousCoords`](10-IsHomogeneousCoords.md) | def | 181–187 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `IsHomogeneousCoords.landsIn_iff_isUnit`, `IsHomogeneousCoords.transition_eq_mul_inverse`, `IsHomogeneousCoords.intro`, `landsIn_mul_opens_iff`](11-IsHomogeneousCoords.landsIn_iff_isUnit-and-3-more.md) | theorems | 190–207 | — | — | ⬜ | *not described yet* |
| 12 | [`IsLinearSystem`](12-IsLinearSystem.md) | structure | 210–222 | — | — | ⬜ | *not described yet* |
| 13 | [`_root_.New.ProjSpace.isLinearSystem_hyperplaneBundle`](13-_root_.New.ProjSpace.isLinearSystem_hyperplaneBundle.md) | lemma | 225–236 | — | — | ⬜ | *not described yet* |
| 14 | [`IsLinearSystem.ext_of_transition_eq_mul`](14-IsLinearSystem.ext_of_transition_eq_mul.md) | lemma | 239–262 | — | — | ⬜ | *not described yet* |
| 15 | [`IsLinearSystem.isSection`](15-IsLinearSystem.isSection.md) | lemma | 265–274 | — | — | ⬜ | *not described yet* |
| 16 | [`IsLinearSystem.pull`](16-IsLinearSystem.pull.md) | lemma | 277–281 | — | — | ⬜ | *not described yet* |
| 17 | [`isHomogeneousCoords_mul_prod`](17-isHomogeneousCoords_mul_prod.md) | lemma | 284–293 | — | — | ⬜ | *not described yet* |
| 18 | [`IsLinearSystem.mul`](18-IsLinearSystem.mul.md) | lemma | 296–309 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `pull_iff`, `smul`](19-pull_iff-and-1-more.md) | theorems | 312–325 | — | — | ⬜ | *not described yet* |
| 20 | [`map`](20-map.md) | lemma | 328–342 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `mul`, `exists_ne_zero`, `ne_zero`](21-mul-and-2-more.md) | theorems | 345–360 | — | — | ⬜ | *not described yet* |
| 22 | [`_root_.New.ProjSpace.exists_hom_mul_coordSection_eq`](22-_root_.New.ProjSpace.exists_hom_mul_coordSection_eq.md) | lemma | 363–380 | — | — | ⬜ | *not described yet* |
| 23 | [`_root_.New.ProjSpace.exists_isHomogeneousCoords`](23-_root_.New.ProjSpace.exists_isHomogeneousCoords.md) | lemma | 383–399 | — | — | ⬜ | *not described yet* |
| 24 | [`IsProjEmbedding`](24-IsProjEmbedding.md) | structure | 402–413 | — | — | ⬜ | *not described yet* |
| 25 | [`IsProjEmbedding.eq_of_isHomogeneousCoords`](25-IsProjEmbedding.eq_of_isHomogeneousCoords.md) | lemma | 416–426 | — | — | ⬜ | *not described yet* |
| 26 | [`IsProjEmbedding.of_isPullback`](26-IsProjEmbedding.of_isPullback.md) | lemma | 429–439 | — | — | ⬜ | *not described yet* |
| 27 | [`_root_.New.ProjSpace.surjective_eval₂Hom_coordFraction`](27-_root_.New.ProjSpace.surjective_eval2Hom_coordFraction.md) | lemma | 442–462 | — | — | ⬜ | *not described yet* |
| 28 | [`_root_.New.ProjSpace.hom_ext_of_coordSection_eq`](28-_root_.New.ProjSpace.hom_ext_of_coordSection_eq.md) | lemma | 465–474 | — | — | ⬜ | *not described yet* |
| 29 | [`_root_.New.ProjSpace.isProper_specZIsTerminal_from`](29-_root_.New.ProjSpace.isProper_specZIsTerminal_from.md) | lemma | 477–488 | — | — | ⬜ | *not described yet* |
| 30 | [`_root_.New.isProjEmbedding_projSpace`](30-_root_.New.isProjEmbedding_projSpace.md) | lemma | 491–508 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_hom_isHomogeneousCoords_of_cover`](31-exists_hom_isHomogeneousCoords_of_cover.md) | lemma | 511–548 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_landsIn_opens_iff_isUnit`](32-exists_landsIn_opens_iff_isUnit.md) | lemma | 551–578 | — | — | ⬜ | *not described yet* |
| 33 | [`picClass_eq_of_isHomogeneousCoords`](33-picClass_eq_of_isHomogeneousCoords.md) | lemma | 581–602 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_picClass_eq_pull_hyperplane`](34-exists_picClass_eq_pull_hyperplane.md) | lemma | 605–642 | — | — | ⬜ | *not described yet* |
| 35 | [`IsLinearSystem.exists_hom_projSpace`](35-IsLinearSystem.exists_hom_projSpace.md) | lemma | 645–661 | — | — | ⬜ | *not described yet* |
| 36 | [`_root_.New.Variety.HasProjEmbedding`](36-_root_.New.Variety.HasProjEmbedding.md) | class | 664–674 | — | — | ⬜ | *not described yet* |
| 37 | [`instance [h : Variety.HasProjEmbedding s] : IsProper s`](37-instance-h-Variety.HasProjEmbedding-s-IsProper-s.md) | instance | 677–699 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `ext`, `comp`](38-ext-and-1-more.md) | theorems | 702–719 | — | — | ⬜ | *not described yet* |
| 39 | [`mul`](39-mul.md) | lemma | 722–738 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_isClosedImmersion`](40-exists_isClosedImmersion.md) | lemma | 741–757 | — | — | ⬜ | *not described yet* |
| 41 | [`exists_affine_chart`](41-exists_affine_chart.md) | lemma | 760–820 | — | — | ⬜ | *not described yet* |
| 42 | [`pi`](42-pi.md) | def | 823–849 | — | — | ⬜ | *not described yet* |
| 43 | [`pow`](43-pow.md) | def | 852–854 | — | — | ⬜ | *not described yet* |
| 44 | [`picClass_pi`](44-picClass_pi.md) | lemma | 857–872 | — | — | ⬜ | *not described yet* |
| 45 | [`IsLinearSystem.pi`](45-IsLinearSystem.pi.md) | lemma | 875–901 | — | — | ⬜ | *not described yet* |
| 46 | [`pull_pi`](46-pull_pi.md) | lemma | 904–904 | — | — | ⬜ | *not described yet* |
| 47 | [`isProjEmbedding_pi`](47-isProjEmbedding_pi.md) | lemma | 907–930 | — | — | ⬜ | *not described yet* |
| 48 | [`picClass_pow`](48-picClass_pow.md) | lemma | 933–934 | — | — | ⬜ | *not described yet* |
| 49 | [`IsProjEmbedding.pow`](49-IsProjEmbedding.pow.md) | lemma | 937–948 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/LineBundles.lean`](../LineBundles.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/NoetherNormalization.lean`](../../../Cohomology/PointClass/NoetherNormalization.lean/README.md) · [`src/Lib/General/Geometry/DenseComplexPoints.lean`](../DenseComplexPoints.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Pairings.lean`](../../../Shimura/AbelianScheme/Pairings.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../../Shimura/Uniformisation/HolomorphicFamilies.lean/README.md)
<!-- /frag:index -->
