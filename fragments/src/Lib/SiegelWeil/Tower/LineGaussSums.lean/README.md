<!-- frag:readme file src/Lib/SiegelWeil/Tower/LineGaussSums.lean -->
# `src/Lib/SiegelWeil/Tower/LineGaussSums.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 708 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [LineGaussSums.lean](../../../../../../src/Lib/SiegelWeil/Tower/LineGaussSums.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `stdColDatum`, `stdRowDatum`](02-stdColDatum-and-1-more.md) | definitions | 73–83 | — | — | ⬜ | *not described yet* |
| 3 | [`isPrimitiveMatrix_iff_int_and_unit_det`](03-isPrimitiveMatrix_iff_int_and_unit_det.md) | lemma | 86–95 | — | — | ⬜ | *not described yet* |
| 4 | [`_root_.Membership.mem.transpose_mem_schwartzBruhat`](04-_root_.Membership.mem.transpose_mem_schwartzBruhat.md) | lemma | 98–105 | — | — | ⬜ | *not described yet* |
| 5 | [`schwartzBruhat.mem_of_support_isPrimitiveMatrix`](05-schwartzBruhat.mem_of_support_isPrimitiveMatrix.md) | lemma | 108–116 | — | — | ⬜ | *not described yet* |
| 6 | [`invOnUnits_eq_mul_of_unit`](06-invOnUnits_eq_mul_of_unit.md) | lemma | 119–135 | — | — | ⬜ | *not described yet* |
| 7 | [`isIntMatrix_of_stdColDatum_ne_zero`](07-isIntMatrix_of_stdColDatum_ne_zero.md) | lemma | 138–146 | — | — | ⬜ | *not described yet* |
| 8 | [`isPrimitiveMatrix_of_stdColDatum_ne_zero`](08-isPrimitiveMatrix_of_stdColDatum_ne_zero.md) | lemma | 149–156 | — | — | ⬜ | *not described yet* |
| 9 | [`areMatched_stdRowDatum_stdColDatum`](09-areMatched_stdRowDatum_stdColDatum.md) | lemma | 159–190 | — | — | ⬜ | *not described yet* |
| 10 | [`stdColDatum_mem_schwartzBruhat`](10-stdColDatum_mem_schwartzBruhat.md) | lemma | 193–210 | — | — | ⬜ | *not described yet* |
| 11 | [`stdRowDatum_mem`](11-stdRowDatum_mem.md) | lemma | 213–231 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Exchange.map_shear_stdColDatum_eq`](12-New.Exchange.map_shear_stdColDatum_eq.md) | lemma | 234–300 | — | — | ⬜ | *not described yet* |
| 13 | [`frameMatrix`](13-frameMatrix.md) | def | 303–325 | — | — | ⬜ | *not described yet* |
| 14 | [`isPrimitiveMatrix_frameMatrix`](14-isPrimitiveMatrix_frameMatrix.md) | lemma | 328–349 | — | — | ⬜ | *not described yet* |
| 15 | [`stdColDatum_one_mul_mul`](15-stdColDatum_one_mul_mul.md) | lemma | 352–370 | — | — | ⬜ | *not described yet* |
| 16 | [`triangularForm`](16-triangularForm.md) | def | 373–383 | — | — | ⬜ | *not described yet* |
| 17 | [`mul_stdColDatum_triangularForm`](17-mul_stdColDatum_triangularForm.md) | lemma | 386–411 | — | — | ⬜ | *not described yet* |
| 18 | [`ite_isIntegralUnit_eq_ite_invOnUnits_div`](18-ite_isIntegralUnit_eq_ite_invOnUnits_div.md) | lemma | 414–424 | — | — | ⬜ | *not described yet* |
| 19 | [`stdRowDatum_frameAt_lineTermSplitting`](19-stdRowDatum_frameAt_lineTermSplitting.md) | lemma | 427–459 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_lineTerm_localDatum`](20-exists_lineTerm_localDatum.md) | lemma | 462–536 | — | — | ⬜ | *not described yet* |
| 21 | [`components_of_mat_eq_one_add`](21-components_of_mat_eq_one_add.md) | lemma | 539–576 | — | — | ⬜ | *not described yet* |
| 22 | [`apply_shear`](22-apply_shear.md) | lemma | 579–611 | — | — | ⬜ | *not described yet* |
| 23 | [`centreCoeff_shear`](23-centreCoeff_shear.md) | lemma | 614–629 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_linear_centreCoeff`](24-exists_linear_centreCoeff.md) | lemma | 632–687 | — | — | ⬜ | *not described yet* |
| 25 | [`comp_mul_mem_ker`](25-comp_mul_mem_ker.md) | lemma | 690–708 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean`](../../SingularForms/UnimodularCoefficients.lean/README.md) · [`src/Lib/Weil/MixedModel/Slices.lean`](../../../Weil/MixedModel/Slices.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean`](../LargeSideConstantTerm.lean/README.md) · [`src/New/Determinant/Exchange/MatchingPartners.lean`](../../../../New/Determinant/Exchange/MatchingPartners.lean/README.md)
<!-- /frag:index -->
