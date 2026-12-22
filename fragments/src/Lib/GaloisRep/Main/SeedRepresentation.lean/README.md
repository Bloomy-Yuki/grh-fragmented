<!-- frag:readme file src/Lib/GaloisRep/Main/SeedRepresentation.lean -->
# `src/Lib/GaloisRep/Main/SeedRepresentation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 899 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [SeedRepresentation.lean](../../../../../../src/Lib/GaloisRep/Main/SeedRepresentation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`New.GaloisRep.invTransposeGL_ofSplitPlace_eq_conjAtSplit`](02-New.GaloisRep.invTransposeGL_ofSplitPlace_eq_conjAtSplit.md) | lemma | 50–55 | — | — | ⬜ | *not described yet* |
| 3 | [`New.GaloisRep.exists_forall_mk_eq_mk_mul_conjAtSplit`](03-New.GaloisRep.exists_forall_mk_eq_mk_mul_conjAtSplit.md) | lemma | 58–86 | — | — | ⬜ | *not described yet* |
| 4 | [`New.GaloisRep.exists_frame_extension`](04-New.GaloisRep.exists_frame_extension.md) | lemma | 89–164 | — | — | ⬜ | *not described yet* |
| 5 | [`New.GaloisRep.exists_central_eigenform`](05-New.GaloisRep.exists_central_eigenform.md) | lemma | 167–223 | — | — | ⬜ | *not described yet* |
| 6 | [`New.GaloisRep.isSplitPrimeToDisc_below_of_prime_norm`](06-New.GaloisRep.isSplitPrimeToDisc_below_of_prime_norm.md) | lemma | 226–250 | — | — | ⬜ | *not described yet* |
| 7 | [`New.GaloisRep.card_eq_and_eventually_charpoly_eq_of_hasNoSmallRelations`](07-New.GaloisRep.card_eq_and_eventually_charpoly_eq_of_hasNoSma.md) | lemma | 253–319 | — | — | ⬜ | *not described yet* |
| 8 | [`New.GaloisRep.exists_galRep_charpoly_eq_of_forall_embedding`](08-New.GaloisRep.exists_galRep_charpoly_eq_of_forall_embedding.md) | lemma | 322–369 | — | — | ⬜ | *not described yet* |
| 9 | [`New.GaloisRep.disjoint_iInf_primeCompl_iff`](09-New.GaloisRep.disjoint_iInf_primeCompl_iff.md) | lemma | 372–396 | — | — | ⬜ | *not described yet* |
| 10 | [`New.GaloisRep.centralChar_mem_algHeckeChars_and_charUnramifiedAt`](10-New.GaloisRep.centralChar_mem_algHeckeChars_and_charUnramifi.md) | lemma | 399–448 | — | — | ⬜ | *not described yet* |
| 11 | [`New.GaloisRep.levelPlaces`](11-New.GaloisRep.levelPlaces.md) | def | 451–460 | — | — | ⬜ | *not described yet* |
| 12 | [`New.GaloisRep.mem_or_star_mem_insert_filter_of_isSplitPrimeToDisc`](12-New.GaloisRep.mem_or_star_mem_insert_filter_of_isSplitPrimeT.md) | lemma | 463–485 | — | — | ⬜ | *not described yet* |
| 13 | [`New.GaloisRep.exists_apply_mul_eq_of_mem_unitary`](13-New.GaloisRep.exists_apply_mul_eq_of_mem_unitary.md) | lemma | 488–505 | — | — | ⬜ | *not described yet* |
| 14 | [`New.GaloisRep.comp_algebraMap_eq_of_isSafe`](14-New.GaloisRep.comp_algebraMap_eq_of_isSafe.md) | lemma | 508–528 | — | — | ⬜ | *not described yet* |
| 15 | [`New.GaloisRep.exists_padicRep_of_pel`](15-New.GaloisRep.exists_padicRep_of_pel.md) | lemma | 531–570 | — | — | ⬜ | *not described yet* |
| 16 | [`New.GaloisRep.isSafe_and_mem_of_mem_iff`](16-New.GaloisRep.isSafe_and_mem_of_mem_iff.md) | lemma | 573–599 | — | — | ⬜ | *not described yet* |
| 17 | [`New.GaloisRep.isSafe_of_notMem_image_below`](17-New.GaloisRep.isSafe_of_notMem_image_below.md) | lemma | 602–619 | — | — | ⬜ | *not described yet* |
| 18 | [`New.GaloisRep.mem_and_notMem_of_isSafe`](18-New.GaloisRep.mem_and_notMem_of_isSafe.md) | lemma | 622–635 | — | — | ⬜ | *not described yet* |
| 19 | [`New.GaloisRep.exists_levelGU_le_rightStabilizer`](19-New.GaloisRep.exists_levelGU_le_rightStabilizer.md) | lemma | 638–664 | — | — | ⬜ | *not described yet* |
| 20 | [`New.GaloisRep.asAlgebraHom_heckeSum_eq_smul`](20-New.GaloisRep.asAlgebraHom_heckeSum_eq_smul.md) | lemma | 667–706 | — | — | ⬜ | *not described yet* |
| 21 | [`New.GaloisRep.exists_padicRep_of_cuspidal_type_at_embedding`](21-New.GaloisRep.exists_padicRep_of_cuspidal_type_at_embedding.md) | lemma | 709–846 | — | — | ⬜ | *not described yet* |
| 22 | [`New.GaloisRep.exists_rep_of_cuspidal_type`](22-New.GaloisRep.exists_rep_of_cuspidal_type.md) | lemma | 849–899 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Avatar/HeckeBaseChange.lean`](../../../ClassField/Avatar/HeckeBaseChange.lean/README.md) · [`src/Lib/GaloisRep/KillingPolynomials.lean`](../../KillingPolynomials.lean/README.md) · [`src/Lib/GaloisRep/Main/CuspidalTypes.lean`](../CuspidalTypes.lean/README.md) · [`src/Lib/Shimura/Eigenspace.lean`](../../../Shimura/Eigenspace.lean/README.md) · [`src/Lib/Shimura/IntegralModel/PELDataExistence.lean`](../../../Shimura/IntegralModel/PELDataExistence.lean/README.md) · [`src/Lib/Shimura/IntegralModel/TowerExistence.lean`](../../../Shimura/IntegralModel/TowerExistence.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/UniversalFamily.lean`](../../../Shimura/ThetaModuli/UniversalFamily.lean/README.md) · [`src/Lib/Shimura/Transfer/WeightOccurs.lean`](../../../Shimura/Transfer/WeightOccurs.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/SplitCase.lean`](../SplitCase.lean/README.md)
<!-- /frag:index -->
