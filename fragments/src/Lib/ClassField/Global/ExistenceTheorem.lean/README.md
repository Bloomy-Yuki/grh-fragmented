<!-- frag:readme file src/Lib/ClassField/Global/ExistenceTheorem.lean -->
# `src/Lib/ClassField/Global/ExistenceTheorem.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1080 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [ExistenceTheorem.lean](../../../../../../src/Lib/ClassField/Global/ExistenceTheorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–44 | — | — | ⬜ | *not described yet* |
| 2 | [`adeleNorm_adeleNorm`](02-adeleNorm_adeleNorm.md) | lemma | 47–59 | — | — | ⬜ | *not described yet* |
| 3 | [`idelesPowAt`](03-idelesPowAt.md) | abbrev | 62–65 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `idelesPowAt_one`, `val_ideleAt_principalIdele`, `cokerKerIndex_natCast_eq_index_range_powMonoidHom_div`](04-idelesPowAt_one-and-2-more.md) | theorems | 68–84 | — | — | ⬜ | *not described yet* |
| 5 | [`index_range_pow_eq`](05-index_range_pow_eq.md) | lemma | 87–100 | — | — | ⬜ | *not described yet* |
| 6 | [`index_pow_local_le`](06-index_pow_local_le.md) | lemma | 103–155 | — | — | ⬜ | *not described yet* |
| 7 | [`index_idelesPowAt_ne_zero_and_le`](07-index_idelesPowAt_ne_zero_and_le.md) | lemma | 158–187 | — | — | ⬜ | *not described yet* |
| 8 | [`QZChar.sup_le_ker_abelianLift_artinMap`](08-QZChar.sup_le_ker_abelianLift_artinMap.md) | lemma | 190–227 | — | — | ⬜ | *not described yet* |
| 9 | [`QZChar.eq_zero_of_unramified_off`](09-QZChar.eq_zero_of_unramified_off.md) | lemma | 230–257 | — | — | ⬜ | *not described yet* |
| 10 | [`sum_ord_smul_frob_eq_zero`](10-sum_ord_smul_frob_eq_zero.md) | lemma | 260–316 | — | — | ⬜ | *not described yet* |
| 11 | [`IsPlaceOver.smul_root_eq_of_local_pow`](11-IsPlaceOver.smul_root_eq_of_local_pow.md) | lemma | 319–347 | — | — | ⬜ | *not described yet* |
| 12 | [`index_sup_idelesPowAt_le`](12-index_sup_idelesPowAt_le.md) | lemma | 350–405 | — | — | ⬜ | *not described yet* |
| 13 | [`rootPowHom_injective`](13-rootPowHom_injective.md) | lemma | 408–412 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_kummer_hom`](14-exists_kummer_hom.md) | lemma | 415–446 | — | — | ⬜ | *not described yet* |
| 15 | [`kummerChar`](15-kummerChar.md) | def | 449–456 | — | — | ⬜ | *not described yet* |
| 16 | [`rootPowHom_kummerChar`](16-rootPowHom_kummerChar.md) | lemma | 459–467 | — | — | ⬜ | *not described yet* |
| 17 | [`kummerChar_apply_eq_zero_iff`](17-kummerChar_apply_eq_zero_iff.md) | lemma | 470–476 | — | — | ⬜ | *not described yet* |
| 18 | [`QZChar.mem_ker_iff_val_eq_zero`](18-QZChar.mem_ker_iff_val_eq_zero.md) | lemma | 479–483 | — | — | ⬜ | *not described yet* |
| 19 | [`val_pow_eq_algebraMap_of_nsmul_eq_ofBase`](19-val_pow_eq_algebraMap_of_nsmul_eq_ofBase.md) | lemma | 486–492 | — | — | ⬜ | *not described yet* |
| 20 | [`kummerChar_ofBase_apply_eq_zero_of_mem_inertiaGroup`](20-kummerChar_ofBase_apply_eq_zero_of_mem_inertiaGroup.md) | lemma | 495–510 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_unit_pow_eq_of_nsmul_eq_ofBase`](21-exists_unit_pow_eq_of_nsmul_eq_ofBase.md) | lemma | 513–530 | — | — | ⬜ | *not described yet* |
| 22 | [`dvd_natCard_ker_powMonoidHom_of_cyclotomicCharMod_eq_one`](22-dvd_natCard_ker_powMonoidHom_of_cyclotomicCharMod_eq_one.md) | lemma | 533–560 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_range_powMonoidHom_of_kummerChar_eq_zero`](23-mem_range_powMonoidHom_of_kummerChar_eq_zero.md) | lemma | 563–578 | — | — | ⬜ | *not described yet* |
| 24 | [`subgroupOf_comap_idelesPowAt_le_range_powMonoidHom`](24-subgroupOf_comap_idelesPowAt_le_range_powMonoidHom.md) | lemma | 581–615 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_sup_of_kummerChar_artinMap_eq_one`](25-mem_sup_of_kummerChar_artinMap_eq_one.md) | lemma | 618–678 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_kummer_chars`](26-exists_kummer_chars.md) | lemma | 681–704 | — | — | ⬜ | *not described yet* |
| 27 | [`QZChar.apply_eq_zero_of_artinMap_eq_one`](27-QZChar.apply_eq_zero_of_artinMap_eq_one.md) | lemma | 707–744 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_comp_artinMap_of_ker_le`](28-exists_comp_artinMap_of_ker_le.md) | lemma | 747–776 | — | — | ⬜ | *not described yet* |
| 29 | [`QZChar.commutator_le_commutator_ker`](29-QZChar.commutator_le_commutator_ker.md) | lemma | 779–803 | — | — | ⬜ | *not described yet* |
| 30 | [`QZChar.topologicalClosure_commutator_le_map_ker`](30-QZChar.topologicalClosure_commutator_le_map_ker.md) | lemma | 806–825 | — | — | ⬜ | *not described yet* |
| 31 | [`map_conjNormal_eq_of_forall_artinMap_eq`](31-map_conjNormal_eq_of_forall_artinMap_eq.md) | lemma | 828–858 | — | — | ⬜ | *not described yet* |
| 32 | [`QZChar.apply_eq_zero_of_pow_eq_one_of_artinMap_eq_one`](32-QZChar.apply_eq_zero_of_pow_eq_one_of_artinMap_eq_one.md) | lemma | 861–932 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_comp_artinMap`](33-exists_comp_artinMap.md) | lemma | 935–961 | — | — | ⬜ | *not described yet* |
| 34 | [`OddPart.IsUnramifiedTorsionHom`](34-OddPart.IsUnramifiedTorsionHom.md) | structure | 964–978 | — | — | ⬜ | *not described yet* |
| 35 | [`index_map_artinMap_dvd_classNumber_mul_index`](35-index_map_artinMap_dvd_classNumber_mul_index.md) | lemma | 981–1009 | — | — | ⬜ | *not described yet* |
| 36 | [`OddPart.exists_detecting_points_hom`](36-OddPart.exists_detecting_points_hom.md) | lemma | 1012–1080 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/NormTheorems.lean`](../NormTheorems.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GreenbergWiles/SelmerLevels.lean`](../../GreenbergWiles/SelmerLevels.lean/README.md) · [`src/Lib/ClassField/Grunwald.lean`](../../Grunwald.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/GlobalRoot.lean`](../../../GaloisRep/BaseChange/GlobalRoot.lean/README.md) · [`src/Lib/PadicHodge/Characters.lean`](../../../PadicHodge/Characters.lean/README.md) · [`src/New/Congruences/Selmer/AuxiliaryPrimes.lean`](../../../../New/Congruences/Selmer/AuxiliaryPrimes.lean/README.md)
<!-- /frag:index -->
