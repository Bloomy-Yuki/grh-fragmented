<!-- frag:readme file src/New/Determinant/AuxiliaryForms/LastPath.lean -->
# `src/New/Determinant/AuxiliaryForms/LastPath.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1220 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [LastPath.lean](../../../../../../src/New/Determinant/AuxiliaryForms/LastPath.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `diagramWeight_eq_add_succ`, `diagramWeight_eq_zero_of_le_succ`](02-diagramWeight_eq_add_succ-and-1-more.md) | theorems | 65–78 | — | — | ⬜ | *not described yet* |
| 3 | [`add_diagramWeight_mem_Icc_of_interlace`](03-add_diagramWeight_mem_Icc_of_interlace.md) | lemma | 81–113 | — | — | ⬜ | *not described yet* |
| 4 | [`boxes_le_boxes_of_interlace`](04-boxes_le_boxes_of_interlace.md) | lemma | 116–140 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_add_eq_of_interlace`](05-exists_add_eq_of_interlace.md) | lemma | 143–181 | — | — | ⬜ | *not described yet* |
| 6 | [`norm_dotProduct_mulVec_le_of_isDualPairing`](06-norm_dotProduct_mulVec_le_of_isDualPairing.md) | lemma | 184–198 | — | — | ⬜ | *not described yet* |
| 7 | [`IsBranchingPairing`](07-IsBranchingPairing.md) | structure | 201–244 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_isBranchingPairing`](08-exists_isBranchingPairing.md) | lemma | 247–314 | — | — | ⬜ | *not described yet* |
| 9 | [`le_div_two_add_of_paramsCorrespond`](09-le_div_two_add_of_paramsCorrespond.md) | lemma | 317–339 | — | — | ⬜ | *not described yet* |
| 10 | [`LastPathIndex`](10-LastPathIndex.md) | abbrev | 342–361 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_isLiftWeight_isHCParam`](11-exists_isLiftWeight_isHCParam.md) | theorem | 364–427 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `lastPathColumns`, `lastPathDetExp`](12-lastPathColumns-and-1-more.md) | definitions | 430–435 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `isLiftWeight_lastPathColumns`, `gridWeight_eq_lastPathDetExp`, `isHCParam_lastPathColumns`](13-isLiftWeight_lastPathColumns-and-2-more.md) | theorems | 438–460 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `LastPathVector`, `LastPathForm`, `LastPathFiniteDatum`, `lastPathBranching`](14-LastPathVector-and-3-more.md) | definitions | 463–489 | — | — | ⬜ | *not described yet* |
| 15 | [`isBranchingPairing_lastPathBranching`](15-isBranchingPairing_lastPathBranching.md) | lemma | 492–502 | — | — | ⬜ | *not described yet* |
| 16 | [`lastPathPairing`](16-lastPathPairing.md) | abbrev | 505–507 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_lastPathBranching_equivariant`](17-exists_lastPathBranching_equivariant.md) | lemma | 510–535 | — | — | ⬜ | *not described yet* |
| 18 | [`norm_dotProduct_lastPathBranching_mulVec_le`](18-norm_dotProduct_lastPathBranching_mulVec_le.md) | lemma | 538–546 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_integral_eq_lastPathPairing`](19-exists_integral_eq_lastPathPairing.md) | lemma | 549–569 | — | — | ⬜ | *not described yet* |
| 20 | [`isStd_gridSpace_last`](20-isStd_gridSpace_last.md) | instance | 572–582 | — | — | ⬜ | *not described yet* |
| 21 | [`lastPathToAlgForm`](21-lastPathToAlgForm.md) | def | 585–587 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `card_lastPathIndex_le`, `natAbs_lastPathDetExp_le`](22-card_lastPathIndex_le-and-1-more.md) | theorems | 590–604 | — | — | ⬜ | *not described yet* |
| 23 | [`boxes_lastPathColumns_le_natB_mul`](23-boxes_lastPathColumns_le_natB_mul.md) | lemma | 607–620 | — | — | ⬜ | *not described yet* |
| 24 | [`lastPathLevel`](24-lastPathLevel.md) | def | 623–634 | — | — | ⬜ | *not described yet* |
| 25 | [`lastPathLevel_le_principalLevel`](25-lastPathLevel_le_principalLevel.md) | theorem | 637–653 | — | — | ⬜ | *not described yet* |
| 26 | [`gridChar_hasWeight_lastPathDetExp`](26-gridChar_hasWeight_lastPathDetExp.md) | lemma | 656–663 | — | — | ⬜ | *not described yet* |
| 27 | [Short definitions: `lastPathKernel`, `lastPathBlockPoint`, `FixedByOuterLevels`, `lastPathEdgeDatum`, `lastPathChain`](27-lastPathKernel-and-4-more.md) | definitions | 666–707 | — | — | ⬜ | *not described yet* |
| 28 | [`lastPathPeriod`](28-lastPathPeriod.md) | def | 710–721 | — | — | ⬜ | *not described yet* |
| 29 | [`edges_last`](29-edges_last.md) | lemma | 724–749 | — | — | ⬜ | *not described yet* |
| 30 | [`edgeCharProd_last`](30-edgeCharProd_last.md) | lemma | 752–759 | — | — | ⬜ | *not described yet* |
| 31 | [`lastPathKernel_omega_lastPathEdgeDatum`](31-lastPathKernel_omega_lastPathEdgeDatum.md) | lemma | 762–785 | — | — | ⬜ | *not described yet* |
| 32 | [`IsPathDatum.sum_lastPathPairing_omega_invariant`](32-IsPathDatum.sum_lastPathPairing_omega_invariant.md) | lemma | 788–841 | — | — | ⬜ | *not described yet* |
| 33 | [`lastPathPairing_lastPathChain_mem_smoothInvariants`](33-lastPathPairing_lastPathChain_mem_smoothInvariants.md) | lemma | 844–892 | — | — | ⬜ | *not described yet* |
| 34 | [`IsPathDatum.sum_lastPathPairing_mul_level`](34-IsPathDatum.sum_lastPathPairing_mul_level.md) | lemma | 895–938 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_lastPathPeriod_mem_smul_norm_le`](35-exists_lastPathPeriod_mem_smul_norm_le.md) | theorem | 941–1059 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_gridPathMap_eq_ofAlgForm_smul_lastPathChain`](36-exists_gridPathMap_eq_ofAlgForm_smul_lastPathChain.md) | theorem | 1062–1155 | — | — | ⬜ | *not described yet* |
| 37 | [`isProportional_lastPathPeriod`](37-isProportional_lastPathPeriod.md) | theorem | 1158–1220 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/AuxiliaryForms/GridFirstColumns.lean`](../GridFirstColumns.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/RegularParameters.lean`](../RegularParameters.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/SpanningForms.lean`](../SpanningForms.lean/README.md)
<!-- /frag:index -->
