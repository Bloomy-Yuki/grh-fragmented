<!-- frag:readme file src/Lib/Adelic/Unitary/ComponentsAndBlockSums.lean -->
# `src/Lib/Adelic/Unitary/ComponentsAndBlockSums.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 651 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [ComponentsAndBlockSums.lean](../../../../../../src/Lib/Adelic/Unitary/ComponentsAndBlockSums.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `map_evalAt_cutGL`, `mem_intGL_Ô`, `isOpen_localIntGL`, `isCompact_localIntGL`](02-map_evalAt_cutGL-and-3-more.md) | theorems | 57–79 | — | — | ⬜ | *not described yet* |
| 3 | [`_root_.Set.conjClosure`](03-_root_.Set.conjClosure.md) | abbrev | 82–85 | — | — | ⬜ | *not described yet* |
| 4 | [`_root_.Set.Finite.conjClosure`](04-_root_.Set.Finite.conjClosure.md) | lemma | 88–88 | — | — | ⬜ | *not described yet* |
| 5 | [`_root_.Set.IsConjDisjoint`](05-_root_.Set.IsConjDisjoint.md) | abbrev | 91–93 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `Gf.continuous_atPlace`, `Gf.ext`, `Gf.atPlace_star`](06-Gf.continuous_atPlace-and-2-more.md) | theorems | 96–119 | — | — | ⬜ | *not described yet* |
| 7 | [`Gf.eventually_atPlace_mem_localIntGL`](07-Gf.eventually_atPlace_mem_localIntGL.md) | lemma | 122–131 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `mem_stdLevel_iff`, `Gf.atPlace_star_mem_iff`, `Gf.mem_supportedOn`, `Gf.mem_trivialOn`, `Gf.atPlace_star_eq_one_iff`, `Gf.supportedOn_mono`, `Gf.atPlace_eq_one_or`, `Gf.supportedOn_compl`, `Gf.commute_supportedOn_trivialOn`](08-mem_stdLevel_iff-and-8-more.md) | theorems | 134–187 | — | — | ⬜ | *not described yet* |
| 9 | [`Gf.eq_of_supportedOn`](09-Gf.eq_of_supportedOn.md) | lemma | 190–200 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `Gf.mem_stdLevel_iff_of_supportedOn`, `star_idem_conjClosure`](10-Gf.mem_stdLevel_iff_of_supportedOn-and-1-more.md) | theorems | 203–214 | — | — | ⬜ | *not described yet* |
| 11 | [`Gf.componentOn`](11-Gf.componentOn.md) | def | 217–220 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `Gf.atPlace_componentOn`, `Gf.componentOn_mem_supportedOn`, `Gf.componentOn_mem_stdLevel`](12-Gf.atPlace_componentOn-and-2-more.md) | theorems | 223–234 | — | — | ⬜ | *not described yet* |
| 13 | [`Gf.exists_supportedOn_mul_trivialOn`](13-Gf.exists_supportedOn_mul_trivialOn.md) | lemma | 237–246 | — | — | ⬜ | *not described yet* |
| 14 | [`Gf.mem_of_stdLevel_le_of_supportedOn_le`](14-Gf.mem_of_stdLevel_le_of_supportedOn_le.md) | lemma | 249–272 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `atPlace_ofSplitPlace_of_ne`, `ofSplitPlace_mem_supportedOn`, `range_ofSplitPlace`, `ofSplitPlace_mem_stdLevel`](15-atPlace_ofSplitPlace_of_ne-and-3-more.md) | theorems | 275–309 | — | — | ⬜ | *not described yet* |
| 16 | [`continuous_ofSplitPlace`](16-continuous_ofSplitPlace.md) | lemma | 312–323 | — | — | ⬜ | *not described yet* |
| 17 | [`ofSplitPlaces`](17-ofSplitPlaces.md) | def | 326–334 | — | — | ⬜ | *not described yet* |
| 18 | [`atPlace_ofSplitPlaces`](18-atPlace_ofSplitPlaces.md) | lemma | 337–355 | — | — | ⬜ | *not described yet* |
| 19 | [`ofSplitPlaces_mem_supportedOn`](19-ofSplitPlaces_mem_supportedOn.md) | lemma | 358–365 | — | — | ⬜ | *not described yet* |
| 20 | [`ofSplitPlaces_mem_stdLevel`](20-ofSplitPlaces_mem_stdLevel.md) | lemma | 368–378 | — | — | ⬜ | *not described yet* |
| 21 | [`blockGL`](21-blockGL.md) | def | 381–411 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `signMatrix_sum`, `signMatrix_neg`](22-signMatrix_sum-and-1-more.md) | theorems | 414–422 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `reindexGL`, `U.sum`, `U.blockSumOne`, `U.reindex`, `U.block`](23-reindexGL-and-4-more.md) | definitions | 425–462 | — | — | ⬜ | *not described yet* |
| 24 | [`U.block_val`](24-U.block_val.md) | lemma | 465–472 | — | — | ⬜ | *not described yet* |
| 25 | [`G.sum`](25-G.sum.md) | def | 475–487 | — | — | ⬜ | *not described yet* |
| 26 | [`G.adeleMatrix_sum`](26-G.adeleMatrix_sum.md) | lemma | 490–494 | — | — | ⬜ | *not described yet* |
| 27 | [`G.neg`](27-G.neg.md) | def | 497–500 | — | — | ⬜ | *not described yet* |
| 28 | [`stdForm_sum`](28-stdForm_sum.md) | lemma | 503–509 | — | — | ⬜ | *not described yet* |
| 29 | [`gram_mkAdelicGL`](29-gram_mkAdelicGL.md) | lemma | 512–528 | — | — | ⬜ | *not described yet* |
| 30 | [`G.adeleMatrix_neg`](30-G.adeleMatrix_neg.md) | lemma | 531–537 | — | — | ⬜ | *not described yet* |
| 31 | [`G.reindex`](31-G.reindex.md) | def | 540–543 | — | — | ⬜ | *not described yet* |
| 32 | [`G.adeleMatrix_reindex`](32-G.adeleMatrix_reindex.md) | lemma | 546–550 | — | — | ⬜ | *not described yet* |
| 33 | [`Weil.normNegOne`](33-Weil.normNegOne.md) | def | 553–566 | — | — | ⬜ | *not described yet* |
| 34 | [`star_normNegOne_mul_self`](34-star_normNegOne_mul_self.md) | lemma | 569–575 | — | — | ⬜ | *not described yet* |
| 35 | [`normNegOneIdele`](35-normNegOneIdele.md) | def | 578–583 | — | — | ⬜ | *not described yet* |
| 36 | [`signedSpace`](36-signedSpace.md) | def | 586–595 | — | — | ⬜ | *not described yet* |
| 37 | [Short definitions: `sum`, `reindex`](37-sum-and-1-more.md) | definitions | 598–620 | — | — | ⬜ | *not described yet* |
| 38 | [`neg`](38-neg.md) | def | 623–633 | — | — | ⬜ | *not described yet* |
| 39 | [`move`](39-move.md) | def | 636–651 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Witt/WittTheorem.lean`](../../Witt/WittTheorem.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Unitary/CongruenceLevels.lean`](../CongruenceLevels.lean/README.md) · [`src/Lib/General/LinearAlgebra/PartnerAlgebra.lean`](../../../General/LinearAlgebra/PartnerAlgebra.lean/README.md) · [`src/Lib/LocalGL/Iwahori/QuadraticRelation.lean`](../../../LocalGL/Iwahori/QuadraticRelation.lean/README.md) · [`src/Lib/LocalGL/Shintani/CosetDescent.lean`](../../../LocalGL/Shintani/CosetDescent.lean/README.md)
<!-- /frag:index -->
