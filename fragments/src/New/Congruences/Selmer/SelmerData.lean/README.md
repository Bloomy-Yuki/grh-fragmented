<!-- frag:readme file src/New/Congruences/Selmer/SelmerData.lean -->
# `src/New/Congruences/Selmer/SelmerData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 788 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [SelmerData.lean](../../../../../../src/New/Congruences/Selmer/SelmerData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`conjDualHom`](02-conjDualHom.md) | def | 62–75 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `congruenceTerm`, `localTerm`, `placeTerms`, `firstPrimeTerms`](03-congruenceTerm-and-3-more.md) | definitions | 78–105 | — | — | ⬜ | *not described yet* |
| 4 | [`SelmerDatum`](04-SelmerDatum.md) | structure | 108–161 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `globalTerm`, `placesTerm`, `firstPrimeTerm`, `localTerms`, `β`](05-globalTerm-and-4-more.md) | definitions | 164–190 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `β_ne_top`, `isUnit_ζ_sub_one`](06-_ne_top-and-1-more.md) | theorems | 193–198 | — | — | ⬜ | *not described yet* |
| 7 | [`localRelations`](07-localRelations.md) | def | 201–205 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_obeying_localRelations_iff`](08-mem_obeying_localRelations_iff.md) | lemma | 208–218 | — | — | ⬜ | *not described yet* |
| 9 | [`coboundary_mem_obeying_localRelations`](09-coboundary_mem_obeying_localRelations.md) | lemma | 221–235 | — | — | ⬜ | *not described yet* |
| 10 | [`length_localCocycles_le_finrank_mul`](10-length_localCocycles_le_finrank_mul.md) | lemma | 238–251 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `classRelations`, `tiedSelmer`](11-classRelations-and-1-more.md) | definitions | 254–269 | — | — | ⬜ | *not described yet* |
| 12 | [`apply_γ_eq_zero`](12-apply_-_eq_zero.md) | lemma | 272–280 | — | — | ⬜ | *not described yet* |
| 13 | [`evalConjPair`](13-evalConjPair.md) | def | 283–297 | — | — | ⬜ | *not described yet* |
| 14 | [`evalConjPair_apply`](14-evalConjPair_apply.md) | lemma | 300–301 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_selmerZ1_of_mem_selmerModule`](15-mem_selmerZ1_of_mem_selmerModule.md) | lemma | 304–327 | — | — | ⬜ | *not described yet* |
| 16 | [`IsNewAuxiliaryPrime`](16-IsNewAuxiliaryPrime.md) | structure | 330–373 | — | — | ⬜ | *not described yet* |
| 17 | [`IsTiedPrimes.character_tameGenerator_eq_ite`](17-IsTiedPrimes.character_tameGenerator_eq_ite.md) | lemma | 376–391 | — | — | ⬜ | *not described yet* |
| 18 | [`IsTiedPrimes.insert_of_isNewAuxiliaryPrime`](18-IsTiedPrimes.insert_of_isNewAuxiliaryPrime.md) | lemma | 394–437 | — | — | ⬜ | *not described yet* |
| 19 | [`smul_mem_span_of_forall_smul_mem`](19-smul_mem_span_of_forall_smul_mem.md) | lemma | 440–451 | — | — | ⬜ | *not described yet* |
| 20 | [`eq_top_of_stable_of_isUnit`](20-eq_top_of_stable_of_isUnit.md) | lemma | 454–476 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `ρ_γ`, `ρ_conjGal_γ_inv`, `cyclotomicChar_γ`](21-_-and-2-more.md) | theorems | 479–498 | — | — | ⬜ | *not described yet* |
| 22 | [`sahGroup`](22-sahGroup.md) | def | 501–505 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `commutator_γ_mem`, `commutator_conjGal_γ_mem`, `sahGroup_le`](23-commutator_-_mem-and-2-more.md) | theorems | 508–519 | — | — | ⬜ | *not described yet* |
| 24 | [`instance : T.sahGroup.Normal`](24-instance-T.sahGroup.Normal.md) | instance | 522–531 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `conjGal_mem_sahGroup`, `map_eq_one_of_mem_sahGroup`](25-conjGal_mem_sahGroup-and-1-more.md) | theorems | 534–548 | — | — | ⬜ | *not described yet* |
| 26 | [`ρ_eq_one_of_mem_sahGroup`](26-_eq_one_of_mem_sahGroup.md) | lemma | 551–561 | — | — | ⬜ | *not described yet* |
| 27 | [`sahGroup_le_normalClosure`](27-sahGroup_le_normalClosure.md) | lemma | 564–580 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `bijective_γ_smul_sub`, `cocycle_conj_of_fixed`](28-bijective_-_smul_sub-and-1-more.md) | theorems | 583–600 | — | — | ⬜ | *not described yet* |
| 29 | [`cocycle_commutator_γ`](29-cocycle_commutator_.md) | lemma | 603–611 | — | — | ⬜ | *not described yet* |
| 30 | [`cocycle_eq_zero_of_sahGroup`](30-cocycle_eq_zero_of_sahGroup.md) | lemma | 614–624 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_mem_sahGroup_isUnit_apply`](31-exists_mem_sahGroup_isUnit_apply.md) | lemma | 627–650 | — | — | ⬜ | *not described yet* |
| 32 | [`span_image_sahGroup_eq_top`](32-span_image_sahGroup_eq_top.md) | lemma | 653–679 | — | — | ⬜ | *not described yet* |
| 33 | [`length_torsionBy_pi_quot_le`](33-length_torsionBy_pi_quot_le.md) | lemma | 682–697 | — | — | ⬜ | *not described yet* |
| 34 | [`span_range_smul_single_eq_top`](34-span_range_smul_single_eq_top.md) | lemma | 700–711 | — | — | ⬜ | *not described yet* |
| 35 | [`length_torsionBy_characterModule_le`](35-length_torsionBy_characterModule_le.md) | lemma | 714–734 | — | — | ⬜ | *not described yet* |
| 36 | [`smul_apply_eq_zero_of_mem_conjDualHom`](36-smul_apply_eq_zero_of_mem_conjDualHom.md) | lemma | 737–752 | — | — | ⬜ | *not described yet* |
| 37 | [`congruenceTerm_le`](37-congruenceTerm_le.md) | lemma | 755–788 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GaloisCohomology/TameSelmerCocycles.lean`](../../../../Lib/ClassField/GaloisCohomology/TameSelmerCocycles.lean/README.md) · [`src/Lib/ClassField/GreenbergWiles/SelmerLevels.lean`](../../../../Lib/ClassField/GreenbergWiles/SelmerLevels.lean/README.md) · [`src/Lib/General/NumberTheory/CoefficientRings.lean`](../../../../Lib/General/NumberTheory/CoefficientRings.lean/README.md) · [`src/New/Congruences/Selmer/AuxiliaryPrimes.lean`](../AuxiliaryPrimes.lean/README.md)

**Used by files:** [`src/New/Congruences/Selmer/Count.lean`](../Count.lean/README.md) · [`src/New/Congruences/Selmer/MainSummands.lean`](../MainSummands.lean/README.md) · [`src/New/Congruences/Selmer/OneSystem.lean`](../OneSystem.lean/README.md)
<!-- /frag:index -->
