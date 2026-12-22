<!-- frag:readme file src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean -->
# `src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 967 · **Fragments:** 52 · **Reviewed:** 0/52 · **Source:** [PAdicGauge.lean](../../../../../../src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–66 | — | — | ⬜ | *not described yet* |
| 2 | [`adeleExtension_mem_intGL`](02-adeleExtension_mem_intGL.md) | lemma | 69–86 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_mul_mem_integralAbove`](03-exists_mul_mem_integralAbove.md) | lemma | 89–111 | — | — | ⬜ | *not described yet* |
| 4 | [`weylGauge_embFin`](04-weylGauge_embFin.md) | lemma | 114–134 | — | — | ⬜ | *not described yet* |
| 5 | [`weylGauge_mul_of_mem_integralAbove`](05-weylGauge_mul_of_mem_integralAbove.md) | lemma | 137–151 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `weylGauge_smul`, `weylGauge_le_one_iff`, `weylGauge_sum_le`](06-weylGauge_smul-and-2-more.md) | theorems | 154–174 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `GaugeLe`, `embValRing`](07-GaugeLe-and-1-more.md) | definitions | 177–187 | — | — | ⬜ | *not described yet* |
| 8 | [`integralFormsAt`](08-integralFormsAt.md) | def | 190–200 | — | — | ⬜ | *not described yet* |
| 9 | [`stdLevel_le_localLevel`](09-stdLevel_le_localLevel.md) | lemma | 203–205 | — | — | ⬜ | *not described yet* |
| 10 | [`weylGauge_le_one_of_integralAbove`](10-weylGauge_le_one_of_integralAbove.md) | lemma | 208–220 | — | — | ⬜ | *not described yet* |
| 11 | [`StdClasses`](11-StdClasses.md) | abbrev | 223–245 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_reps_integralAbove`](12-exists_reps_integralAbove.md) | lemma | 248–264 | — | — | ⬜ | *not described yet* |
| 13 | [`instance : Fintype (StdClasses K)`](13-instance-Fintype-StdClasses-K.md) | instance | 267–269 | — | — | ⬜ | *not described yet* |
| 14 | [`Rows.weylGauge_deltaForm_le`](14-Rows.weylGauge_deltaForm_le.md) | lemma | 272–296 | — | — | ⬜ | *not described yet* |
| 15 | [`Rows.weylNormSq_deltaForm_le`](15-Rows.weylNormSq_deltaForm_le.md) | lemma | 299–338 | — | — | ⬜ | *not described yet* |
| 16 | [`LevelPlaces`](16-LevelPlaces.md) | structure | 341–387 | — | — | ⬜ | *not described yet* |
| 17 | [`maxCompactAt_le_levelOf`](17-maxCompactAt_le_levelOf.md) | lemma | 390–400 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `fockLetters`, `letterPoly`, `stdClassSum`](18-fockLetters-and-2-more.md) | definitions | 403–427 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_map_stdClassSum_gramForm_le`](19-norm_map_stdClassSum_gramForm_le.md) | lemma | 430–468 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `isConjApart_chosenPlace`, `placeAt`, `places`, `LevelForm`, `instance : CoeFun (S.LevelForm H χ κ e) fun _ ↦ Gf E n → We…`](20-isConjApart_chosenPlace-and-4-more.md) | definitions | 471–513 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `LevelForm.algFormRep_eq_self_of_mem`, `LevelForm.mem_sphericalAt`](21-LevelForm.algFormRep_eq_self_of_mem-and-1-more.md) | theorems | 516–536 | — | — | ⬜ | *not described yet* |
| 22 | [`_root_.New.Rows.evalForm`](22-_root_.New.Rows.evalForm.md) | def | 539–543 | — | — | ⬜ | *not described yet* |
| 23 | [`_root_.New.Rows.apply_eq_evalForm`](23-_root_.New.Rows.apply_eq_evalForm.md) | lemma | 546–546 | — | — | ⬜ | *not described yet* |
| 24 | [`LevelForm.toSmoothForm`](24-LevelForm.toSmoothForm.md) | def | 549–552 | — | — | ⬜ | *not described yet* |
| 25 | [`LevelForm.innerAt`](25-LevelForm.innerAt.md) | def | 555–569 | — | — | ⬜ | *not described yet* |
| 26 | [`LevelForm.apply_mul_eq_smul`](26-LevelForm.apply_mul_eq_smul.md) | lemma | 572–575 | — | — | ⬜ | *not described yet* |
| 27 | [`LevelForm.innerAt_eq_stdClassSum`](27-LevelForm.innerAt_eq_stdClassSum.md) | lemma | 578–611 | — | — | ⬜ | *not described yet* |
| 28 | [`LevelForm.conj_innerAt`](28-LevelForm.conj_innerAt.md) | lemma | 614–618 | — | — | ⬜ | *not described yet* |
| 29 | [`LevelForm.eq_zero_of_innerAt_self`](29-LevelForm.eq_zero_of_innerAt_self.md) | lemma | 621–633 | — | — | ⬜ | *not described yet* |
| 30 | [`instance : NormedAddCommGroup (S.LevelForm H χ κ e)`](30-instance-NormedAddCommGroup-S.LevelForm-H-e.md) | instance | 636–650 | — | — | ⬜ | *not described yet* |
| 31 | [`instance : InnerProductSpace ℂ (S.LevelForm H χ κ e)`](31-instance-InnerProductSpace-C-S.LevelForm-H-e.md) | instance | 653–653 | — | — | ⬜ | *not described yet* |
| 32 | [`LevelForm.inner_eq_stdClassSum`](32-LevelForm.inner_eq_stdClassSum.md) | lemma | 656–661 | — | — | ⬜ | *not described yet* |
| 33 | [`instance : FiniteDimensional ℂ (S.LevelForm H χ κ e)`](33-instance-FiniteDimensional-C-S.LevelForm-H-e.md) | instance | 664–664 | — | — | ⬜ | *not described yet* |
| 34 | [`isOfFinOrder_level_char`](34-isOfFinOrder_level_char.md) | lemma | 667–670 | — | — | ⬜ | *not described yet* |
| 35 | [`instance : Fact (χ.comp (levelOf.reduction S.placeAt H) =ᶠ[…`](35-instance-Fact-.comp-levelOf.reduction-S.placeAt-H-f.md) | instance | 673–679 | — | — | ⬜ | *not described yet* |
| 36 | [`map_inner_self_eq`](36-map_inner_self_eq.md) | lemma | 682–713 | — | — | ⬜ | *not described yet* |
| 37 | [`normSqAt`](37-normSqAt.md) | def | 716–727 | — | — | ⬜ | *not described yet* |
| 38 | [`norm_map_inner_le`](38-norm_map_inner_le.md) | lemma | 730–738 | — | — | ⬜ | *not described yet* |
| 39 | [`_root_.New.weylGramOver_mul_weylRep`](39-_root_.New.weylGramOver_mul_weylRep.md) | lemma | 741–750 | — | — | ⬜ | *not described yet* |
| 40 | [`_root_.New.map_inv_weightEmbedding_comp_conj`](40-_root_.New.map_inv_weightEmbedding_comp_conj.md) | lemma | 753–764 | — | — | ⬜ | *not described yet* |
| 41 | [`_root_.New.gramForm_mem_embValRing`](41-_root_.New.gramForm_mem_embValRing.md) | lemma | 767–799 | — | — | ⬜ | *not described yet* |
| 42 | [`integralForms`](42-integralForms.md) | def | 802–810 | — | — | ⬜ | *not described yet* |
| 43 | [`norm_nsmul_inner_le_one`](43-norm_nsmul_inner_le_one.md) | lemma | 813–826 | — | — | ⬜ | *not described yet* |
| 44 | [Short definitions: `ValueIndex`, `valueCoord`, `valueMetric`](44-ValueIndex-and-2-more.md) | definitions | 829–847 | — | — | ⬜ | *not described yet* |
| 45 | [`map_valueMetric`](45-map_valueMetric.md) | lemma | 850–856 | — | — | ⬜ | *not described yet* |
| 46 | [`posDef_valueMetric`](46-posDef_valueMetric.md) | lemma | 859–862 | — | — | ⬜ | *not described yet* |
| 47 | [`stdClassSum_gramForm_eq`](47-stdClassSum_gramForm_eq.md) | lemma | 865–879 | — | — | ⬜ | *not described yet* |
| 48 | [`inner_eq_valueCoord`](48-inner_eq_valueCoord.md) | lemma | 882–889 | — | — | ⬜ | *not described yet* |
| 49 | [`normSqAt_eq_re_valueCoord`](49-normSqAt_eq_re_valueCoord.md) | lemma | 892–906 | — | — | ⬜ | *not described yet* |
| 50 | [`weylGauge_add_le_max`](50-weylGauge_add_le_max.md) | lemma | 909–928 | — | — | ⬜ | *not described yet* |
| 51 | [`weylGauge_classSum_le_one`](51-weylGauge_classSum_le_one.md) | lemma | 931–947 | — | — | ⬜ | *not described yet* |
| 52 | [`sqrt_weylNormSq_classSum_le`](52-sqrt_weylNormSq_classSum_le.md) | lemma | 950–967 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/HeckeEigenforms.lean`](../HeckeEigenforms.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatrixNormBounds.lean`](../../../General/LinearAlgebra/MatrixNormBounds.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/WeightCongruence.lean`](../../../GaloisRep/WeightCongruence.lean/README.md) · [`src/Lib/General/Algebra/LevelModulus.lean`](../../../General/Algebra/LevelModulus.lean/README.md) · [`src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean`](../../../SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean/README.md) · [`src/New/Derivatives/Vacuum/TightFrames.lean`](../../../../New/Derivatives/Vacuum/TightFrames.lean/README.md) · [`src/New/OneLift/ComparisonOperator/OneExchange.lean`](../../../../New/OneLift/ComparisonOperator/OneExchange.lean/README.md) · [`src/New/UpperBound/Seesaw/AdmissibleCombinations.lean`](../../../../New/UpperBound/Seesaw/AdmissibleCombinations.lean/README.md)
<!-- /frag:index -->
