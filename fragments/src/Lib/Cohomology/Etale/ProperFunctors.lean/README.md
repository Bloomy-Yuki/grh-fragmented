<!-- frag:readme file src/Lib/Cohomology/Etale/ProperFunctors.lean -->
# `src/Lib/Cohomology/Etale/ProperFunctors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1062 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [ProperFunctors.lean](../../../../../../src/Lib/Cohomology/Etale/ProperFunctors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `IsRelAffine.preimage`, `map_biprod_lift_neg_biprodAddEquiv_symm`](02-IsRelAffine.preimage-and-1-more.md) | theorems | 73–89 | — | — | ⬜ | *not described yet* |
| 3 | [`TestCohomology.isCohomEquiv_sup_of_isCohomDense`](03-TestCohomology.isCohomEquiv_sup_of_isCohomDense.md) | lemma | 92–101 | — | — | ⬜ | *not described yet* |
| 4 | [`TestCohomology.prod_map_homOfLe_eq_comp`](04-TestCohomology.prod_map_homOfLe_eq_comp.md) | lemma | 104–116 | — | — | ⬜ | *not described yet* |
| 5 | [`TestCohomology.mayer_vietoris_injective_of_sub_surjective`](05-TestCohomology.mayer_vietoris_injective_of_sub_surjective.md) | lemma | 119–147 | — | — | ⬜ | *not described yet* |
| 6 | [`TestCohomology.mayer_vietoris_bijective`](06-TestCohomology.mayer_vietoris_bijective.md) | lemma | 150–170 | — | — | ⬜ | *not described yet* |
| 7 | [`TestCohomology.mayer_vietoris_injective`](07-TestCohomology.mayer_vietoris_injective.md) | lemma | 173–191 | — | — | ⬜ | *not described yet* |
| 8 | [`forall_gt_of_chain_counterexample`](08-forall_gt_of_chain_counterexample.md) | lemma | 194–216 | — | — | ⬜ | *not described yet* |
| 9 | [`injective_of_isFilteredColimit_of_map_eq_zero`](09-injective_of_isFilteredColimit_of_map_eq_zero.md) | lemma | 219–256 | — | — | ⬜ | *not described yet* |
| 10 | [`surjective_of_isFilteredColimit_of_exists_lift`](10-surjective_of_isFilteredColimit_of_exists_lift.md) | lemma | 259–309 | — | — | ⬜ | *not described yet* |
| 11 | [`IsZeroLocusFamily`](11-IsZeroLocusFamily.md) | structure | 312–321 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `mem_bot`, `mem_sup_iff`, `antitone`, `antitone_preimage`](12-mem_bot-and-3-more.md) | theorems | 324–351 | — | — | ⬜ | *not described yet* |
| 13 | [`subsingleton_of_mem_span_of_mem_span_one_sub`](13-subsingleton_of_mem_span_of_mem_span_one_sub.md) | lemma | 354–363 | — | — | ⬜ | *not described yet* |
| 14 | [`isZeroLocusFamily_zeroPoints`](14-isZeroLocusFamily_zeroPoints.md) | lemma | 366–378 | — | — | ⬜ | *not described yet* |
| 15 | [`bijective_prod_map_sup_span_of_isCohomDense`](15-bijective_prod_map_sup_span_of_isCohomDense.md) | lemma | 381–404 | — | — | ⬜ | *not described yet* |
| 16 | [`bijective_map_fromPreimage_or_exists_isIdempotentElem`](16-bijective_map_fromPreimage_or_exists_isIdempotentElem.md) | lemma | 407–433 | — | — | ⬜ | *not described yet* |
| 17 | [`IsTestCohomEquiv.of_connected`](17-IsTestCohomEquiv.of_connected.md) | lemma | 436–519 | — | — | ⬜ | *not described yet* |
| 18 | [`IsRelAffine.hasCohomDenseImage_of_lifts`](18-IsRelAffine.hasCohomDenseImage_of_lifts.md) | lemma | 522–601 | — | — | ⬜ | *not described yet* |
| 19 | [`IsCohomDense.of_affine_cover`](19-IsCohomDense.of_affine_cover.md) | lemma | 604–670 | — | — | ⬜ | *not described yet* |
| 20 | [`isRelAffine_pointMap`](20-isRelAffine_pointMap.md) | lemma | 673–705 | — | — | ⬜ | *not described yet* |
| 21 | [`of_isPullback`](21-of_isPullback.md) | lemma | 708–754 | — | — | ⬜ | *not described yet* |
| 22 | [`_root_.New.Variety.isProperOver_id_reprBy`](22-_root_.New.Variety.isProperOver_id_reprBy.md) | lemma | 757–767 | — | — | ⬜ | *not described yet* |
| 23 | [`baseChange`](23-baseChange.md) | lemma | 770–773 | — | — | ⬜ | *not described yet* |
| 24 | [`hasCohomDenseImage_of_surjective`](24-hasCohomDenseImage_of_surjective.md) | lemma | 776–801 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_valuativeLift_hasCohomDenseImage`](25-exists_valuativeLift_hasCohomDenseImage.md) | lemma | 804–873 | — | — | ⬜ | *not described yet* |
| 26 | [`isCohomContinuous`](26-isCohomContinuous.md) | lemma | 876–891 | — | — | ⬜ | *not described yet* |
| 27 | [`New.Variety.IsProperOver.isCohomDense_of_coincidences`](27-New.Variety.IsProperOver.isCohomDense_of_coincidences.md) | lemma | 894–942 | — | — | ⬜ | *not described yet* |
| 28 | [`New.Variety.IsGaloisCovering.hasCohomDenseImage_geomPoints`](28-New.Variety.IsGaloisCovering.hasCohomDenseImage_geomPoints.md) | lemma | 945–973 | — | — | ⬜ | *not described yet* |
| 29 | [`New.Variety.IsGaloisCovering.isCohomDense_permutedPairs`](29-New.Variety.IsGaloisCovering.isCohomDense_permutedPairs.md) | lemma | 976–1008 | — | — | ⬜ | *not described yet* |
| 30 | [`New.Variety.ellAdicCohom.transfer`](30-New.Variety.ellAdicCohom.transfer.md) | lemma | 1011–1062 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/EllAdicCohomology.lean`](../EllAdicCohomology.lean/README.md) · [`src/Lib/Cohomology/Etale/RelativeChains.lean`](../RelativeChains.lean/README.md) · [`src/Lib/General/Geometry/GeometricPoints.lean`](../../../General/Geometry/GeometricPoints.lean/README.md) · [`src/Lib/General/Geometry/PointsOfProperSchemes.lean`](../../../General/Geometry/PointsOfProperSchemes.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/ProperBaseChange/Theorem.lean`](../../ProperBaseChange/Theorem.lean/README.md)
<!-- /frag:index -->
