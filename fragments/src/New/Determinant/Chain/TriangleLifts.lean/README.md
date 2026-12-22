<!-- frag:readme file src/New/Determinant/Chain/TriangleLifts.lean -->
# `src/New/Determinant/Chain/TriangleLifts.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 720 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [TriangleLifts.lean](../../../../../../src/New/Determinant/Chain/TriangleLifts.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | — | — | ⬜ | *not described yet* |
| 2 | [`integral_neg_quotMeasure`](02-integral_neg_quotMeasure.md) | lemma | 58–64 | — | — | ⬜ | *not described yet* |
| 3 | [`formNegEquiv`](03-formNegEquiv.md) | def | 67–80 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `formNegEquiv_apply_neg`, `formNegEquiv_formRep`](04-formNegEquiv_apply_neg-and-1-more.md) | theorems | 83–96 | — | — | ⬜ | *not described yet* |
| 5 | [`Exchange.modTransposedLift_eq_sum`](05-Exchange.modTransposedLift_eq_sum.md) | lemma | 99–108 | — | — | ⬜ | *not described yet* |
| 6 | [`Exchange.lift_modDatum_apply`](06-Exchange.lift_modDatum_apply.md) | lemma | 111–119 | — | — | ⬜ | *not described yet* |
| 7 | [`Exchange.IsEdgeFamily.modTransposedLift_apply`](07-Exchange.IsEdgeFamily.modTransposedLift_apply.md) | lemma | 122–131 | — | — | ⬜ | *not described yet* |
| 8 | [`Exchange.IsEdgeFamily.modTransposedLift_formRep_inv_apply`](08-Exchange.IsEdgeFamily.modTransposedLift_formRep_inv_apply.md) | lemma | 134–154 | — | — | ⬜ | *not described yet* |
| 9 | [`pairWeil_flipScalar`](09-pairWeil_flipScalar.md) | lemma | 157–163 | — | — | ⬜ | *not described yet* |
| 10 | [`oppositeChar`](10-oppositeChar.md) | abbrev | 166–171 | — | — | ⬜ | *not described yet* |
| 11 | [`Exchange.IsEdgeFamily.exists_inner_modLift_eq_inner_modTransposedLift`](11-Exchange.IsEdgeFamily.exists_inner_modLift_eq_inner_modTrans.md) | theorem | 174–222 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `TriangleForm`, `triangleRep`, `triangleLift`, `triangleNegEquiv`](12-TriangleForm-and-3-more.md) | definitions | 225–265 | — | — | ⬜ | *not described yet* |
| 13 | [`triangleNegEquiv_succ_apply`](13-triangleNegEquiv_succ_apply.md) | lemma | 268–272 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `triangleBaseLevel`, `triangleBase`](14-triangleBaseLevel-and-1-more.md) | definitions | 275–286 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_triangleBase_iff`](15-mem_triangleBase_iff.md) | lemma | 289–292 | — | — | ⬜ | *not described yet* |
| 16 | [`triangleEmbedding`](16-triangleEmbedding.md) | abbrev | 295–298 | — | — | ⬜ | *not described yet* |
| 17 | [`triangleNegEquiv_triangleRep`](17-triangleNegEquiv_triangleRep.md) | theorem | 301–312 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `triangleBaseLevel_le_stdLevel`, `triangleRep_triangleNegEquiv_of_mem_triangleBaseLevel`, `levelOfSubgroup_bot_le_triangleBaseLevel`](18-triangleBaseLevel_le_stdLevel-and-2-more.md) | theorems | 315–337 | — | — | ⬜ | *not described yet* |
| 19 | [`hasLevel_triangleNegEquiv`](19-hasLevel_triangleNegEquiv.md) | lemma | 340–348 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_triangleRep_triangleLift_eq_smul`](20-exists_triangleRep_triangleLift_eq_smul.md) | lemma | 351–379 | — | — | ⬜ | *not described yet* |
| 21 | [`isSharp_pointDatum`](21-isSharp_pointDatum.md) | lemma | 382–413 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `triangleFirstLift`, `TriangleCoset`, `triangleRallisTerm`](22-triangleFirstLift-and-2-more.md) | definitions | 416–439 | — | — | ⬜ | *not described yet* |
| 23 | [`two_mul_card_gridIndex_zero_lt`](23-two_mul_card_gridIndex_zero_lt.md) | lemma | 442–448 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_triangleBase_of_inner_eq_inner_triangleFirstLift`](24-mem_triangleBase_of_inner_eq_inner_triangleFirstLift.md) | lemma | 451–477 | — | — | ⬜ | *not described yet* |
| 25 | [`eq_zero_of_triangleFirstLift_eq_zero`](25-eq_zero_of_triangleFirstLift_eq_zero.md) | lemma | 480–493 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_hasSum_triangleRallisTerm`](26-exists_hasSum_triangleRallisTerm.md) | lemma | 496–527 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_hasSum_inner_triangleFirstLift`](27-exists_hasSum_inner_triangleFirstLift.md) | theorem | 530–555 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_flipPoly_map_conj_eq`](28-exists_flipPoly_map_conj_eq.md) | lemma | 558–581 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `triangleKernel`, `leftPairChar`, `EdgePoly`, `EdgeDatum`, `IsLeftPair`, `IsReversedPair`, `triangleTransposedLift`, `triangleReversedLift`, `triangleDatumLift`](29-triangleKernel-and-8-more.md) | definitions | 584–652 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `triangleLift_eq_triangleDatumLift`, `triangleTransposedLift_eq_sum`, `triangleReversedLift_eq_sum`](30-triangleLift_eq_triangleDatumLift-and-2-more.md) | theorems | 655–680 | — | — | ⬜ | *not described yet* |
| 31 | [`fourierDatum`](31-fourierDatum.md) | abbrev | 683–686 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `isEdgeFamily_triangleKernel`, `exists_isLeftPair`](32-isEdgeFamily_triangleKernel-and-1-more.md) | theorems | 689–704 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_isReversedPair`](33-exists_isReversedPair.md) | lemma | 707–720 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/PathData.lean`](../../AuxiliaryForms/PathData.lean/README.md) · [`src/New/Determinant/Exchange/RemovingPlanes.lean`](../../Exchange/RemovingPlanes.lean/README.md)

**Used by files:** [`src/New/Determinant/Chain/ChainNorms.lean`](../ChainNorms.lean/README.md)
<!-- /frag:index -->
