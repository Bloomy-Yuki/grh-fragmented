<!-- frag:readme file src/Lib/PadicComparison/Descent/TestCovers.lean -->
# `src/Lib/PadicComparison/Descent/TestCovers.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 659 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [TestCovers.lean](../../../../../../src/Lib/PadicComparison/Descent/TestCovers.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–73 | — | — | ⬜ | *not described yet* |
| 2 | [`cellPoint`](02-cellPoint.md) | def | 76–82 | — | — | ⬜ | *not described yet* |
| 3 | [`isTest`](03-isTest.md) | lemma | 85–90 | — | — | ⬜ | *not described yet* |
| 4 | [`instance : IsAbsIntegrallyClosed c.ProdRing`](04-instance-IsAbsIntegrallyClosed-c.ProdRing.md) | instance | 93–93 | — | — | ⬜ | *not described yet* |
| 5 | [`isLeftRegular_p`](05-isLeftRegular_p.md) | lemma | 96–99 | — | — | ⬜ | *not described yet* |
| 6 | [`tiltPiEquiv`](06-tiltPiEquiv.md) | def | 102–114 | — | — | ⬜ | *not described yet* |
| 7 | [`dvd_of_untilt_dvd`](07-dvd_of_untilt_dvd.md) | lemma | 117–124 | — | — | ⬜ | *not described yet* |
| 8 | [`isPerfectTorsionFree_tilt`](08-isPerfectTorsionFree_tilt.md) | lemma | 127–142 | — | — | ⬜ | *not described yet* |
| 9 | [`ker_theta`](09-ker_theta.md) | lemma | 145–171 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_isQuotientByElem`](10-exists_isQuotientByElem.md) | lemma | 174–195 | — | — | ⬜ | *not described yet* |
| 11 | [`thetaIso`](11-thetaIso.md) | def | 198–225 | — | — | ⬜ | *not described yet* |
| 12 | [`thetaIso_hom_one_tmul`](12-thetaIso_hom_one_tmul.md) | lemma | 228–235 | — | — | ⬜ | *not described yet* |
| 13 | [`theta_comp_bijective`](13-theta_comp_bijective.md) | lemma | 238–280 | — | — | ⬜ | *not described yet* |
| 14 | [`homTiltIso`](14-homTiltIso.md) | def | 283–314 | — | — | ⬜ | *not described yet* |
| 15 | [`instance : tilt.Full`](15-instance-tilt.Full.md) | instance | 317–329 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `instance : algFunctor.Faithful`, `instance : tilt.Faithful`](16-instance-algFunctor.Faithful-and-1-more.md) | definitions | 332–337 | — | — | ⬜ | *not described yet* |
| 17 | [`preValuationRing_hyperfilter_germ`](17-preValuationRing_hyperfilter_germ.md) | lemma | 340–365 | — | — | ⬜ | *not described yet* |
| 18 | [`surjective_shiftDiff_hyperfilter_germ`](18-surjective_shiftDiff_hyperfilter_germ.md) | lemma | 368–380 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_cell_over`](19-exists_cell_over.md) | lemma | 383–454 | — | — | ⬜ | *not described yet* |
| 20 | [`isCell_of_isSolutionClosed`](20-isCell_of_isSolutionClosed.md) | lemma | 457–483 | — | — | ⬜ | *not described yet* |
| 21 | [`hasCoveringPoints_padic`](21-hasCoveringPoints_padic.md) | instance | 486–517 | — | — | ⬜ | *not described yet* |
| 22 | [`instance : algFunctor.Full`](22-instance-algFunctor.Full.md) | instance | 520–522 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `HasFlatBaseChange.isClosedClass`, `isAffinelyCovered_reprBy`](23-HasFlatBaseChange.isClosedClass-and-1-more.md) | theorems | 525–542 | — | — | ⬜ | *not described yet* |
| 24 | [`isAffinelyCovered_cech`](24-isAffinelyCovered_cech.md) | lemma | 545–588 | — | — | ⬜ | *not described yet* |
| 25 | [`IsAffinelyCovered.devissage_bijective`](25-IsAffinelyCovered.devissage_bijective.md) | lemma | 591–635 | — | — | ⬜ | *not described yet* |
| 26 | [`IsAffinelyCovered.hasFlatBaseChange`](26-IsAffinelyCovered.hasFlatBaseChange.md) | lemma | 638–644 | — | — | ⬜ | *not described yet* |
| 27 | [`hasFlatBaseChange_of_iso_reprBy`](27-hasFlatBaseChange_of_iso_reprBy.md) | lemma | 647–659 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/FilteredLimits.lean`](../../../Cohomology/Etale/FilteredLimits.lean/README.md) · [`src/Lib/General/Algebra/CohomologyBaseChange.lean`](../../../General/Algebra/CohomologyBaseChange.lean/README.md) · [`src/Lib/General/Geometry/EtaleCharts.lean`](../../../General/Geometry/EtaleCharts.lean/README.md)

**Used by files:** [`src/Lib/General/Algebra/PerfectAlgebras.lean`](../../../General/Algebra/PerfectAlgebras.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/GenericFibre.lean`](../../HodgeTate/GenericFibre.lean/README.md)
<!-- /frag:index -->
