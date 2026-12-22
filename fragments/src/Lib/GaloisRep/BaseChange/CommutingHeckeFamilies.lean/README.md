<!-- frag:readme file src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean -->
# `src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 685 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [CommutingHeckeFamilies.lean](../../../../../../src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`IsStep`](02-IsStep.md) | class | 61–77 | — | — | ⬜ | *not described yet* |
| 3 | [`CMTypeOver`](03-CMTypeOver.md) | class | 80–88 | — | — | ⬜ | *not described yet* |
| 4 | [`kerCompNorm`](04-kerCompNorm.md) | abbrev | 91–92 | — | — | ⬜ | *not described yet* |
| 5 | [`IsMatched`](05-IsMatched.md) | def | 95–106 | — | — | ⬜ | *not described yet* |
| 6 | [`placesAbove`](06-placesAbove.md) | def | 109–137 | — | — | ⬜ | *not described yet* |
| 7 | [`atPlace_galoisGf`](07-atPlace_galoisGf.md) | lemma | 140–147 | — | — | ⬜ | *not described yet* |
| 8 | [`IsMatchingPairAbove`](08-IsMatchingPairAbove.md) | abbrev | 150–157 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `continuous_baseChangeGf`, `atPlace_baseChangeGf`, `atPlace_sub_one_apply`, `star_mem_placesAbove`](09-continuous_baseChangeGf-and-3-more.md) | theorems | 160–182 | — | — | ⬜ | *not described yet* |
| 10 | [`map_locMap_mem_intGL_iff`](10-map_locMap_mem_intGL_iff.md) | lemma | 185–192 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `baseChangeGf_mem_stdLevel`, `baseChangeGf_mem_supportedOn`, `idem_smul_eq_iff_mem_trivialOn`, `trivialOn_le_localLevel`, `adeleMap_idem_placesAbove`, `IsStep.isClopen_kerCompNorm`, `IsStep.exists_gal_ne_one`](11-baseChangeGf_mem_stdLevel-and-6-more.md) | theorems | 195–232 | — | — | ⬜ | *not described yet* |
| 12 | [`adeleMap_pow_finrank_eq_one`](12-adeleMap_pow_finrank_eq_one.md) | lemma | 235–243 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `Variety.leftTranslation`, `IsOperatorOf`](13-Variety.leftTranslation-and-1-more.md) | definitions | 246–275 | — | — | ⬜ | *not described yet* |
| 14 | [`indicator_subgroup_mul_left`](14-indicator_subgroup_mul_left.md) | lemma | 278–282 | — | — | ⬜ | *not described yet* |
| 15 | [`IsOperatorOf.heckeFun_mul`](15-IsOperatorOf.heckeFun_mul.md) | lemma | 285–301 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `IsLocalRetraction`, `HeckeCommute`](16-IsLocalRetraction-and-1-more.md) | definitions | 304–335 | — | — | ⬜ | *not described yet* |
| 17 | [`heckeCommute_self`](17-heckeCommute_self.md) | lemma | 338–340 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `IsHeckeProduct`, `heckeFamily`](18-IsHeckeProduct-and-1-more.md) | definitions | 343–361 | — | — | ⬜ | *not described yet* |
| 19 | [`IsCommutingHeckeFamily`](19-IsCommutingHeckeFamily.md) | structure | 364–382 | — | — | ⬜ | *not described yet* |
| 20 | [`IsHeckeFunctionRelation`](20-IsHeckeFunctionRelation.md) | structure | 385–406 | — | — | ⬜ | *not described yet* |
| 21 | [`isCommutingHeckeFamily_of_isLocalRetraction`](21-isCommutingHeckeFamily_of_isLocalRetraction.md) | lemma | 409–491 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_isHeckeFunctionRelation`](22-exists_isHeckeFunctionRelation.md) | lemma | 494–566 | — | — | ⬜ | *not described yet* |
| 23 | [`isLocalRetraction_ofSplitPlace`](23-isLocalRetraction_ofSplitPlace.md) | lemma | 569–593 | — | — | ⬜ | *not described yet* |
| 24 | [`Gf.supportedOn_le_trivialOn`](24-Gf.supportedOn_le_trivialOn.md) | lemma | 596–600 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_remaining_places`](25-exists_remaining_places.md) | lemma | 603–685 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../../../Shimura/HeckeTower/HeckeData.lean/README.md) · [`src/Lib/Weil/Unramified/SplitHecke.lean`](../../../Weil/Unramified/SplitHecke.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Grunwald.lean`](../../../ClassField/Grunwald.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/CongruenceLevelMatching.lean`](../CongruenceLevelMatching.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/GlobalRoot.lean`](../GlobalRoot.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/StepMatchingPairs.lean`](../StepMatchingPairs.lean/README.md)
<!-- /frag:index -->
