<!-- frag:readme file src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean -->
# `src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 733 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [PeriodCoefficients.lean](../../../../../../src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.Function.Bijective.map_prod`](02-_root_.Function.Bijective.map_prod.md) | lemma | 67–79 | — | — | ⬜ | *not described yet* |
| 3 | [`bijective_prod_tilt`](03-bijective_prod_tilt.md) | lemma | 82–108 | — | — | ⬜ | *not described yet* |
| 4 | [`IsPeriodRingPair`](04-IsPeriodRingPair.md) | structure | 111–133 | — | — | ⬜ | *not described yet* |
| 5 | [`isPeriodRingPair_OC`](05-isPeriodRingPair_OC.md) | lemma | 136–146 | — | — | ⬜ | *not described yet* |
| 6 | [`hasPartitions_periodAlg`](06-hasPartitions_periodAlg.md) | lemma | 149–179 | — | — | ⬜ | *not described yet* |
| 7 | [`IsPeriodRingPair.pFlat_smul_eq_zero`](07-IsPeriodRingPair.pFlat_smul_eq_zero.md) | lemma | 182–193 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_wittOfMaxIdeal_of_natCast_mul_mem`](08-mem_wittOfMaxIdeal_of_natCast_mul_mem.md) | lemma | 196–208 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_isReductionMod_wittOfMaxIdeal`](09-exists_isReductionMod_wittOfMaxIdeal.md) | lemma | 211–236 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_comp_eq_tau_smul_id`](10-exists_comp_eq_tau_smul_id.md) | lemma | 239–255 | — | — | ⬜ | *not described yet* |
| 11 | [`CoeffCompBijective.completion_wittOfMaxIdeal_of_almostCoeff`](11-CoeffCompBijective.completion_wittOfMaxIdeal_of_almostCoeff.md) | lemma | 258–362 | — | — | ⬜ | *not described yet* |
| 12 | [`nonempty_completion_wittOfMaxIdeal_iso`](12-nonempty_completion_wittOfMaxIdeal_iso.md) | lemma | 365–408 | — | — | ⬜ | *not described yet* |
| 13 | [`CoeffCompBijective.periodAlg_of_almostCoeff`](13-CoeffCompBijective.periodAlg_of_almostCoeff.md) | lemma | 411–449 | — | — | ⬜ | *not described yet* |
| 14 | [`instance (F : ModuleCat S ⥤ ModuleCat S) [F.Additive] : (mo…`](14-instance-F-ModuleCat-S-ModuleCat-S-F.Additive-mo.md) | instance | 452–471 | — | — | ⬜ | *not described yet* |
| 15 | [`PadicTest.nearZeros`](15-PadicTest.nearZeros.md) | def | 474–488 | — | — | ⬜ | *not described yet* |
| 16 | [`PadicTest.bijective_locConstAlg_map_algebraMap`](16-PadicTest.bijective_locConstAlg_map_algebraMap.md) | lemma | 491–504 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `genericTestOver`, `PadicTest.tiltNearZeros`](17-genericTestOver-and-1-more.md) | definitions | 507–536 | — | — | ⬜ | *not described yet* |
| 18 | [`locConstToTilt`](18-locConstToTilt.md) | def | 539–573 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `oFlatLocConst`, `primitiveMap`](19-oFlatLocConst-and-1-more.md) | definitions | 576–585 | — | — | ⬜ | *not described yet* |
| 20 | [`PadicTest.le_ker_of_tiltNearZeros_le_ker`](20-PadicTest.le_ker_of_tiltNearZeros_le_ker.md) | lemma | 588–630 | — | — | ⬜ | *not described yet* |
| 21 | [`PadicTest.perfectRing_quotient_tiltNearZeros`](21-PadicTest.perfectRing_quotient_tiltNearZeros.md) | lemma | 633–651 | — | — | ⬜ | *not described yet* |
| 22 | [`PadicTest.mem_nearZeros_of_rTensor_eq_zero`](22-PadicTest.mem_nearZeros_of_rTensor_eq_zero.md) | lemma | 654–675 | — | — | ⬜ | *not described yet* |
| 23 | [`tiltTheory`](23-tiltTheory.md) | def | 678–733 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/TorsionTheories.lean`](../../../Cohomology/TorsionTheories.lean/README.md) · [`src/Lib/PadicComparison/Descent/AlmostDescent.lean`](../../Descent/AlmostDescent.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/GenericFibre.lean`](../../HodgeTate/GenericFibre.lean/README.md) · [`src/Lib/PadicHodge/ArtinSchreierSequence.lean`](../../../PadicHodge/ArtinSchreierSequence.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/PointClass/ProjectiveSpace.lean`](../../../Cohomology/PointClass/ProjectiveSpace.lean/README.md) · [`src/Lib/Cohomology/ProjectiveLine/PerfectLine.lean`](../../../Cohomology/ProjectiveLine/PerfectLine.lean/README.md) · [`src/Lib/PadicComparison/Crystalline/ComparisonMap.lean`](../../Crystalline/ComparisonMap.lean/README.md) · [`src/Lib/PadicComparison/HodgeTate/Map.lean`](../../HodgeTate/Map.lean/README.md) · [`src/Lib/PadicComparison/Primitive/Periods.lean`](../Periods.lean/README.md)
<!-- /frag:index -->
