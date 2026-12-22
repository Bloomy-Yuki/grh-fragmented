<!-- frag:readme file src/Lib/LocalGL/Green/LabelCharacters.lean -->
# `src/Lib/LocalGL/Green/LabelCharacters.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 705 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [LabelCharacters.lean](../../../../../../src/Lib/LocalGL/Green/LabelCharacters.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–3 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `Matrix.vecMulVec_left_injective_of_ne_zero`, `LinearMap.apply_one_eq_neg_charpoly_coeff_zero`](02-Matrix.vecMulVec_left_injective_of_ne_zero-and-1-more.md) | theorems | 6–63 | — | — | ⬜ | *not described yet* |
| 3 | [`labelChar_X_sub_C`](03-labelChar_X_sub_C.md) | lemma | 66–118 | — | — | ⬜ | *not described yet* |
| 4 | [`splits_of_forall_root_pow_card_eq`](04-splits_of_forall_root_pow_card_eq.md) | lemma | 121–135 | — | — | ⬜ | *not described yet* |
| 5 | [`IsLabel.exists_eq_prod_charName_of_splits`](05-IsLabel.exists_eq_prod_charName_of_splits.md) | lemma | 138–157 | — | — | ⬜ | *not described yet* |
| 6 | [`IsLabel.exists_eq_prod_charName_of_root_pow_card_eq`](06-IsLabel.exists_eq_prod_charName_of_root_pow_card_eq.md) | lemma | 160–165 | — | — | ⬜ | *not described yet* |
| 7 | [`rankPart_labelChar`](07-rankPart_labelChar.md) | lemma | 168–185 | — | — | ⬜ | *not described yet* |
| 8 | [`skew_greenTau_labelChar_eq_zero`](08-skew_greenTau_labelChar_eq_zero.md) | lemma | 188–217 | — | — | ⬜ | *not described yet* |
| 9 | [`rankInner_labelChar_mul_constOne`](09-rankInner_labelChar_mul_constOne.md) | lemma | 220–238 | — | — | ⬜ | *not described yet* |
| 10 | [`rankInner_labelChar`](10-rankInner_labelChar.md) | lemma | 241–291 | — | — | ⬜ | *not described yet* |
| 11 | [`IsLabel.isIrreducibleChar_labelChar`](11-IsLabel.isIrreducibleChar_labelChar.md) | lemma | 294–322 | — | — | ⬜ | *not described yet* |
| 12 | [`IsLabel.isChar_labelChar`](12-IsLabel.isChar_labelChar.md) | lemma | 325–335 | — | — | ⬜ | *not described yet* |
| 13 | [`lift_labelChar_self`](13-lift_labelChar_self.md) | lemma | 338–344 | — | — | ⬜ | *not described yet* |
| 14 | [`skew_detChar_labelChar_eq_zero`](14-skew_detChar_labelChar_eq_zero.md) | lemma | 347–361 | — | — | ⬜ | *not described yet* |
| 15 | [`labelIdem_orthogonal`](15-labelIdem_orthogonal.md) | lemma | 364–413 | — | — | ⬜ | *not described yet* |
| 16 | [`isClassFunction_labelIdem_coeff`](16-isClassFunction_labelIdem_coeff.md) | lemma | 416–420 | — | — | ⬜ | *not described yet* |
| 17 | [`hyperplaneSum_mul_labelIdem`](17-hyperplaneSum_mul_labelIdem.md) | lemma | 423–514 | — | — | ⬜ | *not described yet* |
| 18 | [`tupleIdem`](18-tupleIdem.md) | def | 517–524 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `isCentralProj_tupleIdem`, `tupleIdem_orthogonal`, `isCentralProj_sum_tupleIdem`](19-isCentralProj_tupleIdem-and-2-more.md) | theorems | 527–556 | — | — | ⬜ | *not described yet* |
| 20 | [`scaleRootsEquiv`](20-scaleRootsEquiv.md) | def | 559–585 | — | — | ⬜ | *not described yet* |
| 21 | [`IsLabel.scaleRoots`](21-IsLabel.scaleRoots.md) | lemma | 588–597 | — | — | ⬜ | *not described yet* |
| 22 | [`injOn_Iio_pow_card_pow_of_isPrimitiveRoot`](22-injOn_Iio_pow_card_pow_of_isPrimitiveRoot.md) | lemma | 600–640 | — | — | ⬜ | *not described yet* |
| 23 | [`evalGL_labelChar_mul_det`](23-evalGL_labelChar_mul_det.md) | lemma | 643–705 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/GaloisCovers.lean`](../../../General/Geometry/GaloisCovers.lean/README.md) · [`src/Lib/LocalGL/Shintani/CosetDescent.lean`](../../Shintani/CosetDescent.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/CuspidalType.lean`](../../../Adelic/TraceFormula/CuspidalType.lean/README.md) · [`src/Lib/LocalGL/Shintani/LiftingGreenCharacters.lean`](../../Shintani/LiftingGreenCharacters.lean/README.md) · [`src/New/OneLift/TestedForms.lean`](../../../../New/OneLift/TestedForms.lean/README.md) · [`src/New/UpperBound/Objects/LabelsAndIndexTypes.lean`](../../../../New/UpperBound/Objects/LabelsAndIndexTypes.lean/README.md)
<!-- /frag:index -->
