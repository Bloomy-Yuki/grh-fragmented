<!-- frag:readme file src/Lib/ClassField/HeckeCharacter/Basic.lean -->
# `src/Lib/ClassField/HeckeCharacter/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 902 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [Basic.lean](../../../../../../src/Lib/ClassField/HeckeCharacter/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`circleChar_inv_apply`](02-circleChar_inv_apply.md) | lemma | 60–61 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `charsTrivialOnPrincipal`, `HeckeChar`, `AutChar`, `HeckeChar.finPart`, `HeckeChar.atUniformizer`](03-charsTrivialOnPrincipal-and-4-more.md) | definitions | 64–95 | — | — | ⬜ | *not described yet* |
| 4 | [`divStar`](04-divStar.md) | def | 98–106 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `coe_divStar`, `comp_divStar_mem_charsTrivialOnPrincipal`](05-coe_divStar-and-1-more.md) | theorems | 109–119 | — | — | ⬜ | *not described yet* |
| 6 | [`AutChar.baseChange`](06-AutChar.baseChange.md) | def | 122–127 | — | — | ⬜ | *not described yet* |
| 7 | [`AutChar.baseChange_toUnits`](07-AutChar.baseChange_toUnits.md) | lemma | 130–135 | — | — | ⬜ | *not described yet* |
| 8 | [`AutChar.HasWeight`](08-AutChar.HasWeight.md) | class | 138–151 | — | — | ⬜ | *not described yet* |
| 9 | [`rationalU1`](09-rationalU1.md) | def | 154–178 | — | — | ⬜ | *not described yet* |
| 10 | [`integralU1`](10-integralU1.md) | def | 181–194 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `mem_integralU1_iff`, `reduceAt_eq_one_iff`](11-mem_integralU1_iff-and-1-more.md) | theorems | 197–209 | — | — | ⬜ | *not described yet* |
| 12 | [`isOpen_integralU1`](12-isOpen_integralU1.md) | lemma | 212–222 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_integralU1_of_snd_eq_one`](13-mem_integralU1_of_snd_eq_one.md) | lemma | 225–228 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_snd_div_divStar_finIdeleIncl_eq_one`](14-exists_snd_div_divStar_finIdeleIncl_eq_one.md) | lemma | 231–255 | — | — | ⬜ | *not described yet* |
| 15 | [`divStar_eq_of_eq_mul_star`](15-divStar_eq_of_eq_mul_star.md) | lemma | 258–265 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_eq_mul_star`](16-exists_eq_mul_star.md) | theorem | 268–276 | — | — | ⬜ | *not described yet* |
| 17 | [`divStar_surjective`](17-divStar_surjective.md) | lemma | 279–297 | — | — | ⬜ | *not described yet* |
| 18 | [`AutChar.baseChange_injective`](18-AutChar.baseChange_injective.md) | lemma | 300–307 | — | — | ⬜ | *not described yet* |
| 19 | [`reduceU1`](19-reduceU1.md) | def | 310–317 | — | — | ⬜ | *not described yet* |
| 20 | [`divStar_principalIdele_mem_sup`](20-divStar_principalIdele_mem_sup.md) | lemma | 320–332 | — | — | ⬜ | *not described yet* |
| 21 | [`divStar_mem_integralU1_empty`](21-divStar_mem_integralU1_empty.md) | lemma | 335–346 | — | — | ⬜ | *not described yet* |
| 22 | [`AdelicU1ClassGroup`](22-AdelicU1ClassGroup.md) | abbrev | 349–354 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_mk_divStar_eq`](23-exists_mk_divStar_eq.md) | lemma | 357–364 | — | — | ⬜ | *not described yet* |
| 24 | [`finite_u1_classGroup`](24-finite_u1_classGroup.md) | instance | 367–382 | — | — | ⬜ | *not described yet* |
| 25 | [`card_u1_classGroup_dvd_classNumber`](25-card_u1_classGroup_dvd_classNumber.md) | lemma | 385–415 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `mem_integralU1_empty_of_snd_mem_Ô`, `snd_mem_Ô_of_mem_integralU1`, `reduceAt_eq_one_of_mem_integralU1`, `val_reduceU1`, `isUnit_reduceAt_unitary`, `norm_map_unitary`, `norm_unitary_fst`](26-mem_integralU1_empty_of_snd_mem_O-and-6-more.md) | theorems | 418–485 | — | — | ⬜ | *not described yet* |
| 27 | [`pow_torsionOrder_eq_one`](27-pow_torsionOrder_eq_one.md) | lemma | 488–502 | — | — | ⬜ | *not described yet* |
| 28 | [`finprod_tame_eq_prod_reduceU1`](28-finprod_tame_eq_prod_reduceU1.md) | lemma | 505–521 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_unitary_of_mem_rationalU1`](29-exists_unitary_of_mem_rationalU1.md) | lemma | 524–534 | — | — | ⬜ | *not described yet* |
| 30 | [`eq_of_mem_integralU1`](30-eq_of_mem_integralU1.md) | lemma | 537–556 | — | — | ⬜ | *not described yet* |
| 31 | [`HasWeight.one`](31-HasWeight.one.md) | instance | 559–562 | — | — | ⬜ | *not described yet* |
| 32 | [`HasWeight.mul`](32-HasWeight.mul.md) | lemma | 565–590 | — | — | ⬜ | *not described yet* |
| 33 | [`HasWeight.inv`](33-HasWeight.inv.md) | instance | 593–596 | — | — | ⬜ | *not described yet* |
| 34 | [`HasWeight.zpow`](34-HasWeight.zpow.md) | lemma | 599–607 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_hasWeight`](35-exists_hasWeight.md) | lemma | 610–648 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_hasWeight_of_prod_eq_one`](36-exists_hasWeight_of_prod_eq_one.md) | lemma | 651–684 | — | — | ⬜ | *not described yet* |
| 37 | [`tameChars`](37-tameChars.md) | def | 687–693 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_mem_tameChars`](38-exists_mem_tameChars.md) | lemma | 696–737 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_classGroup_char_eq_of_hasWeight_zero`](39-exists_classGroup_char_eq_of_hasWeight_zero.md) | lemma | 740–754 | — | — | ⬜ | *not described yet* |
| 40 | [`finite_tameChars`](40-finite_tameChars.md) | instance | 757–772 | — | — | ⬜ | *not described yet* |
| 41 | [`finite_setOf_hasWeight`](41-finite_setOf_hasWeight.md) | lemma | 775–792 | — | — | ⬜ | *not described yet* |
| 42 | [`HasWeight.isOfFinOrder_apply`](42-HasWeight.isOfFinOrder_apply.md) | lemma | 795–802 | — | — | ⬜ | *not described yet* |
| 43 | [`HasWeight.exists_pow_eq_prod`](43-HasWeight.exists_pow_eq_prod.md) | lemma | 805–845 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_conj`](44-exists_conj.md) | lemma | 848–902 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GaloisCohomology/KummerCyclicClasses.lean`](../../GaloisCohomology/KummerCyclicClasses.lean/README.md) · [`src/Lib/ClassField/Places/Ideles.lean`](../../Places/Ideles.lean/README.md) · [`src/Lib/GaloisRep/Hilbert90/UnitaryGroups.lean`](../../../GaloisRep/Hilbert90/UnitaryGroups.lean/README.md)

**Used by files:** [`src/Lib/Weil/Construction/WeilData.lean`](../../../Weil/Construction/WeilData.lean/README.md)
<!-- /frag:index -->
