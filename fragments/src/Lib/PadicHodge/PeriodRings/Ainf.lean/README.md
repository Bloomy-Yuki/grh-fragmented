<!-- frag:readme file src/Lib/PadicHodge/PeriodRings/Ainf.lean -->
# `src/Lib/PadicHodge/PeriodRings/Ainf.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1169 · **Fragments:** 67 · **Reviewed:** 0/67 · **Source:** [Ainf.lean](../../../../../../src/Lib/PadicHodge/PeriodRings/Ainf.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.New.mk_complex_eq_mk_padicAlgCl`](02-_root_.New.mk_complex_eq_mk_padicAlgCl.md) | lemma | 55–62 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `FrobGal`, `OFlat`, `Ainf`, `CFlat`, `WittCFlat`, `theta`](03-FrobGal-and-5-more.md) | definitions | 65–99 | — | — | ⬜ | *not described yet* |
| 4 | [`theta_teichmuller`](04-theta_teichmuller.md) | lemma | 102–104 | — | — | ⬜ | *not described yet* |
| 5 | [`instance {G : Type*} [AddCommMonoid G] [Module ℚ≥0 G] : Per…`](05-instance-G-Type-AddCommMonoid-G-Module-Q-0-G-Per.md) | instance | 107–110 | — | — | ⬜ | *not described yet* |
| 6 | [`untilt_mapMonoidHom_idealQuotientMk`](06-untilt_mapMonoidHom_idealQuotientMk.md) | lemma | 113–121 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_tilt_lift_of_character`](07-exists_tilt_lift_of_character.md) | lemma | 124–146 | — | — | ⬜ | *not described yet* |
| 8 | [`epsPow`](08-epsPow.md) | def | 149–162 | — | — | ⬜ | *not described yet* |
| 9 | [`isPrimitiveRoot_untilt_epsPow`](09-isPrimitiveRoot_untilt_epsPow.md) | lemma | 165–170 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `epsRoot`, `epsTilt`](10-epsRoot-and-1-more.md) | definitions | 173–180 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `epsPow_one`, `untilt_epsTilt`](11-epsPow_one-and-1-more.md) | theorems | 183–189 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `tau`, `mu`, `xi`](12-tau-and-2-more.md) | definitions | 192–200 | — | — | ⬜ | *not described yet* |
| 13 | [`xi_mul_tau`](13-xi_mul_tau.md) | lemma | 203–205 | — | — | ⬜ | *not described yet* |
| 14 | [`OFlat.exists_coeff_root_near`](14-OFlat.exists_coeff_root_near.md) | lemma | 208–243 | — | — | ⬜ | *not described yet* |
| 15 | [`OFlat.iterateSeq`](15-OFlat.iterateSeq.md) | def | 246–250 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `OFlat.coeff_add_pow_pow`, `OFlat.coeff_eval_eq_of_coeff_eq`](16-OFlat.coeff_add_pow_pow-and-1-more.md) | theorems | 253–261 | — | — | ⬜ | *not described yet* |
| 17 | [`OFlat.isAbsIntegrallyClosed`](17-OFlat.isAbsIntegrallyClosed.md) | lemma | 264–302 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `frobEnd`, `instance : Algebra ℤ_[p] (WittVector p R)`, `instance (priority`](18-frobEnd-and-2-more.md) | definitions | 305–323 | — | — | ⬜ | *not described yet* |
| 19 | [`actOFlat`](19-actOFlat.md) | instance | 326–334 | — | — | ⬜ | *not described yet* |
| 20 | [`FrobGal.galAct`](20-FrobGal.galAct.md) | instance | 337–340 | — | — | ⬜ | *not described yet* |
| 21 | [`FrobGal.smulCommClass_gal`](21-FrobGal.smulCommClass_gal.md) | lemma | 343–345 | — | — | ⬜ | *not described yet* |
| 22 | [`FrobGal.smul_def`](22-FrobGal.smul_def.md) | lemma | 348–360 | — | — | ⬜ | *not described yet* |
| 23 | [`smul_frobEnd`](23-smul_frobEnd.md) | lemma | 363–369 | — | — | ⬜ | *not described yet* |
| 24 | [`OFlat.untiltRoot`](24-OFlat.untiltRoot.md) | def | 372–373 | — | — | ⬜ | *not described yet* |
| 25 | [`OFlat.mk_untiltRoot`](25-OFlat.mk_untiltRoot.md) | lemma | 376–377 | — | — | ⬜ | *not described yet* |
| 26 | [`wittVector_map_algebraMap`](26-wittVector_map_algebraMap.md) | lemma | 380–393 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `instance [MulSemiringAction M R] : SMulCommClass M ℤ_[p] (W…`, `instance [MulSemiringAction M Ainf] [MulSemiringAction M S]…`, `instance [CharP S p] [Algebra R S] : IsScalarTower ℤ_[p] (W…`](27-instance-MulSemiringAction-M-R-SMulCommClass-M-Z_-and-2-more.md) | definitions | 396–407 | — | — | ⬜ | *not described yet* |
| 28 | [`OFlat.frobEnd_apply`](28-OFlat.frobEnd_apply.md) | lemma | 410–413 | — | — | ⬜ | *not described yet* |
| 29 | [`instance [SMul S A] [SMulDistribClass FrobGal S A] : SMulDi…`](29-instance-SMul-S-A-SMulDistribClass-FrobGal-S-A-SMulDi.md) | instance | 416–419 | — | — | ⬜ | *not described yet* |
| 30 | [`frobEnd_algebraMap`](30-frobEnd_algebraMap.md) | lemma | 422–424 | — | — | ⬜ | *not described yet* |
| 31 | [`instance : MulSemiringAction G CFlat`](31-instance-MulSemiringAction-G-CFlat.md) | instance | 427–427 | — | — | ⬜ | *not described yet* |
| 32 | [Short definitions: `instance : SMulDistribClass G Ainf WittCFlat`, `instance : CharP (IsLocalRing.ResidueField OFlat) p`, `instance : IsAlgClosed CFlat`, `toWittResidue`](32-instance-SMulDistribClass-G-Ainf-WittCFlat-and-3-more.md) | definitions | 430–462 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `Witt.p_dvd_iff`, `Ainf.isUnit_iff_isUnit_constantCoeff`](33-Witt.p_dvd_iff-and-1-more.md) | theorems | 465–479 | — | — | ⬜ | *not described yet* |
| 34 | [`Witt.exists_map_sub_mul_map_eq`](34-Witt.exists_map_sub_mul_map_eq.md) | lemma | 482–500 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `Witt.artin_schreier_witt`, `Witt.pow_dvd_sub_iff_coeff_eq`, `Witt.mem_span_pair_iff`](35-Witt.artin_schreier_witt-and-2-more.md) | theorems | 503–528 | — | — | ⬜ | *not described yet* |
| 36 | [`Witt.dvd_of_mem_of_constantCoeff_dvd`](36-Witt.dvd_of_mem_of_constantCoeff_dvd.md) | lemma | 531–552 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `frobEnd_eq_frobenius`, `smul_teichmuller`, `frobEnd_teichmuller`, `iterate_frobEnd_teichmuller`, `untilt_ofAdd_smul`, `untilt_frobGal_smul`, `theta_smul`, `constantCoeff_frobEnd`, `constantCoeff_iterate_frobEnd`, `associated_smul_of_dvd`](37-frobEnd_eq_frobenius-and-9-more.md) | theorems | 555–625 | — | — | ⬜ | *not described yet* |
| 38 | [`instance : FaithfulSMul ℤ_[p] (WittVector p k)`](38-instance-FaithfulSMul-Z_-p-WittVector-p-k.md) | instance | 628–631 | — | — | ⬜ | *not described yet* |
| 39 | [`theta_eq_zero_iff_dvd_of_untilt_dvd`](39-theta_eq_zero_iff_dvd_of_untilt_dvd.md) | lemma | 634–650 | — | — | ⬜ | *not described yet* |
| 40 | [`instance : FaithfulSMul Ainf WittCFlat`](40-instance-FaithfulSMul-Ainf-WittCFlat.md) | instance | 653–656 | — | — | ⬜ | *not described yet* |
| 41 | [`isUnit_algebraMap_wittCFlat_of_not_p_dvd`](41-isUnit_algebraMap_wittCFlat_of_not_p_dvd.md) | lemma | 659–666 | — | — | ⬜ | *not described yet* |
| 42 | [`exists_algebraMap_eq_of_frobenius_eq`](42-exists_algebraMap_eq_of_frobenius_eq.md) | lemma | 669–686 | — | — | ⬜ | *not described yet* |
| 43 | [Short theorems: `frobEnd_bijective`, `theta_surjective`, `frobEnd_tau`, `theta_tau_ne_zero`, `iterate_frobEnd_mu`, `theta_iterate_frobEnd_mu`, `theta_mu`](43-frobEnd_bijective-and-6-more.md) | theorems | 689–724 | — | — | ⬜ | *not described yet* |
| 44 | [`theta_iterate_frobEnd_xi`](44-theta_iterate_frobEnd_xi.md) | lemma | 727–737 | — | — | ⬜ | *not described yet* |
| 45 | [`theta_xi`](45-theta_xi.md) | lemma | 740–743 | — | — | ⬜ | *not described yet* |
| 46 | [`toWittResidue_tau`](46-toWittResidue_tau.md) | lemma | 746–763 | — | — | ⬜ | *not described yet* |
| 47 | [`associated_p_xi_sub_teichmuller`](47-associated_p_xi_sub_teichmuller.md) | lemma | 766–789 | — | — | ⬜ | *not described yet* |
| 48 | [`untilt_constantCoeff_xi_dvd_p`](48-untilt_constantCoeff_xi_dvd_p.md) | lemma | 792–799 | — | — | ⬜ | *not described yet* |
| 49 | [`toWittResidue_smul_of_isFrob`](49-toWittResidue_smul_of_isFrob.md) | lemma | 802–840 | — | — | ⬜ | *not described yet* |
| 50 | [Short theorems: `not_p_dvd_tau`, `constantCoeff_mu_ne_zero`, `theta_eq_zero_iff_xi_dvd`, `not_p_dvd_xi`, `OFlat.exists_dvd_pow`](50-not_p_dvd_tau-and-4-more.md) | theorems | 843–875 | — | — | ⬜ | *not described yet* |
| 51 | [`existsUnique_shiftDiff_eq_of_pow_eq_zero`](51-existsUnique_shiftDiff_eq_of_pow_eq_zero.md) | lemma | 878–888 | — | — | ⬜ | *not described yet* |
| 52 | [`OFlat.exists_pow_coeff_eq_zero`](52-OFlat.exists_pow_coeff_eq_zero.md) | lemma | 891–905 | — | — | ⬜ | *not described yet* |
| 53 | [`OFlat.isHausdorff_span_singleton_of_not_isUnit`](53-OFlat.isHausdorff_span_singleton_of_not_isUnit.md) | lemma | 908–919 | — | — | ⬜ | *not described yet* |
| 54 | [`OFlat.shiftDiff_surjective_of_not_isUnit`](54-OFlat.shiftDiff_surjective_of_not_isUnit.md) | lemma | 922–941 | — | — | ⬜ | *not described yet* |
| 55 | [`OFlat.isHausdorff_and_shiftDiff_surjective`](55-OFlat.isHausdorff_and_shiftDiff_surjective.md) | lemma | 944–946 | — | — | ⬜ | *not described yet* |
| 56 | [`pow_pow_dvd_constantCoeff_mu_of_eq_mul`](56-pow_pow_dvd_constantCoeff_mu_of_eq_mul.md) | lemma | 949–973 | — | — | ⬜ | *not described yet* |
| 57 | [`mu_dvd_of_theta_frobEnd`](57-mu_dvd_of_theta_frobEnd.md) | lemma | 976–1003 | — | — | ⬜ | *not described yet* |
| 58 | [Short theorems: `tau_dvd_of_theta_frobEnd`, `Ainf.prime_p`](58-tau_dvd_of_theta_frobEnd-and-1-more.md) | theorems | 1006–1023 | — | — | ⬜ | *not described yet* |
| 59 | [`Ainf.mem_radical_of_not_isUnit`](59-Ainf.mem_radical_of_not_isUnit.md) | lemma | 1026–1034 | — | — | ⬜ | *not described yet* |
| 60 | [`Ainf.exists_frobEnd_sub_xi_pow_mul_eq`](60-Ainf.exists_frobEnd_sub_xi_pow_mul_eq.md) | lemma | 1037–1042 | — | — | ⬜ | *not described yet* |
| 61 | [`dvd_of_forall_exists_sub_mem_span_pow`](61-dvd_of_forall_exists_sub_mem_span_pow.md) | lemma | 1045–1079 | — | — | ⬜ | *not described yet* |
| 62 | [`Ainf.shiftDiff_surjective`](62-Ainf.shiftDiff_surjective.md) | lemma | 1082–1101 | — | — | ⬜ | *not described yet* |
| 63 | [Short theorems: `Ainf.prime_xi`, `associated_smul_tau`](63-Ainf.prime_xi-and-1-more.md) | theorems | 1104–1118 | — | — | ⬜ | *not described yet* |
| 64 | [`smul_xi_mem_span`](64-smul_xi_mem_span.md) | lemma | 1121–1130 | — | — | ⬜ | *not described yet* |
| 65 | [`Ainf.isAdicComplete_span_pair`](65-Ainf.isAdicComplete_span_pair.md) | lemma | 1133–1154 | — | — | ⬜ | *not described yet* |
| 66 | [`Ainf.isAdicComplete_span_singleton`](66-Ainf.isAdicComplete_span_singleton.md) | lemma | 1157–1158 | — | — | ⬜ | *not described yet* |
| 67 | [`instance : IsAdicComplete (span {↑p, xi}) Ainf`](67-instance-IsAdicComplete-span-p-xi-Ainf.md) | instance | 1161–1169 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/PeriodRings/AxTheorem.lean`](../AxTheorem.lean/README.md)

**Used by files:** [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/CrystallineRings.lean`](../CrystallineRings.lean/README.md)
<!-- /frag:index -->
