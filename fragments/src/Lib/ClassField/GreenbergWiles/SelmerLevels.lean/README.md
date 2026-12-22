<!-- frag:readme file src/Lib/ClassField/GreenbergWiles/SelmerLevels.lean -->
# `src/Lib/ClassField/GreenbergWiles/SelmerLevels.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 694 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [SelmerLevels.lean](../../../../../../src/Lib/ClassField/GreenbergWiles/SelmerLevels.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`IsTameGeneratorFor`](02-IsTameGeneratorFor.md) | def | 57–70 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_isTameGeneratorFor`](03-exists_isTameGeneratorFor.md) | lemma | 73–94 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `PlaceAboveLevel`, `instance : MulAction G (PlaceAboveLevel N)`](04-PlaceAboveLevel-and-1-more.md) | definitions | 97–108 | — | — | ⬜ | *not described yet* |
| 5 | [`instance (Q : Subgroup G) [Q.Normal] : MulAction (G ⧸ Q) (M…`](05-instance-Q-Subgroup-G-Q.Normal-MulAction-G-Q-M.md) | instance | 111–121 | — | — | ⬜ | *not described yet* |
| 6 | [`DiscreteModule.Z1.eq_zero_on_decompGroup`](06-DiscreteModule.Z1.eq_zero_on_decompGroup.md) | lemma | 124–134 | — | — | ⬜ | *not described yet* |
| 7 | [`selmerZ1`](07-selmerZ1.md) | def | 137–156 | — | — | ⬜ | *not described yet* |
| 8 | [`finite_cocycles_unramified_outside`](08-finite_cocycles_unramified_outside.md) | theorem | 159–226 | — | — | ⬜ | *not described yet* |
| 9 | [`selmerZ1.finite_unramified_cocycles`](09-selmerZ1.finite_unramified_cocycles.md) | lemma | 229–240 | — | — | ⬜ | *not described yet* |
| 10 | [`sUnits`](10-sUnits.md) | def | 243–250 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_sUnits_iff`](11-mem_sUnits_iff.md) | lemma | 253–256 | — | — | ⬜ | *not described yet* |
| 12 | [`fixedSUnits`](12-fixedSUnits.md) | abbrev | 259–260 | — | — | ⬜ | *not described yet* |
| 13 | [`fixedSUnitsRep`](13-fixedSUnitsRep.md) | abbrev | 263–272 | — | — | ⬜ | *not described yet* |
| 14 | [`SplitPlaces`](14-SplitPlaces.md) | structure | 275–311 | — | — | ⬜ | *not described yet* |
| 15 | [`ofBase_mem_sUnits`](15-ofBase_mem_sUnits.md) | lemma | 314–334 | — | — | ⬜ | *not described yet* |
| 16 | [`SplitPlaces.FrobeniiDetectRoots`](16-SplitPlaces.FrobeniiDetectRoots.md) | abbrev | 337–342 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_sUnits_of_nsmul_mem`](17-mem_sUnits_of_nsmul_mem.md) | lemma | 345–349 | — | — | ⬜ | *not described yet* |
| 18 | [`SplitPlaces.decompGroup_le`](18-SplitPlaces.decompGroup_le.md) | lemma | 352–361 | — | — | ⬜ | *not described yet* |
| 19 | [`SplitPlaces.liftToSubgroup`](19-SplitPlaces.liftToSubgroup.md) | def | 364–421 | — | — | ⬜ | *not described yet* |
| 20 | [`SplitPlaces.mem_and_conj_mem`](20-SplitPlaces.mem_and_conj_mem.md) | lemma | 424–440 | — | — | ⬜ | *not described yet* |
| 21 | [`finrank_prod_int_le_of_surjective`](21-finrank_prod_int_le_of_surjective.md) | lemma | 443–472 | — | — | ⬜ | *not described yet* |
| 22 | [`linearIndependent_sUnit_log`](22-linearIndependent_sUnit_log.md) | lemma | 475–523 | — | — | ⬜ | *not described yet* |
| 23 | [`PlaceAboveLevel.bijective_orbits`](23-PlaceAboveLevel.bijective_orbits.md) | lemma | 526–580 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_surjective_sUnit_to_fixedSUnits`](24-exists_surjective_sUnit_to_fixedSUnits.md) | lemma | 583–602 | — | — | ⬜ | *not described yet* |
| 25 | [`ordRat_inv_smul`](25-ordRat_inv_smul.md) | lemma | 605–612 | — | — | ⬜ | *not described yet* |
| 26 | [`IsLargeLevel.dirichlet_fixedSUnits`](26-IsLargeLevel.dirichlet_fixedSUnits.md) | lemma | 615–694 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/ExistenceTheorem.lean`](../../Global/ExistenceTheorem.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GreenbergWiles/SplitPrimeReciprocity.lean`](../SplitPrimeReciprocity.lean/README.md) · [`src/Lib/Cyclotomic/Kolyvagin/DerivativeCocycles.lean`](../../../Cyclotomic/Kolyvagin/DerivativeCocycles.lean/README.md) · [`src/New/Congruences/Selmer/SelmerData.lean`](../../../../New/Congruences/Selmer/SelmerData.lean/README.md)
<!-- /frag:index -->
