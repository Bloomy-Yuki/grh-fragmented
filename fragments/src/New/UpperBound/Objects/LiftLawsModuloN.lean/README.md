<!-- frag:readme file src/New/UpperBound/Objects/LiftLawsModuloN.lean -->
# `src/New/UpperBound/Objects/LiftLawsModuloN.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1025 · **Fragments:** 55 · **Reviewed:** 0/55 · **Source:** [LiftLawsModuloN.lean](../../../../../../src/New/UpperBound/Objects/LiftLawsModuloN.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`IsSplitLevel`](02-IsSplitLevel.md) | class | 51–61 | — | — | ⬜ | *not described yet* |
| 3 | [`residueOverN`](03-residueOverN.md) | def | 64–67 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `residueOverN_apply`, `idem_mul_residueOverN`](04-residueOverN_apply-and-1-more.md) | theorems | 70–80 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `diagN`, `residueEquiv`, `reduction`](05-diagN-and-2-more.md) | definitions | 83–106 | — | — | ⬜ | *not described yet* |
| 6 | [`reduction_eq_iff`](06-reduction_eq_iff.md) | lemma | 109–128 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : IsLocalHom Λ.reduction`](07-instance-IsLocalHom-.reduction.md) | instance | 131–131 | — | — | ⬜ | *not described yet* |
| 8 | [`reduction_surjective`](08-reduction_surjective.md) | lemma | 134–138 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `inclGL`, `reductionGL`, `liftGL`](09-inclGL-and-2-more.md) | definitions | 141–152 | — | — | ⬜ | *not described yet* |
| 10 | [`reductionGL_liftGL`](10-reductionGL_liftGL.md) | lemma | 155–157 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `diagNInv`, `psiN`, `lastBasisVector`](11-diagNInv-and-2-more.md) | definitions | 160–170 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_GL_last_col_and_row`](12-exists_GL_last_col_and_row.md) | lemma | 173–188 | — | — | ⬜ | *not described yet* |
| 13 | [`lastRowColGL`](13-lastRowColGL.md) | def | 191–194 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `lastRowColGL_col_and_row`, `lastRowColGL_smul_lastBasisVector`, `lastBasisVector_vecMul_lastRowColGL`](14-lastRowColGL_col_and_row-and-2-more.md) | theorems | 197–220 | — | — | ⬜ | *not described yet* |
| 15 | [`upOperator`](15-upOperator.md) | def | 223–229 | — | — | ⬜ | *not described yet* |
| 16 | [`mirabolic`](16-mirabolic.md) | def | 232–236 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_mirabolic`](17-mem_mirabolic.md) | lemma | 239–245 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `ramified`, `liftFn`](18-ramified-and-1-more.md) | definitions | 248–261 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `liftFn_comp_mul`, `liftFn_inclGL`](19-liftFn_comp_mul-and-1-more.md) | theorems | 264–280 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `lastRowDatum`, `lastColDatum`, `charDatum`, `directDatum`, `mirrorDatum`, `gluedDatum`](20-lastRowDatum-and-5-more.md) | definitions | 283–316 | — | — | ⬜ | *not described yet* |
| 21 | [`gluedDatum_eq_sum`](21-gluedDatum_eq_sum.md) | lemma | 319–327 | — | — | ⬜ | *not described yet* |
| 22 | [`primitiveVectors`](22-primitiveVectors.md) | abbrev | 330–333 | — | — | ⬜ | *not described yet* |
| 23 | [`LiftLaw`](23-LiftLaw.md) | structure | 336–350 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `reduction_eq_zero_iff`, `reduction_eq_one_iff`](24-reduction_eq_zero_iff-and-1-more.md) | theorems | 353–370 | — | — | ⬜ | *not described yet* |
| 25 | [`reduction_comp_eq_lastBasisVector_iff`](25-reduction_comp_eq_lastBasisVector_iff.md) | lemma | 373–381 | — | — | ⬜ | *not described yet* |
| 26 | [`liftFn_indicator_apply`](26-liftFn_indicator_apply.md) | lemma | 384–398 | — | — | ⬜ | *not described yet* |
| 27 | [`lastRowDatum_apply`](27-lastRowDatum_apply.md) | lemma | 401–410 | — | — | ⬜ | *not described yet* |
| 28 | [`directDatum_apply`](28-directDatum_apply.md) | lemma | 413–422 | — | — | ⬜ | *not described yet* |
| 29 | [`lastRowDatum_conj_diagNInv`](29-lastRowDatum_conj_diagNInv.md) | lemma | 425–452 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_inclGL_eq`](30-exists_inclGL_eq.md) | lemma | 455–468 | — | — | ⬜ | *not described yet* |
| 31 | [`directDatum_ne_zero_of_mem_mirabolic`](31-directDatum_ne_zero_of_mem_mirabolic.md) | lemma | 471–480 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_inclGL_eq_conj_diagNInv`](32-exists_inclGL_eq_conj_diagNInv.md) | lemma | 483–501 | — | — | ⬜ | *not described yet* |
| 33 | [`directDatum_mul_mul_of_mem_mirabolic`](33-directDatum_mul_mul_of_mem_mirabolic.md) | lemma | 504–532 | — | — | ⬜ | *not described yet* |
| 34 | [`mirrorDatum_mul_mul_of_mem_mirabolic`](34-mirrorDatum_mul_mul_of_mem_mirabolic.md) | lemma | 535–563 | — | — | ⬜ | *not described yet* |
| 35 | [`mirabolic_fix_upOperator`](35-mirabolic_fix_upOperator.md) | lemma | 566–600 | — | — | ⬜ | *not described yet* |
| 36 | [Short theorems: `commute_upOperator`, `scalar_commute_upOperator`](36-commute_upOperator-and-1-more.md) | theorems | 603–613 | — | — | ⬜ | *not described yet* |
| 37 | [`map_mem_ramified`](37-map_mem_ramified.md) | lemma | 616–625 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `upOperator_mem_ramified`, `upOperator_pow_mem_ramified`](38-upOperator_mem_ramified-and-1-more.md) | theorems | 628–638 | — | — | ⬜ | *not described yet* |
| 39 | [`liftFn_comp_eq_sum_smul`](39-liftFn_comp_eq_sum_smul.md) | lemma | 641–653 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_GL_smul_lastBasisVector`](40-exists_GL_smul_lastBasisVector.md) | lemma | 656–667 | — | — | ⬜ | *not described yet* |
| 41 | [`mem_ramified`](41-mem_ramified.md) | lemma | 670–684 | — | — | ⬜ | *not described yet* |
| 42 | [`apply_liftFn_eq_zero_of_smul_invariant`](42-apply_liftFn_eq_zero_of_smul_invariant.md) | lemma | 687–701 | — | — | ⬜ | *not described yet* |
| 43 | [`apply_liftFn_indicator_eq_zero`](43-apply_liftFn_indicator_eq_zero.md) | lemma | 704–721 | — | — | ⬜ | *not described yet* |
| 44 | [`inclGL_lastColDatum`](44-inclGL_lastColDatum.md) | lemma | 724–742 | — | — | ⬜ | *not described yet* |
| 45 | [`charDatum_inclGL`](45-charDatum_inclGL.md) | lemma | 745–758 | — | — | ⬜ | *not described yet* |
| 46 | [`mirrorDatum_eq_unitCorner`](46-mirrorDatum_eq_unitCorner.md) | lemma | 761–782 | — | — | ⬜ | *not described yet* |
| 47 | [`mirror_eq_upOperator_direct`](47-mirror_eq_upOperator_direct.md) | lemma | 785–805 | — | — | ⬜ | *not described yet* |
| 48 | [`mirror_eq_direct_upOperator`](48-mirror_eq_direct_upOperator.md) | lemma | 808–838 | — | — | ⬜ | *not described yet* |
| 49 | [`upOperator_direct`](49-upOperator_direct.md) | lemma | 841–848 | — | — | ⬜ | *not described yet* |
| 50 | [`sum_charDatum_lastColDatum`](50-sum_charDatum_lastColDatum.md) | lemma | 851–879 | — | — | ⬜ | *not described yet* |
| 51 | [`glued_eq_direct_direct_upOperator`](51-glued_eq_direct_direct_upOperator.md) | lemma | 882–915 | — | — | ⬜ | *not described yet* |
| 52 | [`compUpTo_direct_mem_ramified`](52-compUpTo_direct_mem_ramified.md) | lemma | 918–940 | — | — | ⬜ | *not described yet* |
| 53 | [`upOperator_compUpTo_direct`](53-upOperator_compUpTo_direct.md) | lemma | 943–956 | — | — | ⬜ | *not described yet* |
| 54 | [`gluedLift`](54-gluedLift.md) | abbrev | 959–969 | — | — | ⬜ | *not described yet* |
| 55 | [`compUpTo_gluedLift_eq_smul`](55-compUpTo_gluedLift_eq_smul.md) | lemma | 972–1025 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`](../../../../Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean/README.md) · [`src/Lib/General/LinearAlgebra/TensorChains.lean`](../../../../Lib/General/LinearAlgebra/TensorChains.lean/README.md)

**Used by files:** [`src/New/UpperBound/Objects/LiftChains.lean`](../LiftChains.lean/README.md)
<!-- /frag:index -->
