<!-- frag:readme file src/New/Spanning/Unfolding/FillingAdmissible.lean -->
# `src/New/Spanning/Unfolding/FillingAdmissible.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 830 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [FillingAdmissible.lean](../../../../../../src/New/Spanning/Unfolding/FillingAdmissible.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`filling_fits`](02-filling_fits.md) | lemma | 59–106 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `inclXFin_zero_mem_stdLevel_iff`, `comap_inclXFin_zero_chosenLevel`](03-inclXFin_zero_mem_stdLevel_iff-and-1-more.md) | theorems | 109–127 | — | — | ⬜ | *not described yet* |
| 4 | [`sourceFormCoords`](04-sourceFormCoords.md) | def | 130–135 | — | — | ⬜ | *not described yet* |
| 5 | [`goodProjTranslate`](05-goodProjTranslate.md) | abbrev | 138–146 | — | — | ⬜ | *not described yet* |
| 6 | [`card_besselSystem_le_add_pow`](06-card_besselSystem_le_add_pow.md) | lemma | 149–192 | — | — | ⬜ | *not described yet* |
| 7 | [`card_besselSystem_le_pow`](07-card_besselSystem_le_pow.md) | lemma | 195–202 | — | — | ⬜ | *not described yet* |
| 8 | [`card_besselCoord_le_pow`](08-card_besselCoord_le_pow.md) | lemma | 205–214 | — | — | ⬜ | *not described yet* |
| 9 | [`card_besselCoord_mul_factorial_le`](09-card_besselCoord_mul_factorial_le.md) | lemma | 217–234 | — | — | ⬜ | *not described yet* |
| 10 | [`targetParameter_sub_mem_Icc`](10-targetParameter_sub_mem_Icc.md) | lemma | 237–249 | — | — | ⬜ | *not described yet* |
| 11 | [`filling_besselDegree_eq_exp_sum`](11-filling_besselDegree_eq_exp_sum.md) | lemma | 252–288 | — | — | ⬜ | *not described yet* |
| 12 | [`log_filling_besselDegree_mem_Icc`](12-log_filling_besselDegree_mem_Icc.md) | lemma | 291–337 | — | — | ⬜ | *not described yet* |
| 13 | [`relIndex_latticeStabilizer`](13-relIndex_latticeStabilizer.md) | lemma | 340–399 | — | — | ⬜ | *not described yet* |
| 14 | [`card_classes_eq_card_mul_pow_mul_mass`](14-card_classes_eq_card_mul_pow_mul_mass.md) | lemma | 402–426 | — | — | ⬜ | *not described yet* |
| 15 | [`prod_frameMass_mul_div_eq`](15-prod_frameMass_mul_div_eq.md) | lemma | 429–437 | — | — | ⬜ | *not described yet* |
| 16 | [`prod_unitSphereMass_mul_div_eq`](16-prod_unitSphereMass_mul_div_eq.md) | lemma | 440–454 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `filling_mainSecondMoment_eq`, `pow_sub_one_pos`](17-filling_mainSecondMoment_eq-and-1-more.md) | theorems | 457–471 | — | — | ⬜ | *not described yet* |
| 18 | [`card_sq_mul_mass_mul_prod_le`](18-card_sq_mul_mass_mul_prod_le.md) | theorem | 474–508 | — | — | ⬜ | *not described yet* |
| 19 | [`card_mul_card_classes_mul_prod_le`](19-card_mul_card_classes_mul_prod_le.md) | theorem | 511–539 | — | — | ⬜ | *not described yet* |
| 20 | [`card_mul_prod_frameMass_le`](20-card_mul_prod_frameMass_le.md) | theorem | 542–559 | — | — | ⬜ | *not described yet* |
| 21 | [`scaledSiegelConst_le`](21-scaledSiegelConst_le.md) | lemma | 562–622 | — | — | ⬜ | *not described yet* |
| 22 | [`filling_reduction_surjective`](22-filling_reduction_surjective.md) | lemma | 625–633 | — | — | ⬜ | *not described yet* |
| 23 | [`mainSecondMoment_div_identitySecondMoment_eq`](23-mainSecondMoment_div_identitySecondMoment_eq.md) | lemma | 636–659 | — | — | ⬜ | *not described yet* |
| 24 | [`abs_log_mainSecondMoment_div_identitySecondMoment_sub_le`](24-abs_log_mainSecondMoment_div_identitySecondMoment_sub_le.md) | lemma | 662–727 | — | — | ⬜ | *not described yet* |
| 25 | [`mainSecondMoment_div_identitySecondMoment_mem_Icc`](25-mainSecondMoment_div_identitySecondMoment_mem_Icc.md) | theorem | 730–764 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `N_le_pow`, `pow_div_le_pow_sub_one`](26-N_le_pow-and-1-more.md) | theorems | 767–783 | — | — | ⬜ | *not described yet* |
| 27 | [`instance : D.filling.IsAdmissible`](27-instance-D.filling.IsAdmissible.md) | instance | 786–830 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Groups/IndexOfProduct.lean`](../../../../Lib/General/Groups/IndexOfProduct.lean/README.md) · [`src/New/Spanning/Unfolding/FrameMass.lean`](../FrameMass.lean/README.md) · [`src/New/Spanning/Unfolding/PoincareSeries.lean`](../PoincareSeries.lean/README.md) · [`src/New/Spanning/Unfolding/ReducedGroups.lean`](../ReducedGroups.lean/README.md) · [`src/New/UpperBound/Seesaw/EdgePairEvaluation.lean`](../../../UpperBound/Seesaw/EdgePairEvaluation.lean/README.md) · [`src/New/UpperBound/Size/ShortColumns.lean`](../../../UpperBound/Size/ShortColumns.lean/README.md)

**Used by files:** [`src/New/Spanning/Unfolding/SeriesPeriod.lean`](../SeriesPeriod.lean/README.md) · [`src/New/UpperBound/Size/ArchimedeanSize.lean`](../../../UpperBound/Size/ArchimedeanSize.lean/README.md)
<!-- /frag:index -->
