<!-- frag:readme file src/Lib/Cohomology/Etale/RelativeChains.lean -->
# `src/Lib/Cohomology/Etale/RelativeChains.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 524 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [RelativeChains.lean](../../../../../../src/Lib/Cohomology/Etale/RelativeChains.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `relFreeAb.shortExact`, `relFreeAb.isCohomEquiv_iff_subsingleton_rel`, `relFreeAb.mk_eq_zero`](02-relFreeAb.shortExact-and-2-more.md) | theorems | 56–76 | — | — | ⬜ | *not described yet* |
| 3 | [`instance : HasFlatValues (freeAb V)`](03-instance-HasFlatValues-freeAb-V.md) | instance | 79–80 | — | — | ⬜ | *not described yet* |
| 4 | [`relFreeAb.mem_of_mk_mem`](04-relFreeAb.mem_of_mk_mem.md) | lemma | 83–88 | — | — | ⬜ | *not described yet* |
| 5 | [`instance : HasFlatValues (relFreeAb U)`](05-instance-HasFlatValues-relFreeAb-U.md) | instance | 91–102 | — | — | ⬜ | *not described yet* |
| 6 | [`freeAb.prod`](06-freeAb.prod.md) | def | 105–107 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : IsIso (freeAb.prod V V')`](07-instance-IsIso-freeAb.prod-V-V.md) | instance | 110–119 | — | — | ⬜ | *not described yet* |
| 8 | [`relFreeAb.mem_of_map_eq_zero`](08-relFreeAb.mem_of_map_eq_zero.md) | lemma | 122–150 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `zeroSection`, `locallyZero`](09-zeroSection-and-1-more.md) | definitions | 153–168 | — | — | ⬜ | *not described yet* |
| 10 | [`cohomology_eq_zero_of_locallyZero`](10-cohomology_eq_zero_of_locallyZero.md) | theorem | 171–195 | — | — | ⬜ | *not described yet* |
| 11 | [`isCohomEquiv_of_locallyZero`](11-isCohomEquiv_of_locallyZero.md) | lemma | 198–231 | — | — | ⬜ | *not described yet* |
| 12 | [`LocalIso.isCohomEquiv`](12-LocalIso.isCohomEquiv.md) | lemma | 234–240 | — | — | ⬜ | *not described yet* |
| 13 | [`permutedPairs`](13-permutedPairs.md) | abbrev | 243–251 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_transfer_map`](14-exists_transfer_map.md) | lemma | 254–305 | — | — | ⬜ | *not described yet* |
| 15 | [`map`](15-map.md) | def | 308–312 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `π_map`, `map_comp_map`](16-_map-and-1-more.md) | theorems | 315–319 | — | — | ⬜ | *not described yet* |
| 17 | [`shortExact_triple`](17-shortExact_triple.md) | lemma | 322–350 | — | — | ⬜ | *not described yet* |
| 18 | [`isCohomEquiv_of_le`](18-isCohomEquiv_of_le.md) | lemma | 353–366 | — | — | ⬜ | *not described yet* |
| 19 | [`excision`](19-excision.md) | lemma | 369–384 | — | — | ⬜ | *not described yet* |
| 20 | [`relFreeAb.restrict`](20-relFreeAb.restrict.md) | abbrev | 387–398 | — | — | ⬜ | *not described yet* |
| 21 | [`relFreeAb.shortExact_restrict_of_inf_eq`](21-relFreeAb.shortExact_restrict_of_inf_eq.md) | lemma | 401–411 | — | — | ⬜ | *not described yet* |
| 22 | [`homOfLe_comp_homOfLe`](22-homOfLe_comp_homOfLe.md) | lemma | 414–416 | — | — | ⬜ | *not described yet* |
| 23 | [`relFreeAb.eq_zero_and_exists_glued_of_iSup`](23-relFreeAb.eq_zero_and_exists_glued_of_iSup.md) | lemma | 419–488 | — | — | ⬜ | *not described yet* |
| 24 | [`relFreeAb.exists_glued_class`](24-relFreeAb.exists_glued_class.md) | lemma | 491–508 | — | — | ⬜ | *not described yet* |
| 25 | [`relFreeAb.prod`](25-relFreeAb.prod.md) | def | 511–524 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/DenseSubfunctors.lean`](../DenseSubfunctors.lean/README.md) · [`src/Lib/Cohomology/Hodge/CupProduct.lean`](../../Hodge/CupProduct.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/ProperFunctors.lean`](../ProperFunctors.lean/README.md) · [`src/Lib/Cohomology/TorsionTheories.lean`](../../TorsionTheories.lean/README.md) · [`src/Lib/PadicComparison/Descent/AlmostDescent.lean`](../../../PadicComparison/Descent/AlmostDescent.lean/README.md)
<!-- /frag:index -->
