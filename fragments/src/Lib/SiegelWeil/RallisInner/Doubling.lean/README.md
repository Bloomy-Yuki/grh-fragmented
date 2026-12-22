<!-- frag:readme file src/Lib/SiegelWeil/RallisInner/Doubling.lean -->
# `src/Lib/SiegelWeil/RallisInner/Doubling.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 700 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [Doubling.lean](../../../../../../src/Lib/SiegelWeil/RallisInner/Doubling.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`negSourceFactor`](02-negSourceFactor.md) | def | 61–64 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `norm_negSourceFactor`, `theta_negSourceFactor_smul`](03-norm_negSourceFactor-and-1-more.md) | theorems | 67–76 | — | — | ⬜ | *not described yet* |
| 4 | [`doubleDatum`](04-doubleDatum.md) | def | 79–84 | — | — | ⬜ | *not described yet* |
| 5 | [`graphSplitting`](05-graphSplitting.md) | def | 87–107 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `cosetTerm`, `weilMatrixCoeff`, `IsClean`](06-cosetTerm-and-2-more.md) | definitions | 110–136 | — | — | ⬜ | *not described yet* |
| 7 | [`IsSharp`](07-IsSharp.md) | structure | 139–166 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `doubleDatum_apply`, `theta_doubleDatum`, `rho_fromCols_boxProd`](08-doubleDatum_apply-and-2-more.md) | theorems | 169–186 | — | — | ⬜ | *not described yet* |
| 9 | [`doubleDatum_apply_fromCols`](09-doubleDatum_apply_fromCols.md) | lemma | 189–199 | — | — | ⬜ | *not described yet* |
| 10 | [`rho_fromCols_zero_doubleDatum`](10-rho_fromCols_zero_doubleDatum.md) | lemma | 202–207 | — | — | ⬜ | *not described yet* |
| 11 | [`zeroTerm_graphSplitting`](11-zeroTerm_graphSplitting.md) | lemma | 210–250 | — | — | ⬜ | *not described yet* |
| 12 | [`zeroTerm_doubleDatum_rho`](12-zeroTerm_doubleDatum_rho.md) | lemma | 253–278 | — | — | ⬜ | *not described yet* |
| 13 | [`pairWeil_rho_shiftMatrix`](13-pairWeil_rho_shiftMatrix.md) | lemma | 281–300 | — | — | ⬜ | *not described yet* |
| 14 | [`mul_eq_zero_of_zeroTerm_ne_zero`](14-mul_eq_zero_of_zeroTerm_ne_zero.md) | lemma | 303–334 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_graph_eq_of_zeroTerm_ne_zero`](15-exists_graph_eq_of_zeroTerm_ne_zero.md) | lemma | 337–370 | — | — | ⬜ | *not described yet* |
| 16 | [`graphSplitting_lagrangian_injective`](16-graphSplitting_lagrangian_injective.md) | lemma | 373–382 | — | — | ⬜ | *not described yet* |
| 17 | [`theta_splitWeil_doubleDatum`](17-theta_splitWeil_doubleDatum.md) | lemma | 385–409 | — | — | ⬜ | *not described yet* |
| 18 | [`zeroTerm_graphSplitting_doubleDatum`](18-zeroTerm_graphSplitting_doubleDatum.md) | lemma | 412–421 | — | — | ⬜ | *not described yet* |
| 19 | [`integral_conj_theta_mul_theta`](19-integral_conj_theta_mul_theta.md) | theorem | 424–447 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_doubling_bound`](20-exists_doubling_bound.md) | lemma | 450–489 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_doubling_le_height`](21-exists_doubling_le_height.md) | lemma | 492–528 | — | — | ⬜ | *not described yet* |
| 22 | [`measurePreserving_quotMeasure_unfold`](22-measurePreserving_quotMeasure_unfold.md) | lemma | 531–541 | — | — | ⬜ | *not described yet* |
| 23 | [`enorm_mul_height_pow_le`](23-enorm_mul_height_pow_le.md) | lemma | 544–555 | — | — | ⬜ | *not described yet* |
| 24 | [`inner_product_formula`](24-inner_product_formula.md) | theorem | 558–633 | — | — | ⬜ | *not described yet* |
| 25 | [`weilMatrixCoeff_mul`](25-weilMatrixCoeff_mul.md) | lemma | 636–669 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_integral_isotropic_frame`](26-exists_integral_isotropic_frame.md) | lemma | 672–700 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Formula/WeilRange.lean`](../../Formula/WeilRange.lean/README.md) · [`src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean`](../../UnramifiedSeries/VacuumCoefficients.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/RallisInner/SharpData.lean`](../SharpData.lean/README.md)
<!-- /frag:index -->
