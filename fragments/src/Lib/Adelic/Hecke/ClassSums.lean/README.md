<!-- frag:readme file src/Lib/Adelic/Hecke/ClassSums.lean -->
# `src/Lib/Adelic/Hecke/ClassSums.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 892 · **Fragments:** 43 · **Reviewed:** 0/43 · **Source:** [ClassSums.lean](../../../../../../src/Lib/Adelic/Hecke/ClassSums.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`rightStabilizer`](02-rightStabilizer.md) | def | 59–66 | — | — | ⬜ | *not described yet* |
| 3 | [`mem_rightStabilizer`](03-mem_rightStabilizer.md) | lemma | 69–70 | — | — | ⬜ | *not described yet* |
| 4 | [`classIntegral`](04-classIntegral.md) | def | 73–80 | — | — | ⬜ | *not described yet* |
| 5 | [`HasFiniteType`](05-HasFiniteType.md) | class | 83–93 | — | — | ⬜ | *not described yet* |
| 6 | [`surjective_doubleCoset_mk_mul`](06-surjective_doubleCoset_mk_mul.md) | lemma | 96–120 | — | — | ⬜ | *not described yet* |
| 7 | [`smoothInvariants`](07-smoothInvariants.md) | def | 123–125 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_transporter`](08-exists_transporter.md) | lemma | 128–153 | — | — | ⬜ | *not described yet* |
| 9 | [`card_classAut_out`](09-card_classAut_out.md) | lemma | 156–171 | — | — | ⬜ | *not described yet* |
| 10 | [`classIntegral_const_mul`](10-classIntegral_const_mul.md) | lemma | 174–182 | — | — | ⬜ | *not described yet* |
| 11 | [`classIntegral_eq_classSum`](11-classIntegral_eq_classSum.md) | lemma | 185–191 | — | — | ⬜ | *not described yet* |
| 12 | [`apply_doubleCoset_out`](12-apply_doubleCoset_out.md) | lemma | 194–200 | — | — | ⬜ | *not described yet* |
| 13 | [`HasFiniteType.of_le`](13-HasFiniteType.of_le.md) | lemma | 203–220 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `card_classes_eq_classSum`, `classIntegral_mem_nsmul`](14-card_classes_eq_classSum-and-1-more.md) | theorems | 223–242 | — | — | ⬜ | *not described yet* |
| 15 | [`classSum_pos`](15-classSum_pos.md) | lemma | 245–254 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `classSum_one_pos`, `map_classSum`, `classSum_sum`](16-classSum_one_pos-and-2-more.md) | theorems | 257–270 | — | — | ⬜ | *not described yet* |
| 17 | [`card_filter_out_inv_mul_mem_eq_one`](17-card_filter_out_inv_mul_mem_eq_one.md) | lemma | 273–285 | — | — | ⬜ | *not described yet* |
| 18 | [`classSum_eq_relIndex_smul`](18-classSum_eq_relIndex_smul.md) | lemma | 288–352 | — | — | ⬜ | *not described yet* |
| 19 | [`classSum_one_of_le`](19-classSum_one_of_le.md) | lemma | 355–360 | — | — | ⬜ | *not described yet* |
| 20 | [`classIntegral_eq_classSum_mul`](20-classIntegral_eq_classSum_mul.md) | lemma | 363–390 | — | — | ⬜ | *not described yet* |
| 21 | [`classIntegral_eq_inv_smul_classSum`](21-classIntegral_eq_inv_smul_classSum.md) | lemma | 393–399 | — | — | ⬜ | *not described yet* |
| 22 | [`classIntegral_sum`](22-classIntegral_sum.md) | lemma | 402–441 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `classIntegral_add`, `classIntegral_map_mul_right`](23-classIntegral_add-and-1-more.md) | theorems | 444–472 | — | — | ⬜ | *not described yet* |
| 24 | [`smoothFunctions`](24-smoothFunctions.md) | def | 475–493 | — | — | ⬜ | *not described yet* |
| 25 | [`New.card_filter_smul_eq_ite_card_classAut`](25-New.card_filter_smul_eq_ite_card_classAut.md) | lemma | 496–539 | — | — | ⬜ | *not described yet* |
| 26 | [`New.classSum_ite_card_classAut`](26-New.classSum_ite_card_classAut.md) | lemma | 542–551 | — | — | ⬜ | *not described yet* |
| 27 | [`New.indicator_orbit_eq_sum`](27-New.indicator_orbit_eq_sum.md) | lemma | 554–589 | — | — | ⬜ | *not described yet* |
| 28 | [`New.classSum_card_orbit`](28-New.classSum_card_orbit.md) | lemma | 592–627 | — | — | ⬜ | *not described yet* |
| 29 | [`IsUnitary`](29-IsUnitary.md) | structure | 630–657 | — | — | ⬜ | *not described yet* |
| 30 | [`IsUnitary.adjoint_eq_inv`](30-IsUnitary.adjoint_eq_inv.md) | lemma | 660–666 | — | — | ⬜ | *not described yet* |
| 31 | [Short definitions: `IsSmoothRep`, `instance : Module ℚ V`, `instance : Unique (DoubleCoset.Quotient ({1} : Set G) (Set.…`, `instance [CompactSpace G] : HasFiniteType (⊥ : Subgroup G) ⊤`](31-IsSmoothRep-and-3-more.md) | definitions | 669–696 | — | — | ⬜ | *not described yet* |
| 32 | [`orbit_mem_smoothInvariants`](32-orbit_mem_smoothInvariants.md) | lemma | 699–717 | — | — | ⬜ | *not described yet* |
| 33 | [`compactMean`](33-compactMean.md) | def | 720–729 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `map_compactMean`, `apply_compactMean`, `compactMean_apply`](34-map_compactMean-and-2-more.md) | theorems | 732–757 | — | — | ⬜ | *not described yet* |
| 35 | [`map_compactMean_of_const`](35-map_compactMean_of_const.md) | lemma | 760–768 | — | — | ⬜ | *not described yet* |
| 36 | [`map_compactMean_of_factor`](36-map_compactMean_of_factor.md) | lemma | 771–781 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `compactMean_mem_levelSpace`, `compactMean_eq_self`](37-compactMean_mem_levelSpace-and-1-more.md) | theorems | 784–789 | — | — | ⬜ | *not described yet* |
| 38 | [`IsUnitary.compactMean_adjoint`](38-IsUnitary.compactMean_adjoint.md) | lemma | 792–809 | — | — | ⬜ | *not described yet* |
| 39 | [`New.sum_mul_out`](39-New.sum_mul_out.md) | lemma | 812–827 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `classSum_comm`, `mul_classSum`, `classSum_mul`](40-classSum_comm-and-2-more.md) | theorems | 830–859 | — | — | ⬜ | *not described yet* |
| 41 | [`smul_classSum_mem`](41-smul_classSum_mem.md) | lemma | 862–871 | — | — | ⬜ | *not described yet* |
| 42 | [`classSum_le_card_mul`](42-classSum_le_card_mul.md) | lemma | 874–881 | — | — | ⬜ | *not described yet* |
| 43 | [`classSum_le_card_mul_sq`](43-classSum_le_card_mul_sq.md) | lemma | 884–892 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Hecke/Basic.lean`](../Basic.lean/README.md) · [`src/Lib/Adelic/QuotientMeasure/Basic.lean`](../../QuotientMeasure/Basic.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GaloisCohomology/KummerCyclicClasses.lean`](../../../ClassField/GaloisCohomology/KummerCyclicClasses.lean/README.md) · [`src/Lib/LocalGL/Iwahori/ParahoricStructure.lean`](../../../LocalGL/Iwahori/ParahoricStructure.lean/README.md)
<!-- /frag:index -->
