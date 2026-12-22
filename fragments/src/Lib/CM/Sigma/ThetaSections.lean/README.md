<!-- frag:readme file src/Lib/CM/Sigma/ThetaSections.lean -->
# `src/Lib/CM/Sigma/ThetaSections.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1033 · **Fragments:** 53 · **Reviewed:** 0/53 · **Source:** [ThetaSections.lean](../../../../../../src/Lib/CM/Sigma/ThetaSections.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`isAppellHumbert_multiplier`](02-isAppellHumbert_multiplier.md) | instance | 65–70 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `theta_mem`, `differentiable_theta`, `theta_zero`, `theta_eq_zero_iff`](03-theta_mem-and-3-more.md) | theorems | 73–95 | — | — | ⬜ | *not described yet* |
| 4 | [`deriv_θ_ne_zero`](04-deriv_-_ne_zero.md) | lemma | 98–114 | — | — | ⬜ | *not described yet* |
| 5 | [`twistedTranslate_theta_of_mem`](05-twistedTranslate_theta_of_mem.md) | lemma | 117–121 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_sections_iff_twistedTranslate`](06-mem_sections_iff_twistedTranslate.md) | lemma | 124–138 | — | — | ⬜ | *not described yet* |
| 7 | [`multiplier_eq_neg_sigmaSign`](07-multiplier_eq_neg_sigmaSign.md) | lemma | 141–156 | — | — | ⬜ | *not described yet* |
| 8 | [`twistedTranslate_theta_eq_neg_iff`](08-twistedTranslate_theta_eq_neg_iff.md) | lemma | 159–174 | — | — | ⬜ | *not described yet* |
| 9 | [`sigma_add_two_t`](09-sigma_add_two_t.md) | lemma | 177–187 | — | — | ⬜ | *not described yet* |
| 10 | [`theta_neg`](10-theta_neg.md) | lemma | 190–202 | — | — | ⬜ | *not described yet* |
| 11 | [`theta_sq`](11-theta_sq.md) | lemma | 205–216 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `g₃_eq`, `disc_eq`, `translatedX_add_of_mem`, `translatedX_neg`, `deriv_translatedX`](12-g3_eq-and-4-more.md) | theorems | 219–250 | — | — | ⬜ | *not described yet* |
| 13 | [`deriv_translatedY_eq`](13-deriv_translatedY_eq.md) | lemma | 253–265 | — | — | ⬜ | *not described yet* |
| 14 | [`deriv_translatedX_sq`](14-deriv_translatedX_sq.md) | lemma | 268–278 | — | — | ⬜ | *not described yet* |
| 15 | [`weierstrass_equation`](15-weierstrass_equation.md) | lemma | 281–292 | — | — | ⬜ | *not described yet* |
| 16 | [`theta_add_mul_theta_sub`](16-theta_add_mul_theta_sub.md) | lemma | 295–309 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `analyticAt_translatedX_zero`, `analyticAt_translatedY_zero`, `deriv_translatedY_zero`](17-analyticAt_translatedX_zero-and-2-more.md) | theorems | 312–326 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_mul_sigma_sq_eq_translatedX_mul_theta_sq`](18-exists_mul_sigma_sq_eq_translatedX_mul_theta_sq.md) | lemma | 329–365 | — | — | ⬜ | *not described yet* |
| 19 | [`isOpen_setOf_add_t_notMem`](19-isOpen_setOf_add_t_notMem.md) | lemma | 368–370 | — | — | ⬜ | *not described yet* |
| 20 | [`mul_sigma_mul_deriv_sigma_eq_of_mul_sigma_sq_eq`](20-mul_sigma_mul_deriv_sigma_eq_of_mul_sigma_sq_eq.md) | lemma | 373–384 | — | — | ⬜ | *not described yet* |
| 21 | [`sigma_sq_eq_translatedX_mul_theta_sq`](21-sigma_sq_eq_translatedX_mul_theta_sq.md) | lemma | 387–403 | — | — | ⬜ | *not described yet* |
| 22 | [`translatedX_mul_translatedX_add_t`](22-translatedX_mul_translatedX_add_t.md) | lemma | 406–415 | — | — | ⬜ | *not described yet* |
| 23 | [`translatedYThetaCube_eq_translatedY_mul_theta_cube`](23-translatedYThetaCube_eq_translatedY_mul_theta_cube.md) | lemma | 418–431 | — | — | ⬜ | *not described yet* |
| 24 | [`sigma_sq_eq_and_translatedYThetaCube_eq`](24-sigma_sq_eq_and_translatedYThetaCube_eq.md) | lemma | 434–441 | — | — | ⬜ | *not described yet* |
| 25 | [`translatedYThetaCube_sq_add`](25-translatedYThetaCube_sq_add.md) | lemma | 444–456 | — | — | ⬜ | *not described yet* |
| 26 | [`hermitianForm_mul_of_isIsogeny`](26-hermitianForm_mul_of_isIsogeny.md) | lemma | 459–468 | — | — | ⬜ | *not described yet* |
| 27 | [`twistedTranslate_comp_isogeny`](27-twistedTranslate_comp_isogeny.md) | lemma | 471–488 | — | — | ⬜ | *not described yet* |
| 28 | [`multiplier_quadGen_mul`](28-multiplier_quadGen_mul.md) | lemma | 491–513 | — | — | ⬜ | *not described yet* |
| 29 | [`mul_mem_or_mul_sub_t_mem`](29-mul_mem_or_mul_sub_t_mem.md) | lemma | 516–536 | — | — | ⬜ | *not described yet* |
| 30 | [`multiplier_eq_canonicalMultiplier`](30-multiplier_eq_canonicalMultiplier.md) | lemma | 539–561 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_int_twistedTranslate_theta_eq_neg_one_zpow`](31-exists_int_twistedTranslate_theta_eq_neg_one_zpow.md) | theorem | 564–585 | — | — | ⬜ | *not described yet* |
| 32 | [`multiplier_mul_of_isIsogeny`](32-multiplier_mul_of_isIsogeny.md) | lemma | 588–608 | — | — | ⬜ | *not described yet* |
| 33 | [`comp_mul_mem_sections`](33-comp_mul_mem_sections.md) | lemma | 611–631 | — | — | ⬜ | *not described yet* |
| 34 | [`mem_sections_iff`](34-mem_sections_iff.md) | lemma | 634–665 | — | — | ⬜ | *not described yet* |
| 35 | [`deriv_add_of_mem_sections`](35-deriv_add_of_mem_sections.md) | lemma | 668–682 | — | — | ⬜ | *not described yet* |
| 36 | [Short definitions: `monomialDeg`, `monomialSection`](36-monomialDeg-and-1-more.md) | definitions | 685–696 | — | — | ⬜ | *not described yet* |
| 37 | [`differentiable_monomialSection`](37-differentiable_monomialSection.md) | lemma | 699–701 | — | — | ⬜ | *not described yet* |
| 38 | [`monomialSection_eq`](38-monomialSection_eq.md) | lemma | 704–715 | — | — | ⬜ | *not described yet* |
| 39 | [`monomialSection_mem`](39-monomialSection_mem.md) | lemma | 718–737 | — | — | ⬜ | *not described yet* |
| 40 | [`sections_zero_le_const`](40-sections_zero_le_const.md) | lemma | 740–745 | — | — | ⬜ | *not described yet* |
| 41 | [`deriv_twistedTranslate_theta_comp_mul_ne_zero`](41-deriv_twistedTranslate_theta_comp_mul_ne_zero.md) | lemma | 748–761 | — | — | ⬜ | *not described yet* |
| 42 | [`differentiable_ite_deriv_div_deriv`](42-differentiable_ite_deriv_div_deriv.md) | lemma | 764–787 | — | — | ⬜ | *not described yet* |
| 43 | [`exists_mul_eq_of_mem_sections`](43-exists_mul_eq_of_mem_sections.md) | lemma | 790–824 | — | — | ⬜ | *not described yet* |
| 44 | [`monomialSection_neg_t_ne_zero`](44-monomialSection_neg_t_ne_zero.md) | lemma | 827–837 | — | — | ⬜ | *not described yet* |
| 45 | [`spanningExponents`](45-spanningExponents.md) | def | 840–841 | — | — | ⬜ | *not described yet* |
| 46 | [`mk_mem_spanningExponents`](46-mk_mem_spanningExponents.md) | lemma | 844–846 | — | — | ⬜ | *not described yet* |
| 47 | [`mul_theta_mem_span_monomialSection`](47-mul_theta_mem_span_monomialSection.md) | lemma | 849–857 | — | — | ⬜ | *not described yet* |
| 48 | [`sections_le_span_monomialSection`](48-sections_le_span_monomialSection.md) | lemma | 860–904 | — | — | ⬜ | *not described yet* |
| 49 | [`twistedTranslate_comp_mem`](49-twistedTranslate_comp_mem.md) | lemma | 907–941 | — | — | ⬜ | *not described yet* |
| 50 | [Short theorems: `constantCoeff_taylorVia`, `derivative_taylorVia`, `taylorAtZero_congr`, `taylorAtZero_monomialSection_eq`](50-constantCoeff_taylorVia-and-3-more.md) | theorems | 944–993 | — | — | ⬜ | *not described yet* |
| 51 | [`taylorVia_curve_eq`](51-taylorVia_curve_eq.md) | lemma | 996–1004 | — | — | ⬜ | *not described yet* |
| 52 | [`derivative_taylorVia_translatedX`](52-derivative_taylorVia_translatedX.md) | lemma | 1007–1015 | — | — | ⬜ | *not described yet* |
| 53 | [`derivative_taylorVia_translatedY`](53-derivative_taylorVia_translatedY.md) | lemma | 1018–1033 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/MeanValueAndTaylor.lean`](../../../General/Analysis/MeanValueAndTaylor.lean/README.md) · [`src/Lib/General/NumberTheory/SUnitsAndClassNumber.lean`](../../../General/NumberTheory/SUnitsAndClassNumber.lean/README.md)

**Used by files:** [`src/Lib/CM/GoodReduction.lean`](../../GoodReduction.lean/README.md) · [`src/Lib/CM/Integrality/Doubling.lean`](../../Integrality/Doubling.lean/README.md)
<!-- /frag:index -->
