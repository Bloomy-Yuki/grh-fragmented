<!-- frag:readme file src/New/Determinant/Exchange/LargeTriple.lean -->
# `src/New/Determinant/Exchange/LargeTriple.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1243 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [LargeTriple.lean](../../../../../../src/New/Determinant/Exchange/LargeTriple.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`thetaOnRealData`](02-thetaOnRealData.md) | def | 73–82 | — | — | ⬜ | *not described yet* |
| 3 | [`RepresentedBy.of_conjTranspose_mul_mul`](03-RepresentedBy.of_conjTranspose_mul_mul.md) | lemma | 85–104 | — | — | ⬜ | *not described yet* |
| 4 | [`SlicesVanishOutside`](04-SlicesVanishOutside.md) | def | 107–111 | — | — | ⬜ | *not described yet* |
| 5 | [`coordMatrix_mul_fromBlocks_eq_fromCols`](05-coordMatrix_mul_fromBlocks_eq_fromCols.md) | lemma | 114–139 | — | — | ⬜ | *not described yet* |
| 6 | [`hasIntegrableTerms_localDatum_of_eq_stdDatum`](06-hasIntegrableTerms_localDatum_of_eq_stdDatum.md) | lemma | 142–182 | — | — | ⬜ | *not described yet* |
| 7 | [`thetaTerm_localDatum_of_eq_stdDatum`](07-thetaTerm_localDatum_of_eq_stdDatum.md) | lemma | 185–233 | — | — | ⬜ | *not described yet* |
| 8 | [`centreCoeff_thetaIntegral_localDatum_eq_zero`](08-centreCoeff_thetaIntegral_localDatum_eq_zero.md) | lemma | 236–287 | — | — | ⬜ | *not described yet* |
| 9 | [`thetaTerm_eq_and_centreCoeff_eq_zero`](09-thetaTerm_eq_and_centreCoeff_eq_zero.md) | lemma | 290–339 | — | — | ⬜ | *not described yet* |
| 10 | [`thetaOnRealData_boxProd_eq_mul`](10-thetaOnRealData_boxProd_eq_mul.md) | lemma | 342–380 | — | — | ⬜ | *not described yet* |
| 11 | [`thetaLarge_eq_apply_one_of_even_rank`](11-thetaLarge_eq_apply_one_of_even_rank.md) | theorem | 383–444 | — | — | ⬜ | *not described yet* |
| 12 | [`equalRankThetaRatio`](12-equalRankThetaRatio.md) | def | 447–454 | — | — | ⬜ | *not described yet* |
| 13 | [`RowColExchangeIdentity`](13-RowColExchangeIdentity.md) | def | 457–476 | — | — | ⬜ | *not described yet* |
| 14 | [`mem_map_sum_iff_fixes_cols`](14-mem_map_sum_iff_fixes_cols.md) | lemma | 479–495 | — | — | ⬜ | *not described yet* |
| 15 | [`map_snd_adeleMatrix_inv_mul`](15-map_snd_adeleMatrix_inv_mul.md) | lemma | 498–504 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_blockSumOne_mul_mem_stdLevel`](16-exists_blockSumOne_mul_mem_stdLevel.md) | lemma | 507–540 | — | — | ⬜ | *not described yet* |
| 17 | [`namedVector_det_fromCols_eq_boxProd`](17-namedVector_det_fromCols_eq_boxProd.md) | lemma | 543–576 | — | — | ⬜ | *not described yet* |
| 18 | [`namedVector_det_star_eq_vacElem`](18-namedVector_det_star_eq_vacElem.md) | lemma | 579–604 | — | — | ⬜ | *not described yet* |
| 19 | [`det_mem_idelesUnitOff_of_mul_mem`](19-det_mem_idelesUnitOff_of_mul_mem.md) | lemma | 607–614 | — | — | ⬜ | *not described yet* |
| 20 | [`stdColDatum_transpose_eq_stdDatum`](20-stdColDatum_transpose_eq_stdDatum.md) | lemma | 617–642 | — | — | ⬜ | *not described yet* |
| 21 | [`gram_sum_fromRows_one_zero`](21-gram_sum_fromRows_one_zero.md) | lemma | 645–651 | — | — | ⬜ | *not described yet* |
| 22 | [`thetaTerm_stdRowDatum_mul_of_mem_stdLevel`](22-thetaTerm_stdRowDatum_mul_of_mem_stdLevel.md) | lemma | 654–676 | — | — | ⬜ | *not described yet* |
| 23 | [`thetaTerm_stdRowDatum_eq`](23-thetaTerm_stdRowDatum_eq.md) | lemma | 679–730 | — | — | ⬜ | *not described yet* |
| 24 | [`thetaTerm_stdColDatum_eq`](24-thetaTerm_stdColDatum_eq.md) | lemma | 733–780 | — | — | ⬜ | *not described yet* |
| 25 | [`infiniteDet`](25-infiniteDet.md) | def | 783–785 | — | — | ⬜ | *not described yet* |
| 26 | [`infiniteDet_apply`](26-infiniteDet_apply.md) | lemma | 788–792 | — | — | ⬜ | *not described yet* |
| 27 | [`det_eq_realIdele_mul_finIdeleIncl`](27-det_eq_realIdele_mul_finIdeleIncl.md) | lemma | 795–802 | — | — | ⬜ | *not described yet* |
| 28 | [`IsPeriodIdentity`](28-IsPeriodIdentity.md) | def | 805–833 | — | — | ⬜ | *not described yet* |
| 29 | [`thetaOnRealData_smul`](29-thetaOnRealData_smul.md) | lemma | 836–840 | — | — | ⬜ | *not described yet* |
| 30 | [`thetaOnRealData_mul_real`](30-thetaOnRealData_mul_real.md) | lemma | 843–860 | — | — | ⬜ | *not described yet* |
| 31 | [`adeleMatrix_inv_sum_mul_mul_fromRows`](31-adeleMatrix_inv_sum_mul_mul_fromRows.md) | lemma | 863–869 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_integral_thetaTerm_eq_of_periods`](32-exists_integral_thetaTerm_eq_of_periods.md) | lemma | 872–991 | — | — | ⬜ | *not described yet* |
| 33 | [`hasIntegrableTerms_and_centreCoeff_thetaLarge_eq_zero`](33-hasIntegrableTerms_and_centreCoeff_thetaLarge_eq_zero.md) | lemma | 994–1020 | — | — | ⬜ | *not described yet* |
| 34 | [`hasIntegrableTerms_and_centreCoeff_thetaSmall_eq_zero`](34-hasIntegrableTerms_and_centreCoeff_thetaSmall_eq_zero.md) | lemma | 1023–1048 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_centreCoeff_eq_mul_of_isPeriodIdentity`](35-exists_centreCoeff_eq_mul_of_isPeriodIdentity.md) | lemma | 1051–1142 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_thetaLarge_eq_smul_of_isPeriodIdentity`](36-exists_thetaLarge_eq_smul_of_isPeriodIdentity.md) | lemma | 1145–1205 | — | — | ⬜ | *not described yet* |
| 37 | [`rowColExchangeIdentity_of_periods`](37-rowColExchangeIdentity_of_periods.md) | lemma | 1208–1243 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Formula/StrongApproximation.lean`](../../../../Lib/SiegelWeil/Formula/StrongApproximation.lean/README.md) · [`src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean`](../../../../Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean/README.md) · [`src/New/Determinant/Exchange/EquivariantDifference.lean`](../EquivariantDifference.lean/README.md) · [`src/New/Determinant/Exchange/NegativeIndices.lean`](../NegativeIndices.lean/README.md) · [`src/New/Determinant/Exchange/StableSpacesStandardData.lean`](../StableSpacesStandardData.lean/README.md)

**Used by files:** [`src/New/Determinant/Exchange/RealVectors.lean`](../RealVectors.lean/README.md) · [`src/New/Determinant/Exchange/RemovingPlanes.lean`](../RemovingPlanes.lean/README.md)
<!-- /frag:index -->
