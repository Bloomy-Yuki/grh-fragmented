<!-- frag:readme file src/Lib/PadicHodge/Characters.lean -->
# `src/Lib/PadicHodge/Characters.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1181 · **Fragments:** 50 · **Reviewed:** 0/50 · **Source:** [Characters.lean](../../../../../src/Lib/PadicHodge/Characters.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–81 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_avatar`](02-exists_avatar.md) | lemma | 84–130 | — | — | ⬜ | *not described yet* |
| 3 | [`avatar`](03-avatar.md) | def | 133–140 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `continuous_avatar`, `avatar_apply_of_artinMap_eq`](04-continuous_avatar-and-1-more.md) | theorems | 143–160 | — | — | ⬜ | *not described yet* |
| 5 | [`avatar_localArtin`](05-avatar_localArtin.md) | lemma | 163–191 | — | — | ⬜ | *not described yet* |
| 6 | [`IsFiniteTypeAt.aeval_eq_zero_of_roots`](06-IsFiniteTypeAt.aeval_eq_zero_of_roots.md) | lemma | 194–224 | — | — | ⬜ | *not described yet* |
| 7 | [`PolyKillsAt.isKilledBy_of_roots`](07-PolyKillsAt.isKilledBy_of_roots.md) | lemma | 227–248 | — | — | ⬜ | *not described yet* |
| 8 | [`PolyKillsAt.of_dvd`](08-PolyKillsAt.of_dvd.md) | lemma | 251–259 | — | — | ⬜ | *not described yet* |
| 9 | [`isGoodAt_iff`](09-isGoodAt_iff.md) | lemma | 262–290 | — | — | ⬜ | *not described yet* |
| 10 | [`twistPairing`](10-twistPairing.md) | def | 293–308 | — | — | ⬜ | *not described yet* |
| 11 | [`twistPairing_decompRep`](11-twistPairing_decompRep.md) | lemma | 311–318 | — | — | ⬜ | *not described yet* |
| 12 | [`isAdmissible_twist`](12-isAdmissible_twist.md) | lemma | 321–332 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `twist_apply_eq_one`, `IsFiniteTypeAt.twist`, `IsGoodAt.twist`](13-twist_apply_eq_one-and-2-more.md) | theorems | 335–360 | — | — | ⬜ | *not described yet* |
| 14 | [`eval₂_comp_C_mul_X`](14-eval2_comp_C_mul_X.md) | lemma | 363–371 | — | — | ⬜ | *not described yet* |
| 15 | [`PolyKillsAt.twist`](15-PolyKillsAt.twist.md) | lemma | 374–412 | — | — | ⬜ | *not described yet* |
| 16 | [`jump_twist`](16-jump_twist.md) | lemma | 415–438 | — | — | ⬜ | *not described yet* |
| 17 | [`JumpsRelAt.twist`](17-JumpsRelAt.twist.md) | lemma | 441–459 | — | — | ⬜ | *not described yet* |
| 18 | [`localConditions_twist`](18-localConditions_twist.md) | lemma | 462–492 | — | — | ⬜ | *not described yet* |
| 19 | [`instance : MulSemiringAction FrobGal (Ainf ⊗[ℤ_[p]] T)`](19-instance-MulSemiringAction-FrobGal-Ainf-Z_-p-T.md) | instance | 495–523 | — | — | ⬜ | *not described yet* |
| 20 | [`rTensor_frobenius_sub_id_apply`](20-rTensor_frobenius_sub_id_apply.md) | lemma | 526–529 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_frobenius_smul_sub_eq`](21-exists_frobenius_smul_sub_eq.md) | lemma | 532–540 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_one_tmul_eq_of_frobenius_smul_eq`](22-exists_one_tmul_eq_of_frobenius_smul_eq.md) | lemma | 543–555 | — | — | ⬜ | *not described yet* |
| 23 | [`map_toWittResidue_smul_of_isWeilPair`](23-map_toWittResidue_smul_of_isWeilPair.md) | lemma | 558–566 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_isUnit_mul_frobenius_smul_eq`](24-exists_isUnit_mul_frobenius_smul_eq.md) | lemma | 569–606 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_unramified_period`](25-exists_unramified_period.md) | lemma | 609–664 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_root_near_one`](26-exists_root_near_one.md) | lemma | 667–677 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_openSubgroup_trivial_on_inertia_and_norm_sub_lt_one`](27-exists_openSubgroup_trivial_on_inertia_and_norm_sub_lt_one.md) | lemma | 680–693 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_isFrob_and_dense`](28-exists_isFrob_and_dense.md) | lemma | 696–718 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_period_of_character`](29-exists_period_of_character.md) | lemma | 721–783 | — | — | ⬜ | *not described yet* |
| 30 | [`span_range_one_tmul_mul_eq_top`](30-span_range_one_tmul_mul_eq_top.md) | lemma | 786–797 | — | — | ⬜ | *not described yet* |
| 31 | [`jump_eq_jump_one_of_period`](31-jump_eq_jump_one_of_period.md) | lemma | 800–829 | — | — | ⬜ | *not described yet* |
| 32 | [`toBmaxTensor`](32-toBmaxTensor.md) | def | 832–836 | — | — | ⬜ | *not described yet* |
| 33 | [`tensorAction_one_tmul_mul_toBmaxTensor`](33-tensorAction_one_tmul_mul_toBmaxTensor.md) | lemma | 839–848 | — | — | ⬜ | *not described yet* |
| 34 | [`one_tmul_mul_toBmaxTensor_mem_dpcris`](34-one_tmul_mul_toBmaxTensor_mem_dpcris.md) | lemma | 851–862 | — | — | ⬜ | *not described yet* |
| 35 | [`IsPotentiallyCrystalline.of_unramified_char`](35-IsPotentiallyCrystalline.of_unramified_char.md) | lemma | 865–882 | — | — | ⬜ | *not described yet* |
| 36 | [`jump_eq_jump_one_of_unramified_char`](36-jump_eq_jump_one_of_unramified_char.md) | lemma | 885–894 | — | — | ⬜ | *not described yet* |
| 37 | [`isKilledBy_X_sub_C_of_unramified_char`](37-isKilledBy_X_sub_C_of_unramified_char.md) | lemma | 897–915 | — | — | ⬜ | *not described yet* |
| 38 | [`isPotentiallyCrystalline_of_unramified_char`](38-isPotentiallyCrystalline_of_unramified_char.md) | lemma | 918–938 | — | — | ⬜ | *not described yet* |
| 39 | [`eventually_eq_one_of_finite_image_inertia`](39-eventually_eq_one_of_finite_image_inertia.md) | lemma | 941–968 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `isOpenEmbedding_toGp`, `eventually_eq_one_of_isWeilPair_zero`](40-isOpenEmbedding_toGp-and-1-more.md) | theorems | 971–985 | — | — | ⬜ | *not described yet* |
| 41 | [`IsFiniteTypeAt.scalar_of_finite_image_inertia`](41-IsFiniteTypeAt.scalar_of_finite_image_inertia.md) | lemma | 988–997 | — | — | ⬜ | *not described yet* |
| 42 | [`polyKillsAt_X_sub_C_of_finite_image_inertia`](42-polyKillsAt_X_sub_C_of_finite_image_inertia.md) | lemma | 1000–1017 | — | — | ⬜ | *not described yet* |
| 43 | [`JumpsRelAt.congr`](43-JumpsRelAt.congr.md) | lemma | 1020–1041 | — | — | ⬜ | *not described yet* |
| 44 | [`hasJumpsAt_zero_of_finite_image_inertia`](44-hasJumpsAt_zero_of_finite_image_inertia.md) | lemma | 1044–1055 | — | — | ⬜ | *not described yet* |
| 45 | [`localConditions_char_of_finite_image_inertia`](45-localConditions_char_of_finite_image_inertia.md) | lemma | 1058–1073 | — | — | ⬜ | *not described yet* |
| 46 | [`AvatarCompatAt`](46-AvatarCompatAt.md) | def | 1076–1096 | — | — | ⬜ | *not described yet* |
| 47 | [`_root_.New.AlgHeckeChar.avatar_frob`](47-_root_.New.AlgHeckeChar.avatar_frob.md) | lemma | 1099–1107 | — | — | ⬜ | *not described yet* |
| 48 | [`_root_.New.AlgHeckeChar.eventually_avatar_frob`](48-_root_.New.AlgHeckeChar.eventually_avatar_frob.md) | lemma | 1110–1120 | — | — | ⬜ | *not described yet* |
| 49 | [`avatarCompatAt_of_type_eq_zero`](49-avatarCompatAt_of_type_eq_zero.md) | lemma | 1123–1156 | — | — | ⬜ | *not described yet* |
| 50 | [`AvatarCompatAt.isSphericalAbove_of_unramified`](50-AvatarCompatAt.isSphericalAbove_of_unramified.md) | lemma | 1159–1181 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/ExistenceTheorem.lean`](../../ClassField/Global/ExistenceTheorem.lean/README.md) · [`src/Lib/GaloisRep/Main/LocalConditions.lean`](../../GaloisRep/Main/LocalConditions.lean/README.md) · [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../General/NumberTheory/PadicLimitsValuation.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Avatar/HeckeBaseChange.lean`](../../ClassField/Avatar/HeckeBaseChange.lean/README.md) · [`src/Lib/GaloisRep/Main/AttachedRepresentations.lean`](../../GaloisRep/Main/AttachedRepresentations.lean/README.md) · [`src/Lib/GaloisRep/Main/CuspidalTypes.lean`](../../GaloisRep/Main/CuspidalTypes.lean/README.md)
<!-- /frag:index -->
