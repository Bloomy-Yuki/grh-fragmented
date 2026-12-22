<!-- frag:readme file src/New/Congruences/FirstOrder/TraceRelations.lean -->
# `src/New/Congruences/FirstOrder/TraceRelations.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1033 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [TraceRelations.lean](../../../../../../src/New/Congruences/FirstOrder/TraceRelations.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`oddClassBound`](02-oddClassBound.md) | def | 73–78 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `oddClassBound_ne_zero`, `oddClassBound_le`, `eventually_length_shaOdd_le`](03-oddClassBound_ne_zero-and-2-more.md) | theorems | 81–100 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `localDefectBound`, `denominatorError`](04-localDefectBound-and-1-more.md) | definitions | 103–117 | — | — | ⬜ | *not described yet* |
| 5 | [`denominatorError_eq_natCast`](05-denominatorError_eq_natCast.md) | lemma | 120–128 | — | — | ⬜ | *not described yet* |
| 6 | [`denominatorError_ne_top`](06-denominatorError_ne_top.md) | lemma | 131–132 | — | — | ⬜ | *not described yet* |
| 7 | [`clearingBound`](07-clearingBound.md) | def | 135–141 | — | — | ⬜ | *not described yet* |
| 8 | [`add_denominatorError_le_mul_clearingBound`](08-add_denominatorError_le_mul_clearingBound.md) | lemma | 144–168 | — | — | ⬜ | *not described yet* |
| 9 | [`mul_padicValNat_add_le_add_denominatorError`](09-mul_padicValNat_add_le_add_denominatorError.md) | lemma | 171–212 | — | — | ⬜ | *not described yet* |
| 10 | [`ribetCocycles.apply_eq_zero`](10-ribetCocycles.apply_eq_zero.md) | lemma | 215–224 | — | — | ⬜ | *not described yet* |
| 11 | [`ribetCocycles.mem_selmerModule`](11-ribetCocycles.mem_selmerModule.md) | lemma | 227–260 | — | — | ⬜ | *not described yet* |
| 12 | [`isTraceIdeal_withConjInv`](12-isTraceIdeal_withConjInv.md) | lemma | 263–343 | — | — | ⬜ | *not described yet* |
| 13 | [`restrictToCoeffRing`](13-restrictToCoeffRing.md) | abbrev | 346–349 | — | — | ⬜ | *not described yet* |
| 14 | [`IsTraceIdeal.of_isLatticeIn`](14-IsTraceIdeal.of_isLatticeIn.md) | lemma | 352–389 | — | — | ⬜ | *not described yet* |
| 15 | [`summandRep_some_apply`](15-summandRep_some_apply.md) | lemma | 392–397 | — | — | ⬜ | *not described yet* |
| 16 | [`summandCoordIndexEquiv`](16-summandCoordIndexEquiv.md) | def | 400–406 | — | — | ⬜ | *not described yet* |
| 17 | [`blockDiagonal'_summandRep`](17-blockDiagonal-_summandRep.md) | lemma | 409–423 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_blockDiagonal_lattice`](18-exists_blockDiagonal_lattice.md) | lemma | 426–486 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_blockDiagonal_lattices`](19-exists_blockDiagonal_lattices.md) | lemma | 489–518 | — | — | ⬜ | *not described yet* |
| 20 | [`IsTwistedLattice.twistRep_apply_eq_of_eq_one`](20-IsTwistedLattice.twistRep_apply_eq_of_eq_one.md) | lemma | 521–532 | — | — | ⬜ | *not described yet* |
| 21 | [`IsTwistedLattice.twistRep_eq_one_of_mem_inertiaAbove`](21-IsTwistedLattice.twistRep_eq_one_of_mem_inertiaAbove.md) | lemma | 535–553 | — | — | ⬜ | *not described yet* |
| 22 | [`length_ribetCocyclesVanishingOn_le`](22-length_ribetCocyclesVanishingOn_le.md) | lemma | 556–593 | — | — | ⬜ | *not described yet* |
| 23 | [`hasTriangleCost_of_isCharacterCocycle`](23-hasTriangleCost_of_isCharacterCocycle.md) | lemma | 596–662 | — | — | ⬜ | *not described yet* |
| 24 | [`isTameType_of_mem_placesAboveM`](24-isTameType_of_mem_placesAboveM.md) | lemma | 665–701 | — | — | ⬜ | *not described yet* |
| 25 | [`crystallineColength_le_sum_dualDefect`](25-crystallineColength_le_sum_dualDefect.md) | lemma | 704–725 | — | — | ⬜ | *not described yet* |
| 26 | [`hasJumps_localLattice_summandRep`](26-hasJumps_localLattice_summandRep.md) | lemma | 728–752 | — | — | ⬜ | *not described yet* |
| 27 | [`sum_index_mul_defectBound_le`](27-sum_index_mul_defectBound_le.md) | lemma | 755–800 | — | — | ⬜ | *not described yet* |
| 28 | [`eventually_exists_inClass_sum_dualDefect_le`](28-eventually_exists_inClass_sum_dualDefect_le.md) | lemma | 803–904 | — | — | ⬜ | *not described yet* |
| 29 | [`pow_chosenGroupOrder_eq_one_of_mem_inertiaAbove`](29-pow_chosenGroupOrder_eq_one_of_mem_inertiaAbove.md) | lemma | 907–939 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_tame_relations`](30-exists_tame_relations.md) | lemma | 942–1033 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cyclotomic/OddSha.lean`](../../../../Lib/Cyclotomic/OddSha.lean/README.md) · [`src/New/Congruences/FirstOrder/TateTwistCocycles.lean`](../TateTwistCocycles.lean/README.md) · [`src/New/Congruences/GaloisRepresentations/RowsAndColumnsFromLabels.lean`](../../GaloisRepresentations/RowsAndColumnsFromLabels.lean/README.md) · [`src/New/Congruences/LocalLoss/CrystallineDefect.lean`](../../LocalLoss/CrystallineDefect.lean/README.md) · [`src/New/Congruences/LocalLoss/LocalLattices.lean`](../../LocalLoss/LocalLattices.lean/README.md) · [`src/New/Congruences/LocalLoss/TateDualBound.lean`](../../LocalLoss/TateDualBound.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/RibetElement.lean`](../RibetElement.lean/README.md)
<!-- /frag:index -->
