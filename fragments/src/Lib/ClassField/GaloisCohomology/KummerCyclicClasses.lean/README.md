<!-- frag:readme file src/Lib/ClassField/GaloisCohomology/KummerCyclicClasses.lean -->
# `src/Lib/ClassField/GaloisCohomology/KummerCyclicClasses.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 793 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [KummerCyclicClasses.lean](../../../../../../src/Lib/ClassField/GaloisCohomology/KummerCyclicClasses.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [`ext`](02-ext.md) | lemma | 78–79 | — | — | ⬜ | *not described yet* |
| 3 | [`ofNeZero`](03-ofNeZero.md) | def | 82–84 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `val_ofNeZero`, `val_unitsRep`, `val_ofBase`](04-val_ofNeZero-and-2-more.md) | theorems | 87–98 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_nsmul`](05-exists_nsmul.md) | lemma | 101–109 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `unitsModule`, `instance [Finite A] : Finite (A →+ DiscreteUnits Ω)`, `instance : DivisibleBy (DiscreteUnits Ω) ℤ`, `pairingAnnihilator`](06-unitsModule-and-3-more.md) | definitions | 112–161 | — | — | ⬜ | *not described yet* |
| 7 | [`index_ker_flip_dvd`](07-index_ker_flip_dvd.md) | lemma | 164–178 | — | — | ⬜ | *not described yet* |
| 8 | [`card_pairingAnnihilator_mul_card`](08-card_pairingAnnihilator_mul_card.md) | lemma | 181–196 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `instance : TopologicalSpace (A →+ B)`, `instance : DiscreteTopology (A →+ B)`](09-instance-TopologicalSpace-A-B-and-1-more.md) | definitions | 199–205 | — | — | ⬜ | *not described yet* |
| 10 | [`DiscreteModule.cartierDual`](10-DiscreteModule.cartierDual.md) | abbrev | 208–224 | — | — | ⬜ | *not described yet* |
| 11 | [`cupProduct`](11-cupProduct.md) | def | 227–244 | — | — | ⬜ | *not described yet* |
| 12 | [`DiscreteModule.evalCup`](12-DiscreteModule.evalCup.md) | abbrev | 247–251 | — | — | ⬜ | *not described yet* |
| 13 | [`cupProduct_flip`](13-cupProduct_flip.md) | lemma | 254–286 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Period.mem_span_fixed`](14-New.Period.mem_span_fixed.md) | lemma | 289–349 | — | — | ⬜ | *not described yet* |
| 15 | [`isGalois_fixedFieldOf`](15-isGalois_fixedFieldOf.md) | instance | 352–375 | — | — | ⬜ | *not described yet* |
| 16 | [`mk_eq_neg_cyclicClass_ofZModCocycle`](16-mk_eq_neg_cyclicClass_ofZModCocycle.md) | lemma | 378–405 | — | — | ⬜ | *not described yet* |
| 17 | [`hilbert90_unitsRep`](17-hilbert90_unitsRep.md) | lemma | 408–441 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_kummer_cocycle`](18-exists_kummer_cocycle.md) | lemma | 444–488 | — | — | ⬜ | *not described yet* |
| 19 | [`IsProGalois.of_fixingSubgroup_eq`](19-IsProGalois.of_fixingSubgroup_eq.md) | lemma | 491–526 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_carry_eq_one_sub_ite`](20-exists_carry_eq_one_sub_ite.md) | lemma | 529–550 | — | — | ⬜ | *not described yet* |
| 21 | [`hilbert90_funModule`](21-hilbert90_funModule.md) | lemma | 553–561 | — | — | ⬜ | *not described yet* |
| 22 | [`QZChar.exists_eq_cyclicClass_of_resH2_eq_zero`](22-QZChar.exists_eq_cyclicClass_of_resH2_eq_zero.md) | lemma | 564–642 | — | — | ⬜ | *not described yet* |
| 23 | [`QZChar.exists_corestrictH0_eq_of_cyclicClass_eq_zero`](23-QZChar.exists_corestrictH0_eq_of_cyclicClass_eq_zero.md) | lemma | 645–711 | — | — | ⬜ | *not described yet* |
| 24 | [`QZChar.cyclicClass_spec`](24-QZChar.cyclicClass_spec.md) | lemma | 714–742 | — | — | ⬜ | *not described yet* |
| 25 | [`corestrictH0_ofBase_eq_norm`](25-corestrictH0_ofBase_eq_norm.md) | lemma | 745–773 | — | — | ⬜ | *not described yet* |
| 26 | [`cyclicClass_eq_zero_iff_norm`](26-cyclicClass_eq_zero_iff_norm.md) | lemma | 776–793 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Hecke/ClassSums.lean`](../../../Adelic/Hecke/ClassSums.lean/README.md) · [`src/Lib/ClassField/GaloisCohomology/ShapiroCorestriction.lean`](../ShapiroCorestriction.lean/README.md) · [`src/Lib/ClassField/Places/LocalFields.lean`](../../Places/LocalFields.lean/README.md)

**Used by files:** [`src/Lib/ClassField/HeckeCharacter/Basic.lean`](../../HeckeCharacter/Basic.lean/README.md) · [`src/Lib/ClassField/LocalDuality/KummerFiniteness.lean`](../../LocalDuality/KummerFiniteness.lean/README.md) · [`src/Lib/ClassField/Places/TameInertia.lean`](../../Places/TameInertia.lean/README.md)
<!-- /frag:index -->
