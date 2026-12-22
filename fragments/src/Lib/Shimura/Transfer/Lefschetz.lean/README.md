<!-- frag:readme file src/Lib/Shimura/Transfer/Lefschetz.lean -->
# `src/Lib/Shimura/Transfer/Lefschetz.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 582 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [Lefschetz.lean](../../../../../../src/Lib/Shimura/Transfer/Lefschetz.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–45 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `IsNullHecke`, `OccursInWeight`](02-IsNullHecke-and-1-more.md) | definitions | 48–67 | — | — | ⬜ | *not described yet* |
| 3 | [`realVecAction_eq_toLin'`](03-realVecAction_eq_toLin.md) | lemma | 70–72 | — | — | ⬜ | *not described yet* |
| 4 | [`relIndex_comap_one_sub_two_smul`](04-relIndex_comap_one_sub_two_smul.md) | lemma | 75–126 | — | — | ⬜ | *not described yet* |
| 5 | [`tripleClass`](05-tripleClass.md) | abbrev | 129–133 | — | — | ⬜ | *not described yet* |
| 6 | [`triple_class_eq_iff`](06-triple_class_eq_iff.md) | lemma | 136–151 | — | — | ⬜ | *not described yet* |
| 7 | [`Model.point_comp_deck_injective`](07-Model.point_comp_deck_injective.md) | lemma | 154–183 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `solutionLattice`, `SolutionQuotient`](08-solutionLattice-and-1-more.md) | definitions | 186–196 | — | — | ⬜ | *not described yet* |
| 9 | [`frameLattice_le_solutionLattice_and_card`](09-frameLattice_le_solutionLattice_and_card.md) | lemma | 199–213 | — | — | ⬜ | *not described yet* |
| 10 | [`IsFixedPair`](10-IsFixedPair.md) | structure | 216–227 | — | — | ⬜ | *not described yet* |
| 11 | [`IsFixedPair.conj`](11-IsFixedPair.conj.md) | lemma | 230–252 | — | — | ⬜ | *not described yet* |
| 12 | [`existsUnique_isFixedPair`](12-existsUnique_isFixedPair.md) | lemma | 255–284 | — | — | ⬜ | *not described yet* |
| 13 | [`eval_one_localTerm`](13-eval_one_localTerm.md) | lemma | 287–297 | — | — | ⬜ | *not described yet* |
| 14 | [`isLevelIso_act_iff`](14-isLevelIso_act_iff.md) | lemma | 300–311 | — | — | ⬜ | *not described yet* |
| 15 | [`eval_one_localTerm_ne_zero`](15-eval_one_localTerm_ne_zero.md) | lemma | 314–321 | — | — | ⬜ | *not described yet* |
| 16 | [`IsFixedPair.isSignedFrame`](16-IsFixedPair.isSignedFrame.md) | lemma | 324–329 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_isFixedPair_of_countTerm_ne_zero`](17-exists_isFixedPair_of_countTerm_ne_zero.md) | lemma | 332–349 | — | — | ⬜ | *not described yet* |
| 18 | [`Model.comp_leg_eq_of_comp_deck_eq`](18-Model.comp_leg_eq_of_comp_deck_eq.md) | lemma | 352–358 | — | — | ⬜ | *not described yet* |
| 19 | [`Model.point_mem_range_of_class_eq`](19-Model.point_mem_range_of_class_eq.md) | lemma | 361–385 | — | — | ⬜ | *not described yet* |
| 20 | [`Model.exists_isFixedPair_of_point_eq`](20-Model.exists_isFixedPair_of_point_eq.md) | lemma | 388–405 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_of_isFixedPair_of_class_eq`](21-eq_of_isFixedPair_of_class_eq.md) | lemma | 408–416 | — | — | ⬜ | *not described yet* |
| 22 | [`IsFixedPair.ratConj_reflection_eq`](22-IsFixedPair.ratConj_reflection_eq.md) | lemma | 419–423 | — | — | ⬜ | *not described yet* |
| 23 | [`Model.isTangentPoly_localTerm`](23-Model.isTangentPoly_localTerm.md) | lemma | 426–444 | — | — | ⬜ | *not described yet* |
| 24 | [`Model.bijOn_points_setOf_class_eq`](24-Model.bijOn_points_setOf_class_eq.md) | lemma | 447–493 | — | — | ⬜ | *not described yet* |
| 25 | [`Model.isNullHecke_of_isNullFamily`](25-Model.isNullHecke_of_isNullFamily.md) | lemma | 496–582 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Combinatorics.lean`](../../../General/Combinatorics.lean/README.md) · [`src/Lib/Shimura/HeckeTower/Model.lean`](../../HeckeTower/Model.lean/README.md) · [`src/Lib/Shimura/Transfer/MarkedPairs.lean`](../MarkedPairs.lean/README.md)

**Used by files:** [`src/Lib/Shimura/Eigenspace.lean`](../../Eigenspace.lean/README.md) · [`src/Lib/Shimura/Transfer/WeightOccurs.lean`](../WeightOccurs.lean/README.md)
<!-- /frag:index -->
