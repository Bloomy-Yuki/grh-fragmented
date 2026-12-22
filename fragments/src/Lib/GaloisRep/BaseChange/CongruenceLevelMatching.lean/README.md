<!-- frag:readme file src/Lib/GaloisRep/BaseChange/CongruenceLevelMatching.lean -->
# `src/Lib/GaloisRep/BaseChange/CongruenceLevelMatching.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 954 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [CongruenceLevelMatching.lean](../../../../../../src/Lib/GaloisRep/BaseChange/CongruenceLevelMatching.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–50 | — | — | ⬜ | *not described yet* |
| 2 | [`New.charpoly_map_eq_self_of_smul_sub_one`](02-New.charpoly_map_eq_self_of_smul_sub_one.md) | lemma | 53–69 | — | — | ⬜ | *not described yet* |
| 3 | [`New.exists_det_one_add_smul_eq`](03-New.exists_det_one_add_smul_eq.md) | lemma | 72–91 | — | — | ⬜ | *not described yet* |
| 4 | [`New.aeval_charpoly_dvd_of_smul_sub_one`](04-New.aeval_charpoly_dvd_of_smul_sub_one.md) | lemma | 94–103 | — | — | ⬜ | *not described yet* |
| 5 | [`New.star_smul_sub_one_mul_one_add_smul_eq_neg`](05-New.star_smul_sub_one_mul_one_add_smul_eq_neg.md) | lemma | 106–115 | — | — | ⬜ | *not described yet* |
| 6 | [`indicator_comp_eq_and_inv_mul_mem_of_mem_imp_mem`](06-indicator_comp_eq_and_inv_mul_mem_of_mem_imp_mem.md) | lemma | 118–135 | — | — | ⬜ | *not described yet* |
| 7 | [`New.exists_twisted_root_of_smul_sub_one`](07-New.exists_twisted_root_of_smul_sub_one.md) | lemma | 138–186 | — | — | ⬜ | *not described yet* |
| 8 | [`New.exists_det_one_add_smul_aeval_eq_of_smul_sub_one`](08-New.exists_det_one_add_smul_aeval_eq_of_smul_sub_one.md) | lemma | 189–217 | — | — | ⬜ | *not described yet* |
| 9 | [`New.exists_isNormRoot_and_mem_of_mem`](09-New.exists_isNormRoot_and_mem_of_mem.md) | lemma | 220–300 | — | — | ⬜ | *not described yet* |
| 10 | [`New.cocyclesSplit_and_isMatchingPair_of_congruence`](10-New.cocyclesSplit_and_isMatchingPair_of_congruence.md) | lemma | 303–403 | — | — | ⬜ | *not described yet* |
| 11 | [`IsStepUnramifiedPlace`](11-IsStepUnramifiedPlace.md) | structure | 406–434 | — | — | ⬜ | *not described yet* |
| 12 | [`IsStepUnramifiedAt`](12-IsStepUnramifiedAt.md) | def | 437–443 | — | — | ⬜ | *not described yet* |
| 13 | [`IsMatchingLevel`](13-IsMatchingLevel.md) | structure | 446–461 | — | — | ⬜ | *not described yet* |
| 14 | [`IsBaseChangeLevel`](14-IsBaseChangeLevel.md) | structure | 464–480 | — | — | ⬜ | *not described yet* |
| 15 | [`IsStepUnramifiedPlace.of_star`](15-IsStepUnramifiedPlace.of_star.md) | lemma | 483–511 | — | — | ⬜ | *not described yet* |
| 16 | [`adeleOneOn`](16-adeleOneOn.md) | def | 514–517 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `continuous_adeleOneOn`, `adeleOneOn_mul_adeleOneOn_of_mul_eq_one`](17-continuous_adeleOneOn-and-1-more.md) | theorems | 520–534 | — | — | ⬜ | *not described yet* |
| 18 | [`isStepUnramifiedPlace_of_mem_placesAbove`](18-isStepUnramifiedPlace_of_mem_placesAbove.md) | lemma | 537–545 | — | — | ⬜ | *not described yet* |
| 19 | [`eventually_mem_kerCompNorm_of_apply_localNorm_eq_one`](19-eventually_mem_kerCompNorm_of_apply_localNorm_eq_one.md) | lemma | 548–573 | — | — | ⬜ | *not described yet* |
| 20 | [`eventually_mem_kerCompNorm`](20-eventually_mem_kerCompNorm.md) | lemma | 576–581 | — | — | ⬜ | *not described yet* |
| 21 | [`eventually_mem_of_baseChangeGf_congr`](21-eventually_mem_of_baseChangeGf_congr.md) | lemma | 584–610 | — | — | ⬜ | *not described yet* |
| 22 | [`congruenceLevel`](22-congruenceLevel.md) | def | 613–618 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_congruenceLevel`](23-mem_congruenceLevel.md) | lemma | 621–625 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_localLevel_congruenceLevel`](24-mem_localLevel_congruenceLevel.md) | lemma | 628–655 | — | — | ⬜ | *not described yet* |
| 25 | [`isIntegrallyClosedIn_Ô`](25-isIntegrallyClosedIn_O.md) | lemma | 658–663 | — | — | ⬜ | *not described yet* |
| 26 | [`intAdeleMap`](26-intAdeleMap.md) | def | 666–669 | — | — | ⬜ | *not described yet* |
| 27 | [`intAdeleMap_iterate`](27-intAdeleMap_iterate.md) | lemma | 672–678 | — | — | ⬜ | *not described yet* |
| 28 | [`notMem_inertia_of_comap_ne`](28-notMem_inertia_of_comap_ne.md) | lemma | 681–689 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_intAdeleMap_eq_isUnit_sub_star`](29-exists_intAdeleMap_eq_isUnit_sub_star.md) | lemma | 692–704 | — | — | ⬜ | *not described yet* |
| 30 | [`galoisGf_mem_localLevel_congruenceLevel_iff`](30-galoisGf_mem_localLevel_congruenceLevel_iff.md) | lemma | 707–720 | — | — | ⬜ | *not described yet* |
| 31 | [`isMatchingLevel_congruenceLevel`](31-isMatchingLevel_congruenceLevel.md) | lemma | 723–792 | — | — | ⬜ | *not described yet* |
| 32 | [`congruenceLevel_adeleOneOn_eq_localIntGL_of_mem`](32-congruenceLevel_adeleOneOn_eq_localIntGL_of_mem.md) | lemma | 795–801 | — | — | ⬜ | *not described yet* |
| 33 | [`comap_localLevel_congruenceLevel_le`](33-comap_localLevel_congruenceLevel_le.md) | lemma | 804–826 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_isTameAtLevel_intAdeleMap`](34-exists_isTameAtLevel_intAdeleMap.md) | lemma | 829–885 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_isBaseChangeLevel`](35-exists_isBaseChangeLevel.md) | lemma | 888–954 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/HeckeEigenforms.lean`](../../../Adelic/AutomorphicForms/HeckeEigenforms.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean`](../CommutingHeckeFamilies.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/BaseChange/PrimeDegreeTransfer.lean`](../PrimeDegreeTransfer.lean/README.md)
<!-- /frag:index -->
