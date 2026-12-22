<!-- frag:readme file src/Lib/Shimura/IntegralModel/UniversalFamily.lean -->
# `src/Lib/Shimura/IntegralModel/UniversalFamily.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1119 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [UniversalFamily.lean](../../../../../../src/Lib/Shimura/IntegralModel/UniversalFamily.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [`New.ThetaObject.TorusModel.exists_torusModel_of_isPullbackAlong`](02-New.ThetaObject.TorusModel.exists_torusModel_of_isPullbackAl.md) | lemma | 71–155 | — | — | ⬜ | *not described yet* |
| 3 | [`atGeneric_comp_nsmul`](03-atGeneric_comp_nsmul.md) | lemma | 158–185 | — | — | ⬜ | *not described yet* |
| 4 | [`New.ThetaObject.TorusModel.exists_mem_thetaSpace_of_periodic`](04-New.ThetaObject.TorusModel.exists_mem_thetaSpace_of_periodic.md) | lemma | 188–219 | — | — | ⬜ | *not described yet* |
| 5 | [`New.ThetaObject.TorusModel.pullSections_eq_smul_of_theta`](05-New.ThetaObject.TorusModel.pullSections_eq_smul_of_theta.md) | lemma | 222–258 | — | — | ⬜ | *not described yet* |
| 6 | [`New.ThetaObject.TorusModel.mem_map_span_of_periodic`](06-New.ThetaObject.TorusModel.mem_map_span_of_periodic.md) | lemma | 261–343 | — | — | ⬜ | *not described yet* |
| 7 | [`New.ThetaObject.TorusModel.sum_pullSections_translation_mem_map_span`](07-New.ThetaObject.TorusModel.sum_pullSections_translation_mem_.md) | lemma | 346–372 | — | — | ⬜ | *not described yet* |
| 8 | [`apply_mem_of_forall_apply_sectionLift_mem`](08-apply_mem_of_forall_apply_sectionLift_mem.md) | lemma | 375–419 | — | — | ⬜ | *not described yet* |
| 9 | [`New.ThetaObject.TorusModel.span_coordSection_eq_top_of_isPullbackAlong`](09-New.ThetaObject.TorusModel.span_coordSection_eq_top_of_isPul.md) | lemma | 422–494 | — | — | ⬜ | *not described yet* |
| 10 | [`New.ThetaObject.TorusModel.hasSpanningCoords_of_specMap_comp_eq`](10-New.ThetaObject.TorusModel.hasSpanningCoords_of_specMap_comp.md) | lemma | 497–548 | — | — | ⬜ | *not described yet* |
| 11 | [`Variety.UniversalFamily`](11-Variety.UniversalFamily.md) | structure | 551–594 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `instance {S : Scheme} {F : Discrete κ ⥤ Over S} : HasLimit F`, `ThetaFamily.fibrePower`, `ThetaFamily.proj`, `ThetaObject.pointOf`](12-instance-S-Scheme-F-Discrete-Over-S-HasLimit-F-and-3-more.md) | definitions | 597–628 | — | — | ⬜ | *not described yet* |
| 13 | [`ThetaFamily.IsPointOf`](13-ThetaFamily.IsPointOf.md) | inductive | 631–646 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `ThetaObject.pointOf_hom`, `ThetaObject.pointOf_proj`](14-ThetaObject.pointOf_hom-and-1-more.md) | theorems | 649–657 | — | — | ⬜ | *not described yet* |
| 15 | [`Variety.UniversalFamily.exists_isPointOf`](15-Variety.UniversalFamily.exists_isPointOf.md) | lemma | 660–672 | — | — | ⬜ | *not described yet* |
| 16 | [`Variety.UniversalFamily.datumPoint`](16-Variety.UniversalFamily.datumPoint.md) | def | 675–680 | — | — | ⬜ | *not described yet* |
| 17 | [`fibrePower_ext_iff`](17-fibrePower_ext_iff.md) | lemma | 683–696 | — | — | ⬜ | *not described yet* |
| 18 | [`ThetaFamily.IsPointOf.of_generic`](18-ThetaFamily.IsPointOf.of_generic.md) | lemma | 699–722 | — | — | ⬜ | *not described yet* |
| 19 | [`mem_Ô_of_torsionClass_mulVec_eq_zero`](19-mem_O-_of_torsionClass_mulVec_eq_zero.md) | lemma | 725–734 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_levelGU_of_torsionClass_mulVec_eq`](20-mem_levelGU_of_torsionClass_mulVec_eq.md) | lemma | 737–753 | — | — | ⬜ | *not described yet* |
| 21 | [`torsionClass_mulVec_eq_of_mem_levelGU`](21-torsionClass_mulVec_eq_of_mem_levelGU.md) | lemma | 756–771 | — | — | ⬜ | *not described yet* |
| 22 | [`eq_of_polarisationForm_eq`](22-eq_of_polarisationForm_eq.md) | lemma | 774–786 | — | — | ⬜ | *not described yet* |
| 23 | [`ThetaObject.TorusModel.eq_and_comp_toFamily_eq_of_mem_levelGU`](23-ThetaObject.TorusModel.eq_and_comp_toFamily_eq_of_mem_levelG.md) | lemma | 789–836 | — | — | ⬜ | *not described yet* |
| 24 | [`ThetaFamily.IsPointOf.eq_iff`](24-ThetaFamily.IsPointOf.eq_iff.md) | lemma | 839–927 | — | — | ⬜ | *not described yet* |
| 25 | [`GraphClosure`](25-GraphClosure.md) | abbrev | 930–939 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `isPointOf_datumPoint`, `IsPointOf.eq_datumPoint`, `datumPoint_eq_iff`](26-isPointOf_datumPoint-and-2-more.md) | theorems | 943–962 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `instance : HasProjEmbedding X.total.hom`, `instance : HasProjEmbedding (X.fibrePower κ).hom`, `instance (C : U.GraphClosure γ ν) : HasProjEmbedding C.sche…`](27-instance-HasProjEmbedding-X.total.hom-and-2-more.md) | definitions | 965–975 | — | — | ⬜ | *not described yet* |
| 28 | [`GraphClosure.exists_level_point_eq`](28-GraphClosure.exists_level_point_eq.md) | lemma | 978–1001 | — | — | ⬜ | *not described yet* |
| 29 | [`smooth_fibrePower`](29-smooth_fibrePower.md) | lemma | 1004–1027 | — | — | ⬜ | *not described yet* |
| 30 | [`smoothOfRelativeDimension_fibrePower_one`](30-smoothOfRelativeDimension_fibrePower_one.md) | lemma | 1030–1036 | — | — | ⬜ | *not described yet* |
| 31 | [`smoothOfRelativeDimension_fibrePower`](31-smoothOfRelativeDimension_fibrePower.md) | lemma | 1039–1048 | — | — | ⬜ | *not described yet* |
| 32 | [`isDenseFamily_datumPoint`](32-isDenseFamily_datumPoint.md) | lemma | 1051–1072 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_comp_datumPoint_act`](33-exists_comp_datumPoint_act.md) | lemma | 1075–1094 | — | — | ⬜ | *not described yet* |
| 34 | [`smooth_and_isDenseFamily_and_exists_comp_eq_act`](34-smooth_and_isDenseFamily_and_exists_comp_eq_act.md) | lemma | 1097–1119 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/GaloisCovers.lean`](../../../General/Geometry/GaloisCovers.lean/README.md) · [`src/Lib/General/Geometry/SerreTheorem.lean`](../../../General/Geometry/SerreTheorem.lean/README.md) · [`src/Lib/Shimura/HeckeTower/Model.lean`](../../HeckeTower/Model.lean/README.md) · [`src/Lib/Shimura/Uniformisation/TorusModel.lean`](../../Uniformisation/TorusModel.lean/README.md)

**Used by files:** [`src/Lib/Shimura/CongruenceRelation/HeckeNeighbours.lean`](../../CongruenceRelation/HeckeNeighbours.lean/README.md) · [`src/Lib/Shimura/IntegralModel/BallImmersion.lean`](../BallImmersion.lean/README.md)
<!-- /frag:index -->
