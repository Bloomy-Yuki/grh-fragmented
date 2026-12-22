<!-- frag:readme file src/Lib/Shimura/ThetaModuli/ThetaFamilyRigidity.lean -->
# `src/Lib/Shimura/ThetaModuli/ThetaFamilyRigidity.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 667 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [ThetaFamilyRigidity.lean](../../../../../../src/Lib/Shimura/ThetaModuli/ThetaFamilyRigidity.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`ThetaFamily`](02-ThetaFamily.md) | structure | 58–107 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `ThetaObject`, `groupScheme`, `toFamily`](03-ThetaObject-and-2-more.md) | definitions | 110–134 | — | — | ⬜ | *not described yet* |
| 4 | [`isGroupBaseChange`](04-isGroupBaseChange.md) | lemma | 137–139 | — | — | ⬜ | *not described yet* |
| 5 | [`smoothOfRelativeDimension`](05-smoothOfRelativeDimension.md) | instance | 142–148 | — | — | ⬜ | *not described yet* |
| 6 | [`lineBundle`](06-lineBundle.md) | def | 151–156 | — | — | ⬜ | *not described yet* |
| 7 | [`isProjEmbedding`](07-isProjEmbedding.md) | lemma | 159–161 | — | — | ⬜ | *not described yet* |
| 8 | [`levelPoints`](08-levelPoints.md) | def | 164–167 | — | — | ⬜ | *not described yet* |
| 9 | [`levelPoints_comp_toFamily`](09-levelPoints_comp_toFamily.md) | lemma | 170–173 | — | — | ⬜ | *not described yet* |
| 10 | [`hasClassLaws`](10-hasClassLaws.md) | lemma | 176–185 | — | — | ⬜ | *not described yet* |
| 11 | [`pairing_pow_smul_adjoint`](11-pairing_pow_smul_adjoint.md) | lemma | 188–238 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `IsPullbackAlong`, `schemeMap`](12-IsPullbackAlong-and-1-more.md) | definitions | 241–254 | — | — | ⬜ | *not described yet* |
| 13 | [`comp_toFamily`](13-comp_toFamily.md) | lemma | 257–258 | — | — | ⬜ | *not described yet* |
| 14 | [`isGroupBaseChange`](14-isGroupBaseChange.md) | lemma | 261–278 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `lineBundle_eq_pull`, `lineBundle_pow_eq_pull`](15-lineBundle_eq_pull-and-1-more.md) | theorems | 281–288 | — | — | ⬜ | *not described yet* |
| 16 | [`levelPoints_eq_pullSection`](16-levelPoints_eq_pullSection.md) | lemma | 291–299 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_isPullbackAlong`](17-exists_isPullbackAlong.md) | lemma | 302–303 | — | — | ⬜ | *not described yet* |
| 18 | [`baseHom`](18-baseHom.md) | def | 306–310 | — | — | ⬜ | *not described yet* |
| 19 | [`FullLevelStructure`](19-FullLevelStructure.md) | structure | 313–335 | — | — | ⬜ | *not described yet* |
| 20 | [`IsPullbackAlong.baseHom_eq_comp`](20-IsPullbackAlong.baseHom_eq_comp.md) | lemma | 338–344 | — | — | ⬜ | *not described yet* |
| 21 | [`IsTangentLogAt`](21-IsTangentLogAt.md) | structure | 347–365 | — | — | ⬜ | *not described yet* |
| 22 | [`IsTangentLog`](22-IsTangentLog.md) | def | 368–373 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_isTangentLog`](23-exists_isTangentLog.md) | lemma | 376–431 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_tangent_log`](24-exists_tangent_log.md) | lemma | 434–451 | — | — | ⬜ | *not described yet* |
| 25 | [`FullLevelStructure.exists_isTranslationLift`](25-FullLevelStructure.exists_isTranslationLift.md) | lemma | 454–464 | — | — | ⬜ | *not described yet* |
| 26 | [`FullLevelStructure.exists_pullback`](26-FullLevelStructure.exists_pullback.md) | lemma | 467–518 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `HasSpanningCoords`, `thetaConstants`](27-HasSpanningCoords-and-1-more.md) | definitions | 521–545 | — | — | ⬜ | *not described yet* |
| 28 | [`isThetaStructure`](28-isThetaStructure.md) | lemma | 548–557 | — | — | ⬜ | *not described yet* |
| 29 | [`eq_zero_of_pairing_eq_zero`](29-eq_zero_of_pairing_eq_zero.md) | lemma | 560–625 | — | — | ⬜ | *not described yet* |
| 30 | [`eq_and_comp_toFamily_eq_of_hom`](30-eq_and_comp_toFamily_eq_of_hom.md) | lemma | 628–667 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/AbelianScheme/TangentCoordinates.lean`](../../AbelianScheme/TangentCoordinates.lean/README.md) · [`src/Lib/Shimura/ThetaGroup.lean`](../../ThetaGroup.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/PELThetaTori.lean`](../PELThetaTori.lean/README.md)

**Used by files:** [`src/Lib/Shimura/HeckeTower/Model.lean`](../../HeckeTower/Model.lean/README.md) · [`src/Lib/Shimura/Uniformisation/TorusModel.lean`](../../Uniformisation/TorusModel.lean/README.md)
<!-- /frag:index -->
