<!-- frag:readme file src/Lib/PadicComparison/Crystalline/ComparisonMap.lean -->
# `src/Lib/PadicComparison/Crystalline/ComparisonMap.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1341 · **Fragments:** 35 · **Reviewed:** 0/35 · **Source:** [ComparisonMap.lean](../../../../../../src/Lib/PadicComparison/Crystalline/ComparisonMap.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–91 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance : Module.Flat Amax Bmax`, `crysPeriodCoeff`, `CrysPeriodAlgebra`](02-instance-Module.Flat-Amax-Bmax-and-2-more.md) | definitions | 94–112 | — | — | ⬜ | *not described yet* |
| 3 | [`integersToPdQuotient`](03-integersToPdQuotient.md) | def | 115–123 | — | — | ⬜ | *not described yet* |
| 4 | [`integersToPdQuotient_untilt`](04-integersToPdQuotient_untilt.md) | lemma | 126–131 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_crysPeriodAlgebra`](05-exists_crysPeriodAlgebra.md) | lemma | 134–184 | — | — | ⬜ | *not described yet* |
| 6 | [`crysThickening`](06-crysThickening.md) | def | 187–207 | — | — | ⬜ | *not described yet* |
| 7 | [`toPdReduction`](07-toPdReduction.md) | def | 210–221 | — | — | ⬜ | *not described yet* |
| 8 | [`testToPdReduction`](08-testToPdReduction.md) | def | 224–239 | — | — | ⬜ | *not described yet* |
| 9 | [`testToPdReduction_theta`](09-testToPdReduction_theta.md) | lemma | 242–255 | — | — | ⬜ | *not described yet* |
| 10 | [`HasCrysComparison`](10-HasCrysComparison.md) | def | 258–264 | — | — | ⬜ | *not described yet* |
| 11 | [`bijective_comp_toPdReduction_app`](11-bijective_comp_toPdReduction_app.md) | lemma | 267–300 | — | — | ⬜ | *not described yet* |
| 12 | [`hasCrysComparison_of_witt`](12-hasCrysComparison_of_witt.md) | lemma | 303–371 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_isCompletionBijective_witt_tensor`](13-exists_isCompletionBijective_witt_tensor.md) | lemma | 374–457 | — | — | ⬜ | *not described yet* |
| 14 | [`hasCrysComparison_of_etale`](14-hasCrysComparison_of_etale.md) | lemma | 460–501 | — | — | ⬜ | *not described yet* |
| 15 | [`CrysPeriodAlgebra.p_mul_teichmuller_sub_one_dvd`](15-CrysPeriodAlgebra.p_mul_teichmuller_sub_one_dvd.md) | lemma | 504–549 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `_root_.NNRat.equivIcoProdNat`, `lineGen`, `lineEnvelope`, `lineEnvelope.incl`, `lineEnvelope.var`](16-_root_.NNRat.equivIcoProdNat-and-4-more.md) | definitions | 552–578 | — | — | ⬜ | *not described yet* |
| 17 | [`pdQuotientMk_lineEnvelope_var_ofAdd_one`](17-pdQuotientMk_lineEnvelope_var_ofAdd_one.md) | lemma | 581–589 | — | — | ⬜ | *not described yet* |
| 18 | [`lineEnvelope.point`](18-lineEnvelope.point.md) | abbrev | 592–598 | — | — | ⬜ | *not described yet* |
| 19 | [`bijective_pointMap_lineEnvelope_point`](19-bijective_pointMap_lineEnvelope_point.md) | lemma | 601–643 | — | — | ⬜ | *not described yet* |
| 20 | [`koszulExact_lineEnvelope`](20-koszulExact_lineEnvelope.md) | lemma | 646–705 | — | — | ⬜ | *not described yet* |
| 21 | [`compatibleRootsAreLines_crysTest`](21-compatibleRootsAreLines_crysTest.md) | lemma | 708–746 | — | — | ⬜ | *not described yet* |
| 22 | [`IsClosedClass.of_prod_nat`](22-IsClosedClass.of_prod_nat.md) | lemma | 749–773 | — | — | ⬜ | *not described yet* |
| 23 | [`Comparison.IsBijective.isBijectiveOn_of_compatibleRoots`](23-Comparison.IsBijective.isBijectiveOn_of_compatibleRoots.md) | lemma | 776–844 | — | — | ⬜ | *not described yet* |
| 24 | [`compatibleRootsAreLines_padicTest`](24-compatibleRootsAreLines_padicTest.md) | lemma | 847–880 | — | — | ⬜ | *not described yet* |
| 25 | [`hasCrysComparison_chart`](25-hasCrysComparison_chart.md) | lemma | 883–930 | — | — | ⬜ | *not described yet* |
| 26 | [`HasFlatBaseChange.pdReduction_reprBy`](26-HasFlatBaseChange.pdReduction_reprBy.md) | lemma | 933–1044 | — | — | ⬜ | *not described yet* |
| 27 | [`hasFlatBaseChange_freeAb_pdReduction_of_isCharting`](27-hasFlatBaseChange_freeAb_pdReduction_of_isCharting.md) | lemma | 1047–1060 | — | — | ⬜ | *not described yet* |
| 28 | [`counitCoeff`](28-counitCoeff.md) | def | 1063–1073 | — | — | ⬜ | *not described yet* |
| 29 | [`coeffCompBijective_counitCoeff`](29-coeffCompBijective_counitCoeff.md) | lemma | 1076–1087 | — | — | ⬜ | *not described yet* |
| 30 | [`crysComparison`](30-crysComparison.md) | abbrev | 1090–1102 | — | — | ⬜ | *not described yet* |
| 31 | [`toCrysPoints`](31-toCrysPoints.md) | def | 1105–1114 | — | — | ⬜ | *not described yet* |
| 32 | [Short definitions: `crysBaseChange`, `toCrysBaseChange`](32-crysBaseChange-and-1-more.md) | definitions | 1117–1132 | — | — | ⬜ | *not described yet* |
| 33 | [`crysBaseChangeAdj`](33-crysBaseChangeAdj.md) | def | 1135–1157 | — | — | ⬜ | *not described yet* |
| 34 | [`bijective_pullₗ_toCrysBaseChange`](34-bijective_pulll_toCrysBaseChange.md) | lemma | 1160–1238 | — | — | ⬜ | *not described yet* |
| 35 | [`span_range_crysComparison_pull_eq_top`](35-span_range_crysComparison_pull_eq_top.md) | lemma | 1241–1341 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicComparison/Crystalline/DividedPowerEnvelope.lean`](../DividedPowerEnvelope.lean/README.md) · [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../Primitive/PeriodCoefficients.lean/README.md)

**Used by files:** [`src/Lib/PadicComparison/CrystallineFrobenius.lean`](../../CrystallineFrobenius.lean/README.md)
<!-- /frag:index -->
