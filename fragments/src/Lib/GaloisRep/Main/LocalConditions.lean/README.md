<!-- frag:readme file src/Lib/GaloisRep/Main/LocalConditions.lean -->
# `src/Lib/GaloisRep/Main/LocalConditions.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 571 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [LocalConditions.lean](../../../../../../src/Lib/GaloisRep/Main/LocalConditions.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `_root_.New.GalRep`, `PadicPlaceEmbedding`, `decompRep`, `IsGoodAt`, `IsFiniteTypeAt`, `PolyKillsAt`](02-_root_.New.GalRep-and-5-more.md) | definitions | 61–120 | — | — | ⬜ | *not described yet* |
| 3 | [`JumpsRelAt`](03-JumpsRelAt.md) | def | 123–139 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `HasJumpsAt`, `OccursIn`](04-HasJumpsAt-and-1-more.md) | definitions | 142–148 | — | — | ⬜ | *not described yet* |
| 5 | [`IsSphericalAbove`](05-IsSphericalAbove.md) | def | 151–164 | — | — | ⬜ | *not described yet* |
| 6 | [`isFrob_iff`](06-isFrob_iff.md) | lemma | 167–207 | — | — | ⬜ | *not described yet* |
| 7 | [`isWeilPair_zero_iff`](07-isWeilPair_zero_iff.md) | lemma | 210–216 | — | — | ⬜ | *not described yet* |
| 8 | [`cyclotomicGp_eq_cyclotomicChar`](08-cyclotomicGp_eq_cyclotomicChar.md) | lemma | 219–229 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `Matrix.eq_zero_of_mulVec_eq_zero_of_mul_eq_one`, `apply_mem_decompGroup_iff`](09-Matrix.eq_zero_of_mulVec_eq_zero_of_mul_eq_one-and-1-more.md) | theorems | 232–270 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_inertiaGroup_comap_of_apply_mem_inertiaGroup`](10-mem_inertiaGroup_comap_of_apply_mem_inertiaGroup.md) | lemma | 273–287 | — | — | ⬜ | *not described yet* |
| 11 | [`decompComap`](11-decompComap.md) | def | 290–294 | — | — | ⬜ | *not described yet* |
| 12 | [`PadicPlaceEmbedding.inducesPlace_comp`](12-PadicPlaceEmbedding.inducesPlace_comp.md) | lemma | 297–317 | — | — | ⬜ | *not described yet* |
| 13 | [`PadicPlaceEmbedding.isOpenEmbedding_comp`](13-PadicPlaceEmbedding.isOpenEmbedding_comp.md) | lemma | 320–326 | — | — | ⬜ | *not described yet* |
| 14 | [`PadicPlaceEmbedding.comap`](14-PadicPlaceEmbedding.comap.md) | abbrev | 329–337 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `PadicPlaceEmbedding.map_nearOne_comap`, `toLin'_decompRep_comp_of_mem`](15-PadicPlaceEmbedding.map_nearOne_comap-and-1-more.md) | theorems | 340–358 | — | — | ⬜ | *not described yet* |
| 16 | [`PadicPlaceEmbedding.eventually_toLin'_decompRep`](16-PadicPlaceEmbedding.eventually_toLin-_decompRep.md) | lemma | 361–371 | — | — | ⬜ | *not described yet* |
| 17 | [`PadicPlaceEmbedding.isPotentiallyCrystalline_decompRep_of_comap`](17-PadicPlaceEmbedding.isPotentiallyCrystalline_decompRep_of_co.md) | lemma | 374–391 | — | — | ⬜ | *not described yet* |
| 18 | [`PadicPlaceEmbedding.isKilledBy_decompRep_of_comap`](18-PadicPlaceEmbedding.isKilledBy_decompRep_of_comap.md) | lemma | 394–424 | — | — | ⬜ | *not described yet* |
| 19 | [`PadicPlaceEmbedding.jump_decompRep_comap`](19-PadicPlaceEmbedding.jump_decompRep_comap.md) | lemma | 427–452 | — | — | ⬜ | *not described yet* |
| 20 | [`valuation_comap_eq_one`](20-valuation_comap_eq_one.md) | lemma | 455–459 | — | — | ⬜ | *not described yet* |
| 21 | [`isFiniteTypeAt_of_retract`](21-isFiniteTypeAt_of_retract.md) | lemma | 462–484 | — | — | ⬜ | *not described yet* |
| 22 | [`jumpsRelAt_of_retract`](22-jumpsRelAt_of_retract.md) | lemma | 487–509 | — | — | ⬜ | *not described yet* |
| 23 | [`polyKillsAt_of_retract`](23-polyKillsAt_of_retract.md) | lemma | 512–535 | — | — | ⬜ | *not described yet* |
| 24 | [`New.GaloisRep.local_clauses_of_retract`](24-New.GaloisRep.local_clauses_of_retract.md) | lemma | 538–571 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Main/Defs.lean`](../Defs.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/HodgeTateJumps.lean`](../../../PadicHodge/Crystalline/HodgeTateJumps.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/Regularity.lean`](../../../PadicHodge/Crystalline/Regularity.lean/README.md)

**Used by files:** [`src/Lib/PadicComparison/HodgeTate/PeriodMap.lean`](../../../PadicComparison/HodgeTate/PeriodMap.lean/README.md) · [`src/Lib/PadicHodge/Characters.lean`](../../../PadicHodge/Characters.lean/README.md) · [`src/Lib/PadicHodge/Limit/TraceLimit.lean`](../../../PadicHodge/Limit/TraceLimit.lean/README.md) · [`src/New/Congruences/LocalLoss/Basic.lean`](../../../../New/Congruences/LocalLoss/Basic.lean/README.md)
<!-- /frag:index -->
