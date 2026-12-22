<!-- frag:readme file src/New/Congruences/FirstOrder/KummerMaps.lean -->
# `src/New/Congruences/FirstOrder/KummerMaps.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 949 · **Fragments:** 45 · **Reviewed:** 0/45 · **Source:** [KummerMaps.lean](../../../../../../src/New/Congruences/FirstOrder/KummerMaps.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–44 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsNuSplitPlace`, `primeBelowPlus`](02-IsNuSplitPlace-and-1-more.md) | definitions | 47–55 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `primeBelowPlus_star`, `q_primeBelowPlus`](03-primeBelowPlus_star-and-1-more.md) | theorems | 58–68 | — | — | ⬜ | *not described yet* |
| 4 | [`toGalPlus`](04-toGalPlus.md) | def | 71–77 | — | — | ⬜ | *not described yet* |
| 5 | [`conjPlus`](05-conjPlus.md) | def | 80–86 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `isOpenEmbedding_toGalPlus`, `index_range_toGalPlus`, `isComplexConj_conjPlus`, `conjPlus_mul_self`, `isFrob_toGalPlus_iff`, `toGalPlus_mem_inertiaGroup_iff`, `cyclotomicChar_toGalPlus`, `toGalPlus_conjGal`, `notMem_range_toGalPlus`](06-isOpenEmbedding_toGalPlus-and-8-more.md) | theorems | 89–127 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_toGalPlus_eq_ite`](07-exists_toGalPlus_eq_ite.md) | lemma | 130–140 | — | — | ⬜ | *not described yet* |
| 8 | [`ofGalPlus`](08-ofGalPlus.md) | def | 143–145 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `toGalPlus_ofGalPlus`, `toGalPlus_ofGalPlus_of_mem`, `toGalPlus_ofGalPlus_of_notMem`, `ofGalPlus_toGalPlus`](09-toGalPlus_ofGalPlus-and-3-more.md) | theorems | 148–165 | — | — | ⬜ | *not described yet* |
| 10 | [`continuous_ofGalPlus`](10-continuous_ofGalPlus.md) | lemma | 168–183 | — | — | ⬜ | *not described yet* |
| 11 | [`ofGalPlus_mul_eq_or`](11-ofGalPlus_mul_eq_or.md) | lemma | 186–205 | — | — | ⬜ | *not described yet* |
| 12 | [`inertiaGroup_le_range_toGalPlus`](12-inertiaGroup_le_range_toGalPlus.md) | lemma | 208–231 | — | — | ⬜ | *not described yet* |
| 13 | [`ofGalPlus_mem_inertiaAbove`](13-ofGalPlus_mem_inertiaAbove.md) | lemma | 234–243 | — | — | ⬜ | *not described yet* |
| 14 | [`cyclotomicPlus`](14-cyclotomicPlus.md) | def | 246–251 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `cyclotomicPlus_apply`, `continuous_cyclotomicPlus`, `cyclotomicPlus_eq_one_of_mem_inertiaAbove`, `cyclotomicPlus_eq_one_of_isComplexConj`](15-cyclotomicPlus_apply-and-3-more.md) | theorems | 254–279 | — | — | ⬜ | *not described yet* |
| 16 | [`cyclotomicKerPlus`](16-cyclotomicKerPlus.md) | def | 282–288 | — | — | ⬜ | *not described yet* |
| 17 | [`toGalPlus_mem_cyclotomicKerPlus_iff`](17-toGalPlus_mem_cyclotomicKerPlus_iff.md) | lemma | 291–293 | — | — | ⬜ | *not described yet* |
| 18 | [`cyclotomicPlusMod`](18-cyclotomicPlusMod.md) | def | 296–299 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `cyclotomicPlusMod_apply`, `cyclotomicKerPlus_le_ker`, `isOpen_ker_cyclotomicPlusMod`](19-cyclotomicPlusMod_apply-and-2-more.md) | theorems | 302–316 | — | — | ⬜ | *not described yet* |
| 20 | [`tateTwistPlus`](20-tateTwistPlus.md) | abbrev | 319–324 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `tateTwistPlus_ρ`, `tateTwistPlus_ρ_eq_one`, `cyclotomicPlusMod_eq_one`](21-tateTwistPlus_-and-2-more.md) | theorems | 327–340 | — | — | ⬜ | *not described yet* |
| 22 | [`familyPlace`](22-familyPlace.md) | def | 343–351 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `exists_familyPlace_eq`, `isPlaceOver_familyPlace`, `exists_isFrob_familyPlace`](23-exists_familyPlace_eq-and-2-more.md) | theorems | 354–379 | — | — | ⬜ | *not described yet* |
| 24 | [`familyPrimes`](24-familyPrimes.md) | def | 382–387 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_familyPrimes`](25-mem_familyPrimes.md) | lemma | 390–394 | — | — | ⬜ | *not described yet* |
| 26 | [`cyclotomicPlusMod_eq_one_of_mem_decompGroup`](26-cyclotomicPlusMod_eq_one_of_mem_decompGroup.md) | lemma | 397–418 | — | — | ⬜ | *not described yet* |
| 27 | [`kummerSetting`](27-kummerSetting.md) | def | 421–453 | — | — | ⬜ | *not described yet* |
| 28 | [`IsKummerMap`](28-IsKummerMap.md) | def | 456–473 | — | — | ⬜ | *not described yet* |
| 29 | [`HasKummerType`](29-HasKummerType.md) | structure | 476–489 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `map_one`, `map_inv`](30-map_one-and-1-more.md) | theorems | 492–502 | — | — | ⬜ | *not described yet* |
| 31 | [`map_pow`](31-map_pow.md) | lemma | 505–513 | — | — | ⬜ | *not described yet* |
| 32 | [`IsKummerMap.hasKummerType`](32-IsKummerMap.hasKummerType.md) | theorem | 516–552 | — | — | ⬜ | *not described yet* |
| 33 | [`comp_ofGalPlus_mem_Z1`](33-comp_ofGalPlus_mem_Z1.md) | lemma | 555–564 | — | — | ⬜ | *not described yet* |
| 34 | [`two_nsmul_comp_ofGalPlus_mem_cocycles`](34-two_nsmul_comp_ofGalPlus_mem_cocycles.md) | lemma | 567–632 | — | — | ⬜ | *not described yet* |
| 35 | [`primeBelowPlus_mem_of_mem_conjClosure`](35-primeBelowPlus_mem_of_mem_conjClosure.md) | lemma | 635–648 | — | — | ⬜ | *not described yet* |
| 36 | [`IsKummerMap.sum_eq_zero`](36-IsKummerMap.sum_eq_zero.md) | theorem | 651–705 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_isTameGeneratorFor_toGalPlus`](37-exists_isTameGeneratorFor_toGalPlus.md) | lemma | 708–716 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_apply_eq_nsmul_of_mem_evenClasses`](38-exists_apply_eq_nsmul_of_mem_evenClasses.md) | lemma | 719–750 | — | — | ⬜ | *not described yet* |
| 39 | [`IsKummerMap.nsmul_apply_tameGenerator_eq_zero`](39-IsKummerMap.nsmul_apply_tameGenerator_eq_zero.md) | theorem | 753–790 | — | — | ⬜ | *not described yet* |
| 40 | [Short definitions: `reductionModL`, `kummerReductions`](40-reductionModL-and-1-more.md) | definitions | 793–804 | — | — | ⬜ | *not described yet* |
| 41 | [`natCast_dvd_sub_of_cast_eq`](41-natCast_dvd_sub_of_cast_eq.md) | lemma | 807–811 | — | — | ⬜ | *not described yet* |
| 42 | [`exists_apply_toGalPlus_eq_ofZMod`](42-exists_apply_toGalPlus_eq_ofZMod.md) | lemma | 814–832 | — | — | ⬜ | *not described yet* |
| 43 | [`finite_kummerReductions`](43-finite_kummerReductions.md) | lemma | 835–855 | — | — | ⬜ | *not described yet* |
| 44 | [`card_reductions_le`](44-card_reductions_le.md) | lemma | 858–895 | — | — | ⬜ | *not described yet* |
| 45 | [`exists_card_lt_finrank_kummerReductions`](45-exists_card_lt_finrank_kummerReductions.md) | theorem | 898–949 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GreenbergWiles/RelationsModL.lean`](../../../../Lib/ClassField/GreenbergWiles/RelationsModL.lean/README.md) · [`src/Lib/GaloisRep/Main/Defs.lean`](../../../../Lib/GaloisRep/Main/Defs.lean/README.md) · [`src/New/Congruences/FirstOrder/EvenClasses.lean`](../EvenClasses.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/TrianglePrimes.lean`](../TrianglePrimes.lean/README.md)
<!-- /frag:index -->
