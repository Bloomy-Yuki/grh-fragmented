<!-- frag:readme file src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean -->
# `src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 802 · **Fragments:** 42 · **Reviewed:** 0/42 · **Source:** [ContinuousCocycles.lean](../../../../../../src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`instance (priority`](02-instance-priority.md) | instance | 65–66 | — | — | ⬜ | *not described yet* |
| 3 | [`Z1`](03-Z1.md) | def | 69–77 | — | — | ⬜ | *not described yet* |
| 4 | [`coboundaryMap`](04-coboundaryMap.md) | abbrev | 80–82 | — | — | ⬜ | *not described yet* |
| 5 | [`Z2`](05-Z2.md) | def | 85–94 | — | — | ⬜ | *not described yet* |
| 6 | [`B2`](06-B2.md) | def | 97–106 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `H2`, `pairMapZ1`](07-H2-and-1-more.md) | definitions | 109–126 | — | — | ⬜ | *not described yet* |
| 8 | [`pairMapH2`](08-pairMapH2.md) | def | 129–140 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `actionRep`, `charRep`, `QZ`, `instance : TopologicalSpace QZ`, `instance : DiscreteTopology QZ`, `QZ.mk`, `QZ.fracRep`, `QZ.carry`](09-actionRep-and-7-more.md) | definitions | 143–202 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `QZ.mk_fracRep`, `QZ.fracRep_mk`, `QZ.fracRep_add`, `QZ.cast_carry`](10-QZ.mk_fracRep-and-3-more.md) | theorems | 205–222 | — | — | ⬜ | *not described yet* |
| 11 | [`QZ.carry_add_add_carry`](11-QZ.carry_add_add_carry.md) | lemma | 225–233 | — | — | ⬜ | *not described yet* |
| 12 | [`QZChar`](12-QZChar.md) | abbrev | 236–241 | — | — | ⬜ | *not described yet* |
| 13 | [`QZChar.apply_mul`](13-QZChar.apply_mul.md) | lemma | 244–247 | — | — | ⬜ | *not described yet* |
| 14 | [`carry_smul_mem_Z2`](14-carry_smul_mem_Z2.md) | lemma | 250–266 | — | — | ⬜ | *not described yet* |
| 15 | [`cyclicClass`](15-cyclicClass.md) | def | 269–294 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `IsUniformiser`, `fixedFieldOf`, `cyclotomicCharMod`, `QZChar.toHom`, `QZChar.ker`](16-IsUniformiser-and-4-more.md) | definitions | 297–347 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `QZChar.toHom_apply`, `QZChar.mem_ker_iff`, `QZChar.isClosed_ker`](17-QZChar.toHom_apply-and-2-more.md) | theorems | 350–364 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `QZChar.abelianLift`, `DiscreteUnits.ofBase`, `residueCard`, `ordRat`](18-QZChar.abelianLift-and-3-more.md) | definitions | 367–412 | — | — | ⬜ | *not described yet* |
| 19 | [`valuation_pow_eq_iff_mul_ordRat_eq_of_exists`](19-valuation_pow_eq_iff_mul_ordRat_eq_of_exists.md) | lemma | 415–423 | — | — | ⬜ | *not described yet* |
| 20 | [`IsClassOfInvariant`](20-IsClassOfInvariant.md) | def | 426–438 | — | — | ⬜ | *not described yet* |
| 21 | [`Cohomology.classOfInvariant`](21-Cohomology.classOfInvariant.md) | def | 441–446 | — | — | ⬜ | *not described yet* |
| 22 | [`Cohomology.isClassOfInvariant_classOfInvariant_of_exists`](22-Cohomology.isClassOfInvariant_classOfInvariant_of_exists.md) | lemma | 449–455 | — | — | ⬜ | *not described yet* |
| 23 | [`IsLocalArtin`](23-IsLocalArtin.md) | def | 458–469 | — | — | ⬜ | *not described yet* |
| 24 | [`localArtin`](24-localArtin.md) | def | 472–484 | — | — | ⬜ | *not described yet* |
| 25 | [`isLocalArtin_localArtin_comp_of_exists`](25-isLocalArtin_localArtin_comp_of_exists.md) | lemma | 487–495 | — | — | ⬜ | *not described yet* |
| 26 | [`placeOver`](26-placeOver.md) | def | 498–501 | — | — | ⬜ | *not described yet* |
| 27 | [`isPlaceOver_placeOver_of_exists`](27-isPlaceOver_placeOver_of_exists.md) | lemma | 504–513 | — | — | ⬜ | *not described yet* |
| 28 | [`New.DiscreteModule`](28-New.DiscreteModule.md) | structure | 516–551 | — | — | ⬜ | *not described yet* |
| 29 | [`New.subgroupIncl`](29-New.subgroupIncl.md) | def | 554–557 | — | — | ⬜ | *not described yet* |
| 30 | [Short definitions: `instance : CoeSort (DiscreteModule R Γ) Type`, `Hom`, `coboundary`, `H0`, `H2`, `restrictAlong`, `restrictTo`, `resH2`, `Hom.mapH2`, `IsShortExact`](30-instance-CoeSort-DiscreteModule-R-Type-and-9-more.md) | definitions | 560–623 | — | — | ⬜ | *not described yet* |
| 31 | [`IsShortExact.restrictAlong`](31-IsShortExact.restrictAlong.md) | lemma | 626–634 | — | — | ⬜ | *not described yet* |
| 32 | [`submodule`](32-submodule.md) | abbrev | 637–639 | — | — | ⬜ | *not described yet* |
| 33 | [`discreteTopology_quotient`](33-discreteTopology_quotient.md) | lemma | 642–644 | — | — | ⬜ | *not described yet* |
| 34 | [`quotient`](34-quotient.md) | abbrev | 647–654 | — | — | ⬜ | *not described yet* |
| 35 | [`isShortExact_submodule`](35-isShortExact_submodule.md) | lemma | 657–665 | — | — | ⬜ | *not described yet* |
| 36 | [Short definitions: `funModule`, `const`](36-funModule-and-1-more.md) | definitions | 668–686 | — | — | ⬜ | *not described yet* |
| 37 | [`sum`](37-sum.md) | def | 689–698 | — | — | ⬜ | *not described yet* |
| 38 | [`Hom.mapZ1`](38-Hom.mapZ1.md) | abbrev | 701–725 | — | — | ⬜ | *not described yet* |
| 39 | [`card_eq_mul_of_exact`](39-card_eq_mul_of_exact.md) | lemma | 728–739 | — | — | ⬜ | *not described yet* |
| 40 | [`IsShortExact.card_eq_card_mul_card`](40-IsShortExact.card_eq_card_mul_card.md) | lemma | 742–751 | — | — | ⬜ | *not described yet* |
| 41 | [`mem_Z1_of_injective_of_comp_mem_Z1`](41-mem_Z1_of_injective_of_comp_mem_Z1.md) | lemma | 754–769 | — | — | ⬜ | *not described yet* |
| 42 | [`Hom.card_eq_card_comap_mul_card_map`](42-Hom.card_eq_card_comap_mul_card_map.md) | lemma | 772–802 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/GaloisDefs.lean`](../../Places/GaloisDefs.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Places/ProfiniteGalois.lean`](../../Places/ProfiniteGalois.lean/README.md) · [`src/Lib/General/Algebra/CartanMap.lean`](../../../General/Algebra/CartanMap.lean/README.md) · [`src/Lib/General/Groups/ProfiniteCharacters.lean`](../../../General/Groups/ProfiniteCharacters.lean/README.md)
<!-- /frag:index -->
