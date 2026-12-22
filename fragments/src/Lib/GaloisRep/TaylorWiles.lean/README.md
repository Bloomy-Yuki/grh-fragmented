<!-- frag:readme file src/Lib/GaloisRep/TaylorWiles.lean -->
# `src/Lib/GaloisRep/TaylorWiles.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 906 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [TaylorWiles.lean](../../../../../src/Lib/GaloisRep/TaylorWiles.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–73 | — | — | ⬜ | *not described yet* |
| 2 | [`TaylorWilesPlaces`](02-TaylorWilesPlaces.md) | structure | 76–86 | — | — | ⬜ | *not described yet* |
| 3 | [`TaylorWilesPlaces.place`](03-TaylorWilesPlaces.place.md) | abbrev | 89–95 | — | — | ⬜ | *not described yet* |
| 4 | [`BaseLevel`](04-BaseLevel.md) | structure | 98–123 | — | — | ⬜ | *not described yet* |
| 5 | [`ellIntegralForms`](05-ellIntegralForms.md) | def | 126–145 | — | — | ⬜ | *not described yet* |
| 6 | [`localGroupAlgebra_le_endPreserving`](06-localGroupAlgebra_le_endPreserving.md) | lemma | 148–167 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `repOff`, `formsOfLevel`, `Eigensystem`](07-repOff-and-2-more.md) | definitions | 170–185 | — | — | ⬜ | *not described yet* |
| 8 | [`IsOffLevel`](08-IsOffLevel.md) | def | 188–199 | — | — | ⬜ | *not described yet* |
| 9 | [`repOff_eq_of_mem_trivialOn`](09-repOff_eq_of_mem_trivialOn.md) | lemma | 202–209 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `FormEnd`, `integralEnd`](10-FormEnd-and-1-more.md) | definitions | 212–223 | — | — | ⬜ | *not described yet* |
| 11 | [`formsOfLevel_base_le`](11-formsOfLevel_base_le.md) | lemma | 226–237 | — | — | ⬜ | *not described yet* |
| 12 | [`instance : FiniteDimensional ℂ (D.formsOfLevel L)`](12-instance-FiniteDimensional-C-D.formsOfLevel-L.md) | instance | 240–295 | — | — | ⬜ | *not described yet* |
| 13 | [`instance : Fintype (D.Eigensystem L)`](13-instance-Fintype-D.Eigensystem-L.md) | instance | 298–310 | — | — | ⬜ | *not described yet* |
| 14 | [`_root_.New.Patching.Isotypic.eventually_le_eigenformsAt_of_fg`](14-_root_.New.Patching.Isotypic.eventually_le_eigenformsAt_of_f.md) | lemma | 313–330 | — | — | ⬜ | *not described yet* |
| 15 | [`eventually_isOffLevel`](15-eventually_isOffLevel.md) | lemma | 333–346 | — | — | ⬜ | *not described yet* |
| 16 | [`formsOfLevel_le_levelSpace`](16-formsOfLevel_le_levelSpace.md) | lemma | 349–368 | — | — | ⬜ | *not described yet* |
| 17 | [`diagOp`](17-diagOp.md) | def | 371–379 | — | — | ⬜ | *not described yet* |
| 18 | [`diagOp_apply`](18-diagOp_apply.md) | lemma | 382–396 | — | — | ⬜ | *not described yet* |
| 19 | [`formsOfLevel_le_of_eigensystem`](19-formsOfLevel_le_of_eigensystem.md) | lemma | 399–445 | — | — | ⬜ | *not described yet* |
| 20 | [`formEnd_ext`](20-formEnd_ext.md) | lemma | 448–462 | — | — | ⬜ | *not described yet* |
| 21 | [`systemAction`](21-systemAction.md) | def | 465–483 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `heckeAlgebra`, `heckeAction`](22-heckeAlgebra-and-1-more.md) | definitions | 486–500 | — | — | ⬜ | *not described yet* |
| 23 | [`isClosed_heckeAlgebra`](23-isClosed_heckeAlgebra.md) | lemma | 503–524 | — | — | ⬜ | *not described yet* |
| 24 | [`reindexResidueGL`](24-reindexResidueGL.md) | abbrev | 527–553 | — | — | ⬜ | *not described yet* |
| 25 | [`localOperators`](25-localOperators.md) | def | 556–568 | — | — | ⬜ | *not described yet* |
| 26 | [`residueRep`](26-residueRep.md) | def | 571–592 | — | — | ⬜ | *not described yet* |
| 27 | [`residueRep_apply_coe`](27-residueRep_apply_coe.md) | lemma | 595–601 | — | — | ⬜ | *not described yet* |
| 28 | [`mem_formsOfLevel_empty_iff_residueRep_fixed`](28-mem_formsOfLevel_empty_iff_residueRep_fixed.md) | lemma | 604–623 | — | — | ⬜ | *not described yet* |
| 29 | [`localOperators.commute_heckeAction`](29-localOperators.commute_heckeAction.md) | lemma | 626–635 | — | — | ⬜ | *not described yet* |
| 30 | [`residueRep_mulSingle`](30-residueRep_mulSingle.md) | lemma | 638–669 | — | — | ⬜ | *not described yet* |
| 31 | [`residueRep_mem_localOperators`](31-residueRep_mem_localOperators.md) | lemma | 672–680 | — | — | ⬜ | *not described yet* |
| 32 | [`reindexGL_atPlace_mem_proIwahori_of_mem_levelOf`](32-reindexGL_atPlace_mem_proIwahori_of_mem_levelOf.md) | lemma | 683–698 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_localOperators_aeval_hecke`](33-exists_localOperators_aeval_hecke.md) | lemma | 701–770 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_orbit_weight`](34-exists_orbit_weight.md) | lemma | 773–826 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_higman_operator`](35-exists_higman_operator.md) | lemma | 829–906 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/LocalGlobal/LocalFormTypes.lean`](../LocalGlobal/LocalFormTypes.lean/README.md) · [`src/Lib/GaloisRep/Main/AllRanks.lean`](../Main/AllRanks.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/TiedTraces.lean`](../../../New/Congruences/FirstOrder/TiedTraces.lean/README.md) · [`src/New/Congruences/FirstOrder/TrianglePrimes.lean`](../../../New/Congruences/FirstOrder/TrianglePrimes.lean/README.md) · [`src/New/Congruences/GaloisRepresentations/BaseLevelOfLabel.lean`](../../../New/Congruences/GaloisRepresentations/BaseLevelOfLabel.lean/README.md)
<!-- /frag:index -->
