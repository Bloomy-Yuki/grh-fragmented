<!-- frag:readme file src/New/UpperBound/Seesaw/UnfoldingStages.lean -->
# `src/New/UpperBound/Seesaw/UnfoldingStages.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1235 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [UnfoldingStages.lean](../../../../../../src/New/UpperBound/Seesaw/UnfoldingStages.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–72 | — | — | ⬜ | *not described yet* |
| 2 | [`integrable_algFormCoeff_mul_theta_tripleWeil`](02-integrable_algFormCoeff_mul_theta_tripleWeil.md) | lemma | 75–94 | — | — | ⬜ | *not described yet* |
| 3 | [`arrowProduct_integrated_polyVector`](03-arrowProduct_integrated_polyVector.md) | lemma | 97–119 | — | — | ⬜ | *not described yet* |
| 4 | [`integral_theta_tripleWeil_eq_lift_comp`](04-integral_theta_tripleWeil_eq_lift_comp.md) | lemma | 122–241 | — | — | ⬜ | *not described yet* |
| 5 | [`DoubleLiftData.constTerm_mul_constTerm_eq_inv_mul_zeroTerm`](05-DoubleLiftData.constTerm_mul_constTerm_eq_inv_mul_zeroTerm.md) | lemma | 244–299 | — | — | ⬜ | *not described yet* |
| 6 | [`formAdjoint_fromRows`](06-formAdjoint_fromRows.md) | lemma | 302–306 | — | — | ⬜ | *not described yet* |
| 7 | [`DoubleLiftData.exists_add_eq_homAtPoint_stackedStringMap`](07-DoubleLiftData.exists_add_eq_homAtPoint_stackedStringMap.md) | lemma | 309–362 | — | — | ⬜ | *not described yet* |
| 8 | [`formAdjoint_stackedStringMap_mul_stackedStringMap`](08-formAdjoint_stackedStringMap_mul_stackedStringMap.md) | lemma | 365–374 | — | — | ⬜ | *not described yet* |
| 9 | [`constTermAtStringMap_unipotent_mul_right`](09-constTermAtStringMap_unipotent_mul_right.md) | lemma | 377–386 | — | — | ⬜ | *not described yet* |
| 10 | [`constTermAtStringMap_unipotent_mul_left`](10-constTermAtStringMap_unipotent_mul_left.md) | lemma | 389–398 | — | — | ⬜ | *not described yet* |
| 11 | [`mul_constTermAtStringMap_unipotent_mul`](11-mul_constTermAtStringMap_unipotent_mul.md) | lemma | 401–414 | — | — | ⬜ | *not described yet* |
| 12 | [`DoubleLiftData.zeroTerm_stackedStringMap_planes`](12-DoubleLiftData.zeroTerm_stackedStringMap_planes.md) | lemma | 417–460 | — | — | ⬜ | *not described yet* |
| 13 | [`DoubleLiftData.exists_integral_constTermAtStringMap_mul_eq`](13-DoubleLiftData.exists_integral_constTermAtStringMap_mul_eq.md) | lemma | 463–570 | — | — | ⬜ | *not described yet* |
| 14 | [`inclXFin_mem_chosenLevel`](14-inclXFin_mem_chosenLevel.md) | lemma | 573–602 | — | — | ⬜ | *not described yet* |
| 15 | [`movedDatum`](15-movedDatum.md) | def | 605–608 | — | — | ⬜ | *not described yet* |
| 16 | [`twistedPairWeil_movedDatum`](16-twistedPairWeil_movedDatum.md) | lemma | 611–617 | — | — | ⬜ | *not described yet* |
| 17 | [`constTermAtStringMap_movedDatum`](17-constTermAtStringMap_movedDatum.md) | lemma | 620–631 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `unfoldStageOn`, `unfoldStage`](18-unfoldStageOn-and-1-more.md) | definitions | 634–648 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `unfoldStageOn_zero`, `unfoldStageOn_succ`](19-unfoldStageOn_zero-and-1-more.md) | theorems | 651–662 | — | — | ⬜ | *not described yet* |
| 20 | [`unfoldStageOn_update`](20-unfoldStageOn_update.md) | lemma | 665–674 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `unfoldStage_update`, `isEquivariant_unfoldStageOn`, `continuous_unfoldStage`, `fixesLeft_ratBessel_unfoldStage`](21-unfoldStage_update-and-3-more.md) | theorems | 677–710 | — | — | ⬜ | *not described yet* |
| 22 | [`integral_unfoldStageOn`](22-integral_unfoldStageOn.md) | lemma | 713–738 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_zeroTerm_eq_integrated`](23-exists_zeroTerm_eq_integrated.md) | lemma | 741–782 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_unfoldStage_eq_algFormCoeff_of_sourceFn`](24-exists_unfoldStage_eq_algFormCoeff_of_sourceFn.md) | lemma | 785–837 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_unfoldStageOn_even_eq_sourceFn`](25-exists_unfoldStageOn_even_eq_sourceFn.md) | lemma | 840–866 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_unfoldStage_eq_algFormCoeff`](26-exists_unfoldStage_eq_algFormCoeff.md) | lemma | 869–898 | — | — | ⬜ | *not described yet* |
| 27 | [`liftWeilFin_pointDatumY`](27-liftWeilFin_pointDatumY.md) | lemma | 901–911 | — | — | ⬜ | *not described yet* |
| 28 | [`doubleLiftEvalY_inclXFin`](28-doubleLiftEvalY_inclXFin.md) | lemma | 914–937 | — | — | ⬜ | *not described yet* |
| 29 | [`liftWeilFin_translatedPointDatumY`](29-liftWeilFin_translatedPointDatumY.md) | lemma | 940–951 | — | — | ⬜ | *not described yet* |
| 30 | [`map_evaluatedDatum_of_conj_mem`](30-map_evaluatedDatum_of_conj_mem.md) | lemma | 954–981 | — | — | ⬜ | *not described yet* |
| 31 | [`evaluatedDatum_out`](31-evaluatedDatum_out.md) | lemma | 984–992 | — | — | ⬜ | *not described yet* |
| 32 | [`twistIdele`](32-twistIdele.md) | def | 995–996 | — | — | ⬜ | *not described yet* |
| 33 | [`valued_twistIdele`](33-valued_twistIdele.md) | lemma | 999–1026 | — | — | ⬜ | *not described yet* |
| 34 | [`finHeisenbergOp_generator_smul_pointDatumY`](34-finHeisenbergOp_generator_smul_pointDatumY.md) | lemma | 1029–1060 | — | — | ⬜ | *not described yet* |
| 35 | [`unfoldStage_eq_zero_of_scalingGenerator`](35-unfoldStage_eq_zero_of_scalingGenerator.md) | lemma | 1063–1097 | — | — | ⬜ | *not described yet* |
| 36 | [`map_stringMapFin_latticePlus_gradingY`](36-map_stringMapFin_latticePlus_gradingY.md) | lemma | 1100–1113 | — | — | ⬜ | *not described yet* |
| 37 | [`notMem_Q_of_mem_piNPlaces`](37-notMem_Q_of_mem_piNPlaces.md) | lemma | 1116–1122 | — | — | ⬜ | *not described yet* |
| 38 | [`unfoldStage_eq_zero_of_latticeSplitsAt`](38-unfoldStage_eq_zero_of_latticeSplitsAt.md) | lemma | 1125–1154 | — | — | ⬜ | *not described yet* |
| 39 | [`hasLatticeBounds_of_unfoldStage_ne_zero`](39-hasLatticeBounds_of_unfoldStage_ne_zero.md) | lemma | 1157–1235 | — | — | ⬜ | *not described yet* |

**Uses files:** [Unfolding.lean](../../../../Lib/Weil/Periods/Unfolding.lean/README.md) · [CharactersAtLevel.lean](../../Objects/CharactersAtLevel.lean/README.md) · [RowChain.lean](../../Objects/RowChain.lean/README.md) · [Frequency.lean](../Frequency.lean/README.md) · [GluedLevel.lean](../GluedLevel.lean/README.md) · [LevelIdeles.lean](../LevelIdeles.lean/README.md) · [Sandwich.lean](../Sandwich.lean/README.md)

**Used by files:** [Cut.lean](../Cut.lean/README.md)
<!-- /frag:index -->
