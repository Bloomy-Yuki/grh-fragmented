<!-- frag:readme file src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean -->
# `src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 793 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [AlbertBrauerHasseNoether.lean](../../../../../../src/Lib/ClassField/Global/AlbertBrauerHasseNoether.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`Cohomology.isTotallyPositive_of_isTotallyComplex`](02-Cohomology.isTotallyPositive_of_isTotallyComplex.md) | lemma | 70–78 | — | — | ⬜ | *not described yet* |
| 3 | [`Cohomology.isReal_comp_algebraMap`](03-Cohomology.isReal_comp_algebraMap.md) | lemma | 81–88 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_isComplexConj`](04-exists_isComplexConj.md) | lemma | 91–102 | — | — | ⬜ | *not described yet* |
| 5 | [`IsComplexConj.mul_self`](05-IsComplexConj.mul_self.md) | lemma | 105–111 | — | — | ⬜ | *not described yet* |
| 6 | [`IsTotallyPositive.exists_resH2_cyclicClass_eq_zero`](06-IsTotallyPositive.exists_resH2_cyclicClass_eq_zero.md) | lemma | 114–144 | — | — | ⬜ | *not described yet* |
| 7 | [`IsComplexConj.false_of_isTotallyComplex`](07-IsComplexConj.false_of_isTotallyComplex.md) | lemma | 147–152 | — | — | ⬜ | *not described yet* |
| 8 | [`IsComplexConj.cyclotomicCharMod_eq_neg_one`](08-IsComplexConj.cyclotomicCharMod_eq_neg_one.md) | lemma | 155–172 | — | — | ⬜ | *not described yet* |
| 9 | [`IsComplexConj.cyclotomicChar_eq_neg_one`](09-IsComplexConj.cyclotomicChar_eq_neg_one.md) | lemma | 175–185 | — | — | ⬜ | *not described yet* |
| 10 | [`New.exists_mul_prod_eq_one`](10-New.exists_mul_prod_eq_one.md) | lemma | 188–217 | — | — | ⬜ | *not described yet* |
| 11 | [`New.exists_hasPrimeDensity_addChar_uniformizer`](11-New.exists_hasPrimeDensity_addChar_uniformizer.md) | lemma | 220–268 | — | — | ⬜ | *not described yet* |
| 12 | [`index_re_le_sum_of_hasPrimeDensity`](12-index_re_le_sum_of_hasPrimeDensity.md) | lemma | 271–307 | — | — | ⬜ | *not described yet* |
| 13 | [`hasPrimeDensity_addChar_uniformizer_of_adeleNorm_mem`](13-hasPrimeDensity_addChar_uniformizer_of_adeleNorm_mem.md) | lemma | 310–332 | — | — | ⬜ | *not described yet* |
| 14 | [`index_le_finrank_of_adeleNorm_mem`](14-index_le_finrank_of_adeleNorm_mem.md) | lemma | 335–343 | — | — | ⬜ | *not described yet* |
| 15 | [`New.frequently_prime_uniformizer_div_mem_of_adeleNorm_mem`](15-New.frequently_prime_uniformizer_div_mem_of_adeleNorm_mem.md) | lemma | 346–362 | — | — | ⬜ | *not described yet* |
| 16 | [`New.second_inequality`](16-New.second_inequality.md) | lemma | 365–379 | — | — | ⬜ | *not described yet* |
| 17 | [`map_adeleNorm_principalIdele`](17-map_adeleNorm_principalIdele.md) | lemma | 382–403 | — | — | ⬜ | *not described yet* |
| 18 | [`adeleNorm_mem_closure`](18-adeleNorm_mem_closure.md) | lemma | 406–418 | — | — | ⬜ | *not described yet* |
| 19 | [`abelianLift_artinAt_eq_one_of_mem_closure`](19-abelianLift_artinAt_eq_one_of_mem_closure.md) | lemma | 421–444 | — | — | ⬜ | *not described yet* |
| 20 | [`abelianLift_artinMap_adeleNorm`](20-abelianLift_artinMap_adeleNorm.md) | lemma | 447–453 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_localNorm_of_abelianLift_artinAt`](21-exists_localNorm_of_abelianLift_artinAt.md) | lemma | 456–471 | — | — | ⬜ | *not described yet* |
| 22 | [`relIndex_mul_index_sup`](22-relIndex_mul_index_sup.md) | lemma | 474–496 | — | — | ⬜ | *not described yet* |
| 23 | [`relIndex_norm_unit_pow`](23-relIndex_norm_unit_pow.md) | lemma | 499–557 | — | — | ⬜ | *not described yet* |
| 24 | [`isUnramifiedAtInfinitePlaces_of_mem_ker`](24-isUnramifiedAtInfinitePlaces_of_mem_ker.md) | lemma | 560–574 | — | — | ⬜ | *not described yet* |
| 25 | [`card_range_abelianLift_comp_artinAt`](25-card_range_abelianLift_comp_artinAt.md) | lemma | 577–597 | — | — | ⬜ | *not described yet* |
| 26 | [`localSymbols`](26-localSymbols.md) | def | 600–606 | — | — | ⬜ | *not described yet* |
| 27 | [`relIndex_ker_localSymbols_pow_mul_pow`](27-relIndex_ker_localSymbols_pow_mul_pow.md) | lemma | 609–640 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_map_norm_eq_of_abelianLift_artinAt_eq_one`](28-exists_map_norm_eq_of_abelianLift_artinAt_eq_one.md) | lemma | 643–736 | — | — | ⬜ | *not described yet* |
| 29 | [`albert_brauer_hasse_noether`](29-albert_brauer_hasse_noether.md) | lemma | 739–793 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/ArtinMap.lean`](../ArtinMap.lean/README.md) · [`src/Lib/ClassField/HeckeL/ContinuationAtOne.lean`](../../HeckeL/ContinuationAtOne.lean/README.md) · [`src/Lib/General/NumberTheory/SUnitsAndClassNumber.lean`](../../../General/NumberTheory/SUnitsAndClassNumber.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Global/ArtinReciprocity.lean`](../ArtinReciprocity.lean/README.md) · [`src/Lib/GaloisRep/Main/SelmerModules.lean`](../../../GaloisRep/Main/SelmerModules.lean/README.md)
<!-- /frag:index -->
