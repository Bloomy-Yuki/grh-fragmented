<!-- frag:readme file src/Lib/ClassField/Local/ArtinMap.lean -->
# `src/Lib/ClassField/Local/ArtinMap.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1178 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [ArtinMap.lean](../../../../../../src/Lib/ClassField/Local/ArtinMap.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`star_locIdele`](02-star_locIdele.md) | lemma | 73–78 | — | — | ⬜ | *not described yet* |
| 3 | [`algHeckeChars`](03-algHeckeChars.md) | def | 81–96 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `AlgHeckeChar`, `AlgHeckeChar.character`, `AlgHeckeChar.infinityType`](04-AlgHeckeChar-and-2-more.md) | definitions | 99–114 | — | — | ⬜ | *not described yet* |
| 5 | [`artinAt`](05-artinAt.md) | def | 117–130 | — | — | ⬜ | *not described yet* |
| 6 | [`artinMap`](06-artinMap.md) | def | 133–142 | — | — | ⬜ | *not described yet* |
| 7 | [`abelianLift_artinMap_eq_finprod_of_exists`](07-abelianLift_artinMap_eq_finprod_of_exists.md) | theorem | 145–158 | — | — | ⬜ | *not described yet* |
| 8 | [`New.IsLocalArtin.exists_frob_of_isUniformiser`](08-New.IsLocalArtin.exists_frob_of_isUniformiser.md) | lemma | 161–198 | — | — | ⬜ | *not described yet* |
| 9 | [`isOpen_of_forall_pow_mem`](09-isOpen_of_forall_pow_mem.md) | lemma | 201–239 | — | — | ⬜ | *not described yet* |
| 10 | [`continuous_hom_locField_units`](10-continuous_hom_locField_units.md) | lemma | 242–254 | — | — | ⬜ | *not described yet* |
| 11 | [`inertiaAbove`](11-inertiaAbove.md) | def | 257–265 | — | — | ⬜ | *not described yet* |
| 12 | [`isLocalArtin_comp_unitsMap`](12-isLocalArtin_comp_unitsMap.md) | lemma | 268–317 | — | — | ⬜ | *not described yet* |
| 13 | [`isLocalArtin_localArtin`](13-isLocalArtin_localArtin.md) | lemma | 320–362 | — | — | ⬜ | *not described yet* |
| 14 | [`finite_and_localNorm_eq_norm`](14-finite_and_localNorm_eq_norm.md) | lemma | 365–410 | — | — | ⬜ | *not described yet* |
| 15 | [`_root_.New.IsPadicAt.below`](15-_root_.New.IsPadicAt.below.md) | lemma | 413–440 | — | — | ⬜ | *not described yet* |
| 16 | [`_root_.New.IsNormCompatible`](16-_root_.New.IsNormCompatible.md) | structure | 443–463 | — | — | ⬜ | *not described yet* |
| 17 | [`localArtin_localNorm_eq_of_isCompletionEmb`](17-localArtin_localNorm_eq_of_isCompletionEmb.md) | lemma | 466–550 | — | — | ⬜ | *not described yet* |
| 18 | [`isNormCompatible`](18-isNormCompatible.md) | lemma | 553–619 | — | — | ⬜ | *not described yet* |
| 19 | [`localArtin_localNorm`](19-localArtin_localNorm.md) | lemma | 622–631 | — | — | ⬜ | *not described yet* |
| 20 | [`denseRange_localArtin`](20-denseRange_localArtin.md) | lemma | 634–654 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_isFrob_localArtin_eq_inv`](21-exists_isFrob_localArtin_eq_inv.md) | lemma | 657–669 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_mem_inertiaGroup_localArtin_eq`](22-exists_mem_inertiaGroup_localArtin_eq.md) | lemma | 672–683 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_localArtin_eq_of_isFrob_pow`](23-exists_localArtin_eq_of_isFrob_pow.md) | lemma | 686–739 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `exists_localArtin_eq_of_mem_inertiaGroup`, `exists_localArtin_eq_of_isFrob`, `exists_localArtin_eq`](24-exists_localArtin_eq_of_mem_inertiaGroup-and-2-more.md) | theorems | 742–774 | — | — | ⬜ | *not described yet* |
| 25 | [`artinAt_eq_of_localArtin_eq`](25-artinAt_eq_of_localArtin_eq.md) | lemma | 777–809 | — | — | ⬜ | *not described yet* |
| 26 | [`abelianLift_artinAt`](26-abelianLift_artinAt.md) | lemma | 812–822 | — | — | ⬜ | *not described yet* |
| 27 | [`abelianLift_artinAt_principal`](27-abelianLift_artinAt_principal.md) | lemma | 825–838 | — | — | ⬜ | *not described yet* |
| 28 | [`abelianLift_artinAt_eq_one_iff`](28-abelianLift_artinAt_eq_one_iff.md) | lemma | 841–852 | — | — | ⬜ | *not described yet* |
| 29 | [`valuation_smul_div_sub_lt_one`](29-valuation_smul_div_sub_lt_one.md) | lemma | 855–940 | — | — | ⬜ | *not described yet* |
| 30 | [`valuation_sub_lt_one_iff_of_localArtin_eq`](30-valuation_sub_lt_one_iff_of_localArtin_eq.md) | lemma | 943–984 | — | — | ⬜ | *not described yet* |
| 31 | [`IsTameGenerator`](31-IsTameGenerator.md) | def | 987–992 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_tameGenerator`](32-exists_tameGenerator.md) | lemma | 995–1050 | — | — | ⬜ | *not described yet* |
| 33 | [`tameGenerator`](33-tameGenerator.md) | def | 1053–1055 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `exists_isPrimitiveRoot_tameGenerator_smul_div`, `isTameGenerator_tameGenerator`](34-exists_isPrimitiveRoot_tameGenerator_smul_div-and-1-more.md) | theorems | 1058–1068 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_eq_pow_and_apply_conj_eq_pow`](35-exists_eq_pow_and_apply_conj_eq_pow.md) | lemma | 1071–1103 | — | — | ⬜ | *not described yet* |
| 36 | [`tame_inertia`](36-tame_inertia.md) | lemma | 1106–1118 | — | — | ⬜ | *not described yet* |
| 37 | [`IsTameUnit`](37-IsTameUnit.md) | structure | 1121–1133 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_isTameUnit`](38-exists_isTameUnit.md) | lemma | 1136–1178 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/IdeleModulus.lean`](../../../Adelic/Adeles/IdeleModulus.lean/README.md) · [`src/Lib/ClassField/LocalDuality/DualityInequality.lean`](../../LocalDuality/DualityInequality.lean/README.md) · [`src/Lib/ClassField/Places/TameInertia.lean`](../../Places/TameInertia.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Global/ArtinMap.lean`](../../Global/ArtinMap.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/AlgebraicValues.lean`](../../HeckeCharacter/AlgebraicValues.lean/README.md)
<!-- /frag:index -->
