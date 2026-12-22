<!-- frag:readme file src/New/Spanning/MainTerm/GlobalSieve.lean -->
# `src/New/Spanning/MainTerm/GlobalSieve.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1298 · **Fragments:** 51 · **Reviewed:** 0/51 · **Source:** [GlobalSieve.lean](../../../../../../src/New/Spanning/MainTerm/GlobalSieve.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`selfDualChar_apply`](02-selfDualChar_apply.md) | lemma | 65–68 | — | — | ⬜ | *not described yet* |
| 3 | [`charOnPlaces`](03-charOnPlaces.md) | def | 71–78 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `charOnPlaces_evalPlaces`, `continuous_charOnPlaces`](04-charOnPlaces_evalPlaces-and-1-more.md) | theorems | 81–95 | — | — | ⬜ | *not described yet* |
| 5 | [`globalChar`](05-globalChar.md) | def | 98–101 | — | — | ⬜ | *not described yet* |
| 6 | [`continuous_globalChar`](06-continuous_globalChar.md) | lemma | 104–105 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `frequencyDecay`, `ratPoint`](07-frequencyDecay-and-1-more.md) | definitions | 108–118 | — | — | ⬜ | *not described yet* |
| 8 | [`absNorm_denominator_le`](08-absNorm_denominator_le.md) | lemma | 121–145 | — | — | ⬜ | *not described yet* |
| 9 | [`frequency_term_le`](09-frequency_term_le.md) | lemma | 148–186 | — | — | ⬜ | *not described yet* |
| 10 | [`sum_frequencies_le`](10-sum_frequencies_le.md) | theorem | 189–213 | — | — | ⬜ | *not described yet* |
| 11 | [`measurePreserving_scale_evalPlaces`](11-measurePreserving_scale_evalPlaces.md) | lemma | 216–241 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `coe_stdAddChar_apply`, `wave_two_pi_I_mul`](12-coe_stdAddChar_apply-and-1-more.md) | theorems | 244–255 | — | — | ⬜ | *not described yet* |
| 13 | [`stdAddChar_div_deltaE`](13-stdAddChar_div_deltaE.md) | lemma | 258–285 | — | — | ⬜ | *not described yet* |
| 14 | [`mem_ratIntegralOff_of_transform_ne_zero`](14-mem_ratIntegralOff_of_transform_ne_zero.md) | lemma | 288–319 | — | — | ⬜ | *not described yet* |
| 15 | [`extendToAdeles`](15-extendToAdeles.md) | def | 322–327 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `extendToAdeles_of_mem`, `extendToAdeles_of_notMem`, `extendToAdeles_toAdele`](16-extendToAdeles_of_mem-and-2-more.md) | theorems | 330–351 | — | — | ⬜ | *not described yet* |
| 17 | [`extendToAdeles_sub_adeleOfLocal_add`](17-extendToAdeles_sub_adeleOfLocal_add.md) | lemma | 354–371 | — | — | ⬜ | *not described yet* |
| 18 | [`integrable_extendToAdeles`](18-integrable_extendToAdeles.md) | lemma | 374–379 | — | — | ⬜ | *not described yet* |
| 19 | [`lowerSemicontinuousAt_extendToAdeles`](19-lowerSemicontinuousAt_extendToAdeles.md) | lemma | 382–396 | — | — | ⬜ | *not described yet* |
| 20 | [`integral_stdAddChar_mul_extendToAdeles`](20-integral_stdAddChar_mul_extendToAdeles.md) | lemma | 399–441 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_ratPoint_le_mul_add_integral_of_fourier_le`](21-sum_ratPoint_le_mul_add_integral_of_fourier_le.md) | lemma | 444–518 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `GlobalHead`, `unitOrOneAtPlaces`, `IsGlobalSieveSystem`, `BoundsDecay`, `scaledEntry`, `scaledHead`, `poissonConst`](22-GlobalHead-and-6-more.md) | definitions | 521–576 | — | — | ⬜ | *not described yet* |
| 23 | [`poissonConst_nonneg`](23-poissonConst_nonneg.md) | lemma | 579–581 | — | — | ⬜ | *not described yet* |
| 24 | [Short definitions: `entryDensity`, `densitySum`](24-entryDensity-and-1-more.md) | definitions | 584–598 | — | — | ⬜ | *not described yet* |
| 25 | [`entryDensity_scaledEntry`](25-entryDensity_scaledEntry.md) | lemma | 601–618 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `scaledHead_snoc`, `entryDensity_nonneg`](26-scaledHead_snoc-and-1-more.md) | theorems | 621–632 | — | — | ⬜ | *not described yet* |
| 27 | [`lowerSemicontinuousAt_entryDensity`](27-lowerSemicontinuousAt_entryDensity.md) | lemma | 635–660 | — | — | ⬜ | *not described yet* |
| 28 | [`densitySum_succ_le`](28-densitySum_succ_le.md) | lemma | 663–698 | — | — | ⬜ | *not described yet* |
| 29 | [`re_le_of_last_entries_ne`](29-re_le_of_last_entries_ne.md) | lemma | 701–741 | — | — | ⬜ | *not described yet* |
| 30 | [`re_sum_sum_le_densitySum_add`](30-re_sum_sum_le_densitySum_add.md) | lemma | 744–782 | — | — | ⬜ | *not described yet* |
| 31 | [`densitySum_succ_le_mul_densitySum_add`](31-densitySum_succ_le_mul_densitySum_add.md) | lemma | 785–800 | — | — | ⬜ | *not described yet* |
| 32 | [`densitySum_le`](32-densitySum_le.md) | lemma | 803–825 | — | — | ⬜ | *not described yet* |
| 33 | [`frameScaleSq_le_realM_pow`](33-frameScaleSq_le_realM_pow.md) | lemma | 828–839 | — | — | ⬜ | *not described yet* |
| 34 | [`prod_abs_realM`](34-prod_abs_realM.md) | lemma | 842–858 | — | — | ⬜ | *not described yet* |
| 35 | [`decayConst`](35-decayConst.md) | def | 861–867 | — | — | ⬜ | *not described yet* |
| 36 | [`decayConst_nonneg`](36-decayConst_nonneg.md) | lemma | 870–873 | — | — | ⬜ | *not described yet* |
| 37 | [`boundsDecay_prod`](37-boundsDecay_prod.md) | lemma | 876–927 | — | — | ⬜ | *not described yet* |
| 38 | [`headProduct`](38-headProduct.md) | def | 930–932 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `headProduct_ne_zero`, `headProduct_mem_ratIntegralOff`](39-headProduct_ne_zero-and-1-more.md) | theorems | 935–943 | — | — | ⬜ | *not described yet* |
| 40 | [`headProduct_injective`](40-headProduct_injective.md) | lemma | 946–960 | — | — | ⬜ | *not described yet* |
| 41 | [`prod_max_inv_norm_mul_sqrt_genIndex_le`](41-prod_max_inv_norm_mul_sqrt_genIndex_le.md) | lemma | 963–977 | — | — | ⬜ | *not described yet* |
| 42 | [`inv_norm_prod_frameScaleSq_le`](42-inv_norm_prod_frameScaleSq_le.md) | lemma | 980–997 | — | — | ⬜ | *not described yet* |
| 43 | [`globalWeight`](43-globalWeight.md) | def | 1000–1006 | — | — | ⬜ | *not described yet* |
| 44 | [`globalWeight_nonneg`](44-globalWeight_nonneg.md) | lemma | 1009–1012 | — | — | ⬜ | *not described yet* |
| 45 | [`globalWeight_scaledHead`](45-globalWeight_scaledHead.md) | lemma | 1015–1046 | — | — | ⬜ | *not described yet* |
| 46 | [`isIntegral_headProduct_and_norm_le`](46-isIntegral_headProduct_and_norm_le.md) | lemma | 1049–1077 | — | — | ⬜ | *not described yet* |
| 47 | [`globalWeight_scaledHead_le`](47-globalWeight_scaledHead_le.md) | lemma | 1080–1120 | — | — | ⬜ | *not described yet* |
| 48 | [`sum_globalWeight_le`](48-sum_globalWeight_le.md) | lemma | 1123–1158 | — | — | ⬜ | *not described yet* |
| 49 | [`one_le_pow_mul_prod_poissonConst`](49-one_le_pow_mul_prod_poissonConst.md) | lemma | 1161–1182 | — | — | ⬜ | *not described yet* |
| 50 | [`sq_sum_globalWeight_le`](50-sq_sum_globalWeight_le.md) | lemma | 1185–1211 | — | — | ⬜ | *not described yet* |
| 51 | [`sieve`](51-sieve.md) | theorem | 1214–1298 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/MainTerm/Frequencies.lean`](../Frequencies.lean/README.md) · [`src/New/Spanning/RemainingTerms/Box.lean`](../../RemainingTerms/Box.lean/README.md) · [`src/New/Spanning/Unfolding/BesselLevelStructure.lean`](../../Unfolding/BesselLevelStructure.lean/README.md)

**Used by files:** [`src/New/Spanning/MainTerm/FillingLevel.lean`](../FillingLevel.lean/README.md)
<!-- /frag:index -->
