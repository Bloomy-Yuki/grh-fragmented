<!-- frag:readme file src/Lib/SiegelWeil/UnramifiedSeries/RallisSeries.lean -->
# `src/Lib/SiegelWeil/UnramifiedSeries/RallisSeries.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 712 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [RallisSeries.lean](../../../../../../src/Lib/SiegelWeil/UnramifiedSeries/RallisSeries.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–79 | — | — | ⬜ | *not described yet* |
| 2 | [`induction_on_stepWeight`](02-induction_on_stepWeight.md) | lemma | 81–130 | — | — | ⬜ | *not described yet* |
| 3 | [`summable_norm_vacuumCoeff`](03-summable_norm_vacuumCoeff.md) | theorem | 133–145 | — | — | ⬜ | *not described yet* |
| 4 | [`tendstoUniformly_rallisSeries`](04-tendstoUniformly_rallisSeries.md) | lemma | 148–158 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `norm_rallisSeries_le`, `continuous_rallisSeries`, `rallisSeries_comp_mul_left`](05-norm_rallisSeries_le-and-2-more.md) | theorems | 161–188 | — | — | ⬜ | *not described yet* |
| 6 | [`rallisSeries_comp_mul_right`](06-rallisSeries_comp_mul_right.md) | lemma | 191–203 | — | — | ⬜ | *not described yet* |
| 7 | [`rallisSeries_mul_of_mem_localLevel`](07-rallisSeries_mul_of_mem_localLevel.md) | lemma | 206–241 | — | — | ⬜ | *not described yet* |
| 8 | [`hasLevel_rallisSeries`](08-hasLevel_rallisSeries.md) | lemma | 244–253 | — | — | ⬜ | *not described yet* |
| 9 | [`hasSum_integral_mul_rallisSeries`](09-hasSum_integral_mul_rallisSeries.md) | lemma | 256–286 | — | — | ⬜ | *not described yet* |
| 10 | [`realConv_rallisSeries`](10-realConv_rallisSeries.md) | lemma | 289–302 | — | — | ⬜ | *not described yet* |
| 11 | [`hasSum_petersson_rallisSeries`](11-hasSum_petersson_rallisSeries.md) | lemma | 305–324 | — | — | ⬜ | *not described yet* |
| 12 | [`isAutomorphic_rallisSeries`](12-isAutomorphic_rallisSeries.md) | lemma | 327–343 | — | — | ⬜ | *not described yet* |
| 13 | [`isForm_rallisSeries`](13-isForm_rallisSeries.md) | lemma | 346–363 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_form_eq_rallisSeries`](14-exists_form_eq_rallisSeries.md) | theorem | 366–379 | — | — | ⬜ | *not described yet* |
| 15 | [`rallisSeries_union`](15-rallisSeries_union.md) | lemma | 382–416 | — | — | ⬜ | *not described yet* |
| 16 | [`tsum_compl_one_norm_vacuumCoeff_le`](16-tsum_compl_one_norm_vacuumCoeff_le.md) | lemma | 419–446 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_zero_of_rallisSeries_eq_zero_of_tsum_le`](17-eq_zero_of_rallisSeries_eq_zero_of_tsum_le.md) | lemma | 449–489 | — | — | ⬜ | *not described yet* |
| 18 | [`hasLevel_rallisSeries_of_disjoint`](18-hasLevel_rallisSeries_of_disjoint.md) | lemma | 492–501 | — | — | ⬜ | *not described yet* |
| 19 | [`eq_zero_of_rallisSeries_eq_zero`](19-eq_zero_of_rallisSeries_eq_zero.md) | theorem | 504–534 | — | — | ⬜ | *not described yet* |
| 20 | [`vacuumSum`](20-vacuumSum.md) | def | 537–545 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `rallisSeries_const`, `IsUnramifiedOn.mono`, `vacuumCoeff_cosetRep_mk`](21-rallisSeries_const-and-2-more.md) | theorems | 548–567 | — | — | ⬜ | *not described yet* |
| 22 | [`vacuumSum_eq_tsum`](22-vacuumSum_eq_tsum.md) | lemma | 570–582 | — | — | ⬜ | *not described yet* |
| 23 | [`vacuumSum_empty`](23-vacuumSum_empty.md) | lemma | 585–592 | — | — | ⬜ | *not described yet* |
| 24 | [`vacuumSum_union`](24-vacuumSum_union.md) | lemma | 595–606 | — | — | ⬜ | *not described yet* |
| 25 | [`tendsto_vacuumSum_inter`](25-tendsto_vacuumSum_inter.md) | lemma | 609–654 | — | — | ⬜ | *not described yet* |
| 26 | [`vacuumSum_eq_of_hasProd`](26-vacuumSum_eq_of_hasProd.md) | lemma | 657–712 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean`](../VacuumCoefficients.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/RallisInner/SharpData.lean`](../../RallisInner/SharpData.lean/README.md)

**External packages:** `Mathlib`
<!-- /frag:index -->
