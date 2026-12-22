<!-- frag:readme file src/Lib/Adelic/AutomorphicForms/SmoothAlgebraicForms.lean -->
# `src/Lib/Adelic/AutomorphicForms/SmoothAlgebraicForms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 613 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [SmoothAlgebraicForms.lean](../../../../../../src/Lib/Adelic/AutomorphicForms/SmoothAlgebraicForms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`SmoothForm`](02-SmoothForm.md) | def | 70–72 | — | — | ⬜ | *not described yet* |
| 3 | [`smoothFormRep`](03-smoothFormRep.md) | def | 75–82 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `Space.weightRep`, `AlgForm`, `algFormRep`, `weylGauge`, `integralAbove`, `algFormCoeff`, `ofAlgForm`](04-Space.weightRep-and-6-more.md) | definitions | 85–175 | — | — | ⬜ | *not described yet* |
| 5 | [`Space.IsStd.eq_stdSpace`](05-Space.IsStd.eq_stdSpace.md) | lemma | 178–178 | — | — | ⬜ | *not described yet* |
| 6 | [`Space.IsStd.std_induction`](06-Space.IsStd.std_induction.md) | lemma | 181–192 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `Space.forms`, `Space.formTranslation`](07-Space.forms-and-1-more.md) | definitions | 195–225 | — | — | ⬜ | *not described yet* |
| 8 | [`pairing_mem_smoothInvariants`](08-pairing_mem_smoothInvariants.md) | lemma | 228–249 | — | — | ⬜ | *not described yet* |
| 9 | [`smoothPairing`](09-smoothPairing.md) | def | 252–265 | — | — | ⬜ | *not described yet* |
| 10 | [`smoothPairing_apply`](10-smoothPairing_apply.md) | lemma | 268–275 | — | — | ⬜ | *not described yet* |
| 11 | [`smoothPairing_formTranslation`](11-smoothPairing_formTranslation.md) | lemma | 278–293 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `hcParameter_strictAnti`, `isHCParam_hcParameter`](12-hcParameter_strictAnti-and-1-more.md) | theorems | 296–325 | — | — | ⬜ | *not described yet* |
| 13 | [`hcParameter_eq_of_steps`](13-hcParameter_eq_of_steps.md) | lemma | 328–350 | — | — | ⬜ | *not described yet* |
| 14 | [`apply_eq_zero_of_mul_gramForm_highestVector`](14-apply_eq_zero_of_mul_gramForm_highestVector.md) | lemma | 353–372 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `eq_zero_of_forall_gramForm_translate_eq_zero`, `eq_zero_of_forall_map_translate_highestVector_eq_zero`](15-eq_zero_of_forall_gramForm_translate_eq_zero-and-1-more.md) | theorems | 375–394 | — | — | ⬜ | *not described yet* |
| 16 | [`span_translate_highestVector_eq_top`](16-span_translate_highestVector_eq_top.md) | lemma | 397–408 | — | — | ⬜ | *not described yet* |
| 17 | [`span_gramForm_highestVector_comp_eq_top`](17-span_gramForm_highestVector_comp_eq_top.md) | lemma | 411–423 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `highestVector_cyclic`, `exists_decreasingPosition_eq_of_injective`, `decreasingPosition_lt_card_of_lt`, `IsHCParam.injective`](18-highestVector_cyclic-and-3-more.md) | theorems | 426–465 | — | — | ⬜ | *not described yet* |
| 19 | [`IsHCParam.eq_hcParameter`](19-IsHCParam.eq_hcParameter.md) | lemma | 468–485 | — | — | ⬜ | *not described yet* |
| 20 | [`IsHCParam.exists_decreasingPosition_eq`](20-IsHCParam.exists_decreasingPosition_eq.md) | lemma | 488–498 | — | — | ⬜ | *not described yet* |
| 21 | [`IsHCParam.image_eq`](21-IsHCParam.image_eq.md) | lemma | 501–508 | — | — | ⬜ | *not described yet* |
| 22 | [`IsHCParam.hasGap`](22-IsHCParam.hasGap.md) | lemma | 511–517 | — | — | ⬜ | *not described yet* |
| 23 | [`IsHCParam.lowestKType_eq`](23-IsHCParam.lowestKType_eq.md) | lemma | 520–539 | — | — | ⬜ | *not described yet* |
| 24 | [`IsHCParam.gramForm_conjWeylRep_eq_dsCoeff`](24-IsHCParam.gramForm_conjWeylRep_eq_dsCoeff.md) | lemma | 542–572 | — | — | ⬜ | *not described yet* |
| 25 | [`IsHCParam.prod_formalDegree`](25-IsHCParam.prod_formalDegree.md) | lemma | 575–613 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/DefiniteClassSums.lean`](../../Reduction/DefiniteClassSums.lean/README.md) · [`src/Lib/GLn/SchurModule/SchurOrthogonality.lean`](../../../GLn/SchurModule/SchurOrthogonality.lean/README.md) · [`src/Lib/GaloisRep/Main/Defs.lean`](../../../GaloisRep/Main/Defs.lean/README.md) · [`src/Lib/Weil/Construction/ThetaJets.lean`](../../../Weil/Construction/ThetaJets.lean/README.md)

**Used by files:** [`src/Lib/GLn/SchurModule/SchurNorm.lean`](../../../GLn/SchurModule/SchurNorm.lean/README.md) · [`src/Lib/Weil/DualPair/WeilAction.lean`](../../../Weil/DualPair/WeilAction.lean/README.md)
<!-- /frag:index -->
