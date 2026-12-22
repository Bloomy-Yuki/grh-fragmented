<!-- frag:readme file src/New/Congruences/FirstOrder/RibetMatrices.lean -->
# `src/New/Congruences/FirstOrder/RibetMatrices.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1091 · **Fragments:** 47 · **Reviewed:** 0/47 · **Source:** [RibetMatrices.lean](../../../../../../src/New/Congruences/FirstOrder/RibetMatrices.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`polyAction`](02-polyAction.md) | def | 50–66 | — | — | ⬜ | *not described yet* |
| 3 | [`polyAction_single`](03-polyAction_single.md) | lemma | 69–74 | — | — | ⬜ | *not described yet* |
| 4 | [`polyAction_aeval`](04-polyAction_aeval.md) | lemma | 77–86 | — | — | ⬜ | *not described yet* |
| 5 | [`polyChar`](05-polyChar.md) | def | 89–93 | — | — | ⬜ | *not described yet* |
| 6 | [`polyChar_single`](06-polyChar_single.md) | lemma | 96–99 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `coordRows`, `polyActionAtZero`](07-coordRows-and-1-more.md) | definitions | 102–112 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `coordRows_apply`, `polyChar_coordRows`, `polyActionAtZero_single`, `polyActionAtZero_X_smul`, `polyActionAtZero_coordRows`](08-coordRows_apply-and-4-more.md) | theorems | 115–147 | — | — | ⬜ | *not described yet* |
| 9 | [`rowValue`](09-rowValue.md) | def | 150–153 | — | — | ⬜ | *not described yet* |
| 10 | [`rowValue_apply`](10-rowValue_apply.md) | lemma | 156–158 | — | — | ⬜ | *not described yet* |
| 11 | [`evalRowAtChar`](11-evalRowAtChar.md) | def | 160–165 | — | — | ⬜ | *not described yet* |
| 12 | [`evalRowAtChar_apply`](12-evalRowAtChar_apply.md) | lemma | 168–171 | — | — | ⬜ | *not described yet* |
| 13 | [`traceLeftIdeal`](13-traceLeftIdeal.md) | def | 174–179 | — | — | ⬜ | *not described yet* |
| 14 | [`mem_traceLeftIdeal_of_forall`](14-mem_traceLeftIdeal_of_forall.md) | lemma | 182–188 | — | — | ⬜ | *not described yet* |
| 15 | [`augmentationIdeal`](15-augmentationIdeal.md) | abbrev | 191–194 | — | — | ⬜ | *not described yet* |
| 16 | [`tieIdeal`](16-tieIdeal.md) | def | 197–208 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `ker_le_tieIdeal`, `map_augmentationIdeal_le_tieIdeal`, `tie_mem_tieIdeal`, `mul_mem_tieIdeal`](17-ker_le_tieIdeal-and-3-more.md) | theorems | 211–239 | — | — | ⬜ | *not described yet* |
| 18 | [`tiedRows`](18-tiedRows.md) | def | 242–246 | — | — | ⬜ | *not described yet* |
| 19 | [`mem_tiedRows`](19-mem_tiedRows.md) | lemma | 249–252 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `normaliserRow`, `tiedNormaliser`](20-normaliserRow-and-1-more.md) | definitions | 255–268 | — | — | ⬜ | *not described yet* |
| 21 | [`C_algebraMap_trace`](21-C_algebraMap_trace.md) | lemma | 271–276 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `ribetGenerators`, `AreCoordinates`](22-ribetGenerators-and-1-more.md) | definitions | 279–290 | — | — | ⬜ | *not described yet* |
| 23 | [`polyAction_rowValue_coordRows`](23-polyAction_rowValue_coordRows.md) | lemma | 293–310 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `polyAction_rowValue_coordRows_of_areCoordinates`, `rowValue_mem_augmentationIdeal`, `mem_tiedRows_of_forall_eq_zero`](24-polyAction_rowValue_coordRows_of_areCoordinates-and-2-more.md) | theorems | 313–334 | — | — | ⬜ | *not described yet* |
| 25 | [`coordRows_cocycle_mem_tiedRows`](25-coordRows_cocycle_mem_tiedRows.md) | lemma | 337–351 | — | — | ⬜ | *not described yet* |
| 26 | [`coordRows_gen_sub_single_mem_tiedRows`](26-coordRows_gen_sub_single_mem_tiedRows.md) | lemma | 354–362 | — | — | ⬜ | *not described yet* |
| 27 | [`coordRows_linearCombination_mem_tiedRows`](27-coordRows_linearCombination_mem_tiedRows.md) | lemma | 365–375 | — | — | ⬜ | *not described yet* |
| 28 | [`smul_mem_tiedRows`](28-smul_mem_tiedRows.md) | lemma | 378–385 | — | — | ⬜ | *not described yet* |
| 29 | [`coordRows_tau_sub_mem_tiedRows`](29-coordRows_tau_sub_mem_tiedRows.md) | lemma | 388–422 | — | — | ⬜ | *not described yet* |
| 30 | [`polyAction_rowValue_normaliserRow`](30-polyAction_rowValue_normaliserRow.md) | lemma | 425–432 | — | — | ⬜ | *not described yet* |
| 31 | [`sub_one_smul_normaliserRow_mem_tiedRows`](31-sub_one_smul_normaliserRow_mem_tiedRows.md) | lemma | 435–456 | — | — | ⬜ | *not described yet* |
| 32 | [`single_mem_tiedRows`](32-single_mem_tiedRows.md) | lemma | 459–473 | — | — | ⬜ | *not described yet* |
| 33 | [`smul_one_mem_traceLeftIdeal`](33-smul_one_mem_traceLeftIdeal.md) | lemma | 476–485 | — | — | ⬜ | *not described yet* |
| 34 | [`tie_mem_traceLeftIdeal`](34-tie_mem_traceLeftIdeal.md) | lemma | 488–520 | — | — | ⬜ | *not described yet* |
| 35 | [`tieIdeal_le`](35-tieIdeal_le.md) | lemma | 523–542 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_mem_tiedRows_polyActionAtZero_eq`](36-exists_mem_tiedRows_polyActionAtZero_eq.md) | lemma | 545–571 | — | — | ⬜ | *not described yet* |
| 37 | [`coboundary_eq_zero_of_apply_eq_zero`](37-coboundary_eq_zero_of_apply_eq_zero.md) | lemma | 574–585 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_tiedRows_addVal_det_le`](38-exists_tiedRows_addVal_det_le.md) | lemma | 588–617 | — | — | ⬜ | *not described yet* |
| 39 | [`isCharacterCocycle_of_tiedRows`](39-isCharacterCocycle_of_tiedRows.md) | lemma | 620–669 | — | — | ⬜ | *not described yet* |
| 40 | [`mem_map_tiedRows_iff`](40-mem_map_tiedRows_iff.md) | lemma | 672–734 | — | — | ⬜ | *not described yet* |
| 41 | [`tie_mem_map_tiedRows`](41-tie_mem_map_tiedRows.md) | lemma | 737–767 | — | — | ⬜ | *not described yet* |
| 42 | [`exists_mem_fittingIdeal_character`](42-exists_mem_fittingIdeal_character.md) | lemma | 770–840 | — | — | ⬜ | *not described yet* |
| 43 | [`det_map_polyChar_tame_rows`](43-det_map_polyChar_tame_rows.md) | lemma | 843–869 | — | — | ⬜ | *not described yet* |
| 44 | [`CharacterRows`](44-CharacterRows.md) | structure | 872–914 | — | — | ⬜ | *not described yet* |
| 45 | [`exists_unit_rows_mem_tiedRows`](45-exists_unit_rows_mem_tiedRows.md) | lemma | 917–953 | — | — | ⬜ | *not described yet* |
| 46 | [`exists_sum_mul_det_of_mem_fittingIdeal_evalRowAtChar`](46-exists_sum_mul_det_of_mem_fittingIdeal_evalRowAtChar.md) | lemma | 956–984 | — | — | ⬜ | *not described yet* |
| 47 | [`nonempty_characterRows`](47-nonempty_characterRows.md) | lemma | 987–1091 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Congruences/FirstOrder/FittingBlock.lean`](../FittingBlock.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/RibetLemma.lean`](../RibetLemma.lean/README.md)
<!-- /frag:index -->
