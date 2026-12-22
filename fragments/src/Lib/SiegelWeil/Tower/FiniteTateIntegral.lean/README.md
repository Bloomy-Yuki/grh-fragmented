<!-- frag:readme file src/Lib/SiegelWeil/Tower/FiniteTateIntegral.lean -->
# `src/Lib/SiegelWeil/Tower/FiniteTateIntegral.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 420 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [FiniteTateIntegral.lean](../../../../../../src/Lib/SiegelWeil/Tower/FiniteTateIntegral.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `lValueProd`, `lValueProdInt`, `lSharp`](02-lValueProd-and-2-more.md) | definitions | 50–69 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `SplitTameChar.weight_ne_zero`, `SplitTameChar.L_ne_zero`, `lSharp_pos`](03-SplitTameChar.weight_ne_zero-and-2-more.md) | theorems | 72–84 | — | — | ⬜ | *not described yet* |
| 4 | [`lValueProd_succ`](04-lValueProd_succ.md) | theorem | 87–100 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `lValueProd_pos`, `lValueProdInt_pos`, `lValueProdInt_natCast`, `lValueProdInt_neg_natCast`, `lValueProdInt_succ`, `lValueProdInt_neg`](05-lValueProd_pos-and-5-more.md) | theorems | 103–140 | — | — | ⬜ | *not described yet* |
| 6 | [`lineFinFactor`](06-lineFinFactor.md) | def | 143–154 | — | — | ⬜ | *not described yet* |
| 7 | [`lineFinFactor_zero`](07-lineFinFactor_zero.md) | lemma | 157–158 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_lineFinFactor_uniformizer_eq`](08-exists_lineFinFactor_uniformizer_eq.md) | lemma | 161–178 | — | — | ⬜ | *not described yet* |
| 9 | [`valuation_of_lineFinFactor_ne_zero`](09-valuation_of_lineFinFactor_ne_zero.md) | lemma | 181–198 | — | — | ⬜ | *not described yet* |
| 10 | [`lineFinFactor_mul_finPart`](10-lineFinFactor_mul_finPart.md) | lemma | 201–207 | — | — | ⬜ | *not described yet* |
| 11 | [`lineFinFactor_congr`](11-lineFinFactor_congr.md) | lemma | 210–224 | — | — | ⬜ | *not described yet* |
| 12 | [`finTateIntegrand`](12-finTateIntegrand.md) | def | 227–230 | — | — | ⬜ | *not described yet* |
| 13 | [`measureReal_idelesUnitOff_empty_pos`](13-measureReal_idelesUnitOff_empty_pos.md) | lemma | 233–236 | — | — | ⬜ | *not described yet* |
| 14 | [`integral_finTateIntegrand`](14-integral_finTateIntegrand.md) | lemma | 239–255 | — | — | ⬜ | *not described yet* |
| 15 | [`continuousOn_L`](15-continuousOn_L.md) | lemma | 258–263 | — | — | ⬜ | *not described yet* |
| 16 | [`poissonVariable`](16-poissonVariable.md) | def | 266–272 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `poissonVariable_true`, `poissonVariable_false`](17-poissonVariable_true-and-1-more.md) | theorems | 275–278 | — | — | ⬜ | *not described yet* |
| 18 | [`baseChange_poissonVariable`](18-baseChange_poissonVariable.md) | lemma | 281–289 | — | — | ⬜ | *not described yet* |
| 19 | [`ideleAbs_poissonVariable_false`](19-ideleAbs_poissonVariable_false.md) | lemma | 292–294 | — | — | ⬜ | *not described yet* |
| 20 | [`ideleParts`](20-ideleParts.md) | def | 297–300 | — | — | ⬜ | *not described yet* |
| 21 | [`realIdele_mul_finIdeleIncl_ideleParts`](21-realIdele_mul_finIdeleIncl_ideleParts.md) | lemma | 303–305 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_haar_ideleParts`](22-exists_haar_ideleParts.md) | lemma | 308–323 | — | — | ⬜ | *not described yet* |
| 23 | [`principalAdeleUnit`](23-principalAdeleUnit.md) | abbrev | 326–327 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_equiv_principalAdeleUnits`](24-exists_equiv_principalAdeleUnits.md) | lemma | 330–345 | — | — | ⬜ | *not described yet* |
| 25 | [`measurePreserving_prod_parameters`](25-measurePreserving_prod_parameters.md) | lemma | 348–369 | — | — | ⬜ | *not described yet* |
| 26 | [`integral_ideleClass_tsum`](26-integral_ideleClass_tsum.md) | lemma | 372–420 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Avatar/HeckeBaseChange.lean`](../../../ClassField/Avatar/HeckeBaseChange.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/SiegelWeil/Tower/RealConeIntegral.lean`](../RealConeIntegral.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean`](../LargeSideConstantTerm.lean/README.md) · [`src/New/OneLift/HeckeValues/TwistedRatio.lean`](../../../../New/OneLift/HeckeValues/TwistedRatio.lean/README.md)
<!-- /frag:index -->
