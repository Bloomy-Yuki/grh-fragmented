<!-- frag:readme file src/New/UpperBound/ElementaryDivisors/RootLemma.lean -->
# `src/New/UpperBound/ElementaryDivisors/RootLemma.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1182 · **Fragments:** 48 · **Reviewed:** 0/48 · **Source:** [RootLemma.lean](../../../../../../src/New/UpperBound/ElementaryDivisors/RootLemma.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`stepanov_count`](02-stepanov_count.md) | lemma | 60–84 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `IsRealFiltration`, `adicFiltration`](03-IsRealFiltration-and-1-more.md) | definitions | 87–109 | — | — | ⬜ | *not described yet* |
| 4 | [`mem_adicFiltration_iff`](04-mem_adicFiltration_iff.md) | lemma | 112–113 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `instance (w : R) : IsRealFiltration (adicFiltration w)`, `gaussFiltration`](05-instance-w-R-IsRealFiltration-adicFiltration-w-and-1-more.md) | definitions | 116–131 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `mem_gaussFiltration_iff`, `mem_adicFiltration_of_nonpos`, `monomial_mem_gaussFiltration`, `C_mem_gaussFiltration`](06-mem_gaussFiltration_iff-and-3-more.md) | theorems | 134–153 | — | — | ⬜ | *not described yet* |
| 7 | [`instance {σ R : Type} [CommRing R] {F : ℝ → AddSubgroup R}…`](07-instance-R-Type-CommRing-R-F-R-AddSubgroup-R.md) | instance | 156–166 | — | — | ⬜ | *not described yet* |
| 8 | [`algHom_sub_mem_of_mem_gaussFiltration`](08-algHom_sub_mem_of_mem_gaussFiltration.md) | lemma | 169–207 | — | — | ⬜ | *not described yet* |
| 9 | [`rootSL`](09-rootSL.md) | def | 210–222 | — | — | ⬜ | *not described yet* |
| 10 | [`rootSL_le_levi`](10-rootSL_le_levi.md) | lemma | 225–227 | — | — | ⬜ | *not described yet* |
| 11 | [`FrobeniusCycle.RootAt`](11-FrobeniusCycle.RootAt.md) | structure | 230–239 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `varX`, `varY`, `IsFixed`, `swapVar`, `merge`, `sign`, `card`, `frobPower`, `poleOrder`, `zeroOrder`](12-varX-and-9-more.md) | definitions | 242–295 | — | — | ⬜ | *not described yet* |
| 13 | [`crossSign`](13-crossSign.md) | def | 298–300 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `cast_card_pos`, `varX_snd`, `varY_snd`, `varX_ne_varY`, `varY_ne_varX`, `varY_inj`, `swapVar_snd`, `swapVar_varX`, `swapVar_varY`, `var_cases`](14-cast_card_pos-and-9-more.md) | theorems | 303–339 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `sign_varX`, `sign_varY_letter`, `sign_varY_eq_one_or_neg_one`, `frobPower_letter`, `merge_varX`, `merge_varY`, `poleOrder_varX`, `poleOrder_varY`, `zeroOrder_varX`, `zeroOrder_varY`](15-sign_varX-and-9-more.md) | theorems | 342–374 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `crossSign_varX`, `crossSign_varY`, `ne_varX`, `ne_varY`, `swapVar_eq`, `merge_eq`, `sign_eq_zero`, `poleOrder_eq_zero`, `zeroOrder_eq_zero`](16-crossSign_varX-and-8-more.md) | theorems | 377–407 | — | — | ⬜ | *not described yet* |
| 17 | [`crossSign_eq_zero`](17-crossSign_eq_zero.md) | lemma | 410–417 | — | — | ⬜ | *not described yet* |
| 18 | [`IsFixed.swapVar_merge_eq_self_and_weights_eq_zero`](18-IsFixed.swapVar_merge_eq_self_and_weights_eq_zero.md) | lemma | 420–437 | — | — | ⬜ | *not described yet* |
| 19 | [`defectWeight_eq`](19-defectWeight_eq.md) | lemma | 440–451 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `swapTransvection`, `moveSign`](20-swapTransvection-and-1-more.md) | definitions | 454–465 | — | — | ⬜ | *not described yet* |
| 21 | [`swapTransvection_mem_rootSL`](21-swapTransvection_mem_rootSL.md) | lemma | 468–491 | — | — | ⬜ | *not described yet* |
| 22 | [`polyAction_swapTransvection_X`](22-polyAction_swapTransvection_X.md) | lemma | 494–532 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `HasBoundedIncrements`, `slope`](23-HasBoundedIncrements-and-1-more.md) | definitions | 535–545 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `card_mul_slope`, `HasBoundedIncrements.slope_pos`](24-card_mul_slope-and-1-more.md) | theorems | 548–556 | — | — | ⬜ | *not described yet* |
| 25 | [`HasBoundedIncrements.frobPower_mul_slope_le`](25-HasBoundedIncrements.frobPower_mul_slope_le.md) | lemma | 559–567 | — | — | ⬜ | *not described yet* |
| 26 | [`HasBoundedIncrements.two_le_card_mul_frobPower_mul_slope`](26-HasBoundedIncrements.two_le_card_mul_frobPower_mul_slope.md) | lemma | 570–579 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `mainSubst`, `crossSubst`, `_root_.New.FrobeniusCycle.iteratedGaussFiltration`](27-mainSubst-and-2-more.md) | definitions | 582–607 | — | — | ⬜ | *not described yet* |
| 28 | [`algebraMap_mem_iteratedGaussFiltration`](28-algebraMap_mem_iteratedGaussFiltration.md) | lemma | 610–615 | — | — | ⬜ | *not described yet* |
| 29 | [`C_monomial_mul_X_mem_iteratedGaussFiltration`](29-C_monomial_mul_X_mem_iteratedGaussFiltration.md) | lemma | 618–627 | — | — | ⬜ | *not described yet* |
| 30 | [`HasBoundedIncrements.aeval_mem_and_sub_mem_iteratedGaussFiltration`](30-HasBoundedIncrements.aeval_mem_and_sub_mem_iteratedGaussFilt.md) | lemma | 630–670 | — | — | ⬜ | *not described yet* |
| 31 | [`_root_.New.FrobeniusCycle.frobeniusError`](31-_root_.New.FrobeniusCycle.frobeniusError.md) | def | 673–676 | — | — | ⬜ | *not described yet* |
| 32 | [`frobeniusError_mul_X_mem`](32-frobeniusError_mul_X_mem.md) | lemma | 679–699 | — | — | ⬜ | *not described yet* |
| 33 | [`_root_.New.shiftCoeff`](33-_root_.New.shiftCoeff.md) | def | 702–706 | — | — | ⬜ | *not described yet* |
| 34 | [`shiftCoeff_aeval_swapTransvection_X`](34-shiftCoeff_aeval_swapTransvection_X.md) | lemma | 709–750 | — | — | ⬜ | *not described yet* |
| 35 | [`HasBoundedIncrements.subst_swapVar_mem_iteratedGaussFiltration`](35-HasBoundedIncrements.subst_swapVar_mem_iteratedGaussFiltrati.md) | lemma | 753–779 | — | — | ⬜ | *not described yet* |
| 36 | [`HasBoundedIncrements.add_le_sub_zeroOrder_mul_slope_add_two`](36-HasBoundedIncrements.add_le_sub_zeroOrder_mul_slope_add_two.md) | lemma | 782–803 | — | — | ⬜ | *not described yet* |
| 37 | [`HasBoundedIncrements.shiftCoeff_aeval_mem`](37-HasBoundedIncrements.shiftCoeff_aeval_mem.md) | lemma | 806–854 | — | — | ⬜ | *not described yet* |
| 38 | [`mergedCoeff`](38-mergedCoeff.md) | def | 857–862 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `mergedCoeff_add`, `mergedCoeff_sub`, `mergedCoeff_shiftCoeff`](39-mergedCoeff_add-and-2-more.md) | theorems | 865–881 | — | — | ⬜ | *not described yet* |
| 40 | [`pow_dvd_coeff_mergedCoeff`](40-pow_dvd_coeff_mergedCoeff.md) | lemma | 884–909 | — | — | ⬜ | *not described yet* |
| 41 | [`eq_of_mapDomain_merge_eq`](41-eq_of_mapDomain_merge_eq.md) | lemma | 912–937 | — | — | ⬜ | *not described yet* |
| 42 | [`coeff_mergedCoeff_aeval_mainSubst`](42-coeff_mergedCoeff_aeval_mainSubst.md) | lemma | 940–963 | — | — | ⬜ | *not described yet* |
| 43 | [`HasBoundedIncrements.weight_zeroOrder_mul_card_le`](43-HasBoundedIncrements.weight_zeroOrder_mul_card_le.md) | lemma | 966–1030 | — | — | ⬜ | *not described yet* |
| 44 | [`FrobeniusCycle.defect_nonpos_of_extreme_term`](44-FrobeniusCycle.defect_nonpos_of_extreme_term.md) | theorem | 1033–1065 | — | — | ⬜ | *not described yet* |
| 45 | [`FrobeniusCycle.totalDegree_polyAction_le`](45-FrobeniusCycle.totalDegree_polyAction_le.md) | lemma | 1068–1083 | — | — | ⬜ | *not described yet* |
| 46 | [`FrobeniusCycle.weight_sub_defectWeight_div_three`](46-FrobeniusCycle.weight_sub_defectWeight_div_three.md) | lemma | 1086–1092 | — | — | ⬜ | *not described yet* |
| 47 | [`FrobeniusCycle.mem_gaussFiltration_sub_defect_div_three`](47-FrobeniusCycle.mem_gaussFiltration_sub_defect_div_three.md) | theorem | 1095–1161 | — | — | ⬜ | *not described yet* |
| 48 | [`FrobeniusCycle.weight_defectWeight_nonpos_of_least`](48-FrobeniusCycle.weight_defectWeight_nonpos_of_least.md) | lemma | 1164–1182 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/UpperBound/ElementaryDivisors/TwistingData.lean`](../TwistingData.lean/README.md)

**Used by files:** [`src/New/UpperBound/ElementaryDivisors/DefectCount.lean`](../DefectCount.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/Edges.lean`](../Edges.lean/README.md) · [`src/New/UpperBound/ElementaryDivisors/FrobeniusFactors.lean`](../FrobeniusFactors.lean/README.md)
<!-- /frag:index -->
