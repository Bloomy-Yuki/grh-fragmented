<!-- frag:readme file src/Lib/DiscreteSeries/Character/FormalDegree.lean -->
# `src/Lib/DiscreteSeries/Character/FormalDegree.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 631 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [FormalDegree.lean](../../../../../../src/Lib/DiscreteSeries/Character/FormalDegree.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`dotProduct_add_gain_le_comp_perm`](02-dotProduct_add_gain_le_comp_perm.md) | theorem | 54–66 | — | — | ⬜ | *not described yet* |
| 3 | [`sum_sign_mul_eval_alternant`](03-sum_sign_mul_eval_alternant.md) | lemma | 69–87 | — | — | ⬜ | *not described yet* |
| 4 | [`lowerCount_dotProduct_lt_of_coeff_ne_zero`](04-lowerCount_dotProduct_lt_of_coeff_ne_zero.md) | lemma | 90–127 | — | — | ⬜ | *not described yet* |
| 5 | [`coeff_top_of_isConeSeriesMultiple`](05-coeff_top_of_isConeSeriesMultiple.md) | lemma | 130–189 | — | — | ⬜ | *not described yet* |
| 6 | [`prod_compact_mul_prod_noncompact`](06-prod_compact_mul_prod_noncompact.md) | lemma | 192–199 | — | — | ⬜ | *not described yet* |
| 7 | [`prod_noncompact_neg`](07-prod_noncompact_neg.md) | lemma | 202–215 | — | — | ⬜ | *not described yet* |
| 8 | [`lowestKType_add_lowerCount_eq`](08-lowestKType_add_lowerCount_eq.md) | lemma | 218–234 | — | — | ⬜ | *not described yet* |
| 9 | [`add_smul_lowerCount_lt`](09-add_smul_lowerCount_lt.md) | lemma | 237–260 | — | — | ⬜ | *not described yet* |
| 10 | [`coeff_mul_alternant_of_level_le`](10-coeff_mul_alternant_of_level_le.md) | lemma | 263–284 | — | — | ⬜ | *not described yet* |
| 11 | [`coeff_alternant_self`](11-coeff_alternant_self.md) | lemma | 287–291 | — | — | ⬜ | *not described yet* |
| 12 | [`eq_smul_of_coeff_eq_of_level_le`](12-eq_smul_of_coeff_eq_of_level_le.md) | lemma | 294–309 | — | — | ⬜ | *not described yet* |
| 13 | [`lowerCount_neg_compactForm_lt`](13-lowerCount_neg_compactForm_lt.md) | lemma | 312–318 | — | — | ⬜ | *not described yet* |
| 14 | [`numeratorExponent`](14-numeratorExponent.md) | def | 321–324 | — | — | ⬜ | *not described yet* |
| 15 | [`two_mul_numeratorExponent`](15-two_mul_numeratorExponent.md) | lemma | 327–335 | — | — | ⬜ | *not described yet* |
| 16 | [`torusEval_rootProd_mul_kTypeChar`](16-torusEval_rootProd_mul_kTypeChar.md) | lemma | 338–348 | — | — | ⬜ | *not described yet* |
| 17 | [`level_add_lt_of_coeff_ne_zero`](17-level_add_lt_of_coeff_ne_zero.md) | lemma | 351–363 | — | — | ⬜ | *not described yet* |
| 18 | [`coeff_pow_mul_alternant_one_of_level_le`](18-coeff_pow_mul_alternant_one_of_level_le.md) | lemma | 366–390 | — | — | ⬜ | *not described yet* |
| 19 | [`isWeylAntisymm_pow_mul_alternant`](19-isWeylAntisymm_pow_mul_alternant.md) | lemma | 393–403 | — | — | ⬜ | *not described yet* |
| 20 | [`isConeSeriesMultiple_pow_mul_alternant`](20-isConeSeriesMultiple_pow_mul_alternant.md) | lemma | 406–414 | — | — | ⬜ | *not described yet* |
| 21 | [`formalDegree_mul_kTypeNormSq_and_isOrbitalLaurent`](21-formalDegree_mul_kTypeNormSq_and_isOrbitalLaurent.md) | lemma | 417–504 | — | — | ⬜ | *not described yet* |
| 22 | [`formalDegree_eq_weylDimensionPoly`](22-formalDegree_eq_weylDimensionPoly.md) | theorem | 507–513 | — | — | ⬜ | *not described yet* |
| 23 | [`integrable_dsCoeff_conj`](23-integrable_dsCoeff_conj.md) | theorem | 516–545 | — | — | ⬜ | *not described yet* |
| 24 | [`neg_one_pow_mul_sum_integral_dsKernel`](24-neg_one_pow_mul_sum_integral_dsKernel.md) | theorem | 548–606 | — | — | ⬜ | *not described yet* |
| 25 | [`harish_chandra_degree_and_orbital`](25-harish_chandra_degree_and_orbital.md) | theorem | 609–631 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Character/MultiplicityOrbitalIntegral.lean`](../MultiplicityOrbitalIntegral.lean/README.md) · [`src/Lib/DiscreteSeries/Character/OpenOrbitIntegral.lean`](../OpenOrbitIntegral.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/TraceComparison.lean`](../../../Adelic/TraceFormula/TraceComparison.lean/README.md) · [`src/New/Spanning/Bessel/FillingData.lean`](../../../../New/Spanning/Bessel/FillingData.lean/README.md)
<!-- /frag:index -->
