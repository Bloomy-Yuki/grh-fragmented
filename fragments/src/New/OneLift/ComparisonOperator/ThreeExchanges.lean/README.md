<!-- frag:readme file src/New/OneLift/ComparisonOperator/ThreeExchanges.lean -->
# `src/New/OneLift/ComparisonOperator/ThreeExchanges.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1090 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [ThreeExchanges.lean](../../../../../../src/New/OneLift/ComparisonOperator/ThreeExchanges.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–86 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `signPoint`, `mainPairPoint`](02-signPoint-and-1-more.md) | definitions | 89–95 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `k_add_six_le_t`, `signPoint_mem_Icc`, `mainPairPoint_mem_Icc`, `k_add_t_add_one_le_liftWeight`, `liftWeight_le_four_mul_b`, `exponent_add_mainPairPoint_le_liftWeight`, `chiMLocal_zpow_eq_one_of_not_isChosen`](03-k_add_six_le_t-and-6-more.md) | theorems | 98–143 | — | — | ⬜ | *not described yet* |
| 4 | [`exchangePair`](04-exchangePair.md) | def | 146–185 | — | — | ⬜ | *not described yet* |
| 5 | [`heckeValueProd`](05-heckeValueProd.md) | def | 188–198 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_mul_stdClassSum_modKernelStdSpace_eq_one`](06-exists_mul_stdClassSum_modKernelStdSpace_eq_one.md) | lemma | 201–263 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_stdClassSum_modKernelStdSpace_neg_eq_one`](07-exists_stdClassSum_modKernelStdSpace_neg_eq_one.md) | lemma | 266–294 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_mul_stdClassSum_eq_carrierForm`](08-exists_mul_stdClassSum_eq_carrierForm.md) | lemma | 297–373 | — | — | ⬜ | *not described yet* |
| 9 | [`carrierForm_mem_rapidOfLevel_and_isAdelicHol`](09-carrierForm_mem_rapidOfLevel_and_isAdelicHol.md) | lemma | 376–444 | — | — | ⬜ | *not described yet* |
| 10 | [`fockInner_realPairWeil_variableMinor_pow_eq_self`](10-fockInner_realPairWeil_variableMinor_pow_eq_self.md) | lemma | 447–489 | — | — | ⬜ | *not described yet* |
| 11 | [`carrierForm_ne_zero`](11-carrierForm_ne_zero.md) | lemma | 492–525 | — | — | ⬜ | *not described yet* |
| 12 | [`carrierChar_inv_div_twistedChiMPow_mul_upsilonU1_pow`](12-carrierChar_inv_div_twistedChiMPow_mul_upsilonU1_pow.md) | lemma | 528–563 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `twistedChiMPow_inv_mul_upsilonU1_pow`, `twistedChiMPow_mul_upsilonU1_pow`](13-twistedChiMPow_inv_mul_upsilonU1_pow-and-1-more.md) | theorems | 566–580 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `enlargedSpace`, `enlargedPoint`](14-enlargedSpace-and-1-more.md) | definitions | 583–597 | — | — | ⬜ | *not described yet* |
| 15 | [`signOrder`](15-signOrder.md) | def | 600–609 | — | — | ⬜ | *not described yet* |
| 16 | [`signs_eq_blockSigns_signOrder`](16-signs_eq_blockSigns_signOrder.md) | lemma | 612–629 | — | — | ⬜ | *not described yet* |
| 17 | [`invariantTraceChar`](17-invariantTraceChar.md) | def | 632–638 | — | — | ⬜ | *not described yet* |
| 18 | [`invariantTraceChar_mul`](18-invariantTraceChar_mul.md) | lemma | 641–650 | — | — | ⬜ | *not described yet* |
| 19 | [`twistedChiMod`](19-twistedChiMod.md) | abbrev | 653–657 | — | — | ⬜ | *not described yet* |
| 20 | [`thirdExchangeKernel`](20-thirdExchangeKernel.md) | def | 660–675 | — | — | ⬜ | *not described yet* |
| 21 | [`thirdExchangeLeftSide`](21-thirdExchangeLeftSide.md) | def | 678–685 | — | — | ⬜ | *not described yet* |
| 22 | [`firstFactorChar_mul_upsilonU1_pow`](22-firstFactorChar_mul_upsilonU1_pow.md) | lemma | 688–696 | — | — | ⬜ | *not described yet* |
| 23 | [`isTameFor_twistedChiMPow_mul_carrierChar`](23-isTameFor_twistedChiMPow_mul_carrierChar.md) | lemma | 699–713 | — | — | ⬜ | *not described yet* |
| 24 | [`matchedPoly_constantRows`](24-matchedPoly_constantRows.md) | lemma | 716–747 | — | — | ⬜ | *not described yet* |
| 25 | [`integral_carrierForm_mul_eq_card_mul_choiceFn`](25-integral_carrierForm_mul_eq_card_mul_choiceFn.md) | lemma | 750–786 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_mul_thirdExchangeLeftSide_eq_choiceFn`](26-exists_mul_thirdExchangeLeftSide_eq_choiceFn.md) | lemma | 789–839 | — | — | ⬜ | *not described yet* |
| 27 | [`productDatum`](27-productDatum.md) | def | 842–853 | — | — | ⬜ | *not described yet* |
| 28 | [`stdClassSum_thirdExchangeKernel_productDatum`](28-stdClassSum_thirdExchangeKernel_productDatum.md) | lemma | 856–923 | — | — | ⬜ | *not described yet* |
| 29 | [`stdClassSum_thirdExchangeKernel_eq_productDatum`](29-stdClassSum_thirdExchangeKernel_eq_productDatum.md) | lemma | 926–963 | — | — | ⬜ | *not described yet* |
| 30 | [`thirdExchangeLeftSide_eq_kernelClassSum`](30-thirdExchangeLeftSide_eq_kernelClassSum.md) | lemma | 966–981 | — | — | ⬜ | *not described yet* |
| 31 | [`goodForms_mem_rapidOfLevel`](31-goodForms_mem_rapidOfLevel.md) | lemma | 984–1006 | — | — | ⬜ | *not described yet* |
| 32 | [`polyVector_letterPoly_mem_holomorphicData`](32-polyVector_letterPoly_mem_holomorphicData.md) | lemma | 1009–1045 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_choiceFn_eq_mul_kernelClassSum`](33-exists_choiceFn_eq_mul_kernelClassSum.md) | lemma | 1048–1056 | — | — | ⬜ | *not described yet* |
| 34 | [`mul_choiceFn_mem_rapidOfLevel`](34-mul_choiceFn_mem_rapidOfLevel.md) | lemma | 1059–1072 | — | — | ⬜ | *not described yet* |
| 35 | [`isAdelicHol_choiceFn`](35-isAdelicHol_choiceFn.md) | lemma | 1075–1090 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Reproduction.lean`](../../../../Lib/SiegelWeil/Reproduction.lean/README.md) · [`src/New/Determinant/Exchange/ExplicitMatching.lean`](../../../Determinant/Exchange/ExplicitMatching.lean/README.md) · [`src/New/OneLift/ComparisonOperator/FirstFactors.lean`](../FirstFactors.lean/README.md)

**Used by files:** [`src/New/Congruences/Selmer/ClassSums.lean`](../../../Congruences/Selmer/ClassSums.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ProductsSpan.lean`](../ProductsSpan.lean/README.md) · [`src/New/OneLift/HeckeValues/TwistedValueHeights.lean`](../../HeckeValues/TwistedValueHeights.lean/README.md)
<!-- /frag:index -->
