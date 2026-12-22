<!-- frag:readme file src/New/Determinant/Exchange/StableSpacesStandardData.lean -->
# `src/New/Determinant/Exchange/StableSpacesStandardData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 882 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [StableSpacesStandardData.lean](../../../../../../src/New/Determinant/Exchange/StableSpacesStandardData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [`IntegralFrame.exists_stdRowDatum_eq_stdDatum`](02-IntegralFrame.exists_stdRowDatum_eq_stdDatum.md) | lemma | 56–82 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_pow_smul_add_eq`](03-exists_pow_smul_add_eq.md) | lemma | 85–104 | — | — | ⬜ | *not described yet* |
| 4 | [`match_mul_stdColDatum_translate`](04-match_mul_stdColDatum_translate.md) | lemma | 107–149 | — | — | ⬜ | *not described yet* |
| 5 | [`match_mem_of_stdColDatum`](05-match_mem_of_stdColDatum.md) | lemma | 152–216 | — | — | ⬜ | *not described yet* |
| 6 | [`IntegralFrame.stdColDatum_shear_of_isIntMatrix`](06-IntegralFrame.stdColDatum_shear_of_isIntMatrix.md) | lemma | 219–241 | — | — | ⬜ | *not described yet* |
| 7 | [`sum_mul_addChar_lift_eq_zero`](07-sum_mul_addChar_lift_eq_zero.md) | lemma | 244–264 | — | — | ⬜ | *not described yet* |
| 8 | [`invOnUnits_det_eq_resChar_det`](08-invOnUnits_det_eq_resChar_det.md) | lemma | 267–272 | — | — | ⬜ | *not described yet* |
| 9 | [`IntegralFrame.stdColDatum_mul_sub_smul`](09-IntegralFrame.stdColDatum_mul_sub_smul.md) | lemma | 275–308 | — | — | ⬜ | *not described yet* |
| 10 | [`IntegralFrame.match_mem_of_isPrimitiveMatrix_vanishing`](10-IntegralFrame.match_mem_of_isPrimitiveMatrix_vanishing.md) | lemma | 311–406 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Exchange.IsEquivariantLift.apply_eq_zero_of_centreCoeff_eq_zero`](11-New.Exchange.IsEquivariantLift.apply_eq_zero_of_centreCoeff_.md) | lemma | 409–505 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Exchange.SplitTameChar.isIntMatrix_glue_hermitian`](12-New.Exchange.SplitTameChar.isIntMatrix_glue_hermitian.md) | lemma | 508–532 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Exchange.IsSelfDualTestPair`](13-New.Exchange.IsSelfDualTestPair.md) | def | 535–548 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Space.Splitting.VanishesAtSelfDual`](14-New.Space.Splitting.VanishesAtSelfDual.md) | def | 551–565 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Space.Splitting.centreCoeff_eq_zero_of_orthonormal`](15-New.Space.Splitting.centreCoeff_eq_zero_of_orthonormal.md) | lemma | 568–617 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Exchange.IsEquivariantLift.partialMean_shear`](16-New.Exchange.IsEquivariantLift.partialMean_shear.md) | lemma | 620–653 | — | — | ⬜ | *not described yet* |
| 17 | [`New.Exchange.IsEquivariantLift.exists_linear_partialMean`](17-New.Exchange.IsEquivariantLift.exists_linear_partialMean.md) | lemma | 656–703 | — | — | ⬜ | *not described yet* |
| 18 | [`New.Exchange.IsEquivariantLift.shearInvariant_stdColDatum`](18-New.Exchange.IsEquivariantLift.shearInvariant_stdColDatum.md) | lemma | 706–784 | — | — | ⬜ | *not described yet* |
| 19 | [`New.Exchange.IsEquivariantLift.apply_eq_zero_of_areMatched`](19-New.Exchange.IsEquivariantLift.apply_eq_zero_of_areMatched.md) | theorem | 787–882 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/Exchange/MatchingPartners.lean`](../MatchingPartners.lean/README.md)

**Used by files:** [`src/New/Determinant/Exchange/LargeTriple.lean`](../LargeTriple.lean/README.md)
<!-- /frag:index -->
