<!-- frag:readme file src/Lib/Cohomology/Etale/DenseSubfunctors.lean -->
# `src/Lib/Cohomology/Etale/DenseSubfunctors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 659 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [DenseSubfunctors.lean](../../../../../../src/Lib/Cohomology/Etale/DenseSubfunctors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [`mono_of_app_injective`](02-mono_of_app_injective.md) | lemma | 55–56 | — | — | ⬜ | *not described yet* |
| 3 | [`mayer_vietoris_shortExact`](03-mayer_vietoris_shortExact.md) | lemma | 59–83 | — | — | ⬜ | *not described yet* |
| 4 | [`isCohomEquiv_iff_range`](04-isCohomEquiv_iff_range.md) | lemma | 86–94 | — | — | ⬜ | *not described yet* |
| 5 | [`isCohomEquiv`](05-isCohomEquiv.md) | lemma | 97–114 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `preimage`, `of_top_le`](06-preimage-and-1-more.md) | theorems | 117–128 | — | — | ⬜ | *not described yet* |
| 7 | [`trans`](07-trans.md) | lemma | 131–151 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `mono`, `of_preimage_le`](08-mono-and-1-more.md) | theorems | 154–164 | — | — | ⬜ | *not described yet* |
| 9 | [`inf`](09-inf.md) | lemma | 167–173 | — | — | ⬜ | *not described yet* |
| 10 | [`IsClosedClass.freeAb_of_bijective`](10-IsClosedClass.freeAb_of_bijective.md) | lemma | 176–198 | — | — | ⬜ | *not described yet* |
| 11 | [`IsClosedClass.freeAb_iSup`](11-IsClosedClass.freeAb_iSup.md) | lemma | 201–228 | — | — | ⬜ | *not described yet* |
| 12 | [`IsClosedClass.comap`](12-IsClosedClass.comap.md) | lemma | 231–243 | — | — | ⬜ | *not described yet* |
| 13 | [`relationLocus`](13-relationLocus.md) | def | 246–269 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `relationLocus_sum_eq_zero`, `H.mapHom_apply`](14-relationLocus_sum_eq_zero-and-1-more.md) | theorems | 272–280 | — | — | ⬜ | *not described yet* |
| 15 | [`H.sum_map_eq_zero_of_relationLocus`](15-H.sum_map_eq_zero_of_relationLocus.md) | lemma | 283–301 | — | — | ⬜ | *not described yet* |
| 16 | [`H.push_bijective_of_points`](16-H.push_bijective_of_points.md) | lemma | 304–334 | — | — | ⬜ | *not described yet* |
| 17 | [`pointMap_bijective_of_existsUnique`](17-pointMap_bijective_of_existsUnique.md) | lemma | 337–345 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_dvd_idempotent_of_notMem`](18-exists_dvd_idempotent_of_notMem.md) | lemma | 348–365 | — | — | ⬜ | *not described yet* |
| 19 | [`elemKillingMaps`](19-elemKillingMaps.md) | abbrev | 368–374 | — | — | ⬜ | *not described yet* |
| 20 | [`preimage_pointMap_elemKillingMaps_sup`](20-preimage_pointMap_elemKillingMaps_sup.md) | lemma | 377–386 | — | — | ⬜ | *not described yet* |
| 21 | [`HasPartitions.eq_zero_of_zero_ring`](21-HasPartitions.eq_zero_of_zero_ring.md) | lemma | 389–404 | — | — | ⬜ | *not described yet* |
| 22 | [`bijective_map_prod_map_of_idempotent`](22-bijective_map_prod_map_of_idempotent.md) | lemma | 407–428 | — | — | ⬜ | *not described yet* |
| 23 | [`HasPartitions.isCohomDense_partition`](23-HasPartitions.isCohomDense_partition.md) | lemma | 431–501 | — | — | ⬜ | *not described yet* |
| 24 | [`HasPartitions.hasZariskiDescent`](24-HasPartitions.hasZariskiDescent.md) | lemma | 504–553 | — | — | ⬜ | *not described yet* |
| 25 | [`H.map_map`](25-H.map_map.md) | lemma | 556–568 | — | — | ⬜ | *not described yet* |
| 26 | [`IsCohomDense.isCohomEquiv_of_fromPreimage`](26-IsCohomDense.isCohomEquiv_of_fromPreimage.md) | lemma | 571–587 | — | — | ⬜ | *not described yet* |
| 27 | [`IsTest.isRadical_span_idempotent`](27-IsTest.isRadical_span_idempotent.md) | lemma | 590–620 | — | — | ⬜ | *not described yet* |
| 28 | [`hasPartitions_locConstCoeff`](28-hasPartitions_locConstCoeff.md) | lemma | 623–659 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/BijectiveComparisons.lean`](../BijectiveComparisons.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/FilteredLimits.lean`](../FilteredLimits.lean/README.md) · [`src/Lib/Cohomology/Etale/RelativeChains.lean`](../RelativeChains.lean/README.md) · [`src/Lib/General/Geometry/EtaleCharts.lean`](../../../General/Geometry/EtaleCharts.lean/README.md)
<!-- /frag:index -->
