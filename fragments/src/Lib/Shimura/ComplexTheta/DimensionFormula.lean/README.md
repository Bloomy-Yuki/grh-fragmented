<!-- frag:readme file src/Lib/Shimura/ComplexTheta/DimensionFormula.lean -->
# `src/Lib/Shimura/ComplexTheta/DimensionFormula.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 841 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [DimensionFormula.lean](../../../../../../src/Lib/Shimura/ComplexTheta/DimensionFormula.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`IsAppellHumbert.summable_and_analyticAt_tsum`](02-IsAppellHumbert.summable_and_analyticAt_tsum.md) | lemma | 66–146 | — | — | ⬜ | *not described yet* |
| 3 | [`IsAppellHumbert.poincareSeries_mem_thetaSpace_and_quotMean`](03-IsAppellHumbert.poincareSeries_mem_thetaSpace_and_quotMean.md) | lemma | 149–209 | — | — | ⬜ | *not described yet* |
| 4 | [`IsAppellHumbert.linearPart_symm`](04-IsAppellHumbert.linearPart_symm.md) | lemma | 212–217 | — | — | ⬜ | *not described yet* |
| 5 | [`IsAppellHumbert.exists_mem_thetaSpace_ne_zero`](05-IsAppellHumbert.exists_mem_thetaSpace_ne_zero.md) | lemma | 220–251 | — | — | ⬜ | *not described yet* |
| 6 | [`IsAppellHumbert.finite_dualLattice_quotient`](06-IsAppellHumbert.finite_dualLattice_quotient.md) | lemma | 254–259 | — | — | ⬜ | *not described yet* |
| 7 | [`linearPartForm`](07-linearPartForm.md) | def | 262–265 | — | — | ⬜ | *not described yet* |
| 8 | [`continuous_uncurry_thetaShift`](08-continuous_uncurry_thetaShift.md) | lemma | 268–273 | — | — | ⬜ | *not described yet* |
| 9 | [`pairingIntegrand`](09-pairingIntegrand.md) | def | 276–282 | — | — | ⬜ | *not described yet* |
| 10 | [`isContPeriodic_pairingIntegrand`](10-isContPeriodic_pairingIntegrand.md) | lemma | 285–303 | — | — | ⬜ | *not described yet* |
| 11 | [`pairingMean`](11-pairingMean.md) | def | 306–309 | — | — | ⬜ | *not described yet* |
| 12 | [`differentiable_pairingMean`](12-differentiable_pairingMean.md) | lemma | 312–343 | — | — | ⬜ | *not described yet* |
| 13 | [`pairingMean_neg`](13-pairingMean_neg.md) | lemma | 346–377 | — | — | ⬜ | *not described yet* |
| 14 | [`pairingMean_eq_zero_of_eq_zero`](14-pairingMean_eq_zero_of_eq_zero.md) | lemma | 380–398 | — | — | ⬜ | *not described yet* |
| 15 | [`IsAppellHumbert.exists_injective_to_dual_quotient`](15-IsAppellHumbert.exists_injective_to_dual_quotient.md) | lemma | 401–476 | — | — | ⬜ | *not described yet* |
| 16 | [`IsAppellHumbert.finite_thetaSpace`](16-IsAppellHumbert.finite_thetaSpace.md) | lemma | 479–489 | — | — | ⬜ | *not described yet* |
| 17 | [`IsAppellHumbert.finrank_thetaSpace_pos`](17-IsAppellHumbert.finrank_thetaSpace_pos.md) | lemma | 492–497 | — | — | ⬜ | *not described yet* |
| 18 | [`IsAppellHumbert.linearIndependent_thetaShiftEnd_out`](18-IsAppellHumbert.linearIndependent_thetaShiftEnd_out.md) | lemma | 500–545 | — | — | ⬜ | *not described yet* |
| 19 | [`IsAppellHumbert.relIndex_dualLattice_eq_finrank_end`](19-IsAppellHumbert.relIndex_dualLattice_eq_finrank_end.md) | lemma | 548–572 | — | — | ⬜ | *not described yet* |
| 20 | [`IsAppellHumbert.span_range_thetaShiftEnd_eq_top`](20-IsAppellHumbert.span_range_thetaShiftEnd_eq_top.md) | lemma | 575–589 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `IsAppellHumbert.finrank_thetaSpace_sq`, `IsAppellHumbert.finrank_sq_eq_relIndex`](21-IsAppellHumbert.finrank_thetaSpace_sq-and-1-more.md) | theorems | 592–611 | — | — | ⬜ | *not described yet* |
| 22 | [`IsAppellHumbert.thetaSpace_le_of_thetaShift_mem`](22-IsAppellHumbert.thetaSpace_le_of_thetaShift_mem.md) | lemma | 614–636 | — | — | ⬜ | *not described yet* |
| 23 | [`IsAppellHumbert.schur_lemma`](23-IsAppellHumbert.schur_lemma.md) | lemma | 639–649 | — | — | ⬜ | *not described yet* |
| 24 | [`IsAppellHumbert.exists_nsmul_mem_of_mem_dualLattice`](24-IsAppellHumbert.exists_nsmul_mem_of_mem_dualLattice.md) | lemma | 652–661 | — | — | ⬜ | *not described yet* |
| 25 | [`New.ThetaTori.eq_zero_of_differentiable_of_mul_eq_zero`](25-New.ThetaTori.eq_zero_of_differentiable_of_mul_eq_zero.md) | lemma | 664–692 | — | — | ⬜ | *not described yet* |
| 26 | [`New.IsAppellHumbert.exists_mem_thetaSpace_nsmul_apply_ne_zero`](26-New.IsAppellHumbert.exists_mem_thetaSpace_nsmul_apply_ne_zer.md) | lemma | 695–731 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `ThetaTori.canonicalMultiplier`, `ThetaTori.normalizedShift`](27-ThetaTori.canonicalMultiplier-and-1-more.md) | definitions | 734–763 | — | — | ⬜ | *not described yet* |
| 28 | [`thetaShift_prod`](28-thetaShift_prod.md) | lemma | 766–772 | — | — | ⬜ | *not described yet* |
| 29 | [`ThetaTori.mem_thetaSpace_iff_normalizedShift`](29-ThetaTori.mem_thetaSpace_iff_normalizedShift.md) | lemma | 775–785 | — | — | ⬜ | *not described yet* |
| 30 | [`ThetaTori.isAppellHumbert_canonicalMultiplier`](30-ThetaTori.isAppellHumbert_canonicalMultiplier.md) | lemma | 788–809 | — | — | ⬜ | *not described yet* |
| 31 | [`IsAppellHumbert.normalizedShift_normalizedShift`](31-IsAppellHumbert.normalizedShift_normalizedShift.md) | lemma | 812–841 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Analysis/HolomorphicIntegrals.lean`](../../../General/Analysis/HolomorphicIntegrals.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean`](../AppellHumbertData.lean/README.md)

**Used by files:** [`src/Lib/CM/Sigma/Basic.lean`](../../../CM/Sigma/Basic.lean/README.md) · [`src/Lib/Shimura/GoodReduction/TorsionSizes.lean`](../../GoodReduction/TorsionSizes.lean/README.md) · [`src/Lib/Weil/Construction/ThetaJets.lean`](../../../Weil/Construction/ThetaJets.lean/README.md)
<!-- /frag:index -->
