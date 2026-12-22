<!-- frag:readme file src/New/UpperBound/Objects/Columns.lean -->
# `src/New/UpperBound/Objects/Columns.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1105 · **Fragments:** 53 · **Reviewed:** 0/53 · **Source:** [Columns.lean](../../../../../../src/New/UpperBound/Objects/Columns.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [`scalarFin_atPlace`](02-scalarFin_atPlace.md) | lemma | 70–74 | — | — | ⬜ | *not described yet* |
| 3 | [`Seesaw.pairWeilFinite_scalarFin`](03-Seesaw.pairWeilFinite_scalarFin.md) | lemma | 77–90 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `Seesaw.poleColumn`, `Seesaw.poleRow`](04-Seesaw.poleColumn-and-1-more.md) | definitions | 93–105 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `Seesaw.poleColumn_apply_eq_zero`, `Seesaw.poleRow_apply_eq_zero`](05-Seesaw.poleColumn_apply_eq_zero-and-1-more.md) | theorems | 108–119 | — | — | ⬜ | *not described yet* |
| 6 | [`Seesaw.doubleLiftGluing`](06-Seesaw.doubleLiftGluing.md) | def | 122–131 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `Space.vacuumProjFinPart`, `detCharAt`, `schrodingerOpAt`, `embedGL`](07-Space.vacuumProjFinPart-and-3-more.md) | definitions | 134–165 | — | — | ⬜ | *not described yet* |
| 8 | [`atPlaces_embedGL`](08-atPlaces_embedGL.md) | lemma | 168–173 | — | — | ⬜ | *not described yet* |
| 9 | [`atPlace_embedGL_diagN`](09-atPlace_embedGL_diagN.md) | lemma | 176–183 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `embedGL_mem_supportedOn`, `isConjDisjoint`, `natCast_level_mem`](10-embedGL_mem_supportedOn-and-2-more.md) | theorems | 186–200 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_integralAbove_of_inclGL_eq`](11-mem_integralAbove_of_inclGL_eq.md) | lemma | 203–216 | — | — | ⬜ | *not described yet* |
| 12 | [`reduction_eq_iff_idem_mul_mem`](12-reduction_eq_iff_idem_mul_mem.md) | lemma | 219–228 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_embedGL_scalar_eq_scalarFin`](13-exists_embedGL_scalar_eq_scalarFin.md) | lemma | 231–255 | — | — | ⬜ | *not described yet* |
| 14 | [`liftFn_eq_residueDatum`](14-liftFn_eq_residueDatum.md) | lemma | 258–276 | — | — | ⬜ | *not described yet* |
| 15 | [`isSchwartzBruhat_liftFn`](15-isSchwartzBruhat_liftFn.md) | instance | 279–285 | — | — | ⬜ | *not described yet* |
| 16 | [`isSchwartzBruhat_liftFn_mul`](16-isSchwartzBruhat_liftFn_mul.md) | lemma | 288–305 | — | — | ⬜ | *not described yet* |
| 17 | [`pairWeilFinite_schrodingerOpAt`](17-pairWeilFinite_schrodingerOpAt.md) | lemma | 308–338 | — | — | ⬜ | *not described yet* |
| 18 | [`detCharAt_inclGL`](18-detCharAt_inclGL.md) | lemma | 341–359 | — | — | ⬜ | *not described yet* |
| 19 | [`norm_detCharAt_diagN_anti`](19-norm_detCharAt_diagN_anti.md) | lemma | 362–400 | — | — | ⬜ | *not described yet* |
| 20 | [`diagN_eq_sdiff_mul`](20-diagN_eq_sdiff_mul.md) | lemma | 403–406 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_sub_residueOverN_mem_iff`](21-exists_sub_residueOverN_mem_iff.md) | lemma | 409–430 | — | — | ⬜ | *not described yet* |
| 22 | [`star_residueOverN_mul_self`](22-star_residueOverN_mul_self.md) | lemma | 433–439 | — | — | ⬜ | *not described yet* |
| 23 | [`idem_add_star_eq`](23-idem_add_star_eq.md) | lemma | 442–453 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_sub_mem_and_sub_star_mem_iff`](24-exists_sub_mem_and_sub_star_mem_iff.md) | lemma | 456–481 | — | — | ⬜ | *not described yet* |
| 25 | [`sum_translate_eq_gluedDatum`](25-sum_translate_eq_gluedDatum.md) | lemma | 484–548 | — | — | ⬜ | *not described yet* |
| 26 | [`doubleLiftGluing_eq_sum_schrodingerOpAt`](26-doubleLiftGluing_eq_sum_schrodingerOpAt.md) | lemma | 551–610 | — | — | ⬜ | *not described yet* |
| 27 | [`piN_ne_zero`](27-piN_ne_zero.md) | lemma | 613–634 | — | — | ⬜ | *not described yet* |
| 28 | [`piNPlaces`](28-piNPlaces.md) | def | 637–639 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `mem_piNPlaces`, `star_mem_piNPlaces_iff`](29-mem_piNPlaces-and-1-more.md) | theorems | 642–650 | — | — | ⬜ | *not described yet* |
| 30 | [`isSplitLevel_piNPlaces`](30-isSplitLevel_piNPlaces.md) | lemma | 653–668 | — | — | ⬜ | *not described yet* |
| 31 | [`card_piNPlaces`](31-card_piNPlaces.md) | lemma | 671–679 | — | — | ⬜ | *not described yet* |
| 32 | [`levelX`](32-levelX.md) | def | 682–689 | — | — | ⬜ | *not described yet* |
| 33 | [`principalLevel_le_levelX`](33-principalLevel_le_levelX.md) | lemma | 692–696 | — | — | ⬜ | *not described yet* |
| 34 | [Short definitions: `isLevel_levelX`, `lastIndexEquiv`](34-isLevel_levelX-and-1-more.md) | definitions | 699–710 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `card_X`, `card_Y_m`, `cast_diagramWeight_columnCount`](35-card_X-and-2-more.md) | theorems | 713–727 | — | — | ⬜ | *not described yet* |
| 36 | [`IsBranchingMap`](36-IsBranchingMap.md) | structure | 730–753 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_sum_columnsY_le_and_pow_le_exp`](37-exists_sum_columnsY_le_and_pow_le_exp.md) | lemma | 756–773 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_isBranchingMap`](38-exists_isBranchingMap.md) | lemma | 776–803 | — | — | ⬜ | *not described yet* |
| 39 | [`branching`](39-branching.md) | def | 806–808 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `isBranchingMap_branching`, `classAut_levelX_zero_eq_bot`](40-isBranchingMap_branching-and-1-more.md) | theorems | 811–819 | — | — | ⬜ | *not described yet* |
| 41 | [Short definitions: `SourceForm`, `FormX`, `borderU`](41-SourceForm-and-2-more.md) | definitions | 822–843 | — | — | ⬜ | *not described yet* |
| 42 | [`restrictToY`](42-restrictToY.md) | def | 846–876 | — | — | ⬜ | *not described yet* |
| 43 | [`isLiftWeight_columnCount`](43-isLiftWeight_columnCount.md) | lemma | 879–906 | — | — | ⬜ | *not described yet* |
| 44 | [`homX`](44-homX.md) | abbrev | 909–912 | — | — | ⬜ | *not described yet* |
| 45 | [`liftKernel`](45-liftKernel.md) | def | 915–936 | — | — | ⬜ | *not described yet* |
| 46 | [Short definitions: `Translations`, `translateDatum`, `chainCombination`, `restrictedChain`](46-Translations-and-3-more.md) | definitions | 939–962 | — | — | ⬜ | *not described yet* |
| 47 | [`m_eq_two_mul_varrho_add_two`](47-m_eq_two_mul_varrho_add_two.md) | lemma | 965–971 | — | — | ⬜ | *not described yet* |
| 48 | [Short definitions: `gluedDoubleLiftDatum`, `admissibleTranslations`, `ChainTensor`, `ChainTensor.IsInvariant`, `gluedVacuum`, `plainTensor`, `gluedTensor`, `supportedTranslations`, `IsChainDatum`](48-gluedDoubleLiftDatum-and-8-more.md) | definitions | 974–1051 | — | — | ⬜ | *not described yet* |
| 49 | [`IsChainDatum.mem_admissibleTranslations`](49-IsChainDatum.mem_admissibleTranslations.md) | lemma | 1054–1059 | — | — | ⬜ | *not described yet* |
| 50 | [`restrictToYOfEq`](50-restrictToYOfEq.md) | def | 1062–1066 | — | — | ⬜ | *not described yet* |
| 51 | [`restrictToYOfEq_apply`](51-restrictToYOfEq_apply.md) | lemma | 1069–1073 | — | — | ⬜ | *not described yet* |
| 52 | [Short definitions: `chainOfTensor`, `compositeLift`](52-chainOfTensor-and-1-more.md) | definitions | 1076–1086 | — | — | ⬜ | *not described yet* |
| 53 | [`IsWeakChainDatum`](53-IsWeakChainDatum.md) | structure | 1089–1105 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Avatar/HeckeBaseChange.lean`](../../../../Lib/ClassField/Avatar/HeckeBaseChange.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../../Lib/ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/GLn/Branching/IntegralMap.lean`](../../../../Lib/GLn/Branching/IntegralMap.lean/README.md) · [`src/Lib/General/Algebra/LevelModulus.lean`](../../../../Lib/General/Algebra/LevelModulus.lean/README.md) · [`src/New/UpperBound/Objects/LiftChains.lean`](../LiftChains.lean/README.md) · [`src/New/UpperBound/Objects/Weights.lean`](../Weights.lean/README.md) · [`src/New/UpperBound/Seesaw/AdmissibleCombinations.lean`](../../Seesaw/AdmissibleCombinations.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/DeepLevelPoincarePeriod.lean`](../../../Determinant/AuxiliaryForms/DeepLevelPoincarePeriod.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../Rows.lean/README.md) · [`src/New/UpperBound/Size/ShortColumns.lean`](../../Size/ShortColumns.lean/README.md)
<!-- /frag:index -->
