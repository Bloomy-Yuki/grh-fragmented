<!-- frag:readme file src/Lib/Weil/Periods/Unfolding.lean -->
# `src/Lib/Weil/Periods/Unfolding.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 621 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [Unfolding.lean](../../../../../../src/Lib/Weil/Periods/Unfolding.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [`New.exists_equiv_quotient_prod_block`](02-New.exists_equiv_quotient_prod_block.md) | lemma | 55–78 | — | — | ⬜ | *not described yet* |
| 3 | [`ratSubst`](03-ratSubst.md) | def | 81–97 | — | — | ⬜ | *not described yet* |
| 4 | [`nonnegMaps_le_comap_ratSubst`](04-nonnegMaps_le_comap_ratSubst.md) | lemma | 100–112 | — | — | ⬜ | *not described yet* |
| 5 | [`instance : MulAction (Y.ratBessel × V'.ratParabolic d) (rat…`](05-instance-MulAction-Y.ratBessel-V-.ratParabolic-d-rat.md) | instance | 115–120 | — | — | ⬜ | *not described yet* |
| 6 | [`mk_out_smul`](06-mk_out_smul.md) | lemma | 123–127 | — | — | ⬜ | *not described yet* |
| 7 | [`agreesWithStringMap_out_smul`](07-agreesWithStringMap_out_smul.md) | lemma | 130–139 | — | — | ⬜ | *not described yet* |
| 8 | [`classTerm`](08-classTerm.md) | def | 142–148 | — | — | ⬜ | *not described yet* |
| 9 | [`continuous_classTerm`](09-continuous_classTerm.md) | lemma | 151–160 | — | — | ⬜ | *not described yet* |
| 10 | [`classTerm_smul`](10-classTerm_smul.md) | lemma | 163–173 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_tsum_enorm_classTerm_le`](11-exists_tsum_enorm_classTerm_le.md) | lemma | 176–216 | — | — | ⬜ | *not described yet* |
| 12 | [`lintegral_tsum_enorm_classTerm_lt_top`](12-lintegral_tsum_enorm_classTerm_lt_top.md) | lemma | 219–226 | — | — | ⬜ | *not described yet* |
| 13 | [`hasSum_integral_classTerm`](13-hasSum_integral_classTerm.md) | lemma | 229–239 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_classTerm_mul_eq_of_not_survives`](14-exists_classTerm_mul_eq_of_not_survives.md) | lemma | 242–260 | — | — | ⬜ | *not described yet* |
| 15 | [`integral_tsum_classTerm_eq_zero`](15-integral_tsum_classTerm_eq_zero.md) | lemma | 263–309 | — | — | ⬜ | *not described yet* |
| 16 | [`tsum_integral_eq_of_not_survives`](16-tsum_integral_eq_of_not_survives.md) | lemma | 312–337 | — | — | ⬜ | *not described yet* |
| 17 | [`agreeingTranslates`](17-agreeingTranslates.md) | def | 340–345 | — | — | ⬜ | *not described yet* |
| 18 | [`smul_mem_agreeingClasses_iff`](18-smul_mem_agreeingClasses_iff.md) | lemma | 348–357 | — | — | ⬜ | *not described yet* |
| 19 | [`tsum_classTerm`](19-tsum_classTerm.md) | lemma | 360–366 | — | — | ⬜ | *not described yet* |
| 20 | [`tsum_agreeingTranslates`](20-tsum_agreeingTranslates.md) | lemma | 369–393 | — | — | ⬜ | *not described yet* |
| 21 | [`tsum_integral_classTerm_agreeingClasses`](21-tsum_integral_classTerm_agreeingClasses.md) | lemma | 396–427 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_equiv_agreeingTranslates`](22-exists_equiv_agreeingTranslates.md) | lemma | 430–461 | — | — | ⬜ | *not described yet* |
| 23 | [`hasSum_unfoldStep`](23-hasSum_unfoldStep.md) | lemma | 464–487 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_tsum_enorm_classTerm_mul_le`](24-exists_tsum_enorm_classTerm_mul_le.md) | lemma | 490–513 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_tsum_enorm_unfoldStep_mul_le`](25-exists_tsum_enorm_unfoldStep_mul_le.md) | lemma | 516–547 | — | — | ⬜ | *not described yet* |
| 26 | [`integral_besselGroup_unfold`](26-integral_besselGroup_unfold.md) | lemma | 550–621 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/ThetaLiftConvergence.lean`](../../DualPair/ThetaLiftConvergence.lean/README.md) · [`src/Lib/Weil/Periods/ConstantTerm.lean`](../ConstantTerm.lean/README.md)

**Used by files:** [`src/New/UpperBound/Seesaw/UnfoldingStages.lean`](../../../../New/UpperBound/Seesaw/UnfoldingStages.lean/README.md)
<!-- /frag:index -->
