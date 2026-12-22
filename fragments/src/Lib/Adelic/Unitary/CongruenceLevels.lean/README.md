<!-- frag:readme file src/Lib/Adelic/Unitary/CongruenceLevels.lean -->
# `src/Lib/Adelic/Unitary/CongruenceLevels.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 634 · **Fragments:** 43 · **Reviewed:** 0/43 · **Source:** [CongruenceLevels.lean](../../../../../../src/Lib/Adelic/Unitary/CongruenceLevels.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_congruenceGL_subset`](02-New.exists_congruenceGL_subset.md) | lemma | 52–73 | — | — | ⬜ | *not described yet* |
| 3 | [`GL_map_surjective`](03-GL_map_surjective.md) | lemma | 76–102 | — | — | ⬜ | *not described yet* |
| 4 | [`reduceGL`](04-reduceGL.md) | def | 105–107 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `reduceGL_surjective`, `isUnit_algebraMap_finAdele`](05-reduceGL_surjective-and-1-more.md) | theorems | 110–118 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_span_iff_valuation_le`](06-mem_span_iff_valuation_le.md) | lemma | 121–134 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `stdLevel.map_apply`, `stdLevel.map_eq_one`](07-stdLevel.map_apply-and-1-more.md) | theorems | 137–152 | — | — | ⬜ | *not described yet* |
| 8 | [`principalLevel`](08-principalLevel.md) | def | 155–166 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `mem_principalLevel`, `map_eq_one_of_mem_principalLevel`](09-mem_principalLevel-and-1-more.md) | theorems | 169–185 | — | — | ⬜ | *not described yet* |
| 10 | [`Variety.isOpen_congruenceGL_span`](10-Variety.isOpen_congruenceGL_span.md) | lemma | 188–198 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `isOpen_principalLevel`, `principalLevel_le_stdLevel`](11-isOpen_principalLevel-and-1-more.md) | theorems | 201–206 | — | — | ⬜ | *not described yet* |
| 12 | [`instance [Fact (a ≠ 0)] : IsLevel (principalLevel n a)`](12-instance-Fact-a-0-IsLevel-principalLevel-n-a.md) | instance | 209–211 | — | — | ⬜ | *not described yet* |
| 13 | [`principalLevel_le_of_dvd`](13-principalLevel_le_of_dvd.md) | lemma | 214–218 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_principalLevel_subset`](14-exists_principalLevel_subset.md) | lemma | 221–230 | — | — | ⬜ | *not described yet* |
| 15 | [`instance : NonarchimedeanGroup (Gf E n)`](15-instance-NonarchimedeanGroup-Gf-E-n.md) | instance | 233–236 | — | — | ⬜ | *not described yet* |
| 16 | [`stdLevel.reduceAt_eq_of_atPlace`](16-stdLevel.reduceAt_eq_of_atPlace.md) | lemma | 239–249 | — | — | ⬜ | *not described yet* |
| 17 | [`stdLevel.reduceAt_eq_one_of_atPlace`](17-stdLevel.reduceAt_eq_one_of_atPlace.md) | lemma | 252–257 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `IsConjApart`, `stdLevel.reduceFamily`, `levelOf`](18-IsConjApart-and-2-more.md) | definitions | 260–289 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `levelOf_le_stdLevel`, `mem_levelOf`](19-levelOf_le_stdLevel-and-1-more.md) | theorems | 292–299 | — | — | ⬜ | *not described yet* |
| 20 | [`levelOf.reduction`](20-levelOf.reduction.md) | def | 302–307 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `inf_trivialOn_le_levelOf`, `principalLevel_le_levelOf`](21-inf_trivialOn_le_levelOf-and-1-more.md) | theorems | 310–322 | — | — | ⬜ | *not described yet* |
| 22 | [`isOpen_levelOf`](22-isOpen_levelOf.md) | lemma | 325–334 | — | — | ⬜ | *not described yet* |
| 23 | [`instIsLevelLevelOf`](23-instIsLevelLevelOf.md) | instance | 337–341 | — | — | ⬜ | *not described yet* |
| 24 | [`relIndex_ne_zero_of_isLevel`](24-relIndex_ne_zero_of_isLevel.md) | lemma | 344–349 | — | — | ⬜ | *not described yet* |
| 25 | [`reduceFamily_ofSplitPlace`](25-reduceFamily_ofSplitPlace.md) | lemma | 352–363 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_reduceFamily_eq`](26-exists_reduceFamily_eq.md) | lemma | 366–385 | — | — | ⬜ | *not described yet* |
| 27 | [`relIndex_levelOf`](27-relIndex_levelOf.md) | lemma | 388–397 | — | — | ⬜ | *not described yet* |
| 28 | [`char_eventually_eq_one`](28-char_eventually_eq_one.md) | lemma | 400–427 | — | — | ⬜ | *not described yet* |
| 29 | [`card_GL_le`](29-card_GL_le.md) | lemma | 430–434 | — | — | ⬜ | *not described yet* |
| 30 | [`dvd_iff_reduceAt_eq_zero`](30-dvd_iff_reduceAt_eq_zero.md) | lemma | 437–453 | — | — | ⬜ | *not described yet* |
| 31 | [`mem_prod_finPlace_iff`](31-mem_prod_finPlace_iff.md) | lemma | 456–462 | — | — | ⬜ | *not described yet* |
| 32 | [`dvd_iff_Ô`](32-dvd_iff_O.md) | lemma | 465–472 | — | — | ⬜ | *not described yet* |
| 33 | [`bijective_quot_Ô`](33-bijective_quot_O.md) | lemma | 475–483 | — | — | ⬜ | *not described yet* |
| 34 | [`map_under_Ô`](34-map_under_O.md) | lemma | 486–494 | — | — | ⬜ | *not described yet* |
| 35 | [`card_Ô_quot_span`](35-card_O-_quot_span.md) | lemma | 497–503 | — | — | ⬜ | *not described yet* |
| 36 | [`principalLevel_subgroupOf_stdLevel_eq_ker`](36-principalLevel_subgroupOf_stdLevel_eq_ker.md) | lemma | 506–515 | — | — | ⬜ | *not described yet* |
| 37 | [`relIndex_principalLevel_le`](37-relIndex_principalLevel_le.md) | lemma | 518–530 | — | — | ⬜ | *not described yet* |
| 38 | [`levelSpace_levelOf_apply`](38-levelSpace_levelOf_apply.md) | lemma | 533–556 | — | — | ⬜ | *not described yet* |
| 39 | [`liftResidue`](39-liftResidue.md) | def | 559–564 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `liftResidue_mem_supportedOn`, `reduceFamily_liftResidue`](40-liftResidue_mem_supportedOn-and-1-more.md) | theorems | 567–573 | — | — | ⬜ | *not described yet* |
| 41 | [`apply_liftResidue_eq`](41-apply_liftResidue_eq.md) | lemma | 576–584 | — | — | ⬜ | *not described yet* |
| 42 | [`map_liftResidue_mem_levelSpace`](42-map_liftResidue_mem_levelSpace.md) | lemma | 587–608 | — | — | ⬜ | *not described yet* |
| 43 | [`levelRep`](43-levelRep.md) | def | 611–634 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/ComponentsAndBlockSums.lean`](../ComponentsAndBlockSums.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Adeles/LocalFactors.lean`](../../Adeles/LocalFactors.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../../Weil/Unramified/HeckeGL.lean/README.md)
<!-- /frag:index -->
