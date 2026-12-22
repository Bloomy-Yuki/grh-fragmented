<!-- frag:readme file src/New/UpperBound/Objects/Parameters.lean -->
# `src/New/UpperBound/Objects/Parameters.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1079 · **Fragments:** 49 · **Reviewed:** 0/49 · **Source:** [Parameters.lean](../../../../../../src/New/UpperBound/Objects/Parameters.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`GridIndex`](02-GridIndex.md) | def | 52–58 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `gridIndex_false`, `gridIndex_true`](03-gridIndex_false-and-1-more.md) | theorems | 61–68 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `gridNumber`, `gridBlockEquiv`](04-gridNumber-and-1-more.md) | definitions | 71–84 | — | — | ⬜ | *not described yet* |
| 5 | [`entrySign_eq_ite`](05-entrySign_eq_ite.md) | lemma | 87–91 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `gridSigns`, `gridParam`](06-gridSigns-and-1-more.md) | definitions | 94–112 | — | — | ⬜ | *not described yet* |
| 7 | [`gridParam_false`](07-gridParam_false.md) | lemma | 115–126 | — | — | ⬜ | *not described yet* |
| 8 | [`gridParam_true`](08-gridParam_true.md) | lemma | 129–139 | — | — | ⬜ | *not described yet* |
| 9 | [`neg_gridParam_true`](09-neg_gridParam_true.md) | lemma | 142–152 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `signsY`, `paramY`, `gridWeight`, `gridHarmonic`](10-signsY-and-3-more.md) | definitions | 155–183 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `card_gridIndex`, `negCount_gridSigns_eq_sum`](11-card_gridIndex-and-1-more.md) | theorems | 186–202 | — | — | ⬜ | *not described yet* |
| 12 | [`negCount_gridSigns`](12-negCount_gridSigns.md) | lemma | 205–217 | — | — | ⬜ | *not described yet* |
| 13 | [`gridSigns_true_zero`](13-gridSigns_true_zero.md) | lemma | 220–227 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_equiv_diagonal_signs`](14-exists_equiv_diagonal_signs.md) | lemma | 230–255 | — | — | ⬜ | *not described yet* |
| 15 | [`gridDiagEquiv`](15-gridDiagEquiv.md) | def | 258–262 | — | — | ⬜ | *not described yet* |
| 16 | [`sumElim_gridSigns_comp_gridDiagEquiv_symm`](16-sumElim_gridSigns_comp_gridDiagEquiv_symm.md) | lemma | 265–274 | — | — | ⬜ | *not described yet* |
| 17 | [`card_gridIndex_mod_two`](17-card_gridIndex_mod_two.md) | lemma | 277–287 | — | — | ⬜ | *not described yet* |
| 18 | [`liftWeight_add_gap_le`](18-liftWeight_add_gap_le.md) | lemma | 290–297 | — | — | ⬜ | *not described yet* |
| 19 | [`gridSigns_eq_one`](19-gridSigns_eq_one.md) | lemma | 300–312 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `sum_ite_lt_sub_two_mul`, `sum_ite_lt_add_two_mul`, `max_min_succ_sub_max_min_mem_Icc`, `targetParameter_sub_one_add`](20-sum_ite_lt_sub_two_mul-and-3-more.md) | theorems | 315–348 | — | — | ⬜ | *not described yet* |
| 21 | [`sum_ite_targetParameter_sub_sum_ite_mem_Icc`](21-sum_ite_targetParameter_sub_sum_ite_mem_Icc.md) | lemma | 351–375 | — | — | ⬜ | *not described yet* |
| 22 | [`gridParam_interlace`](22-gridParam_interlace.md) | lemma | 378–447 | — | — | ⬜ | *not described yet* |
| 23 | [`abs_gridParam_le`](23-abs_gridParam_le.md) | lemma | 450–459 | — | — | ⬜ | *not described yet* |
| 24 | [`card_gridIndex_le`](24-card_gridIndex_le.md) | lemma | 462–469 | — | — | ⬜ | *not described yet* |
| 25 | [`instance : Nonempty (D.GridIndex z i j)`](25-instance-Nonempty-D.GridIndex-z-i-j.md) | instance | 472–474 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `targetParameter_strictAnti`, `two_mul_targetParameter_le`, `gap_le_liftWeight_succ`, `liftWeight_succ_add_gap_le`](26-targetParameter_strictAnti-and-3-more.md) | theorems | 477–497 | — | — | ⬜ | *not described yet* |
| 27 | [`halfGap_le_targetParameter_add_liftWeight`](27-halfGap_le_targetParameter_add_liftWeight.md) | lemma | 500–520 | — | — | ⬜ | *not described yet* |
| 28 | [`targetParameter_add_liftWeight_le_neg_halfGap`](28-targetParameter_add_liftWeight_le_neg_halfGap.md) | lemma | 523–537 | — | — | ⬜ | *not described yet* |
| 29 | [`targetParameter_add_liftWeight_gap`](29-targetParameter_add_liftWeight_gap.md) | lemma | 540–549 | — | — | ⬜ | *not described yet* |
| 30 | [Short definitions: `gridCentres`, `gridBlocks`](30-gridCentres-and-1-more.md) | definitions | 552–566 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `gridBlocks_succ_left`, `gridBlocks_succ_right`, `gridBlocks_succ_right_eq_insert_first`, `card_stem_gridCentres`, `gridBlocks_subset`](31-gridBlocks_succ_left-and-4-more.md) | theorems | 569–600 | — | — | ⬜ | *not described yet* |
| 32 | [`isSeparated_gridCentres`](32-isSeparated_gridCentres.md) | lemma | 603–648 | — | — | ⬜ | *not described yet* |
| 33 | [`entrySign_eq_mul_sign`](33-entrySign_eq_mul_sign.md) | lemma | 651–679 | — | — | ⬜ | *not described yet* |
| 34 | [`gridParam_add_lowering`](34-gridParam_add_lowering.md) | lemma | 682–701 | — | — | ⬜ | *not described yet* |
| 35 | [`gap_le_abs_targetParameter_sub`](35-gap_le_abs_targetParameter_sub.md) | lemma | 704–718 | — | — | ⬜ | *not described yet* |
| 36 | [`three_mul_halfGap_le_abs_targetParameter_add_liftWeight`](36-three_mul_halfGap_le_abs_targetParameter_add_liftWeight.md) | lemma | 721–746 | — | — | ⬜ | *not described yet* |
| 37 | [`gridParam_injective`](37-gridParam_injective.md) | lemma | 749–795 | — | — | ⬜ | *not described yet* |
| 38 | [`even_gridParam_add_card_sub_one`](38-even_gridParam_add_card_sub_one.md) | lemma | 798–811 | — | — | ⬜ | *not described yet* |
| 39 | [`two_mul_gap_le_abs_gridParam_sub`](39-two_mul_gap_le_abs_gridParam_sub.md) | lemma | 814–844 | — | — | ⬜ | *not described yet* |
| 40 | [`hasGap_gridParam`](40-hasGap_gridParam.md) | lemma | 847–853 | — | — | ⬜ | *not described yet* |
| 41 | [`gridSigns_eq_mul_sign`](41-gridSigns_eq_mul_sign.md) | lemma | 856–906 | — | — | ⬜ | *not described yet* |
| 42 | [`isParam_gridParam`](42-isParam_gridParam.md) | lemma | 909–925 | — | — | ⬜ | *not described yet* |
| 43 | [`mul_card_gridIndex_add_pow_three_le`](43-mul_card_gridIndex_add_pow_three_le.md) | lemma | 928–937 | — | — | ⬜ | *not described yet* |
| 44 | [`paramsCorrespond_grid_succ_left`](44-paramsCorrespond_grid_succ_left.md) | lemma | 940–962 | — | — | ⬜ | *not described yet* |
| 45 | [`gridWeight_not`](45-gridWeight_not.md) | lemma | 965–972 | — | — | ⬜ | *not described yet* |
| 46 | [`paramsCorrespond_grid_succ_right`](46-paramsCorrespond_grid_succ_right.md) | lemma | 975–996 | — | — | ⬜ | *not described yet* |
| 47 | [`paramsCorrespond_grid`](47-paramsCorrespond_grid.md) | lemma | 999–1018 | — | — | ⬜ | *not described yet* |
| 48 | [`paramsCorrespond_neg_gridParam_insert_first`](48-paramsCorrespond_neg_gridParam_insert_first.md) | lemma | 1021–1054 | — | — | ⬜ | *not described yet* |
| 49 | [`paramsCorrespond_leftPair`](49-paramsCorrespond_leftPair.md) | lemma | 1057–1079 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Lift.lean`](../../../../Lib/Weil/Lift.lean/README.md) · [`src/New/UpperBound/Objects/InsertBlock.lean`](../InsertBlock.lean/README.md) · [`src/New/UpperBound/Objects/LabelsAndIndexTypes.lean`](../LabelsAndIndexTypes.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/DeepLevelPoincarePeriod.lean`](../../../Determinant/AuxiliaryForms/DeepLevelPoincarePeriod.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../Rows.lean/README.md)
<!-- /frag:index -->
