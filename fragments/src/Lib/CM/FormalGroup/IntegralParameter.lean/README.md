<!-- frag:readme file src/Lib/CM/FormalGroup/IntegralParameter.lean -->
# `src/Lib/CM/FormalGroup/IntegralParameter.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 727 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [IntegralParameter.lean](../../../../../../src/Lib/CM/FormalGroup/IntegralParameter.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `seriesToCp_eq_map`, `coeff_seriesToCp`, `constantCoeff_seriesToCp`, `derivative_seriesToCp`](02-seriesToCp_eq_map-and-3-more.md) | theorems | 63–77 | — | — | ⬜ | *not described yet* |
| 3 | [`IsSeriesGenerator`](03-IsSeriesGenerator.md) | structure | 80–88 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `constantCoeff_rescale`, `rescale_smul`, `constantCoeff_subst_eq`](04-constantCoeff_rescale-and-2-more.md) | theorems | 91–106 | — | — | ⬜ | *not described yet* |
| 5 | [`coeff_one_subst`](05-coeff_one_subst.md) | lemma | 109–116 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `rescale_subst`, `subst_seriesToCp_subst`](06-rescale_subst-and-1-more.md) | theorems | 119–133 | — | — | ⬜ | *not described yet* |
| 7 | [`continuous_subst`](07-continuous_subst.md) | lemma | 136–151 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_subst_inverse`](08-exists_subst_inverse.md) | lemma | 154–179 | — | — | ⬜ | *not described yet* |
| 9 | [`generator_mem`](09-generator_mem.md) | lemma | 182–184 | — | — | ⬜ | *not described yet* |
| 10 | [`smul_mem`](10-smul_mem.md) | lemma | 187–196 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `norm_constantCoeff_le_one`, `norm_coeff_one_le_one`, `norm_constantCoeff_le_one_and_norm_coeff_one_le_one`](11-norm_constantCoeff_le_one-and-2-more.md) | theorems | 199–218 | — | — | ⬜ | *not described yet* |
| 12 | [`of_mem`](12-of_mem.md) | lemma | 221–239 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_mul_eq_one`](13-exists_mul_eq_one.md) | lemma | 242–253 | — | — | ⬜ | *not described yet* |
| 14 | [`rescale_mem`](14-rescale_mem.md) | lemma | 256–270 | — | — | ⬜ | *not described yet* |
| 15 | [`integralSeriesRing`](15-integralSeriesRing.md) | def | 273–283 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `mem_integralSeriesRing`, `isSeriesGenerator_translatedY`](16-mem_integralSeriesRing-and-1-more.md) | theorems | 286–298 | — | — | ⬜ | *not described yet* |
| 17 | [`_root_.New.exists_isRoot_cubic_constantCoeff_eq_zero`](17-_root_.New.exists_isRoot_cubic_constantCoeff_eq_zero.md) | lemma | 301–318 | — | — | ⬜ | *not described yet* |
| 18 | [`taylorVia_translatedX_mem_integralSeriesRing`](18-taylorVia_translatedX_mem_integralSeriesRing.md) | lemma | 321–360 | — | — | ⬜ | *not described yet* |
| 19 | [`derivative_mem_integralSeriesRing`](19-derivative_mem_integralSeriesRing.md) | lemma | 363–386 | — | — | ⬜ | *not described yet* |
| 20 | [`seriesToCp_injective`](20-seriesToCp_injective.md) | lemma | 389–400 | — | — | ⬜ | *not described yet* |
| 21 | [`congruencePart`](21-congruencePart.md) | def | 403–405 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `coeff_congruencePart`, `congruencePart_congruencePart`, `congruencePart_rescale`, `rescale_congruencePart_of_pow_eq_one`](22-coeff_congruencePart-and-3-more.md) | theorems | 408–430 | — | — | ⬜ | *not described yet* |
| 23 | [`congruencePart_eq_sum`](23-congruencePart_eq_sum.md) | lemma | 433–455 | — | — | ⬜ | *not described yet* |
| 24 | [`congruencePart_subst`](24-congruencePart_subst.md) | lemma | 458–475 | — | — | ⬜ | *not described yet* |
| 25 | [`IsSeriesGenerator.subst_injective`](25-IsSeriesGenerator.subst_injective.md) | lemma | 478–484 | — | — | ⬜ | *not described yet* |
| 26 | [`integralBelow`](26-integralBelow.md) | def | 487–499 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `mem_integralBelow`, `X_mul_mem_integralBelow`, `subst_seriesToCp_mem_integralBelow`, `integralBelow_anti`, `norm_pow_sub_one_eq_one`](27-mem_integralBelow-and-4-more.md) | theorems | 502–529 | — | — | ⬜ | *not described yet* |
| 28 | [`mem_range_seriesToCp_of_rescale_eq`](28-mem_range_seriesToCp_of_rescale_eq.md) | lemma | 532–572 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_rescale_eq_smul_X_sub_X_pow`](29-exists_rescale_eq_smul_X_sub_X_pow.md) | lemma | 575–613 | — | — | ⬜ | *not described yet* |
| 30 | [`C_dvd_sub_X_of_rescale_eq`](30-C_dvd_sub_X_of_rescale_eq.md) | lemma | 616–626 | — | — | ⬜ | *not described yet* |
| 31 | [`C_dvd_sub_pow_sub_X_of_rescale_eq`](31-C_dvd_sub_pow_sub_X_of_rescale_eq.md) | lemma | 629–638 | — | — | ⬜ | *not described yet* |
| 32 | [`mem_range_seriesToCp_of_rescale_eq_X_sub_X_pow`](32-mem_range_seriesToCp_of_rescale_eq_X_sub_X_pow.md) | lemma | 641–651 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_seriesToCp_eq_of_rescale_eq`](33-exists_seriesToCp_eq_of_rescale_eq.md) | lemma | 654–670 | — | — | ⬜ | *not described yet* |
| 34 | [`eq_sum_pow_of_sub_pow_eq`](34-eq_sum_pow_of_sub_pow_eq.md) | lemma | 673–680 | — | — | ⬜ | *not described yet* |
| 35 | [`coeff_eq_of_sub_pow_eq_X`](35-coeff_eq_of_sub_pow_eq_X.md) | lemma | 683–701 | — | — | ⬜ | *not described yet* |
| 36 | [`dvd_coeff_sub_of_C_dvd_sub_pow_sub_X`](36-dvd_coeff_sub_of_C_dvd_sub_pow_sub_X.md) | lemma | 704–727 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/CM/Integrality/TorsionValues.lean`](../../Integrality/TorsionValues.lean/README.md)

**Used by files:** [`src/Lib/CM/Integrality/IntegralSections.lean`](../../Integrality/IntegralSections.lean/README.md) · [`src/Lib/General/Algebra/SeriesBounds.lean`](../../../General/Algebra/SeriesBounds.lean/README.md)
<!-- /frag:index -->
