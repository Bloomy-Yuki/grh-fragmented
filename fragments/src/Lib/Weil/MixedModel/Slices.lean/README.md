<!-- frag:readme file src/Lib/Weil/MixedModel/Slices.lean -->
# `src/Lib/Weil/MixedModel/Slices.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 686 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [Slices.lean](../../../../../../src/Lib/Weil/MixedModel/Slices.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–72 | — | — | ⬜ | *not described yet* |
| 2 | [`scaleIdele_fst_apply_ne_zero`](02-scaleIdele_fst_apply_ne_zero.md) | lemma | 75–77 | — | — | ⬜ | *not described yet* |
| 3 | [`vacuumFactor`](03-vacuumFactor.md) | def | 80–84 | — | — | ⬜ | *not described yet* |
| 4 | [`slice_vacElem_eq_vacuumFactor_smul`](04-slice_vacElem_eq_vacuumFactor_smul.md) | lemma | 87–94 | — | — | ⬜ | *not described yet* |
| 5 | [`eq_of_integrated_zeroTerm_eq`](05-eq_of_integrated_zeroTerm_eq.md) | lemma | 97–113 | — | — | ⬜ | *not described yet* |
| 6 | [`_root_.New.Space.Splitting.IsAdapted.mixedModel`](06-_root_.New.Space.Splitting.IsAdapted.mixedModel.md) | def | 116–160 | — | — | ⬜ | *not described yet* |
| 7 | [`zeroTerm_integrated`](07-zeroTerm_integrated.md) | lemma | 163–170 | — | — | ⬜ | *not described yet* |
| 8 | [`slice_integrated`](08-slice_integrated.md) | lemma | 173–205 | — | — | ⬜ | *not described yet* |
| 9 | [`targetWeight`](09-targetWeight.md) | abbrev | 208–230 | — | — | ⬜ | *not described yet* |
| 10 | [`lineTermReal`](10-lineTermReal.md) | def | 233–245 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Exchange.realSlice`](11-New.Exchange.realSlice.md) | def | 248–264 | — | — | ⬜ | *not described yet* |
| 12 | [`ReadsAt.lift`](12-ReadsAt.lift.md) | def | 267–292 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `ReadsAt.continuous_lift_and_apply_lift`, `ReadsAt.continuous_lift`, `ReadsAt.apply_lift`, `ReadsAt.lift_apply`](13-ReadsAt.continuous_lift_and_apply_lift-and-3-more.md) | theorems | 295–315 | — | — | ⬜ | *not described yet* |
| 14 | [`ReadsAt.ψ`](14-ReadsAt.md) | def | 318–321 | — | — | ⬜ | *not described yet* |
| 15 | [`ReadsAt.psi_apply`](15-ReadsAt.psi_apply.md) | lemma | 324–325 | — | — | ⬜ | *not described yet* |
| 16 | [`ReadsAt.hasIntegralConductor_psi`](16-ReadsAt.hasIntegralConductor_psi.md) | lemma | 328–347 | — | — | ⬜ | *not described yet* |
| 17 | [`ReadsAt.measurePreserving_comp`](17-ReadsAt.measurePreserving_comp.md) | lemma | 350–377 | — | — | ⬜ | *not described yet* |
| 18 | [`ReadsAt.sliceDatum_eq_prod_setIntegral_smul`](18-ReadsAt.sliceDatum_eq_prod_setIntegral_smul.md) | lemma | 380–420 | — | — | ⬜ | *not described yet* |
| 19 | [`slice_localDatum`](19-slice_localDatum.md) | lemma | 423–480 | — | — | ⬜ | *not described yet* |
| 20 | [`adaptedFrame`](20-adaptedFrame.md) | def | 483–513 | — | — | ⬜ | *not described yet* |
| 21 | [`IntegralFrame.isIntMatrix_iff_blocks`](21-IntegralFrame.isIntMatrix_iff_blocks.md) | lemma | 516–550 | — | — | ⬜ | *not described yet* |
| 22 | [`IntegralFrame.blocks_mul_K`](22-IntegralFrame.blocks_mul_K.md) | lemma | 553–558 | — | — | ⬜ | *not described yet* |
| 23 | [`IntegralFrame.stdDatum_blocks`](23-IntegralFrame.stdDatum_blocks.md) | lemma | 561–578 | — | — | ⬜ | *not described yet* |
| 24 | [`ReadsAt.setIntegral_psi_mul`](24-ReadsAt.setIntegral_psi_mul.md) | lemma | 581–589 | — | — | ⬜ | *not described yet* |
| 25 | [`ReadsAt.mem_Ô_iff`](25-ReadsAt.mem_O-_iff.md) | lemma | 592–604 | — | — | ⬜ | *not described yet* |
| 26 | [`ReadsAt.homSlice_localDatum`](26-ReadsAt.homSlice_localDatum.md) | lemma | 607–686 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/Tower/LineTerms.lean`](../../../SiegelWeil/Tower/LineTerms.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaIntegrals.lean`](../../DualPair/ThetaIntegrals.lean/README.md) · [`src/Lib/Weil/MixedModel/FockSections.lean`](../FockSections.lean/README.md) · [`src/Lib/Weil/TameGaussSum.lean`](../../TameGaussSum.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Tower/LineGaussSums.lean`](../../../SiegelWeil/Tower/LineGaussSums.lean/README.md) · [`src/Lib/SiegelWeil/Tower/RealConeIntegral.lean`](../../../SiegelWeil/Tower/RealConeIntegral.lean/README.md)
<!-- /frag:index -->
