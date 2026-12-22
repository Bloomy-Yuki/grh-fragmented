<!-- frag:readme file src/Lib/Cohomology/ProperBaseChange/Theorem.lean -->
# `src/Lib/Cohomology/ProperBaseChange/Theorem.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1254 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [Theorem.lean](../../../../../../src/Lib/Cohomology/ProperBaseChange/Theorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–92 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Variety.absIntegrallyClosedSubrings.exists_cocone_iSup`](02-New.Variety.absIntegrallyClosedSubrings.exists_cocone_iSup.md) | lemma | 95–139 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Variety.ResiduePlace.residueValue`](03-New.Variety.ResiduePlace.residueValue.md) | def | 142–156 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Variety.ResiduePlace.residueValue_apply`](04-New.Variety.ResiduePlace.residueValue_apply.md) | lemma | 159–163 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Variety.ResiduePlace.extendedIdeal_le_ker_residueValue_comp`](05-New.Variety.ResiduePlace.extendedIdeal_le_ker_residueValue_c.md) | lemma | 166–174 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Variety.ResiduePlace.valueMap`](06-New.Variety.ResiduePlace.valueMap.md) | def | 177–199 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Variety.ResiduePlace.baseRingMap_valueMap_mk`](07-New.Variety.ResiduePlace.baseRingMap_valueMap_mk.md) | lemma | 202–214 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Variety.ResiduePlace.isAcyclicOver_of_mem_or_inv_mem`](08-New.Variety.ResiduePlace.isAcyclicOver_of_mem_or_inv_mem.md) | lemma | 217–288 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Variety.ResiduePlace.antitoneFamily_map_locConstClass_eq_of_baseRingMap_eq`](09-New.Variety.ResiduePlace.antitoneFamily_map_locConstClass_eq.md) | lemma | 291–329 | — | — | ⬜ | *not described yet* |
| 10 | [`New.Variety.ResiduePlace.placesFiniteOn_eq_inf_of_isSplitting`](10-New.Variety.ResiduePlace.placesFiniteOn_eq_inf_of_isSplittin.md) | lemma | 332–342 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Variety.ResiduePlace.isCohomDense_placesFiniteOn_sup_of_isSplitting`](11-New.Variety.ResiduePlace.isCohomDense_placesFiniteOn_sup_of_.md) | lemma | 345–362 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Variety.ResiduePlace.exists_locConstClass_eq_of_isSplitting`](12-New.Variety.ResiduePlace.exists_locConstClass_eq_of_isSplitt.md) | lemma | 365–452 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Variety.ResiduePlace.exists_isAcyclicOver_placesFiniteOn`](13-New.Variety.ResiduePlace.exists_isAcyclicOver_placesFiniteOn.md) | lemma | 455–533 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Variety.ResiduePlace.isTestCohomEquiv_closedFibre_killingPlaces`](14-New.Variety.ResiduePlace.isTestCohomEquiv_closedFibre_killin.md) | lemma | 536–586 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Variety.ResiduePlace.isZeroLocusFamily_killingPlaces`](15-New.Variety.ResiduePlace.isZeroLocusFamily_killingPlaces.md) | lemma | 589–601 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Variety.ResiduePlace.isTestCohomEquiv_closedFibre`](16-New.Variety.ResiduePlace.isTestCohomEquiv_closedFibre.md) | lemma | 604–645 | — | — | ⬜ | *not described yet* |
| 17 | [`New.Variety.IsProperOver.proper_base_change`](17-New.Variety.IsProperOver.proper_base_change.md) | lemma | 648–701 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `TestCohomology.map_eq_zero_of_factors`, `TestCohomology.map_id_apply`](18-TestCohomology.map_eq_zero_of_factors-and-1-more.md) | theorems | 704–739 | — | — | ⬜ | *not described yet* |
| 19 | [`IsProperOver.injective_map_residue`](19-IsProperOver.injective_map_residue.md) | lemma | 742–784 | — | — | ⬜ | *not described yet* |
| 20 | [`IsProperOver.isTestCohomEquiv_field_extension`](20-IsProperOver.isTestCohomEquiv_field_extension.md) | lemma | 787–860 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `unitPoints_singleton_le_of_forall_dvd`, `map_unitPoints_ι_eq_zero_of_forall_dvd`](21-unitPoints_singleton_le_of_forall_dvd-and-1-more.md) | theorems | 863–877 | — | — | ⬜ | *not described yet* |
| 22 | [`map_unitPoints_ι_add_eq_zero`](22-map_unitPoints_-_add_eq_zero.md) | lemma | 880–930 | — | — | ⬜ | *not described yet* |
| 23 | [`unitVanishingIdeal`](23-unitVanishingIdeal.md) | def | 933–942 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_notMem_map_unitPoints_ι_eq_zero_of_map_residue_eq_zero`](24-exists_notMem_map_unitPoints_-_eq_zero_of_map_residue_eq_zer.md) | lemma | 945–993 | — | — | ⬜ | *not described yet* |
| 25 | [`IsProperOver.isOpen_zero_set_and_eq_zero`](25-IsProperOver.isOpen_zero_set_and_eq_zero.md) | lemma | 996–1039 | — | — | ⬜ | *not described yet* |
| 26 | [`isProperOver_projLinePow`](26-isProperOver_projLinePow.md) | lemma | 1042–1082 | — | — | ⬜ | *not described yet* |
| 27 | [`residueTest`](27-residueTest.md) | def | 1085–1091 | — | — | ⬜ | *not described yet* |
| 28 | [`IsDetectedAtPoints`](28-IsDetectedAtPoints.md) | structure | 1094–1109 | — | — | ⬜ | *not described yet* |
| 29 | [`IdealFamily.pullToTests`](29-IdealFamily.pullToTests.md) | def | 1112–1120 | — | — | ⬜ | *not described yet* |
| 30 | [`botLocusBaseChange`](30-botLocusBaseChange.md) | def | 1123–1130 | — | — | ⬜ | *not described yet* |
| 31 | [`isProperOver_botLocusBaseChange`](31-isProperOver_botLocusBaseChange.md) | lemma | 1133–1160 | — | — | ⬜ | *not described yet* |
| 32 | [`IdealFamily.isDetectedAtPoints_of_proper`](32-IdealFamily.isDetectedAtPoints_of_proper.md) | lemma | 1163–1254 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/ProperFunctors.lean`](../../Etale/ProperFunctors.lean/README.md) · [`src/Lib/Cohomology/ProjectiveLine/ChernClass.lean`](../../ProjectiveLine/ChernClass.lean/README.md) · [`src/Lib/Cohomology/ProperBaseChange/SubringSplitting.lean`](../SubringSplitting.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/ProjectiveLine/TiltedLineFormula.lean`](../../ProjectiveLine/TiltedLineFormula.lean/README.md)
<!-- /frag:index -->
