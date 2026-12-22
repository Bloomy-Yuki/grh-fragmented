<!-- frag:readme file src/Lib/General/Algebra/AdicCompletion.lean -->
# `src/Lib/General/Algebra/AdicCompletion.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 853 · **Fragments:** 44 · **Reviewed:** 0/44 · **Source:** [AdicCompletion.lean](../../../../../../src/Lib/General/Algebra/AdicCompletion.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `ThePrime`, `PadicField`, `PadicIso`](02-ThePrime-and-2-more.md) | definitions | 61–76 | — | — | ⬜ | *not described yet* |
| 3 | [`PadicPlace`](03-PadicPlace.md) | class | 79–85 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `instance : PadicField ℂ_[p] p`, `instance : PadicField (PadicAlgCl p) p`](04-instance-PadicField-C_-p-p-and-1-more.md) | definitions | 88–97 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `norm_p_eq_inv`, `norm_p_lt_one`](05-norm_p_eq_inv-and-1-more.md) | theorems | 100–104 | — | — | ⬜ | *not described yet* |
| 6 | [`valRingCp`](06-valRingCp.md) | def | 107–110 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `mem_valRingCp`, `valRingCp.algebraMap_apply`, `valRingCp.dvd_iff_norm_le`, `valRingCp.isClosed`](07-mem_valRingCp-and-3-more.md) | theorems | 113–126 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `instance : ValuationRing (valRingCp p)`, `instance : IsFractionRing (valRingCp p) ℂ_[p]`, `instance : IsLocalRing (valRingCp p)`, `instance : IsIntegrallyClosed (valRingCp p)`, `instance : Module.Flat (valRingCp p) ℂ_[p]`](08-instance-ValuationRing-valRingCp-p-and-4-more.md) | definitions | 129–145 | — | — | ⬜ | *not described yet* |
| 9 | [`_root_.Nat.Coprime.norm_natCast_eq_one`](09-_root_.Nat.Coprime.norm_natCast_eq_one.md) | lemma | 148–151 | — | — | ⬜ | *not described yet* |
| 10 | [`pow_dvd_of_map`](10-pow_dvd_of_map.md) | lemma | 154–168 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `smodEq_span_pow_iff_dvd`, `eq_of_forall_pow_dvd_sub`, `isUnit_of_dvd_sub`](11-smodEq_span_pow_iff_dvd-and-2-more.md) | theorems | 171–191 | — | — | ⬜ | *not described yet* |
| 12 | [`isAdicComplete_over_base`](12-isAdicComplete_over_base.md) | lemma | 194–200 | — | — | ⬜ | *not described yet* |
| 13 | [`shiftDiff`](13-shiftDiff.md) | def | 203–204 | — | — | ⬜ | *not described yet* |
| 14 | [`shiftDiff_apply`](14-shiftDiff_apply.md) | lemma | 207–207 | — | — | ⬜ | *not described yet* |
| 15 | [`isPrecomplete_of_shiftDiff_surjective`](15-isPrecomplete_of_shiftDiff_surjective.md) | lemma | 210–244 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Adic.ringHom_ext_of_approx`](16-New.Adic.ringHom_ext_of_approx.md) | lemma | 247–259 | — | — | ⬜ | *not described yet* |
| 17 | [`adicMap`](17-adicMap.md) | def | 262–296 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `evalₐ_adicMap`, `adicMap_algebraMap`](18-evala_adicMap-and-1-more.md) | theorems | 299–314 | — | — | ⬜ | *not described yet* |
| 19 | [`actionOfHoms`](19-actionOfHoms.md) | abbrev | 317–327 | — | — | ⬜ | *not described yet* |
| 20 | [`smul_natCast'`](20-smul_natCast.md) | lemma | 330–331 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `extendAction`, `locAction`, `wittAction`, `instance : SMulDistribClass M R R`](21-extendAction-and-3-more.md) | definitions | 334–360 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `smul_algebraMap_eq_algebraMap_smul`, `smulDistribClass_of_tower`](22-smul_algebraMap_eq_algebraMap_smul-and-1-more.md) | theorems | 363–378 | — | — | ⬜ | *not described yet* |
| 23 | [`PrincipalCompletion`](23-PrincipalCompletion.md) | abbrev | 381–383 | — | — | ⬜ | *not described yet* |
| 24 | [`pow_dvd_iff_evalₐ_eq_zero`](24-pow_dvd_iff_evala_eq_zero.md) | lemma | 386–402 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `exists_approx`, `pow_dvd_iff`, `eq_zero_of_forall_pow_dvd`, `isAdicComplete`](25-exists_approx-and-3-more.md) | theorems | 405–427 | — | — | ⬜ | *not described yet* |
| 26 | [`isSMulRegular_completion`](26-isSMulRegular_completion.md) | lemma | 430–451 | — | — | ⬜ | *not described yet* |
| 27 | [`instance [IsPrecomplete I S] [Module.Finite S M] : IsPrecom…`](27-instance-IsPrecomplete-I-S-Module.Finite-S-M-IsPrecom.md) | instance | 454–472 | — | — | ⬜ | *not described yet* |
| 28 | [`isHausdorff_of_injective_pi`](28-isHausdorff_of_injective_pi.md) | lemma | 475–483 | — | — | ⬜ | *not described yet* |
| 29 | [`isAdicComplete_of_free`](29-isAdicComplete_of_free.md) | lemma | 486–490 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_adic_extension`](30-exists_adic_extension.md) | lemma | 493–516 | — | — | ⬜ | *not described yet* |
| 31 | [`mem_span_pair_smul_top`](31-mem_span_pair_smul_top.md) | lemma | 519–522 | — | — | ⬜ | *not described yet* |
| 32 | [`comap_span_pow_smul_le`](32-comap_span_pow_smul_le.md) | lemma | 525–548 | — | — | ⬜ | *not described yet* |
| 33 | [`eq_zero_or_exists_pow_smul_eq`](33-eq_zero_or_exists_pow_smul_eq.md) | lemma | 551–568 | — | — | ⬜ | *not described yet* |
| 34 | [`Lift.AdicBasis`](34-Lift.AdicBasis.md) | structure | 571–584 | — | — | ⬜ | *not described yet* |
| 35 | [`Lift.exists_adicBasis`](35-Lift.exists_adicBasis.md) | lemma | 587–643 | — | — | ⬜ | *not described yet* |
| 36 | [`New.free_finite_of_rank_le`](36-New.free_finite_of_rank_le.md) | lemma | 646–668 | — | — | ⬜ | *not described yet* |
| 37 | [`nsmulRange`](37-nsmulRange.md) | abbrev | 671–683 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `nsmulRange.map_mem`, `nsmulRange.mem_span_pow_smul_top_iff`, `coord_sub_mem_pow`](38-nsmulRange.map_mem-and-2-more.md) | theorems | 686–726 | — | — | ⬜ | *not described yet* |
| 39 | [`eventually_sub_sum_mem`](39-eventually_sub_sum_mem.md) | lemma | 729–750 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `mem_of_coord`, `eq_zero_of_coord`](40-mem_of_coord-and-1-more.md) | theorems | 753–769 | — | — | ⬜ | *not described yet* |
| 41 | [`instance [IsHausdorff (Ideal.span {π}) N] : Fact (shiftDiff…`](41-instance-IsHausdorff-Ideal.span-N-Fact-shiftDiff.md) | instance | 772–798 | — | — | ⬜ | *not described yet* |
| 42 | [`instance [IsAdicComplete (Ideal.span {π}) N] : Fact (shiftD…`](42-instance-IsAdicComplete-Ideal.span-N-Fact-shiftD.md) | instance | 801–817 | — | — | ⬜ | *not described yet* |
| 43 | [`mem_range_of_approx`](43-mem_range_of_approx.md) | lemma | 820–841 | — | — | ⬜ | *not described yet* |
| 44 | [`exists_eq_pow_mul_of_not_forall_dvd`](44-exists_eq_pow_mul_of_not_forall_dvd.md) | lemma | 844–853 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Base.lean`](../../../Base.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Places/ValuationSubrings.lean`](../../../ClassField/Places/ValuationSubrings.lean/README.md) · [`src/Lib/General/Algebra/IntegralPowerSeries.lean`](../IntegralPowerSeries.lean/README.md) · [`src/Lib/General/Algebra/SeriesCongruences.lean`](../SeriesCongruences.lean/README.md) · [`src/Lib/General/NumberTheory/CoefficientRings.lean`](../../NumberTheory/CoefficientRings.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/AxTheorem.lean`](../../../PadicHodge/PeriodRings/AxTheorem.lean/README.md)
<!-- /frag:index -->
