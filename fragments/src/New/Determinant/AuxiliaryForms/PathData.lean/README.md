<!-- frag:readme file src/New/Determinant/AuxiliaryForms/PathData.lean -->
# `src/New/Determinant/AuxiliaryForms/PathData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 917 · **Fragments:** 48 · **Reviewed:** 0/48 · **Source:** [PathData.lean](../../../../../../src/New/Determinant/AuxiliaryForms/PathData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instNeZeroNatB`, `gridLevelGen`, `gridModulus`](02-instNeZeroNatB-and-2-more.md) | definitions | 61–72 | — | — | ⬜ | *not described yet* |
| 3 | [`gridModulus_one_ideal`](03-gridModulus_one_ideal.md) | lemma | 75–78 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `triangleTwist`, `triangleExponent`, `instNeZeroTriangleExponent`, `triangleModulus`](04-triangleTwist-and-3-more.md) | definitions | 81–105 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `triangleModulus_false`, `triangleModulus_true`](05-triangleModulus_false-and-1-more.md) | theorems | 108–111 | — | — | ⬜ | *not described yet* |
| 6 | [`gridModulus_ideal_le_triangleModulus_ideal`](06-gridModulus_ideal_le_triangleModulus_ideal.md) | lemma | 114–132 | — | — | ⬜ | *not described yet* |
| 7 | [`reduceToTriangle`](07-reduceToTriangle.md) | abbrev | 135–140 | — | — | ⬜ | *not described yet* |
| 8 | [`piM_dvd_gridLevelGen`](08-piM_dvd_gridLevelGen.md) | lemma | 143–145 | — | — | ⬜ | *not described yet* |
| 9 | [`gridSpace`](09-gridSpace.md) | def | 148–175 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `gridKernel`, `GridForm`, `gridChar`](10-gridKernel-and-2-more.md) | definitions | 178–196 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `gridChar_true`, `gridChar_false`](11-gridChar_true-and-1-more.md) | theorems | 199–208 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `gridTamePart`, `triangleGLCard`, `GridNode`, `NodeIndex`](12-gridTamePart-and-3-more.md) | definitions | 211–228 | — | — | ⬜ | *not described yet* |
| 13 | [`nodeLevel`](13-nodeLevel.md) | def | 231–239 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `levelIndex`, `gridLevelForms`](14-levelIndex-and-1-more.md) | definitions | 242–252 | — | — | ⬜ | *not described yet* |
| 15 | [`isConjKernelPair_gridKernel`](15-isConjKernelPair_gridKernel.md) | lemma | 255–264 | — | — | ⬜ | *not described yet* |
| 16 | [`gridChar_hasWeight`](16-gridChar_hasWeight.md) | instance | 267–273 | — | — | ⬜ | *not described yet* |
| 17 | [`isEdgeFamily_grid_succ_left`](17-isEdgeFamily_grid_succ_left.md) | lemma | 276–287 | — | — | ⬜ | *not described yet* |
| 18 | [`isEdgeFamily_grid_succ_right`](18-isEdgeFamily_grid_succ_right.md) | lemma | 290–299 | — | — | ⬜ | *not described yet* |
| 19 | [`gridSpace_diag`](19-gridSpace_diag.md) | lemma | 302–312 | — | — | ⬜ | *not described yet* |
| 20 | [`gridSpace_subdiag`](20-gridSpace_subdiag.md) | lemma | 315–337 | — | — | ⬜ | *not described yet* |
| 21 | [`pointTransposedLift`](21-pointTransposedLift.md) | def | 340–350 | — | — | ⬜ | *not described yet* |
| 22 | [`transposedChain`](22-transposedChain.md) | def | 353–363 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `transposedChain_of_lt`, `transposedChain_self`](23-transposedChain_of_lt-and-1-more.md) | theorems | 366–372 | — | — | ⬜ | *not described yet* |
| 24 | [Short definitions: `transposedMove`, `liftMove`](24-transposedMove-and-1-more.md) | definitions | 375–398 | — | — | ⬜ | *not described yet* |
| 25 | [`gridChar_det`](25-gridChar_det.md) | lemma | 401–420 | — | — | ⬜ | *not described yet* |
| 26 | [`levelIndex_eq_card_GL_untwisted`](26-levelIndex_eq_card_GL_untwisted.md) | lemma | 423–448 | — | — | ⬜ | *not described yet* |
| 27 | [`IsSumOfRootsOfUnity`](27-IsSumOfRootsOfUnity.md) | def | 451–465 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `zero`, `of_isOfFinOrder`, `mono`, `mul_left`](28-zero-and-3-more.md) | theorems | 468–488 | — | — | ⬜ | *not described yet* |
| 29 | [`sum`](29-sum.md) | lemma | 491–502 | — | — | ⬜ | *not described yet* |
| 30 | [`mul_mem_nsmul`](30-mul_mem_nsmul.md) | lemma | 505–521 | — | — | ⬜ | *not described yet* |
| 31 | [Short definitions: `EdgeTuple`, `NodeFamily`, `IsVerticalEdge`, `edgeChar`, `tuplesOn`, `edgeMatrixCountBound`, `vectorCountBound`, `IsAdmissibleFamily`, `tupleAction`, `edgeCharProd`](31-EdgeTuple-and-9-more.md) | definitions | 524–591 | — | — | ⬜ | *not described yet* |
| 32 | [`IsPathDatum`](32-IsPathDatum.md) | structure | 594–608 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `IsPathDatum.mono`, `edgeCharProd_mul`, `isOfFinOrder_edgeCharProd`, `tupleAction_mul`, `tupleAction_one`, `mem_tuplesOn`, `tuplesOn_empty`](33-IsPathDatum.mono-and-6-more.md) | theorems | 611–652 | — | — | ⬜ | *not described yet* |
| 34 | [`sum_tuplesOn_insert`](34-sum_tuplesOn_insert.md) | lemma | 655–676 | — | — | ⬜ | *not described yet* |
| 35 | [`sum_tuplesOn_tupleAction`](35-sum_tuplesOn_tupleAction.md) | lemma | 679–689 | — | — | ⬜ | *not described yet* |
| 36 | [`IsPathDatum.sum_tupleAction`](36-IsPathDatum.sum_tupleAction.md) | lemma | 692–699 | — | — | ⬜ | *not described yet* |
| 37 | [`card_matrix_le_edgeMatrixCountBound`](37-card_matrix_le_edgeMatrixCountBound.md) | lemma | 702–713 | — | — | ⬜ | *not described yet* |
| 38 | [`card_tuplesOn_le`](38-card_tuplesOn_le.md) | lemma | 716–728 | — | — | ⬜ | *not described yet* |
| 39 | [Short definitions: `columnEdge`, `rowEdge`, `edges`, `formMap`](39-columnEdge-and-3-more.md) | definitions | 731–766 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `edges_append`, `formMap_append`](40-edges_append-and-1-more.md) | theorems | 769–781 | — | — | ⬜ | *not described yet* |
| 41 | [`formMap_congr`](41-formMap_congr.md) | lemma | 784–792 | — | — | ⬜ | *not described yet* |
| 42 | [`eq_and_le_of_mem_edges`](42-eq_and_le_of_mem_edges.md) | lemma | 795–821 | — | — | ⬜ | *not described yet* |
| 43 | [`card_edges_le`](43-card_edges_le.md) | lemma | 824–837 | — | — | ⬜ | *not described yet* |
| 44 | [`TwoGridPath.edges`](44-TwoGridPath.edges.md) | def | 840–843 | — | — | ⬜ | *not described yet* |
| 45 | [`card_tuplesOn_edges_le`](45-card_tuplesOn_edges_le.md) | lemma | 846–868 | — | — | ⬜ | *not described yet* |
| 46 | [`diagonalPeriodForm`](46-diagonalPeriodForm.md) | def | 871–887 | — | — | ⬜ | *not described yet* |
| 47 | [Short definitions: `PeriodTriple`, `gridPeriod`](47-PeriodTriple-and-1-more.md) | definitions | 890–903 | — | — | ⬜ | *not described yet* |
| 48 | [`IsProportional`](48-IsProportional.md) | def | 906–917 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/DualPair/Flip.lean`](../../../../Lib/Weil/DualPair/Flip.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/GridPaths.lean`](../GridPaths.lean/README.md) · [`src/New/Determinant/Chain/SquareLaw.lean`](../../Chain/SquareLaw.lean/README.md) · [`src/New/Determinant/Twist/FitTwists.lean`](../../Twist/FitTwists.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ExchangeData.lean`](../../../OneLift/ComparisonOperator/ExchangeData.lean/README.md)

**Used by files:** [`src/New/Determinant/AuxiliaryForms/DeepLevelVanishing.lean`](../DeepLevelVanishing.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/GridFirstColumns.lean`](../GridFirstColumns.lean/README.md) · [`src/New/Determinant/AuxiliaryForms/Turns.lean`](../Turns.lean/README.md) · [`src/New/Determinant/Chain/TriangleLifts.lean`](../../Chain/TriangleLifts.lean/README.md)
<!-- /frag:index -->
