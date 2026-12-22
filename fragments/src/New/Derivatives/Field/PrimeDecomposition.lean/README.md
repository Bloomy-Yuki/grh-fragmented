<!-- frag:readme file src/New/Derivatives/Field/PrimeDecomposition.lean -->
# `src/New/Derivatives/Field/PrimeDecomposition.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 980 · **Fragments:** 54 · **Reviewed:** 0/54 · **Source:** [PrimeDecomposition.lean](../../../../../../src/New/Derivatives/Field/PrimeDecomposition.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–36 | — | — | ⬜ | *not described yet* |
| 2 | [`placePerm`](02-placePerm.md) | def | 39–52 | — | — | ⬜ | *not described yet* |
| 3 | [`placePerm_apply`](03-placePerm_apply.md) | lemma | 55–56 | — | — | ⬜ | *not described yet* |
| 4 | [`apply_Phi_eq_Phi_placePerm`](04-apply_Phi_eq_Phi_placePerm.md) | lemma | 59–69 | — | — | ⬜ | *not described yet* |
| 5 | [`zetaInt`](05-zetaInt.md) | abbrev | 72–90 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `coe_zetaInt`, `isPrimitiveRoot_zetaInt`](06-coe_zetaInt-and-1-more.md) | theorems | 93–98 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `betaKInE`, `sqrtNegDInE`](07-betaKInE-and-1-more.md) | definitions | 101–107 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `coe_sqrtNegDInE`, `star_sqrtNegDInE`, `star_zetaInt_pow_mul_zetaInt_pow_eq_one`, `sqrtNegDInE_sq`, `sqrtNegDInE_dvd_d`, `map_differentIdeal_eq_span_sqrtNegDInE`, `betaKInE_mul_one_sub`, `star_betaKInE`](08-coe_sqrtNegDInE-and-7-more.md) | theorems | 110–153 | — | — | ⬜ | *not described yet* |
| 9 | [`instance : HasPrimitiveRoot5040 (P.E s)`](09-instance-HasPrimitiveRoot5040-P.E-s.md) | instance | 156–162 | — | — | ⬜ | *not described yet* |
| 10 | [`eval_derivative_cyclotomic_dvd_q₁`](10-eval_derivative_cyclotomic_dvd_q1.md) | lemma | 165–179 | — | — | ⬜ | *not described yet* |
| 11 | [`map_differentIdeal_adjoin_eq_span`](11-map_differentIdeal_adjoin_eq_span.md) | lemma | 182–207 | — | — | ⬜ | *not described yet* |
| 12 | [`span_derivative_cyclotomic_dvd_differentIdeal`](12-span_derivative_cyclotomic_dvd_differentIdeal.md) | lemma | 210–227 | — | — | ⬜ | *not described yet* |
| 13 | [`differentIdeal_eq_span_and_adjoin_eq_top`](13-differentIdeal_eq_span_and_adjoin_eq_top.md) | lemma | 230–245 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `differentIdeal_eq_span_derivative_cyclotomic`, `adjoin_eq_top_of_isPrimitiveRoot`, `adjoin_betaKInE_zetaInt_eq_top`](14-differentIdeal_eq_span_derivative_cyclotomic-and-2-more.md) | theorems | 248–266 | — | — | ⬜ | *not described yet* |
| 15 | [`relDifferent_spec`](15-relDifferent_spec.md) | lemma | 269–280 | — | — | ⬜ | *not described yet* |
| 16 | [`relDifferentGen`](16-relDifferentGen.md) | abbrev | 283–288 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `relDifferentGen_dvd_q₁`, `differentIdeal_eq_span_relDifferentGen`, `relDifferentGen_ne_zero`, `differentIdeal_eq_span_relDifferentGen_mul`, `conductor_mem_differentIdeal`, `relDifferentGen_eq_prod_sub`](17-relDifferentGen_dvd_q1-and-5-more.md) | theorems | 291–331 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_unit_mul_zetaInt_sub_real`](18-exists_unit_mul_zetaInt_sub_real.md) | lemma | 334–355 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_unit_mul_relDifferentGen_real`](19-exists_unit_mul_relDifferentGen_real.md) | lemma | 358–372 | — | — | ⬜ | *not described yet* |
| 20 | [`differentGenPhase`](20-differentGenPhase.md) | def | 375–378 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `star_differentGenPhase_mul_self`, `star_differentGenPhase_mul_relDifferentGen`, `isUnit_differentGenPhase`](21-star_differentGenPhase_mul_self-and-2-more.md) | theorems | 381–394 | — | — | ⬜ | *not described yet* |
| 22 | [`deltaE`](22-deltaE.md) | def | 397–401 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `deltaE_def`, `star_deltaE`, `differentIdeal_eq_span_deltaE`](23-deltaE_def-and-2-more.md) | theorems | 404–418 | — | — | ⬜ | *not described yet* |
| 24 | [`prod_deltaE_eq_rootDiscr_pow`](24-prod_deltaE_eq_rootDiscr_pow.md) | lemma | 421–435 | — | — | ⬜ | *not described yet* |
| 25 | [`norm_Φ_differentGenPhase`](25-norm_-_differentGenPhase.md) | lemma | 438–443 | — | — | ⬜ | *not described yet* |
| 26 | [`infinitePlace_apply_deltaE`](26-infinitePlace_apply_deltaE.md) | lemma | 446–456 | — | — | ⬜ | *not described yet* |
| 27 | [`galOfPlaceInt`](27-galOfPlaceInt.md) | def | 459–484 | — | — | ⬜ | *not described yet* |
| 28 | [`coe_galOfPlaceInt`](28-coe_galOfPlaceInt.md) | theorem | 487–489 | — | — | ⬜ | *not described yet* |
| 29 | [`instance : SMul (P.Φ s) (FinPlace (P.E s))`](29-instance-SMul-P.-s-FinPlace-P.E-s.md) | instance | 492–494 | — | — | ⬜ | *not described yet* |
| 30 | [`mem_asIdeal_smul_iff`](30-mem_asIdeal_smul_iff.md) | lemma | 497–501 | — | — | ⬜ | *not described yet* |
| 31 | [Short definitions: `frobElem`, `IsIdOrConjWithSign`](31-frobElem-and-1-more.md) | definitions | 504–516 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `isIdOrConjWithSign_refl`, `isIdOrConjWithSign_star`, `IsIdOrConjWithSign.sign_eq_one_or_neg_one`](32-isIdOrConjWithSign_refl-and-2-more.md) | theorems | 519–528 | — | — | ⬜ | *not described yet* |
| 33 | [`ringHom_ext_zetaInt_betaKInE`](33-ringHom_ext_zetaInt_betaKInE.md) | lemma | 531–540 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `ne_two_of_not_dvd_q₁`, `isCoprime_q₀_of_not_dvd`](34-ne_two_of_not_dvd_q1-and-1-more.md) | theorems | 543–553 | — | — | ⬜ | *not described yet* |
| 35 | [`forall_map_galOfPlaceInt_eq_pow_iff`](35-forall_map_galOfPlaceInt_eq_pow_iff.md) | lemma | 556–595 | — | — | ⬜ | *not described yet* |
| 36 | [`chiK_pow_eq_one_or_neg_one`](36-chiK_pow_eq_one_or_neg_one.md) | lemma | 598–604 | — | — | ⬜ | *not described yet* |
| 37 | [`map_galOfPlaceInt_zetaInt_inj`](37-map_galOfPlaceInt_zetaInt_inj.md) | lemma | 607–627 | — | — | ⬜ | *not described yet* |
| 38 | [`map_galOfPlaceInt_eq_pow_iff_eq_frobElem_pow`](38-map_galOfPlaceInt_eq_pow_iff_eq_frobElem_pow.md) | lemma | 630–660 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_mk_galOfPlaceInt_eq_pow_of_smul_eq`](39-exists_mk_galOfPlaceInt_eq_pow_of_smul_eq.md) | lemma | 663–686 | — | — | ⬜ | *not described yet* |
| 40 | [`smul_eq_iff_exists_frobElem_pow`](40-smul_eq_iff_exists_frobElem_pow.md) | lemma | 689–709 | — | — | ⬜ | *not described yet* |
| 41 | [Short theorems: `smul_eq_self_iff_exists_frobElem_pow`, `smul_eq_star_iff_exists_frobElem_pow`](41-smul_eq_self_iff_exists_frobElem_pow-and-1-more.md) | theorems | 712–725 | — | — | ⬜ | *not described yet* |
| 42 | [`q_eq_pow_orderOf_frobElem`](42-q_eq_pow_orderOf_frobElem.md) | lemma | 728–745 | — | — | ⬜ | *not described yet* |
| 43 | [`natCast_notMem_sq`](43-natCast_notMem_sq.md) | lemma | 748–754 | — | — | ⬜ | *not described yet* |
| 44 | [`intValuation_natCast_eq_exp_neg_one`](44-intValuation_natCast_eq_exp_neg_one.md) | lemma | 757–765 | — | — | ⬜ | *not described yet* |
| 45 | [`exists_gal_smul_mem_iff`](45-exists_gal_smul_mem_iff.md) | lemma | 768–780 | — | — | ⬜ | *not described yet* |
| 46 | [`exists_smul_eq_or_star`](46-exists_smul_eq_or_star.md) | lemma | 783–809 | — | — | ⬜ | *not described yet* |
| 47 | [`not_dvd_q₁_mul_d_of_inert`](47-not_dvd_q1_mul_d_of_inert.md) | lemma | 812–821 | — | — | ⬜ | *not described yet* |
| 48 | [Short theorems: `smul_eq_self_iff_of_inert`, `smul_eq_star_iff_of_inert`](48-smul_eq_self_iff_of_inert-and-1-more.md) | theorems | 824–841 | — | — | ⬜ | *not described yet* |
| 49 | [`natCast_dvd_pow_sub_galOfPlaceInt_star`](49-natCast_dvd_pow_sub_galOfPlaceInt_star.md) | lemma | 844–867 | — | — | ⬜ | *not described yet* |
| 50 | [`betaKInE_mul_star_notMem_of_star_eq`](50-betaKInE_mul_star_notMem_of_star_eq.md) | lemma | 870–879 | — | — | ⬜ | *not described yet* |
| 51 | [`not_dvd_q₁_of_star_eq`](51-not_dvd_q1_of_star_eq.md) | lemma | 882–889 | — | — | ⬜ | *not described yet* |
| 52 | [`natCast_eq_neg_one_of_star_eq`](52-natCast_eq_neg_one_of_star_eq.md) | lemma | 892–936 | — | — | ⬜ | *not described yet* |
| 53 | [Short theorems: `q_eq_pow_lcm_of_inert`, `chiK_eq_one_of_modEq_one`, `not_dvd_q₁_mul_d_of_modEq_one`, `frobElem_eq_one`](53-q_eq_pow_lcm_of_inert-and-3-more.md) | theorems | 939–964 | — | — | ⬜ | *not described yet* |
| 54 | [`smul_ne_star`](54-smul_ne_star.md) | lemma | 967–980 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/ValuationSubrings.lean`](../../../../Lib/ClassField/Places/ValuationSubrings.lean/README.md) · [`src/New/Reduction/Data/FieldsAndPlaces.lean`](../../../Reduction/Data/FieldsAndPlaces.lean/README.md)

**Used by files:** [`src/New/Derivatives/Field/WeilData.lean`](../WeilData.lean/README.md)
<!-- /frag:index -->
