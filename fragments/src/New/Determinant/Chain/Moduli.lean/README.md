<!-- frag:readme file src/New/Determinant/Chain/Moduli.lean -->
# `src/New/Determinant/Chain/Moduli.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 473 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [Moduli.lean](../../../../../../src/New/Determinant/Chain/Moduli.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–37 | — | — | ⬜ | *not described yet* |
| 2 | [`card_residueRing_twistModulus`](02-card_residueRing_twistModulus.md) | lemma | 40–50 | — | — | ⬜ | *not described yet* |
| 3 | [`lRatioProd`](03-lRatioProd.md) | def | 53–63 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `CriticalPair.L_inv`, `CriticalPair.L_mul_inv`, `lRatioProd_nonneg`, `CriticalPair.ofReal_lRatioProd`, `CriticalPair.lRatioProd_eq_prod_norm_div`](04-CriticalPair.L_inv-and-4-more.md) | theorems | 66–106 | — | — | ⬜ | *not described yet* |
| 5 | [`CriticalPair.lValueProd_mul_inv_eq`](05-CriticalPair.lValueProd_mul_inv_eq.md) | lemma | 109–128 | — | — | ⬜ | *not described yet* |
| 6 | [`CriticalPair.lRatioProd_one_pow`](06-CriticalPair.lRatioProd_one_pow.md) | lemma | 131–141 | — | — | ⬜ | *not described yet* |
| 7 | [`HasAbsUpToNormPower`](07-HasAbsUpToNormPower.md) | def | 144–149 | — | — | ⬜ | *not described yet* |
| 8 | [`HasAbsUpToNormPower.mul`](08-HasAbsUpToNormPower.mul.md) | lemma | 152–163 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `HasAbsUpToNormPower.of_norm_sq_eq_mul_card_zpow`, `HasAbsUpToNormPower.one`, `HasAbsUpToNormPower.const`, `HasAbsUpToNormPower.inv`](09-HasAbsUpToNormPower.of_norm_sq_eq_mul_card_zpow-and-3-more.md) | theorems | 166–184 | — | — | ⬜ | *not described yet* |
| 10 | [`HasAbsUpToNormPower.prod`](10-HasAbsUpToNormPower.prod.md) | lemma | 187–196 | — | — | ⬜ | *not described yet* |
| 11 | [`HasAbsUpToNormPower.exists_norm_div_eq`](11-HasAbsUpToNormPower.exists_norm_div_eq.md) | lemma | 199–218 | — | — | ⬜ | *not described yet* |
| 12 | [`CriticalPair.hasAbsUpToNormPower_of_norm_sq_eq_lValueProd`](12-CriticalPair.hasAbsUpToNormPower_of_norm_sq_eq_lValueProd.md) | lemma | 221–238 | — | — | ⬜ | *not described yet* |
| 13 | [`IsRamifiedRatio`](13-IsRamifiedRatio.md) | def | 241–246 | — | — | ⬜ | *not described yet* |
| 14 | [`HasSmallRatios.heightLe_inv_rpow_mul_prod`](14-HasSmallRatios.heightLe_inv_rpow_mul_prod.md) | theorem | 249–280 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `IsRamifiedRatio.nonneg`, `IsRamifiedRatio.apply_one`](15-IsRamifiedRatio.nonneg-and-1-more.md) | theorems | 283–293 | — | — | ⬜ | *not described yet* |
| 16 | [`quotientPair`](16-quotientPair.md) | def | 296–315 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `quotientPair_character`, `isRamified_quotientPair`](17-quotientPair_character-and-1-more.md) | theorems | 318–327 | — | — | ⬜ | *not described yet* |
| 18 | [`quotientRatio`](18-quotientRatio.md) | def | 330–336 | — | — | ⬜ | *not described yet* |
| 19 | [`quotientRatio_add_eq_lRatioProd`](19-quotientRatio_add_eq_lRatioProd.md) | lemma | 339–343 | — | — | ⬜ | *not described yet* |
| 20 | [`isRamifiedRatio_quotientRatio`](20-isRamifiedRatio_quotientRatio.md) | lemma | 346–356 | — | — | ⬜ | *not described yet* |
| 21 | [`isPrimitiveMulChar_of_isTameFor`](21-isPrimitiveMulChar_of_isTameFor.md) | lemma | 359–396 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `CriticalPair.isTameFor_mul`, `CriticalPair.isTameFor_mul_inv`](22-CriticalPair.isTameFor_mul-and-1-more.md) | theorems | 399–418 | — | — | ⬜ | *not described yet* |
| 23 | [`CriticalPair.lValueProd_mul_zpow_eq`](23-CriticalPair.lValueProd_mul_zpow_eq.md) | lemma | 421–433 | — | — | ⬜ | *not described yet* |
| 24 | [`CriticalPair.isTameFor_mul_and_lValueProd_eq`](24-CriticalPair.isTameFor_mul_and_lValueProd_eq.md) | theorem | 436–457 | — | — | ⬜ | *not described yet* |
| 25 | [`CriticalPair.isTameFor_inv_mul_pow`](25-CriticalPair.isTameFor_inv_mul_pow.md) | lemma | 460–473 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/GridPaths.lean`](../../AuxiliaryForms/GridPaths.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ExchangeData.lean`](../../../OneLift/ComparisonOperator/ExchangeData.lean/README.md) · [`src/New/OneLift/HeckeValues/TwistedRatio.lean`](../../../OneLift/HeckeValues/TwistedRatio.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/GridFirstColumns.lean`](../../AuxiliaryForms/GridFirstColumns.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/Turns.lean`](../../AuxiliaryForms/Turns.lean/README.md) · [`src/New/Determinant/Chain/ChainNorms.lean`](../ChainNorms.lean/README.md)
<!-- /frag:index -->
