<!-- frag:readme file src/Lib/PadicComparison/HodgeTate/Map.lean -->
# `src/Lib/PadicComparison/HodgeTate/Map.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 925 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [Map.lean](../../../../../../src/Lib/PadicComparison/HodgeTate/Map.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `HodgeTatePair`, `GenericRing`](02-HodgeTatePair-and-1-more.md) | definitions | 78–95 | — | — | ⬜ | *not described yet* |
| 3 | [`instance : Category HodgeTatePair`](03-instance-Category-HodgeTatePair.md) | instance | 98–116 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `testMap`, `moduleMap`, `toTest`, `toHodgeTest`, `PairRing`, `PairRing.base`, `PairRing.sqZero`](04-testMap-and-6-more.md) | definitions | 119–161 | — | — | ⬜ | *not described yet* |
| 5 | [`proj_map_fst`](05-proj_map_fst.md) | lemma | 164–170 | — | — | ⬜ | *not described yet* |
| 6 | [`map_base_add_mulMu_mul`](06-map_base_add_mulMu_mul.md) | lemma | 173–200 | — | — | ⬜ | *not described yet* |
| 7 | [`map_fst_add_mulMu_add`](07-map_fst_add_mulMu_add.md) | lemma | 203–218 | — | — | ⬜ | *not described yet* |
| 8 | [`pairAlg`](08-pairAlg.md) | def | 221–248 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `toSqZero`, `toGeneric`, `formCoeff`, `scalarCoeff`, `instance : CoeffAction k scalarCoeff`](09-toSqZero-and-4-more.md) | definitions | 251–276 | — | — | ⬜ | *not described yet* |
| 10 | [`contractionCocycle`](10-contractionCocycle.md) | def | 279–295 | — | — | ⬜ | *not described yet* |
| 11 | [`contractionPow`](11-contractionPow.md) | def | 298–309 | — | — | ⬜ | *not described yet* |
| 12 | [`wedgePairing`](12-wedgePairing.md) | abbrev | 312–314 | — | — | ⬜ | *not described yet* |
| 13 | [`act_comp_contractionPow`](13-act_comp_contractionPow.md) | lemma | 317–345 | — | — | ⬜ | *not described yet* |
| 14 | [`scaleModule_comp_contractionPow`](14-scaleModule_comp_contractionPow.md) | lemma | 348–406 | — | — | ⬜ | *not described yet* |
| 15 | [`PairH`](15-PairH.md) | abbrev | 409–420 | — | — | ⬜ | *not described yet* |
| 16 | [`hodgeTateMap`](16-hodgeTateMap.md) | def | 423–436 | — | — | ⬜ | *not described yet* |
| 17 | [`PairH.map`](17-PairH.map.md) | def | 439–443 | — | — | ⬜ | *not described yet* |
| 18 | [`restrictToPairs`](18-restrictToPairs.md) | def | 446–457 | — | — | ⬜ | *not described yet* |
| 19 | [`restrictToPairs_map`](19-restrictToPairs_map.md) | lemma | 460–474 | — | — | ⬜ | *not described yet* |
| 20 | [`hodgeTateMap_map`](20-hodgeTateMap_map.md) | lemma | 477–500 | — | — | ⬜ | *not described yet* |
| 21 | [`hodgeTateMap_scale`](21-hodgeTateMap_scale.md) | lemma | 503–517 | — | — | ⬜ | *not described yet* |
| 22 | [`HodgeTatePair.cross`](22-HodgeTatePair.cross.md) | def | 520–537 | — | — | ⬜ | *not described yet* |
| 23 | [`HodgeTatePair.tensorContractionCocycle`](23-HodgeTatePair.tensorContractionCocycle.md) | def | 540–556 | — | — | ⬜ | *not described yet* |
| 24 | [`HodgeTatePair.cup_comp_tensorContractionCocycle_π_true`](24-HodgeTatePair.cup_comp_tensorContractionCocycle_-_true.md) | lemma | 559–588 | — | — | ⬜ | *not described yet* |
| 25 | [`HodgeTatePair.cup_comp_tensorContractionCocycle_π_false`](25-HodgeTatePair.cup_comp_tensorContractionCocycle_-_false.md) | lemma | 591–621 | — | — | ⬜ | *not described yet* |
| 26 | [`HodgeTatePair.tensorContractionCocycle_comp_wedgePairing`](26-HodgeTatePair.tensorContractionCocycle_comp_wedgePairing.md) | lemma | 624–636 | — | — | ⬜ | *not described yet* |
| 27 | [`HodgeTatePair.contractionPow_cup`](27-HodgeTatePair.contractionPow_cup.md) | lemma | 639–683 | — | — | ⬜ | *not described yet* |
| 28 | [`hodgeTateMap_cup`](28-hodgeTateMap_cup.md) | lemma | 686–714 | — | — | ⬜ | *not described yet* |
| 29 | [`PairRestrictBijective`](29-PairRestrictBijective.md) | def | 717–736 | — | — | ⬜ | *not described yet* |
| 30 | [`PairRestrictBijective.injective_restrictToPairs`](30-PairRestrictBijective.injective_restrictToPairs.md) | lemma | 739–744 | — | — | ⬜ | *not described yet* |
| 31 | [`HodgeTatePair.exists_contractionPow_eq_directSum_of`](31-HodgeTatePair.exists_contractionPow_eq_directSum_of.md) | lemma | 747–758 | — | — | ⬜ | *not described yet* |
| 32 | [`PairRestrictBijective.exists_hodgeTateMap_eq`](32-PairRestrictBijective.exists_hodgeTateMap_eq.md) | lemma | 761–773 | — | — | ⬜ | *not described yet* |
| 33 | [`HodgeTatePair.existsUnique_hom`](33-HodgeTatePair.existsUnique_hom.md) | lemma | 776–786 | — | — | ⬜ | *not described yet* |
| 34 | [`HodgeTatePair.isSquareZero_toGeneric`](34-HodgeTatePair.isSquareZero_toGeneric.md) | lemma | 789–805 | — | — | ⬜ | *not described yet* |
| 35 | [`hasPartitions_genericCoeff`](35-hasPartitions_genericCoeff.md) | lemma | 808–811 | — | — | ⬜ | *not described yet* |
| 36 | [`HodgeTatePair.hasPartitions_scalarCoeff`](36-HodgeTatePair.hasPartitions_scalarCoeff.md) | lemma | 814–840 | — | — | ⬜ | *not described yet* |
| 37 | [`IsChartCovered.pairRestrictBijective`](37-IsChartCovered.pairRestrictBijective.md) | lemma | 843–925 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../Primitive/PeriodCoefficients.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/ProjectiveNonvanishing.lean`](../../../Cohomology/PointClass/ProjectiveNonvanishing.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/GaloisWeight.lean`](../GaloisWeight.lean/README.md)
<!-- /frag:index -->
