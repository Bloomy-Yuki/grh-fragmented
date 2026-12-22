<!-- frag:readme file src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean -->
# `src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1053 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [HolomorphicFamilies.lean](../../../../../../src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`ValuativeArc`](02-ValuativeArc.md) | class | 73–82 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `instance : ValuativeArc ℂ`, `instance (V : ValuationSubring ℂ) : ValuativeArc V`, `ComplexPoint`](03-instance-ValuativeArc-C-and-2-more.md) | definitions | 85–98 | — | — | ⬜ | *not described yet* |
| 4 | [`instance : IsSchemeTheoreticallyDominant ‹ValuativeArc O›.g…`](04-instance-IsSchemeTheoreticallyDominant-ValuativeArc-O-.g.md) | instance | 101–112 | — | — | ⬜ | *not described yet* |
| 5 | [`bijective_restrict_genericPt`](05-bijective_restrict_genericPt.md) | lemma | 115–141 | — | — | ⬜ | *not described yet* |
| 6 | [`atGeneric`](06-atGeneric.md) | def | 144–147 | — | — | ⬜ | *not described yet* |
| 7 | [`atGeneric_eq`](07-atGeneric_eq.md) | lemma | 150–153 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `HasGermAt`, `HolomorphicAt`, `IsJet`, `IsFirstOrderConst`, `IsHolomorphicImmersionAt`](08-HasGermAt-and-4-more.md) | definitions | 156–197 | — | — | ⬜ | *not described yet* |
| 9 | [`Uniformisation`](09-Uniformisation.md) | structure | 200–222 | — | — | ⬜ | *not described yet* |
| 10 | [`HasThetaCoords`](10-HasThetaCoords.md) | structure | 225–245 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `GermClass`, `instance : GermClass (ContinuousAt](11-GermClass-and-1-more.md) | definitions | 248–293 | — | — | ⬜ | *not described yet* |
| 12 | [`comp_hom`](12-comp_hom.md) | lemma | 296–300 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_isHomogeneousCoords`](13-exists_isHomogeneousCoords.md) | lemma | 303–316 | — | — | ⬜ | *not described yet* |
| 14 | [`of_affine`](14-of_affine.md) | lemma | 319–351 | — | — | ⬜ | *not described yet* |
| 15 | [`of_isHomogeneousCoords`](15-of_isHomogeneousCoords.md) | lemma | 354–381 | — | — | ⬜ | *not described yet* |
| 16 | [`of_jointly_mono`](16-of_jointly_mono.md) | lemma | 384–420 | — | — | ⬜ | *not described yet* |
| 17 | [`lift`](17-lift.md) | lemma | 423–440 | — | — | ⬜ | *not described yet* |
| 18 | [`instance : GermClass (AnalyticAt ℂ](18-instance-GermClass-AnalyticAt-C-w0-w0.md) | instance | 443–453 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `landsIn`, `ofSection_eq`, `unique`, `comp_hom`](19-landsIn-and-3-more.md) | theorems | 456–484 | — | — | ⬜ | *not described yet* |
| 20 | [`congr`](20-congr.md) | lemma | 487–496 | — | — | ⬜ | *not described yet* |
| 21 | [`fst_comp`](21-fst_comp.md) | lemma | 499–504 | — | — | ⬜ | *not described yet* |
| 22 | [`comp_base_eq`](22-comp_base_eq.md) | lemma | 507–516 | — | — | ⬜ | *not described yet* |
| 23 | [`HolomorphicAt.comp`](23-HolomorphicAt.comp.md) | lemma | 519–523 | — | — | ⬜ | *not described yet* |
| 24 | [`HolomorphicAt.exists_isJet`](24-HolomorphicAt.exists_isJet.md) | lemma | 526–567 | — | — | ⬜ | *not described yet* |
| 25 | [`isJet_comp_iff`](25-isJet_comp_iff.md) | lemma | 570–581 | — | — | ⬜ | *not described yet* |
| 26 | [`isFirstOrderConst_iff`](26-isFirstOrderConst_iff.md) | lemma | 584–591 | — | — | ⬜ | *not described yet* |
| 27 | [`Uniformisation.isHolomorphicImmersionAt_of_isPullback`](27-Uniformisation.isHolomorphicImmersionAt_of_isPullback.md) | lemma | 594–610 | — | — | ⬜ | *not described yet* |
| 28 | [`HolomorphicAt.isFirstOrderConst_of_nsmul`](28-HolomorphicAt.isFirstOrderConst_of_nsmul.md) | lemma | 613–641 | — | — | ⬜ | *not described yet* |
| 29 | [`Uniformisation.hasSignature_iff`](29-Uniformisation.hasSignature_iff.md) | lemma | 644–729 | — | — | ⬜ | *not described yet* |
| 30 | [`Uniformisation.linear_ext`](30-Uniformisation.linear_ext.md) | lemma | 732–766 | — | — | ⬜ | *not described yet* |
| 31 | [`relIndex_comap_eq_det_mul_conj_det`](31-relIndex_comap_eq_det_mul_conj_det.md) | lemma | 769–798 | — | — | ⬜ | *not described yet* |
| 32 | [`Uniformisation.card_torsion`](32-Uniformisation.card_torsion.md) | lemma | 801–830 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `Uniformisation.atGeneric_add`, `atGeneric_add_of_map_eq_zero`, `Uniformisation.atGeneric_add_of_mem`, `Uniformisation.holomorphicAt`](33-Uniformisation.atGeneric_add-and-3-more.md) | theorems | 833–881 | — | — | ⬜ | *not described yet* |
| 34 | [`pull`](34-pull.md) | lemma | 884–904 | — | — | ⬜ | *not described yet* |
| 35 | [`pow`](35-pow.md) | lemma | 907–925 | — | — | ⬜ | *not described yet* |
| 36 | [`pull_translate`](36-pull_translate.md) | lemma | 928–944 | — | — | ⬜ | *not described yet* |
| 37 | [`mul`](37-mul.md) | lemma | 947–955 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_theta_of_isSection`](38-exists_theta_of_isSection.md) | lemma | 958–1014 | — | — | ⬜ | *not described yet* |
| 39 | [`riemannForm_eq_of_isFrame`](39-riemannForm_eq_of_isFrame.md) | lemma | 1017–1053 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/Basic.lean`](../../../GLn/SchurModule/Basic.lean/README.md) · [`src/Lib/General/Geometry/ProjectiveSpace.lean`](../../../General/Geometry/ProjectiveSpace.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/TangentCoordinates.lean`](../../AbelianScheme/TangentCoordinates.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean`](../../ComplexTheta/AppellHumbertData.lean/README.md)

**Used by files:** [`src/Lib/General/Geometry/GaloisCovers.lean`](../../../General/Geometry/GaloisCovers.lean/README.md) · [`src/Lib/General/Geometry/SmoothnessCriterion.lean`](../../../General/Geometry/SmoothnessCriterion.lean/README.md) · [`src/Lib/LocalGL/Iwahori/QuadraticRelation.lean`](../../../LocalGL/Iwahori/QuadraticRelation.lean/README.md) · [`src/Lib/Shimura/ArcExtension.lean`](../../ArcExtension.lean/README.md) · [`src/Lib/Shimura/GoodReduction/GaussSums.lean`](../../GoodReduction/GaussSums.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AppellHumbert.lean`](../AppellHumbert.lean/README.md) · [`src/Lib/Shimura/Uniformisation/LieExponential.lean`](../LieExponential.lean/README.md) · [`src/Lib/Weil/CompactLift/DefiniteThetaLift.lean`](../../../Weil/CompactLift/DefiniteThetaLift.lean/README.md) · [`src/New/Appendix/DiscreteSeries/StationaryPosition.lean`](../../../../New/Appendix/DiscreteSeries/StationaryPosition.lean/README.md) · [`src/New/Derivatives/Vacuum/TightFrames.lean`](../../../../New/Derivatives/Vacuum/TightFrames.lean/README.md) · [`src/New/Spanning/SecondMoment/FewTranslates.lean`](../../../../New/Spanning/SecondMoment/FewTranslates.lean/README.md)
<!-- /frag:index -->
