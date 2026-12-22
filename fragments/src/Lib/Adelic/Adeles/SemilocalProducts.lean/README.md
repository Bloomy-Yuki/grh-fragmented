<!-- frag:readme file src/Lib/Adelic/Adeles/SemilocalProducts.lean -->
# `src/Lib/Adelic/Adeles/SemilocalProducts.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 482 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [SemilocalProducts.lean](../../../../../../src/Lib/Adelic/Adeles/SemilocalProducts.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_principal_near_of_mem_differentIdeal`](02-New.exists_principal_near_of_mem_differentIdeal.md) | lemma | 53–81 | — | — | ⬜ | *not described yet* |
| 3 | [`evalPlaces`](03-evalPlaces.md) | def | 84–106 | — | — | ⬜ | *not described yet* |
| 4 | [`adeleOfLocal`](04-adeleOfLocal.md) | def | 109–124 | — | — | ⬜ | *not described yet* |
| 5 | [`adeleOfLocal_apply`](05-adeleOfLocal_apply.md) | lemma | 127–130 | — | — | ⬜ | *not described yet* |
| 6 | [`continuous_adeleOfLocal`](06-continuous_adeleOfLocal.md) | lemma | 133–142 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `continuous_evalPlaces`, `evalPlaces_adeleOfLocal`, `adeleOfLocal_evalPlaces`](07-continuous_evalPlaces-and-2-more.md) | theorems | 145–161 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `integralOff`, `ratToPlaces`, `Filling.ratIntegralOff`](08-integralOff-and-2-more.md) | definitions | 164–191 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `mem_integralOff`, `isOpen_integralOff`, `evalAt_adeleOfLocal_of_notMem`, `adeleOfLocal_mem_integralOff`, `adeleOfLocal_evalPlaces_mul`, `mem_Ô_iff`, `locProd_O_eq_map_evalPlaces`, `sub_adeleOfLocal_mem_iff`](09-mem_integralOff-and-7-more.md) | theorems | 194–249 | — | — | ⬜ | *not described yet* |
| 10 | [`instance : IsOpenUnits (LocProd S)`](10-instance-IsOpenUnits-LocProd-S.md) | instance | 252–252 | — | — | ⬜ | *not described yet* |
| 11 | [`idealZeta_locProd_le`](11-idealZeta_locProd_le.md) | lemma | 255–278 | — | — | ⬜ | *not described yet* |
| 12 | [`map_evalPlaces_restrict_volume`](12-map_evalPlaces_restrict_volume.md) | lemma | 281–302 | — | — | ⬜ | *not described yet* |
| 13 | [`denomIndex_ne_zero`](13-denomIndex_ne_zero.md) | lemma | 305–308 | — | — | ⬜ | *not described yet* |
| 14 | [`volume_setOf_le_sqrt_inv_norm_sub_one_le`](14-volume_setOf_le_sqrt_inv_norm_sub_one_le.md) | lemma | 311–337 | — | — | ⬜ | *not described yet* |
| 15 | [`locallyIntegrable_one_add_sqrt_inv_norm_sub_one`](15-locallyIntegrable_one_add_sqrt_inv_norm_sub_one.md) | lemma | 340–356 | — | — | ⬜ | *not described yet* |
| 16 | [`genIndex_eq_inv_prod_norm`](16-genIndex_eq_inv_prod_norm.md) | lemma | 359–382 | — | — | ⬜ | *not described yet* |
| 17 | [`sqrt_genIndex_le_prod_norm`](17-sqrt_genIndex_le_prod_norm.md) | lemma | 385–412 | — | — | ⬜ | *not described yet* |
| 18 | [`_root_.Finset.StarStable`](18-_root_.Finset.StarStable.md) | abbrev | 415–418 | — | — | ⬜ | *not described yet* |
| 19 | [`star_mem_of_starStable`](19-star_mem_of_starStable.md) | lemma | 421–424 | — | — | ⬜ | *not described yet* |
| 20 | [`instance : StarRing (LocProd S)`](20-instance-StarRing-LocProd-S.md) | instance | 427–437 | — | — | ⬜ | *not described yet* |
| 21 | [`star_evalPlaces`](21-star_evalPlaces.md) | lemma | 440–441 | — | — | ⬜ | *not described yet* |
| 22 | [`adeleOfLocal_star`](22-adeleOfLocal_star.md) | lemma | 444–451 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : ContinuousStar (LocProd S)`](23-instance-ContinuousStar-LocProd-S.md) | instance | 454–456 | — | — | ⬜ | *not described yet* |
| 24 | [`instance [HasPrimitiveRoot5040 E] : IsAdelic (O : Subring (…`](24-instance-HasPrimitiveRoot5040-E-IsAdelic-O-Subring.md) | instance | 459–482 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Mass.lean`](../../../SiegelWeil/Mass.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/Cuspidality.lean`](../../AutomorphicForms/Cuspidality.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`](../../../ClassField/HeckeCharacter/SplitTameCharacters.lean/README.md) · [`src/New/Spanning/RemainingTerms/Box.lean`](../../../../New/Spanning/RemainingTerms/Box.lean/README.md)
<!-- /frag:index -->
