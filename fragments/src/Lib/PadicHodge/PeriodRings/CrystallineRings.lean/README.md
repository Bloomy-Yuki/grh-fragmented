<!-- frag:readme file src/Lib/PadicHodge/PeriodRings/CrystallineRings.lean -->
# `src/Lib/PadicHodge/PeriodRings/CrystallineRings.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1193 · **Fragments:** 53 · **Reviewed:** 0/53 · **Source:** [CrystallineRings.lean](../../../../../../src/Lib/PadicHodge/PeriodRings/CrystallineRings.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `Amax`, `BPlus`, `Bmax`, `BdRPlus`](02-Amax-and-3-more.md) | definitions | 60–83 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `instance [Algebra R Amax] : IsAdicComplete (span {(p : R)})…`, `amaxImage`](03-instance-Algebra-R-Amax-IsAdicComplete-span-p-R-and-1-more.md) | definitions | 86–101 | — | — | ⬜ | *not described yet* |
| 4 | [`mem_amaxImage_iff`](04-mem_amaxImage_iff.md) | lemma | 104–105 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `Amax.xiDivP`, `isLocalizationAway_p_bPlus`, `instance : IsLocalization.Away (mu : BPlus) Bmax`](05-Amax.xiDivP-and-2-more.md) | definitions | 108–119 | — | — | ⬜ | *not described yet* |
| 6 | [`BPlus.isUnit_p`](06-BPlus.isUnit_p.md) | lemma | 122–123 | — | — | ⬜ | *not described yet* |
| 7 | [`OC.toPadicIntAlgHom`](07-OC.toPadicIntAlgHom.md) | abbrev | 126–140 | — | — | ⬜ | *not described yet* |
| 8 | [`p_mul_X`](08-p_mul_X.md) | lemma | 143–146 | — | — | ⬜ | *not described yet* |
| 9 | [`Amax.p_mem_nonZeroDivisors`](09-Amax.p_mem_nonZeroDivisors.md) | lemma | 149–167 | — | — | ⬜ | *not described yet* |
| 10 | [`Amax.exists_lift`](10-Amax.exists_lift.md) | lemma | 170–186 | — | — | ⬜ | *not described yet* |
| 11 | [`Amax.p_pow_dvd_of_mem_pow`](11-Amax.p_pow_dvd_of_mem_pow.md) | lemma | 189–196 | — | — | ⬜ | *not described yet* |
| 12 | [`Amax.exists_p_pow_dvd_sub_aeval`](12-Amax.exists_p_pow_dvd_sub_aeval.md) | lemma | 199–210 | — | — | ⬜ | *not described yet* |
| 13 | [`Amax.exists_algebraMap_eq_p_pow_mul_sub`](13-Amax.exists_algebraMap_eq_p_pow_mul_sub.md) | lemma | 213–227 | — | — | ⬜ | *not described yet* |
| 14 | [`actAmax`](14-actAmax.md) | instance | 230–247 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `instance : SMulDistribClass FrobGal Ainf Amax`, `actBPlus`, `instance : SMulDistribClass FrobGal Amax BPlus`, `instance : SMulDistribClass FrobGal Ainf BPlus`, `instance : Algebra ℚ_[p] BPlus`, `instance : IsScalarTower ℤ_[p] ℚ_[p] BPlus`](15-instance-SMulDistribClass-FrobGal-Ainf-Amax-and-5-more.md) | definitions | 250–280 | — | — | ⬜ | *not described yet* |
| 16 | [`associated_p_frobEnd_xi`](16-associated_p_frobEnd_xi.md) | lemma | 283–300 | — | — | ⬜ | *not described yet* |
| 17 | [`isUnit_smul_of_dvd_mu`](17-isUnit_smul_of_dvd_mu.md) | lemma | 303–331 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `actBmax`, `instance [SMul FrobGal R] [Algebra R BPlus] [SMulDistribCla…`, `thetaAmax`, `thetaBPlus`](18-actBmax-and-3-more.md) | definitions | 334–356 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `thetaAmax_algebraMap`, `thetaBPlus_algebraMap_Amax`, `thetaBPlus_ainf`](19-thetaAmax_algebraMap-and-2-more.md) | theorems | 359–372 | — | — | ⬜ | *not described yet* |
| 20 | [`thetaBPlus_surjective`](20-thetaBPlus_surjective.md) | lemma | 375–393 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_reduction_mod_p`](21-exists_reduction_mod_p.md) | lemma | 396–454 | — | — | ⬜ | *not described yet* |
| 22 | [`p_pow_dvd_of_dvd_aeval_mul`](22-p_pow_dvd_of_dvd_aeval_mul.md) | lemma | 457–466 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_p_pow_mul_eq_add`](23-exists_p_pow_mul_eq_add.md) | lemma | 469–516 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_span_pow_of_p_pow_dvd`](24-mem_span_pow_of_p_pow_dvd.md) | lemma | 519–545 | — | — | ⬜ | *not described yet* |
| 25 | [`injective_Amax_BPlus`](25-injective_Amax_BPlus.md) | lemma | 548–570 | — | — | ⬜ | *not described yet* |
| 26 | [`BPlus.exists_p_pow_mul_eq_amax`](26-BPlus.exists_p_pow_mul_eq_amax.md) | lemma | 573–583 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `tau_dvd_xi_sub_p`, `exists_tau_dvd_xi_sub_p_mul`](27-tau_dvd_xi_sub_p-and-1-more.md) | theorems | 586–598 | — | — | ⬜ | *not described yet* |
| 28 | [`isAdicComplete_of_p_pow_eq_zero`](28-isAdicComplete_of_p_pow_eq_zero.md) | lemma | 601–619 | — | — | ⬜ | *not described yet* |
| 29 | [`Amax.exists_lift_quotient`](29-Amax.exists_lift_quotient.md) | lemma | 622–644 | — | — | ⬜ | *not described yet* |
| 30 | [`dvd_of_dvd_prime_pow_mul`](30-dvd_of_dvd_prime_pow_mul.md) | lemma | 647–655 | — | — | ⬜ | *not described yet* |
| 31 | [`dvd_of_algebraMap_BPlus_dvd`](31-dvd_of_algebraMap_BPlus_dvd.md) | lemma | 658–700 | — | — | ⬜ | *not described yet* |
| 32 | [`amaxImage.p_pow_mul_mem_of_dvd_mu`](32-amaxImage.p_pow_mul_mem_of_dvd_mu.md) | lemma | 703–745 | — | — | ⬜ | *not described yet* |
| 33 | [`BPlus.exists_Ainf_approx`](33-BPlus.exists_Ainf_approx.md) | lemma | 748–779 | — | — | ⬜ | *not described yet* |
| 34 | [`BPlus.iterate_frobEnd_algebraMap`](34-BPlus.iterate_frobEnd_algebraMap.md) | lemma | 782–789 | — | — | ⬜ | *not described yet* |
| 35 | [`BPlus.dvd_of_thetaBPlus_frobEnd_eq_zero`](35-BPlus.dvd_of_thetaBPlus_frobEnd_eq_zero.md) | lemma | 792–818 | — | — | ⬜ | *not described yet* |
| 36 | [`thetaBPlus_eq_zero_iff`](36-thetaBPlus_eq_zero_iff.md) | lemma | 821–834 | — | — | ⬜ | *not described yet* |
| 37 | [`BPlus.eq_zero_of_forall_pow_dvd`](37-BPlus.eq_zero_of_forall_pow_dvd.md) | lemma | 837–894 | — | — | ⬜ | *not described yet* |
| 38 | [`instance : FaithfulSMul Ainf BPlus`](38-instance-FaithfulSMul-Ainf-BPlus.md) | instance | 897–905 | — | — | ⬜ | *not described yet* |
| 39 | [`BPlus.mu_ne_zero`](39-BPlus.mu_ne_zero.md) | lemma | 908–908 | — | — | ⬜ | *not described yet* |
| 40 | [Short definitions: `thetaEquiv`, `thetaBdR`](40-thetaEquiv-and-1-more.md) | definitions | 911–923 | — | — | ⬜ | *not described yet* |
| 41 | [Short theorems: `thetaBdR_algebraMap_BPlus`, `thetaBdR_ainf`, `BdRPlus.xi_pow_dvd_iff`, `BdRPlus.exists_xi_pow_dvd_sub`](41-thetaBdR_algebraMap_BPlus-and-3-more.md) | theorems | 926–947 | — | — | ⬜ | *not described yet* |
| 42 | [`BdRPlus.exists_Ainf_approx`](42-BdRPlus.exists_Ainf_approx.md) | lemma | 950–970 | — | — | ⬜ | *not described yet* |
| 43 | [`thetaBdR_eq_zero_iff`](43-thetaBdR_eq_zero_iff.md) | lemma | 973–988 | — | — | ⬜ | *not described yet* |
| 44 | [`BdRPlus.isUnit_iff`](44-BdRPlus.isUnit_iff.md) | lemma | 991–1007 | — | — | ⬜ | *not described yet* |
| 45 | [`BdRPlus.exists_associated_xi_pow`](45-BdRPlus.exists_associated_xi_pow.md) | lemma | 1010–1020 | — | — | ⬜ | *not described yet* |
| 46 | [`instance [FaithfulSMul R BPlus] : FaithfulSMul R BdRPlus`](46-instance-FaithfulSMul-R-BPlus-FaithfulSMul-R-BdRPlus.md) | instance | 1023–1033 | — | — | ⬜ | *not described yet* |
| 47 | [`BdRPlus.prime_xi`](47-BdRPlus.prime_xi.md) | lemma | 1036–1040 | — | — | ⬜ | *not described yet* |
| 48 | [`instance : IsDomain BdRPlus`](48-instance-IsDomain-BdRPlus.md) | instance | 1043–1054 | — | — | ⬜ | *not described yet* |
| 49 | [Short definitions: `instance : IsDiscreteValuationRing BdRPlus`, `instance : IsDomain BPlus`, `instance : IsDomain Amax`, `instance : CharZero Amax`, `instance : IsDomain Bmax`](49-instance-IsDiscreteValuationRing-BdRPlus-and-4-more.md) | definitions | 1057–1071 | — | — | ⬜ | *not described yet* |
| 50 | [`injective_BPlus_Bmax`](50-injective_BPlus_Bmax.md) | lemma | 1074–1078 | — | — | ⬜ | *not described yet* |
| 51 | [`Amax.nonempty_adicBasis`](51-Amax.nonempty_adicBasis.md) | lemma | 1081–1096 | — | — | ⬜ | *not described yet* |
| 52 | [`New.Period.xi_pow_dvd_of_algebraMap_BPlus_dvd`](52-New.Period.xi_pow_dvd_of_algebraMap_BPlus_dvd.md) | lemma | 1099–1113 | — | — | ⬜ | *not described yet* |
| 53 | [`New.Period.exists_Ainf_eq_of_contraction`](53-New.Period.exists_Ainf_eq_of_contraction.md) | lemma | 1116–1193 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/PeriodRings/Ainf.lean`](../Ainf.lean/README.md)

**Used by files:** [`src/Lib/PadicComparison/HodgeTate/GenericFibre.lean`](../../../PadicComparison/HodgeTate/GenericFibre.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/DeRhamPeriods.lean`](../DeRhamPeriods.lean/README.md)
<!-- /frag:index -->
