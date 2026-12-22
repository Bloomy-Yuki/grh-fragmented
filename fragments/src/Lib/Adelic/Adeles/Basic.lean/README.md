<!-- frag:readme file src/Lib/Adelic/Adeles/Basic.lean -->
# `src/Lib/Adelic/Adeles/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1406 · **Fragments:** 91 · **Reviewed:** 0/91 · **Source:** [Basic.lean](../../../../../../src/Lib/Adelic/Adeles/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`PlaceEmbedding`](02-PlaceEmbedding.md) | class | 67–72 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `instance (priority`, `CMType`, `isIntegral_rat`, `FinPlace`, `𝔸f`, `instance : DecidableEq (InfinitePlace E)`, `𝔸`, `toAdele`, `instance [PlaceEmbedding E] : Coe E (𝔸 E)`, `instance : Coe E (𝔸f E)`](03-instance-priority-and-9-more.md) | definitions | 75–126 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `LocField`, `LocInt`, `instance : CommSemiring (LocInt w)`, `instance : @IsLocalRing (LocInt w) CommRing.toCommSemiring.…`, `ResField`, `FinPlace.q`](04-LocField-and-5-more.md) | definitions | 129–151 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `FinPlace.one_lt_q`, `FinPlace.q_sub_one_pos`, `FinPlace.one_le_q`, `FinPlace.q_pos`, `FinPlace.q_ne_zero`, `FinPlace.q_bounds`](05-FinPlace.one_lt_q-and-5-more.md) | theorems | 154–172 | — | — | ⬜ | *not described yet* |
| 6 | [`uniformizer`](06-uniformizer.md) | def | 175–178 | — | — | ⬜ | *not described yet* |
| 7 | [`v_uniformizer`](07-v_uniformizer.md) | lemma | 181–183 | — | — | ⬜ | *not described yet* |
| 8 | [`evalAt`](08-evalAt.md) | def | 186–187 | — | — | ⬜ | *not described yet* |
| 9 | [`evalAt_apply`](09-evalAt_apply.md) | lemma | 190–190 | — | — | ⬜ | *not described yet* |
| 10 | [`singleAdele`](10-singleAdele.md) | def | 193–200 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `singleAdele_same`, `singleAdele_of_ne`](11-singleAdele_same-and-1-more.md) | theorems | 203–208 | — | — | ⬜ | *not described yet* |
| 12 | [`Ô`](12-O.md) | def | 211–213 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_Ô`](13-mem_O.md) | lemma | 216–217 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `reduceAt`, `instance : MeasurableSpace (LocField w)`, `instance : BorelSpace (LocField w)`, `instance : MeasurableSpace (𝔸f E)`, `instance : BorelSpace (𝔸f E)`, `starRingOfInvolution`](14-reduceAt-and-5-more.md) | definitions | 220–246 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `v_algebraMap_eq_valuation`, `mem_LocInt`, `v_algebraMap_eq_intValuation`, `v_algebraMap_eq_one`, `continuous_v`, `finite_natCast_mem`](15-v_algebraMap_eq_valuation-and-5-more.md) | theorems | 249–280 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `FinPlace.comap`, `FinPlace.below`](16-FinPlace.comap-and-1-more.md) | definitions | 283–294 | — | — | ⬜ | *not described yet* |
| 17 | [`_root_.DenseRange.eq`](17-_root_.DenseRange.eq.md) | lemma | 297–305 | — | — | ⬜ | *not described yet* |
| 18 | [`locMap`](18-locMap.md) | def | 308–318 | — | — | ⬜ | *not described yet* |
| 19 | [`continuous_locMap`](19-continuous_locMap.md) | lemma | 321–323 | — | — | ⬜ | *not described yet* |
| 20 | [`locMap_algebraMap`](20-locMap_algebraMap.md) | lemma | 326–339 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_v_locMap_eq_pow`](21-exists_v_locMap_eq_pow.md) | lemma | 342–358 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `v_locMap_le_one_iff`, `isEquiv_comap_locMap`](22-v_locMap_le_one_iff-and-1-more.md) | theorems | 361–372 | — | — | ⬜ | *not described yet* |
| 23 | [`v_locMap_eq_of_isUnit_log`](23-v_locMap_eq_of_isUnit_log.md) | lemma | 375–385 | — | — | ⬜ | *not described yet* |
| 24 | [`v_locMap_eq_of_surjective`](24-v_locMap_eq_of_surjective.md) | lemma | 388–393 | — | — | ⬜ | *not described yet* |
| 25 | [`tendsto_place_comap_cofinite`](25-tendsto_place_comap_cofinite.md) | lemma | 396–407 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `adeleMap`, `finAdeleIncl`](26-adeleMap-and-1-more.md) | definitions | 410–420 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `adeleMap_apply`, `continuous_adeleMap`, `adeleMap_algebraMap`](27-adeleMap_apply-and-2-more.md) | theorems | 423–439 | — | — | ⬜ | *not described yet* |
| 28 | [`instance : StarRing (𝓞 E)`](28-instance-StarRing-O-E.md) | instance | 442–446 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `coe_star_ringOfIntegers`, `map_star_complex`, `map_star_CM`](29-coe_star_ringOfIntegers-and-2-more.md) | theorems | 449–462 | — | — | ⬜ | *not described yet* |
| 30 | [Short definitions: `instance : InvolutiveStar (FinPlace E)`, `FinPlace.IsSplit`](30-instance-InvolutiveStar-FinPlace-E-and-1-more.md) | definitions | 465–472 | — | — | ⬜ | *not described yet* |
| 31 | [`mem_star_place`](31-mem_star_place.md) | lemma | 475–476 | — | — | ⬜ | *not described yet* |
| 32 | [`HasPrimitiveRoot5040`](32-HasPrimitiveRoot5040.md) | class | 479–492 | — | — | ⬜ | *not described yet* |
| 33 | [`star_mul_self_of_isPrimitiveRoot`](33-star_mul_self_of_isPrimitiveRoot.md) | lemma | 495–503 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `HasPrimitiveRoot5040.exists_isPrimitiveRoot_of_dvd`, `HasPrimitiveRoot5040.exists_mul_self_eq_neg_one`](34-HasPrimitiveRoot5040.exists_isPrimitiveRoot_of_dvd-and-1-more.md) | theorems | 506–522 | — | — | ⬜ | *not described yet* |
| 35 | [`HasPrimitiveRoot5040.exists_add_star_eq_one_mul_star_eq_two`](35-HasPrimitiveRoot5040.exists_add_star_eq_one_mul_star_eq_two.md) | lemma | 525–543 | — | — | ⬜ | *not described yet* |
| 36 | [`HasPrimitiveRoot5040.exists_mul_self_eq_neg_one_and_mul_star_eq_two`](36-HasPrimitiveRoot5040.exists_mul_self_eq_neg_one_and_mul_star.md) | lemma | 546–553 | — | — | ⬜ | *not described yet* |
| 37 | [`HasPrimitiveRoot5040.exists_isUnit_sub_star`](37-HasPrimitiveRoot5040.exists_isUnit_sub_star.md) | lemma | 556–567 | — | — | ⬜ | *not described yet* |
| 38 | [`conjLoc`](38-conjLoc.md) | def | 570–573 | — | — | ⬜ | *not described yet* |
| 39 | [`v_conjLoc`](39-v_conjLoc.md) | lemma | 576–578 | — | — | ⬜ | *not described yet* |
| 40 | [`valuation_star`](40-valuation_star.md) | lemma | 581–590 | — | — | ⬜ | *not described yet* |
| 41 | [Short theorems: `residue_eq_iff_valuation_sub_lt_one`, `algebraMap_ResField_eq_zero`, `isOpen_v_lt`](41-residue_eq_iff_valuation_sub_lt_one-and-2-more.md) | theorems | 593–626 | — | — | ⬜ | *not described yet* |
| 42 | [`exists_int_approx`](42-exists_int_approx.md) | lemma | 629–646 | — | — | ⬜ | *not described yet* |
| 43 | [Short theorems: `algebraMap_ResField_surjective`, `card_ResField`](43-algebraMap_ResField_surjective-and-1-more.md) | theorems | 649–661 | — | — | ⬜ | *not described yet* |
| 44 | [Short definitions: `instFiniteResField`, `instance : ProperSpace (LocField w)`, `compactSpace_LocInt`](44-instFiniteResField-and-2-more.md) | definitions | 664–676 | — | — | ⬜ | *not described yet* |
| 45 | [`isCompact_LocInt`](45-isCompact_LocInt.md) | lemma | 679–680 | — | — | ⬜ | *not described yet* |
| 46 | [`instance : CharZero (LocField w)`](46-instance-CharZero-LocField-w.md) | instance | 683–683 | — | — | ⬜ | *not described yet* |
| 47 | [Short definitions: `instance (priority`, `instance : Countable (FinPlace E)`, `instance : Fact (∀ w : FinPlace E, IsOpen (LocInt w).carrie…`](47-instance-priority-and-2-more.md) | definitions | 686–701 | — | — | ⬜ | *not described yet* |
| 48 | [Short theorems: `isCompact_Ô`, `isOpen_Ô`, `continuous_evalAt`](48-isCompact_O-and-2-more.md) | theorems | 704–722 | — | — | ⬜ | *not described yet* |
| 49 | [`continuous_singleAdele`](49-continuous_singleAdele.md) | lemma | 725–736 | — | — | ⬜ | *not described yet* |
| 50 | [Short theorems: `algebraMap_mem_Ô`, `coe_mem_Ô`, `isUnit_natCast_finAdele`](50-algebraMap_mem_O-and-2-more.md) | theorems | 739–754 | — | — | ⬜ | *not described yet* |
| 51 | [`exists_natCast_smul_mem_of_isCompact`](51-exists_natCast_smul_mem_of_isCompact.md) | lemma | 757–774 | — | — | ⬜ | *not described yet* |
| 52 | [`mem_nhds_zero_finAdele_iff`](52-mem_nhds_zero_finAdele_iff.md) | lemma | 777–785 | — | — | ⬜ | *not described yet* |
| 53 | [`exists_forall_mul_mem_Ô`](53-exists_forall_mul_mem_O.md) | lemma | 788–792 | — | — | ⬜ | *not described yet* |
| 54 | [`exists_mem_nhds_isIntegral_sub_div`](54-exists_mem_nhds_isIntegral_sub_div.md) | lemma | 795–813 | — | — | ⬜ | *not described yet* |
| 55 | [`finAdele_mul_apply`](55-finAdele_mul_apply.md) | lemma | 816–817 | — | — | ⬜ | *not described yet* |
| 56 | [`exists_eq_mul_iff_v_le`](56-exists_eq_mul_iff_v_le.md) | lemma | 820–834 | — | — | ⬜ | *not described yet* |
| 57 | [`instance : Algebra (𝓞 E) (Ô E)`](57-instance-Algebra-O-E-O-E.md) | instance | 837–837 | — | — | ⬜ | *not described yet* |
| 58 | [Short theorems: `coe_algebraMap_Ô`, `exists_forall_sub_mem_asIdeal_pow`](58-coe_algebraMap_O-and-1-more.md) | theorems | 840–853 | — | — | ⬜ | *not described yet* |
| 59 | [`exists_dvd_algebraMap_sub`](59-exists_dvd_algebraMap_sub.md) | lemma | 856–879 | — | — | ⬜ | *not described yet* |
| 60 | [`denseRange_algebraMap_Ô`](60-denseRange_algebraMap_O.md) | lemma | 882–895 | — | — | ⬜ | *not described yet* |
| 61 | [`denseRange_algebraMap_finAdele`](61-denseRange_algebraMap_finAdele.md) | lemma | 898–911 | — | — | ⬜ | *not described yet* |
| 62 | [`exists_sub_mem_Ô`](62-exists_sub_mem_O.md) | lemma | 914–916 | — | — | ⬜ | *not described yet* |
| 63 | [`instance : PolishSpace (𝔸f E)`](63-instance-PolishSpace-Af-E.md) | instance | 919–928 | — | — | ⬜ | *not described yet* |
| 64 | [`instance : StarRing (𝔸f E)`](64-instance-StarRing-Af-E.md) | instance | 931–936 | — | — | ⬜ | *not described yet* |
| 65 | [`finAdele_star_apply`](65-finAdele_star_apply.md) | lemma | 939–942 | — | — | ⬜ | *not described yet* |
| 66 | [`instance : ContinuousStar (𝔸f E)`](66-instance-ContinuousStar-Af-E.md) | instance | 945–945 | — | — | ⬜ | *not described yet* |
| 67 | [Short theorems: `star_algebraMap_finAdele`, `star_toAdele`, `star_mem_Ô`, `finAdele_add_apply`, `finAdele_sub_apply`, `finAdele_neg_apply`, `finAdele_one_apply`, `finAdele_pow_apply`, `finAdele_natCast_apply`, `finAdele_zero_apply`](67-star_algebraMap_finAdele-and-9-more.md) | theorems | 948–1012 | — | — | ⬜ | *not described yet* |
| 68 | [`idele_inv_apply_and_ne_zero`](68-idele_inv_apply_and_ne_zero.md) | lemma | 1015–1018 | — | — | ⬜ | *not described yet* |
| 69 | [`idem`](69-idem.md) | def | 1021–1025 | — | — | ⬜ | *not described yet* |
| 70 | [Short theorems: `reduceAt_algebraMap`, `idem_apply`, `idem_mem_Ô`](70-reduceAt_algebraMap-and-2-more.md) | theorems | 1028–1042 | — | — | ⬜ | *not described yet* |
| 71 | [`reduceAt_idem`](71-reduceAt_idem.md) | lemma | 1045–1054 | — | — | ⬜ | *not described yet* |
| 72 | [Short theorems: `idem_mul_self`, `idem_compl`](72-idem_mul_self-and-1-more.md) | theorems | 1057–1060 | — | — | ⬜ | *not described yet* |
| 73 | [`exists_idele_eq_uniformizer_zpow`](73-exists_idele_eq_uniformizer_zpow.md) | lemma | 1063–1073 | — | — | ⬜ | *not described yet* |
| 74 | [Short theorems: `idem_of_mem`, `idem_of_notMem`, `idem_mul_mem_Ô`, `reduceAt_eq_zero`](74-idem_of_mem-and-3-more.md) | theorems | 1076–1098 | — | — | ⬜ | *not described yet* |
| 75 | [`isUnit_Ô`](75-isUnit_O.md) | lemma | 1101–1109 | — | — | ⬜ | *not described yet* |
| 76 | [`instance : StarRing (Ô E)`](76-instance-StarRing-O-E.md) | instance | 1112–1114 | — | — | ⬜ | *not described yet* |
| 77 | [Short theorems: `coe_star_Ô`, `v_star_apply`, `q_star`, `star_idem`](77-coe_star_O-and-3-more.md) | theorems | 1117–1136 | — | — | ⬜ | *not described yet* |
| 78 | [`star_singleAdele`](78-star_singleAdele.md) | lemma | 1139–1152 | — | — | ⬜ | *not described yet* |
| 79 | [Short theorems: `FinPlace.mem_comap`, `adeleMap_adeleMap`, `adeleMap_id`](79-FinPlace.mem_comap-and-2-more.md) | theorems | 1155–1190 | — | — | ⬜ | *not described yet* |
| 80 | [`FinPlace.comap_surjective`](80-FinPlace.comap_surjective.md) | lemma | 1193–1201 | — | — | ⬜ | *not described yet* |
| 81 | [`FinPlace.exists_gal_comap_eq`](81-FinPlace.exists_gal_comap_eq.md) | lemma | 1204–1220 | — | — | ⬜ | *not described yet* |
| 82 | [Short theorems: `adeleMap_mem_Ô`, `star_eq_adeleMap`, `below_star`, `adeleMap_star`, `adeleMap_injective`](82-adeleMap_mem_O-and-4-more.md) | theorems | 1223–1275 | — | — | ⬜ | *not described yet* |
| 83 | [`adeleAlgebra`](83-adeleAlgebra.md) | instance | 1278–1281 | — | — | ⬜ | *not described yet* |
| 84 | [`algebraMap_eq_finAdeleIncl`](84-algebraMap_eq_finAdeleIncl.md) | lemma | 1284–1285 | — | — | ⬜ | *not described yet* |
| 85 | [`adeleCombination`](85-adeleCombination.md) | abbrev | 1288–1295 | — | — | ⬜ | *not described yet* |
| 86 | [Short theorems: `adeleCombination_repr`, `continuous_adeleCombination`](86-adeleCombination_repr-and-1-more.md) | theorems | 1298–1309 | — | — | ⬜ | *not described yet* |
| 87 | [`apply_mem_of_adeleCombination_mul_traceDual_mem_Ô`](87-apply_mem_of_adeleCombination_mul_traceDual_mem_O.md) | lemma | 1312–1334 | — | — | ⬜ | *not described yet* |
| 88 | [`isInducing_adeleCombination`](88-isInducing_adeleCombination.md) | lemma | 1337–1353 | — | — | ⬜ | *not described yet* |
| 89 | [`isHomeomorph_adeleCombination`](89-isHomeomorph_adeleCombination.md) | lemma | 1356–1368 | — | — | ⬜ | *not described yet* |
| 90 | [`adeleBasis`](90-adeleBasis.md) | def | 1371–1375 | — | — | ⬜ | *not described yet* |
| 91 | [`mem_range_finAdeleIncl_iff`](91-mem_range_finAdeleIncl_iff.md) | lemma | 1378–1406 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Adeles/AdditiveCharacter.lean`](../AdditiveCharacter.lean/README.md) · [`src/Lib/ClassField/Places/ValuationSubrings.lean`](../../../ClassField/Places/ValuationSubrings.lean/README.md) · [`src/Lib/General/NumberTheory/FrobeniusOrbits.lean`](../../../General/NumberTheory/FrobeniusOrbits.lean/README.md)
<!-- /frag:index -->
