<!-- frag:readme file src/Lib/SiegelWeil/OneVector/FinitePlaceDensity.lean -->
# `src/Lib/SiegelWeil/OneVector/FinitePlaceDensity.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 794 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [FinitePlaceDensity.lean](../../../../../../src/Lib/SiegelWeil/OneVector/FinitePlaceDensity.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [`IntegralPlace`](02-IntegralPlace.md) | class | 64–87 | — | — | ⬜ | *not described yet* |
| 3 | [`integers`](03-integers.md) | abbrev | 90–95 | — | — | ⬜ | *not described yet* |
| 4 | [`data_normalised`](04-data_normalised.md) | theorem | 98–108 | — | — | ⬜ | *not described yet* |
| 5 | [`volume_setOf_mul_mem`](05-volume_setOf_mul_mem.md) | theorem | 111–121 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_ideal_cardQuot_eq`](06-exists_ideal_cardQuot_eq.md) | theorem | 124–139 | — | — | ⬜ | *not described yet* |
| 7 | [`skewMeasure_setOf_mul_mem`](07-skewMeasure_setOf_mul_mem.md) | lemma | 142–158 | — | — | ⬜ | *not described yet* |
| 8 | [`isOpen_isCompact_volume_intVectors`](08-isOpen_isCompact_volume_intVectors.md) | theorem | 161–172 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `modulus_le_volume`, `modulus_le_one`](09-modulus_le_volume-and-1-more.md) | theorems | 175–184 | — | — | ⬜ | *not described yet* |
| 10 | [`unitaryLevel_open_compact`](10-unitaryLevel_open_compact.md) | theorem | 187–198 | — | — | ⬜ | *not described yet* |
| 11 | [`modulus_det_eq_one`](11-modulus_det_eq_one.md) | theorem | 201–203 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_content`](12-exists_content.md) | theorem | 206–231 | — | — | ⬜ | *not described yet* |
| 13 | [`contentIndex`](13-contentIndex.md) | def | 234–237 | — | — | ⬜ | *not described yet* |
| 14 | [`measurable_contentIndex`](14-measurable_contentIndex.md) | theorem | 240–254 | — | — | ⬜ | *not described yet* |
| 15 | [`lintegral_contentIndex_pow_le`](15-lintegral_contentIndex_pow_le.md) | theorem | 257–309 | — | — | ⬜ | *not described yet* |
| 16 | [`topEichlerMatrix`](16-topEichlerMatrix.md) | def | 312–327 | — | — | ⬜ | *not described yet* |
| 17 | [`gram_topEichlerMatrix`](17-gram_topEichlerMatrix.md) | lemma | 330–360 | — | — | ⬜ | *not described yet* |
| 18 | [`topEichler`](18-topEichler.md) | def | 363–373 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `coe_topEichler`, `topEichler_mem_floorGroup`](19-coe_topEichler-and-1-more.md) | theorems | 376–385 | — | — | ⬜ | *not described yet* |
| 20 | [`orbitPoint_topEichler`](20-orbitPoint_topEichler.md) | lemma | 388–407 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `topEichler_single`, `measurable_topEichler`](21-topEichler_single-and-1-more.md) | theorems | 410–420 | — | — | ⬜ | *not described yet* |
| 22 | [`continuousAt_topEichler`](22-continuousAt_topEichler.md) | lemma | 423–432 | — | — | ⬜ | *not described yet* |
| 23 | [`intUnits`](23-intUnits.md) | def | 435–438 | — | — | ⬜ | *not described yet* |
| 24 | [`measurableSet_unitaryLevel`](24-measurableSet_unitaryLevel.md) | lemma | 441–444 | — | — | ⬜ | *not described yet* |
| 25 | [`measurableSet_exists_mul_mem_level`](25-measurableSet_exists_mul_mem_level.md) | lemma | 447–455 | — | — | ⬜ | *not described yet* |
| 26 | [`ascConv_mconv_unfolding`](26-ascConv_mconv_unfolding.md) | theorem | 458–488 | — | — | ⬜ | *not described yet* |
| 27 | [`IntegralPlace.psi_skew_eq_one_iff`](27-IntegralPlace.psi_skew_eq_one_iff.md) | lemma | 491–531 | — | — | ⬜ | *not described yet* |
| 28 | [`IntegralPlace.setIntegral_eq_slab`](28-IntegralPlace.setIntegral_eq_slab.md) | lemma | 534–589 | — | — | ⬜ | *not described yet* |
| 29 | [`Place.IsDisintegration.setLIntegral_slab`](29-Place.IsDisintegration.setLIntegral_slab.md) | lemma | 592–621 | — | — | ⬜ | *not described yet* |
| 30 | [`IntegralPlace.tendsto_average_skew`](30-IntegralPlace.tendsto_average_skew.md) | lemma | 624–673 | — | — | ⬜ | *not described yet* |
| 31 | [`IntegralPlace.integral_skewMeasure_eq_toReal_lintegral`](31-IntegralPlace.integral_skewMeasure_eq_toReal_lintegral.md) | theorem | 676–720 | — | — | ⬜ | *not described yet* |
| 32 | [`IntegralPlace.enorm_localDensity_le`](32-IntegralPlace.enorm_localDensity_le.md) | lemma | 723–741 | — | — | ⬜ | *not described yet* |
| 33 | [`integral_eq_mul_of_section`](33-integral_eq_mul_of_section.md) | lemma | 744–794 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean`](../../../DiscreteSeries/Bruhat/FloorMeasures.lean/README.md) · [`src/Lib/SiegelWeil/Mass.lean`](../../Mass.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/OneVector/ResidueClasses.lean`](../ResidueClasses.lean/README.md)
<!-- /frag:index -->
