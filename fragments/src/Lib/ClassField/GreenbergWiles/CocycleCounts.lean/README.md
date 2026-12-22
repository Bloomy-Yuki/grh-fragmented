<!-- frag:readme file src/Lib/ClassField/GreenbergWiles/CocycleCounts.lean -->
# `src/Lib/ClassField/GreenbergWiles/CocycleCounts.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 838 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [CocycleCounts.lean](../../../../../../src/Lib/ClassField/GreenbergWiles/CocycleCounts.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`New.IsLargeLevel.exists_linearMap_factor_of_ker_le`](02-New.IsLargeLevel.exists_linearMap_factor_of_ker_le.md) | lemma | 69–84 | — | — | ⬜ | *not described yet* |
| 3 | [`New.IsLargeLevel.exists_act_torsion_eq_nsmul`](03-New.IsLargeLevel.exists_act_torsion_eq_nsmul.md) | lemma | 87–109 | — | — | ⬜ | *not described yet* |
| 4 | [`Representation.apply_sum_trace_eq_add`](04-Representation.apply_sum_trace_eq_add.md) | lemma | 112–130 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_act_sub_nsmul_eq_nsmul_of_symbol_eq_zero`](05-exists_act_sub_nsmul_eq_nsmul_of_symbol_eq_zero.md) | lemma | 133–166 | — | — | ⬜ | *not described yet* |
| 6 | [`symbolIntertwiningMap`](06-symbolIntertwiningMap.md) | def | 169–194 | — | — | ⬜ | *not described yet* |
| 7 | [`mem_range_symbolIntertwiningMap`](07-mem_range_symbolIntertwiningMap.md) | lemma | 197–256 | — | — | ⬜ | *not described yet* |
| 8 | [`torsion_le_ker_of_map_act_eq`](08-torsion_le_ker_of_map_act_eq.md) | lemma | 259–279 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_mem_trivialisedCocycles_of_mem_ker`](09-exists_mem_trivialisedCocycles_of_mem_ker.md) | lemma | 282–329 | — | — | ⬜ | *not described yet* |
| 10 | [`AddMonoidHom.card_eq_card_ker_mul_card_mul_card_range`](10-AddMonoidHom.card_eq_card_ker_mul_card_mul_card_range.md) | lemma | 332–337 | — | — | ⬜ | *not described yet* |
| 11 | [`AddMonoidHom.card_pow_succ_eq_card_mul_card_range_mul_card_ker`](11-AddMonoidHom.card_pow_succ_eq_card_mul_card_range_mul_card_k.md) | lemma | 340–348 | — | — | ⬜ | *not described yet* |
| 12 | [`New.IsLargeLevel.SplitPlaces.card_trivialised_of_isHigmanProjective`](12-New.IsLargeLevel.SplitPlaces.card_trivialised_of_isHigmanPro.md) | lemma | 351–474 | — | — | ⬜ | *not described yet* |
| 13 | [`New.IsLargeLevel.SplitPlaces.hasFewCocycles_of_isHigmanProjective`](13-New.IsLargeLevel.SplitPlaces.hasFewCocycles_of_isHigmanProje.md) | lemma | 477–489 | — | — | ⬜ | *not described yet* |
| 14 | [`New.IsLargeLevel.SplitPlaces.card_trivialisedCocycles_eq_of_isHigmanProjective`](14-New.IsLargeLevel.SplitPlaces.card_trivialisedCocycles_eq_of_.md) | lemma | 492–508 | — | — | ⬜ | *not described yet* |
| 15 | [`New.IsLargeLevel.SplitPlaces.fixes_sub_of_frobeniiDetectRoots`](15-New.IsLargeLevel.SplitPlaces.fixes_sub_of_frobeniiDetectRoot.md) | lemma | 511–546 | — | — | ⬜ | *not described yet* |
| 16 | [`New.IsLargeLevel.SplitPlaces.card_trivialised_restrict_of_isHigmanProjective`](16-New.IsLargeLevel.SplitPlaces.card_trivialised_restrict_of_is.md) | lemma | 549–582 | — | — | ⬜ | *not described yet* |
| 17 | [`New.IsLargeLevel.SplitPlaces.card_trivialised_eq_of_map_range_eq_top`](17-New.IsLargeLevel.SplitPlaces.card_trivialised_eq_of_map_rang.md) | lemma | 585–619 | — | — | ⬜ | *not described yet* |
| 18 | [`New.DiscreteModule.trivialisedCocycles.fst_injective`](18-New.DiscreteModule.trivialisedCocycles.fst_injective.md) | lemma | 622–630 | — | — | ⬜ | *not described yet* |
| 19 | [`New.DiscreteModule.trivialisedCocycles.map_range_eq_top_of_hasFewCocycles`](19-New.DiscreteModule.trivialisedCocycles.map_range_eq_top_of_h.md) | lemma | 633–673 | — | — | ⬜ | *not described yet* |
| 20 | [`New.DiscreteModule.trivialisedCocycles.map_range_eq_top_of_restrictTo`](20-New.DiscreteModule.trivialisedCocycles.map_range_eq_top_of_r.md) | lemma | 676–708 | — | — | ⬜ | *not described yet* |
| 21 | [`OpenSubgroup.exists_le_normal_mem_coprime_index`](21-OpenSubgroup.exists_le_normal_mem_coprime_index.md) | lemma | 711–731 | — | — | ⬜ | *not described yet* |
| 22 | [`New.IsLargeLevel.SplitPlaces.hasFewCocycles_of_central`](22-New.IsLargeLevel.SplitPlaces.hasFewCocycles_of_central.md) | theorem | 734–838 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean`](../SplitPrimeReciprocity.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GreenbergWiles/Relations.lean`](../Relations.lean/README.md)
<!-- /frag:index -->
