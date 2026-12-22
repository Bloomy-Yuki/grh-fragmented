<!-- frag:readme file src/Lib/LocalGL/Shintani/CosetRootChoice.lean -->
# `src/Lib/LocalGL/Shintani/CosetRootChoice.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 574 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [CosetRootChoice.lean](../../../../../../src/Lib/LocalGL/Shintani/CosetRootChoice.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `DescendsOnCoset`, `conjCount`, `induceClassFn`](02-DescendsOnCoset-and-2-more.md) | definitions | 55–73 | — | — | ⬜ | *not described yet* |
| 3 | [`IsRootChoice`](03-IsRootChoice.md) | structure | 76–90 | — | — | ⬜ | *not described yet* |
| 4 | [`conjCount_conj`](04-conjCount_conj.md) | lemma | 93–112 | — | — | ⬜ | *not described yet* |
| 5 | [`classInner_induceClassFn_of_surjective`](05-classInner_induceClassFn_of_surjective.md) | lemma | 115–149 | — | — | ⬜ | *not described yet* |
| 6 | [`induceClassFn_mem_virtualChars`](06-induceClassFn_mem_virtualChars.md) | lemma | 152–176 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_isRootChoice`](07-exists_isRootChoice.md) | theorem | 179–253 | — | — | ⬜ | *not described yet* |
| 8 | [`instance : Finite (G ⋊[α] Γ)`](08-instance-Finite-G.md) | instance | 256–258 | — | — | ⬜ | *not described yet* |
| 9 | [`equivProd_symm_mk_one`](09-equivProd_symm_mk_one.md) | lemma | 261–262 | — | — | ⬜ | *not described yet* |
| 10 | [`finMean_ite`](10-finMean_ite.md) | lemma | 265–277 | — | — | ⬜ | *not described yet* |
| 11 | [`IsIrreducibleChar.extend_semidirect`](11-IsIrreducibleChar.extend_semidirect.md) | lemma | 280–360 | — | — | ⬜ | *not described yet* |
| 12 | [`IsRootChoice.apply_emb_eq_one`](12-IsRootChoice.apply_emb_eq_one.md) | lemma | 363–365 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `IsRootChoice.rangeInKer`, `IsRootChoice.conjRoot`](13-IsRootChoice.rangeInKer-and-1-more.md) | definitions | 368–378 | — | — | ⬜ | *not described yet* |
| 14 | [`IsRootChoice.card_preimage_eq`](14-IsRootChoice.card_preimage_eq.md) | lemma | 381–386 | — | — | ⬜ | *not described yet* |
| 15 | [`IsRootChoice.bijective_conjRoot`](15-IsRootChoice.bijective_conjRoot.md) | lemma | 389–412 | — | — | ⬜ | *not described yet* |
| 16 | [`IsRootChoice.exists_conj_eq_of_map_eq`](16-IsRootChoice.exists_conj_eq_of_map_eq.md) | lemma | 415–420 | — | — | ⬜ | *not described yet* |
| 17 | [`IsRootChoice.index_mul_finMean_eq_classInner`](17-IsRootChoice.index_mul_finMean_eq_classInner.md) | lemma | 423–444 | — | — | ⬜ | *not described yet* |
| 18 | [`IsRootChoice.restrict_subgroup`](18-IsRootChoice.restrict_subgroup.md) | lemma | 447–459 | — | — | ⬜ | *not described yet* |
| 19 | [`IsRootChoice.descendsOnCoset_comp`](19-IsRootChoice.descendsOnCoset_comp.md) | lemma | 462–486 | — | — | ⬜ | *not described yet* |
| 20 | [`IsRootChoice.conjCount_root`](20-IsRootChoice.conjCount_root.md) | lemma | 489–503 | — | — | ⬜ | *not described yet* |
| 21 | [`DescendsOnCoset.induce`](21-DescendsOnCoset.induce.md) | lemma | 506–574 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Hilbert90/TameActions.lean`](../../../GaloisRep/Hilbert90/TameActions.lean/README.md) · [`src/Lib/LocalGL/Green/HallAlgebra.lean`](../../Green/HallAlgebra.lean/README.md)

**Used by files:** [`src/Lib/LocalGL/Shintani/CosetDescent.lean`](../CosetDescent.lean/README.md)
<!-- /frag:index -->
