<!-- frag:readme file src/Lib/GaloisRep/BaseChange/GlobalRoot.lean -->
# `src/Lib/GaloisRep/BaseChange/GlobalRoot.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1068 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [GlobalRoot.lean](../../../../../../src/Lib/GaloisRep/BaseChange/GlobalRoot.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_isSelfAdjoint_principalIdele_mul`](02-New.exists_isSelfAdjoint_principalIdele_mul.md) | lemma | 55–82 | — | — | ⬜ | *not described yet* |
| 3 | [`New.finAdeleIncl_adeleNorm_fixedField_zpowers`](03-New.finAdeleIncl_adeleNorm_fixedField_zpowers.md) | lemma | 85–95 | — | — | ⬜ | *not described yet* |
| 4 | [`New.exists_principalIdele_div_mul_adeleMap_eq`](04-New.exists_principalIdele_div_mul_adeleMap_eq.md) | lemma | 98–121 | — | — | ⬜ | *not described yet* |
| 5 | [`New.isCMField_fixedField_zpowers`](05-New.isCMField_fixedField_zpowers.md) | lemma | 124–133 | — | — | ⬜ | *not described yet* |
| 6 | [`New.IsStep.exists_isSelfAdjoint_of_mem_kerCompNorm`](06-New.IsStep.exists_isSelfAdjoint_of_mem_kerCompNorm.md) | lemma | 136–245 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : IsStarNormal γ.val.val`](07-instance-IsStarNormal-.val.val.md) | instance | 248–262 | — | — | ⬜ | *not described yet* |
| 8 | [`U.isRootQuotient_conj`](08-U.isRootQuotient_conj.md) | lemma | 265–282 | — | — | ⬜ | *not described yet* |
| 9 | [`U.isRootQuotient_map`](09-U.isRootQuotient_map.md) | lemma | 285–295 | — | — | ⬜ | *not described yet* |
| 10 | [`U.existsUnique_isRootQuotient`](10-U.existsUnique_isRootQuotient.md) | lemma | 298–311 | — | — | ⬜ | *not described yet* |
| 11 | [`IsRootQuotient.mul`](11-IsRootQuotient.mul.md) | lemma | 314–321 | — | — | ⬜ | *not described yet* |
| 12 | [`IsMatchingPair.mul`](12-IsMatchingPair.mul.md) | lemma | 324–391 | — | — | ⬜ | *not described yet* |
| 13 | [`IsRootQuotient.twistedNorm_eq_mul`](13-IsRootQuotient.twistedNorm_eq_mul.md) | lemma | 394–434 | — | — | ⬜ | *not described yet* |
| 14 | [`New.U.conjTranspose_aeval`](14-New.U.conjTranspose_aeval.md) | lemma | 437–465 | — | — | ⬜ | *not described yet* |
| 15 | [`New.U.mul_star_eq_one_of_isRoot_charpoly`](15-New.U.mul_star_eq_one_of_isRoot_charpoly.md) | lemma | 468–477 | — | — | ⬜ | *not described yet* |
| 16 | [`New.exists_forall_map_dvd_sub`](16-New.exists_forall_map_dvd_sub.md) | lemma | 480–494 | — | — | ⬜ | *not described yet* |
| 17 | [`New.aeval_eq_of_forall_map_dvd_sub`](17-New.aeval_eq_of_forall_map_dvd_sub.md) | lemma | 497–513 | — | — | ⬜ | *not described yet* |
| 18 | [`New.exists_orbit_representatives`](18-New.exists_orbit_representatives.md) | lemma | 516–538 | — | — | ⬜ | *not described yet* |
| 19 | [`New.exists_isSelfAdjoint_along_orbits`](19-New.exists_isSelfAdjoint_along_orbits.md) | lemma | 541–587 | — | — | ⬜ | *not described yet* |
| 20 | [`New.orderOf_eq_of_semiconj`](20-New.orderOf_eq_of_semiconj.md) | lemma | 590–609 | — | — | ⬜ | *not described yet* |
| 21 | [`New.IsRootQuotient.charpoly_dvd_pow`](21-New.IsRootQuotient.charpoly_dvd_pow.md) | lemma | 612–626 | — | — | ⬜ | *not described yet* |
| 22 | [`New.isUnit_and_isRootQuotient_of_isSelfAdjoint`](22-New.isUnit_and_isRootQuotient_of_isSelfAdjoint.md) | lemma | 629–665 | — | — | ⬜ | *not described yet* |
| 23 | [`New.U.mul_star_eq_one_of_mem_roots_of_dvd`](23-New.U.mul_star_eq_one_of_mem_roots_of_dvd.md) | lemma | 668–678 | — | — | ⬜ | *not described yet* |
| 24 | [`New.smul_mem_primeFactors_of_smul_eq`](24-New.smul_mem_primeFactors_of_smul_eq.md) | lemma | 681–692 | — | — | ⬜ | *not described yet* |
| 25 | [`New.IsNormRoot.dvd_pow_of_charpoly_eq`](25-New.IsNormRoot.dvd_pow_of_charpoly_eq.md) | lemma | 695–716 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_mem_coe_eq_norm_aeval_of_forall_det_aeval_mem`](26-exists_mem_coe_eq_norm_aeval_of_forall_det_aeval_mem.md) | theorem | 719–735 | — | — | ⬜ | *not described yet* |
| 27 | [`Polynomial.mapRingHom_pow_apply`](27-Polynomial.mapRingHom_pow_apply.md) | theorem | 738–745 | — | — | ⬜ | *not described yet* |
| 28 | [`New.coe_principalIdele`](28-New.coe_principalIdele.md) | lemma | 748–751 | — | — | ⬜ | *not described yet* |
| 29 | [`New.IsStep.exists_isSelfAdjoint_principalIdele_of_dvd_pow`](29-New.IsStep.exists_isSelfAdjoint_principalIdele_of_dvd_pow.md) | lemma | 754–839 | — | — | ⬜ | *not described yet* |
| 30 | [`New.exists_isSelfAdjoint_principalIdele_of_forall_minimalPeriod`](30-New.exists_isSelfAdjoint_principalIdele_of_forall_minimalPer.md) | lemma | 842–877 | — | — | ⬜ | *not described yet* |
| 31 | [`New.exists_isUnit_aeval_and_isRootQuotient_of_isSelfAdjoint`](31-New.exists_isUnit_aeval_and_isRootQuotient_of_isSelfAdjoint.md) | lemma | 880–962 | — | — | ⬜ | *not described yet* |
| 32 | [`New.exists_global_root`](32-New.exists_global_root.md) | lemma | 965–1068 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/CMSplittingCharacters.lean`](../../../ClassField/Global/CMSplittingCharacters.lean/README.md) · [`src/Lib/ClassField/Global/ExistenceTheorem.lean`](../../../ClassField/Global/ExistenceTheorem.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean`](../CommutingHeckeFamilies.lean/README.md) · [`src/Lib/General/NumberTheory/CMFields.lean`](../../../General/NumberTheory/CMFields.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/BaseChange/TwistedTraceIdentity.lean`](../TwistedTraceIdentity.lean/README.md)
<!-- /frag:index -->
