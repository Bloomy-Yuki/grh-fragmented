<!-- frag:readme file src/Lib/PadicComparison/Descent/TestCategory.lean -->
# `src/Lib/PadicComparison/Descent/TestCategory.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 733 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [TestCategory.lean](../../../../../../src/Lib/PadicComparison/Descent/TestCategory.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`pdIdeal`](02-pdIdeal.md) | def | 60–74 | — | — | ⬜ | *not described yet* |
| 3 | [`pdIdeal_le_comap`](03-pdIdeal_le_comap.md) | lemma | 77–80 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `pdQuotientMk`, `pdQuotientMap`, `IsCompleteTorsionFree`, `CrysTest`](04-pdQuotientMk-and-3-more.md) | definitions | 83–104 | — | — | ⬜ | *not described yet* |
| 5 | [`pdReduction`](05-pdReduction.md) | def | 107–125 | — | — | ⬜ | *not described yet* |
| 6 | [`CrysTest.restrictScalars`](06-CrysTest.restrictScalars.md) | def | 128–131 | — | — | ⬜ | *not described yet* |
| 7 | [`isCompleteTorsionFree_completion`](07-isCompleteTorsionFree_completion.md) | lemma | 134–141 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `asModules`, `tensorWith`, `instance : (tensorWith (S`, `tensorWith.mk`](08-asModules-and-3-more.md) | definitions | 144–184 | — | — | ⬜ | *not described yet* |
| 9 | [`tensorWith.mk_add`](09-tensorWith.mk_add.md) | lemma | 187–192 | — | — | ⬜ | *not described yet* |
| 10 | [`tensorWith.mk_smul`](10-tensorWith.mk_smul.md) | lemma | 195–201 | — | — | ⬜ | *not described yet* |
| 11 | [`baseChangeMap`](11-baseChangeMap.md) | def | 204–221 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `HasFlatBaseChange`, `coeffMap`, `Comparison.ofModuleHom`, `Comparison.restrict`, `algBaseChange`, `not_isUnit_p`, `IsCell`](12-HasFlatBaseChange-and-6-more.md) | definitions | 224–274 | — | — | ⬜ | *not described yet* |
| 13 | [`PadicTest`](13-PadicTest.md) | structure | 277–291 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `ProdRing`, `instance : Algebra OC c.ProdRing`, `instance : Category PadicTest`, `instance : Nontrivial c.ProdRing`](14-ProdRing-and-3-more.md) | definitions | 294–312 | — | — | ⬜ | *not described yet* |
| 15 | [`isAdicComplete_prodRing`](15-isAdicComplete_prodRing.md) | instance | 315–328 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `TiltRing`, `instance : Algebra OFlat c.TiltRing`, `twist`, `algFunctor`, `ringFunctor`](16-TiltRing-and-4-more.md) | definitions | 331–355 | — | — | ⬜ | *not described yet* |
| 17 | [`tilt`](17-tilt.md) | def | 358–370 | — | — | ⬜ | *not described yet* |
| 18 | [`algCompletion`](18-algCompletion.md) | def | 373–391 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `instance : IsCell p OC`, `instance : Algebra Ainf OFlat`, `instance : Algebra Ainf OC`](19-instance-IsCell-p-OC-and-2-more.md) | definitions | 394–402 | — | — | ⬜ | *not described yet* |
| 20 | [`wittFunctor`](20-wittFunctor.md) | def | 405–414 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `periodAlg`, `testPoints`](21-periodAlg-and-1-more.md) | definitions | 417–427 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_compatible_roots`](22-exists_compatible_roots.md) | lemma | 430–447 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_ringHom_of_locallyConstant`](23-exists_ringHom_of_locallyConstant.md) | lemma | 450–496 | — | — | ⬜ | *not described yet* |
| 24 | [`comapAddMonoidHom_surjective_of_isComparableRing`](24-comapAddMonoidHom_surjective_of_isComparableRing.md) | lemma | 499–513 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `locConstAlg`, `instance : Algebra (ZMod p) OFlat`](25-locConstAlg-and-1-more.md) | definitions | 516–523 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `perfectRing_locConstAlg`, `pFlat`, `IsPerfectTorsionFree`, `IsReductionMod`](26-perfectRing_locConstAlg-and-3-more.md) | definitions | 526–552 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `IsReductionMod.surjective`, `IsReductionMod.exact`, `subsingleton_wittVector`](27-IsReductionMod.surjective-and-2-more.md) | theorems | 555–568 | — | — | ⬜ | *not described yet* |
| 28 | [`isReductionMod_constantCoeff`](28-isReductionMod_constantCoeff.md) | lemma | 571–582 | — | — | ⬜ | *not described yet* |
| 29 | [`isCompleteTorsionFree_wittVector`](29-isCompleteTorsionFree_wittVector.md) | lemma | 585–594 | — | — | ⬜ | *not described yet* |
| 30 | [`ker_constantCoeff_eq_span_p`](30-ker_constantCoeff_eq_span_p.md) | lemma | 597–603 | — | — | ⬜ | *not described yet* |
| 31 | [`coeff_lt_eq_zero_iff_exists_p_pow_smul_eq`](31-coeff_lt_eq_zero_iff_exists_p_pow_smul_eq.md) | lemma | 606–615 | — | — | ⬜ | *not described yet* |
| 32 | [`isReductionMod_constantCoeff_and_isCompleteTorsionFree`](32-isReductionMod_constantCoeff_and_isCompleteTorsionFree.md) | lemma | 618–630 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `pFlat_ne_zero`, `not_isUnit_pFlat`, `IsReductionMod.lTensor`](33-pFlat_ne_zero-and-2-more.md) | theorems | 633–652 | — | — | ⬜ | *not described yet* |
| 34 | [`IsReductionMod.bijective_rTensor`](34-IsReductionMod.bijective_rTensor.md) | lemma | 655–663 | — | — | ⬜ | *not described yet* |
| 35 | [`tmul_ext`](35-tmul_ext.md) | lemma | 666–674 | — | — | ⬜ | *not described yet* |
| 36 | [`instance [IsDomain S] [IsBezout S] [IsTorsionFree S L] : Fl…`](36-instance-IsDomain-S-IsBezout-S-IsTorsionFree-S-L-Fl.md) | instance | 677–679 | — | — | ⬜ | *not described yet* |
| 37 | [`isTorsionFree_of_dvd_pow`](37-isTorsionFree_of_dvd_pow.md) | lemma | 682–690 | — | — | ⬜ | *not described yet* |
| 38 | [`isSMulRegular_tensor_of_flat_mod`](38-isSMulRegular_tensor_of_flat_mod.md) | lemma | 693–733 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/Basic.lean`](../../../Cohomology/Etale/Basic.lean/README.md) · [`src/Lib/PadicHodge/PeriodRings/Ainf.lean`](../../../PadicHodge/PeriodRings/Ainf.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean`](../../../Adelic/AutomorphicForms/PAdicGauge.lean/README.md) · [`src/Lib/ClassField/LocalDuality/CrystallineDuality.lean`](../../../ClassField/LocalDuality/CrystallineDuality.lean/README.md) · [`src/Lib/Cohomology/PointClass/NoetherNormalization.lean`](../../../Cohomology/PointClass/NoetherNormalization.lean/README.md) · [`src/Lib/Cohomology/ProperBaseChange/LineCharts.lean`](../../../Cohomology/ProperBaseChange/LineCharts.lean/README.md) · [`src/Lib/Cyclotomic/Kolyvagin/ReciprocityComponentBounds.lean`](../../../Cyclotomic/Kolyvagin/ReciprocityComponentBounds.lean/README.md) · [`src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean`](../../../GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean/README.md) · [`src/Lib/General/Algebra/CohomologyBaseChange.lean`](../../../General/Algebra/CohomologyBaseChange.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../../Shimura/Uniformisation/HolomorphicFamilies.lean/README.md)
<!-- /frag:index -->
