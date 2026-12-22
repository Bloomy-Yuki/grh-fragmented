<!-- frag:readme file src/Lib/DiscreteSeries/Haar/TotalMass.lean -->
# `src/Lib/DiscreteSeries/Haar/TotalMass.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 516 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [TotalMass.lean](../../../../../../src/Lib/DiscreteSeries/Haar/TotalMass.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_unitary_mulVec_eq`](02-exists_unitary_mulVec_eq.md) | lemma | 59–72 | — | — | ⬜ | *not described yet* |
| 3 | [`volume_map_normSq_Iio`](03-volume_map_normSq_Iio.md) | lemma | 75–88 | — | — | ⬜ | *not described yet* |
| 4 | [`integral_sphereDensity_div_two`](04-integral_sphereDensity_div_two.md) | lemma | 91–95 | — | — | ⬜ | *not described yet* |
| 5 | [`measurePreserving_normSq_sphereDensity`](05-measurePreserving_normSq_sphereDensity.md) | lemma | 98–118 | — | — | ⬜ | *not described yet* |
| 6 | [`outerCoords`](06-outerCoords.md) | def | 121–123 | — | — | ⬜ | *not described yet* |
| 7 | [`continuous_outerCoords`](07-continuous_outerCoords.md) | theorem | 126–128 | — | — | ⬜ | *not described yet* |
| 8 | [`HasGramDensity`](08-HasGramDensity.md) | def | 131–136 | — | — | ⬜ | *not described yet* |
| 9 | [`HasGramDensity.lintegral_conjTranspose_mulVec`](09-HasGramDensity.lintegral_conjTranspose_mulVec.md) | theorem | 139–193 | — | — | ⬜ | *not described yet* |
| 10 | [`HasGramDensity.succ`](10-HasGramDensity.succ.md) | theorem | 196–251 | — | — | ⬜ | *not described yet* |
| 11 | [`apply_gramCoords_joinCol`](11-apply_gramCoords_joinCol.md) | lemma | 254–273 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_hasGramDensity`](12-exists_hasGramDensity.md) | theorem | 276–313 | — | — | ⬜ | *not described yet* |
| 13 | [`isProbabilityMeasure_haarU`](13-isProbabilityMeasure_haarU.md) | instance | 316–342 | — | — | ⬜ | *not described yet* |
| 14 | [`instance : IsProbabilityMeasure (α`](14-instance-IsProbabilityMeasure.md) | instance | 345–351 | — | — | ⬜ | *not described yet* |
| 15 | [`IsProperMap.monoidHom_id`](15-IsProperMap.monoidHom_id.md) | theorem | 354–369 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `instance : MetricSpace (U J)`, `instance : ProperSpace (U J)`](16-instance-MetricSpace-U-J-and-1-more.md) | definitions | 372–379 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `New.isCompact_U_norm_le`, `New.measure_sublevel_ne_zero`](17-New.isCompact_U_norm_le-and-1-more.md) | theorems | 382–392 | — | — | ⬜ | *not described yet* |
| 18 | [`measure_ball_le_covering`](18-measure_ball_le_covering.md) | theorem | 395–441 | — | — | ⬜ | *not described yet* |
| 19 | [`measure_ball_ne_top_of_isProperMap`](19-measure_ball_ne_top_of_isProperMap.md) | lemma | 444–451 | — | — | ⬜ | *not described yet* |
| 20 | [`integral_decay_le`](20-integral_decay_le.md) | theorem | 454–493 | — | — | ⬜ | *not described yet* |
| 21 | [`lintegral_decay_le`](21-lintegral_decay_le.md) | theorem | 496–516 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Witt/WittTheorem.lean`](../../../Adelic/Witt/WittTheorem.lean/README.md) · [`src/Lib/DiscreteSeries/Haar/GramPolar.lean`](../GramPolar.lean/README.md) · [`src/Lib/General/Analysis/PackingAndSobolev.lean`](../../../General/Analysis/PackingAndSobolev.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean`](../../FlenstedJensen/RightDerivatives.lean/README.md) · [`src/Lib/DiscreteSeries/Haar/GramFibre.lean`](../GramFibre.lean/README.md)
<!-- /frag:index -->
