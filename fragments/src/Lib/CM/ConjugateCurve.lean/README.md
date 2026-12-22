<!-- frag:readme file src/Lib/CM/ConjugateCurve.lean -->
# `src/Lib/CM/ConjugateCurve.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 812 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [ConjugateCurve.lean](../../../../../src/Lib/CM/ConjugateCurve.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`thetaQuotient`](02-thetaQuotient.md) | def | 65–68 | — | — | ⬜ | *not described yet* |
| 3 | [`map_taylorAtZero_translatedX_and_translatedY`](03-map_taylorAtZero_translatedX_and_translatedY.md) | lemma | 71–112 | — | — | ⬜ | *not described yet* |
| 4 | [`taylorAtZero_monomialSection`](04-taylorAtZero_monomialSection.md) | lemma | 115–127 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_conjugate_factor_of_mem`](05-exists_conjugate_factor_of_mem.md) | lemma | 130–160 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_conjugate_point_of_notMem`](06-exists_conjugate_point_of_notMem.md) | lemma | 163–200 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_conjugate_point`](07-exists_conjugate_point.md) | lemma | 203–219 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_conjugate_section`](08-exists_conjugate_section.md) | lemma | 222–260 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_conj_isogeny_sections`](09-exists_conj_isogeny_sections.md) | lemma | 263–318 | — | — | ⬜ | *not described yet* |
| 10 | [`conj_isogeny_mul_mem_lattice`](10-conj_isogeny_mul_mem_lattice.md) | lemma | 321–337 | — | — | ⬜ | *not described yet* |
| 11 | [`mul_t_mem_of_conj_isogeny_mul_t_mem`](11-mul_t_mem_of_conj_isogeny_mul_t_mem.md) | lemma | 340–352 | — | — | ⬜ | *not described yet* |
| 12 | [`map_eq_self_of_mem_quadInt`](12-map_eq_self_of_mem_quadInt.md) | lemma | 355–360 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_galConjugate_of_g₂_g₃`](13-exists_galConjugate_of_g2_g3.md) | lemma | 363–405 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_galConjugate`](14-exists_galConjugate.md) | lemma | 408–416 | — | — | ⬜ | *not described yet* |
| 15 | [`galConjugate`](15-galConjugate.md) | def | 419–421 | — | — | ⬜ | *not described yet* |
| 16 | [`galConjugate_a₁`](16-galConjugate_a1.md) | lemma | 424–429 | — | — | ⬜ | *not described yet* |
| 17 | [`CMLattice.exists_eq_const_mul_twistedTranslate_theta`](17-CMLattice.exists_eq_const_mul_twistedTranslate_theta.md) | lemma | 432–448 | — | — | ⬜ | *not described yet* |
| 18 | [`rescale_thetaQuotient_of_conj_isogeny`](18-rescale_thetaQuotient_of_conj_isogeny.md) | lemma | 451–482 | — | — | ⬜ | *not described yet* |
| 19 | [`one_lt_norm_quadGen`](19-one_lt_norm_quadGen.md) | lemma | 485–490 | — | — | ⬜ | *not described yet* |
| 20 | [`thetaQuotient_eq_one`](20-thetaQuotient_eq_one.md) | lemma | 493–534 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `taylorAtZero_monomialSection_eq_taylorVia`, `taylorAtZero_theta_eq_taylorVia`, `twistedTranslate_add_self_apply_neg`](21-taylorAtZero_monomialSection_eq_taylorVia-and-2-more.md) | theorems | 537–563 | — | — | ⬜ | *not described yet* |
| 22 | [`twistedTranslate_add_self_apply_zero`](22-twistedTranslate_add_self_apply_zero.md) | lemma | 566–573 | — | — | ⬜ | *not described yet* |
| 23 | [`twistedTranslate_theta_add_two_mul`](23-twistedTranslate_theta_add_two_mul.md) | lemma | 576–604 | — | — | ⬜ | *not described yet* |
| 24 | [`twistedTranslate_theta_eq_of_isIntegral`](24-twistedTranslate_theta_eq_of_isIntegral.md) | lemma | 607–621 | — | — | ⬜ | *not described yet* |
| 25 | [`twistedTranslate_theta_comp_intCast_mul_mem`](25-twistedTranslate_theta_comp_intCast_mul_mem.md) | lemma | 624–632 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_forall_apply_mul_eq_pow_mul`](26-exists_forall_apply_mul_eq_pow_mul.md) | lemma | 635–654 | — | — | ⬜ | *not described yet* |
| 27 | [`apply_mul_eq_zero_iff_of_transport`](27-apply_mul_eq_zero_iff_of_transport.md) | lemma | 657–668 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_quadInt_of_twistedTranslate_theta_eq_zero`](28-exists_quadInt_of_twistedTranslate_theta_eq_zero.md) | lemma | 671–686 | — | — | ⬜ | *not described yet* |
| 29 | [`eq_one_of_taylorVia_twistedTranslate_theta`](29-eq_one_of_taylorVia_twistedTranslate_theta.md) | lemma | 689–739 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_taylorVia_twistedTranslate_theta`](30-exists_taylorVia_twistedTranslate_theta.md) | lemma | 742–812 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/GoodReduction.lean`](../GoodReduction.lean/README.md)

**Used by files:** [`src/Lib/CM/ChowlaSelberg.lean`](../ChowlaSelberg.lean/README.md)
<!-- /frag:index -->
