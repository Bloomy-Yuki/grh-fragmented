<!-- frag:readme file src/Lib/Weil/Periods/Grading.lean -->
# `src/Lib/Weil/Periods/Grading.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1029 · **Fragments:** 56 · **Reviewed:** 0/56 · **Source:** [Grading.lean](../../../../../../src/Lib/Weil/Periods/Grading.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–78 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `gradedBlocks`, `gradedGram`, `Space.ratCoordMatrix`](02-gradedBlocks-and-2-more.md) | definitions | 81–98 | — | — | ⬜ | *not described yet* |
| 3 | [`Grading`](03-Grading.md) | structure | 101–115 | — | — | ⬜ | *not described yet* |
| 4 | [`gradeOf`](04-gradeOf.md) | def | 118–126 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `gradeOf_inl`, `gradeOf_inr`](05-gradeOf_inl-and-1-more.md) | theorems | 129–139 | — | — | ⬜ | *not described yet* |
| 6 | [`unipotent`](06-unipotent.md) | def | 142–145 | — | — | ⬜ | *not described yet* |
| 7 | [`inclX`](07-inclX.md) | def | 148–156 | — | — | ⬜ | *not described yet* |
| 8 | [`ratCoordMatrix_inclX`](08-ratCoordMatrix_inclX.md) | lemma | 159–163 | — | — | ⬜ | *not described yet* |
| 9 | [`besselGroup`](09-besselGroup.md) | def | 166–182 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_besselGroup`](10-mem_besselGroup.md) | lemma | 185–194 | — | — | ⬜ | *not described yet* |
| 11 | [`ratBessel`](11-ratBessel.md) | abbrev | 197–205 | — | — | ⬜ | *not described yet* |
| 12 | [`HasDegreeGe`](12-HasDegreeGe.md) | def | 208–227 | — | — | ⬜ | *not described yet* |
| 13 | [`HasDegreeGe.mul`](13-HasDegreeGe.mul.md) | lemma | 230–240 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `Space.isEmbedding_ratCoordMatrix`, `Space.mem_Gamma_iff_ratCoordMatrix`, `ratCoordMatrix_stdSpace`](14-Space.isEmbedding_ratCoordMatrix-and-2-more.md) | theorems | 243–262 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_unipotent`](15-mem_unipotent.md) | lemma | 265–278 | — | — | ⬜ | *not described yet* |
| 16 | [`hasDegreeGe_two_of_odd`](16-hasDegreeGe_two_of_odd.md) | lemma | 281–288 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_besselGroup_iff_sub_one`](17-mem_besselGroup_iff_sub_one.md) | lemma | 291–298 | — | — | ⬜ | *not described yet* |
| 18 | [`inclX_mem_besselGroup`](18-inclX_mem_besselGroup.md) | lemma | 301–306 | — | — | ⬜ | *not described yet* |
| 19 | [`unipotent_le_besselGroup`](19-unipotent_le_besselGroup.md) | lemma | 309–315 | — | — | ⬜ | *not described yet* |
| 20 | [`isClosed_besselGroup`](20-isClosed_besselGroup.md) | instance | 318–323 | — | — | ⬜ | *not described yet* |
| 21 | [`continuous_inclX`](21-continuous_inclX.md) | lemma | 326–330 | — | — | ⬜ | *not described yet* |
| 22 | [`inclX_mem_ratBessel`](22-inclX_mem_ratBessel.md) | lemma | 333–348 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `stringReversal`, `stringMap`, `AgreesWithStringMap`, `mapDegree`, `nonnegMaps`](23-stringReversal-and-4-more.md) | definitions | 351–402 | — | — | ⬜ | *not described yet* |
| 24 | [`shift`](24-shift.md) | def | 405–416 | — | — | ⬜ | *not described yet* |
| 25 | [`Space.formAdjoint`](25-Space.formAdjoint.md) | def | 419–439 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `Space.formAdjoint_formAdjoint`, `Space.formAdjoint_ratCoordMatrix_mul`, `gradeOf_stringReversal`, `map_gradedGram_mul_apply`, `vecMul_J_apply`](26-Space.formAdjoint_formAdjoint-and-4-more.md) | theorems | 442–481 | — | — | ⬜ | *not described yet* |
| 27 | [`J_inv_eq_gradedGram`](27-J_inv_eq_gradedGram.md) | lemma | 484–490 | — | — | ⬜ | *not described yet* |
| 28 | [`formAdjoint_apply`](28-formAdjoint_apply.md) | lemma | 493–503 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_besselGroup_iff`](29-mem_besselGroup_iff.md) | lemma | 506–538 | — | — | ⬜ | *not described yet* |
| 30 | [`hasDegreeGe_zero_of_mem_besselGroup`](30-hasDegreeGe_zero_of_mem_besselGroup.md) | lemma | 541–549 | — | — | ⬜ | *not described yet* |
| 31 | [`submatrix_inl_map_J`](31-submatrix_inl_map_J.md) | lemma | 552–558 | — | — | ⬜ | *not described yet* |
| 32 | [`submatrix_inl_ratCoordMatrix_unitary`](32-submatrix_inl_ratCoordMatrix_unitary.md) | lemma | 561–582 | — | — | ⬜ | *not described yet* |
| 33 | [`submatrix_inl_ratCoordMatrix_mul`](33-submatrix_inl_ratCoordMatrix_mul.md) | lemma | 585–603 | — | — | ⬜ | *not described yet* |
| 34 | [`besselProj`](34-besselProj.md) | def | 606–614 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `adeleMatrix_besselProj`, `continuous_besselProj`, `besselProj_inclX`](35-adeleMatrix_besselProj-and-2-more.md) | theorems | 617–633 | — | — | ⬜ | *not described yet* |
| 36 | [`mem_unipotent_iff_besselProj_eq_one`](36-mem_unipotent_iff_besselProj_eq_one.md) | lemma | 636–645 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `mul_inv_inclX_besselProj_mem_unipotent`, `besselProj_mem_Gamma`](37-mul_inv_inclX_besselProj_mem_unipotent-and-1-more.md) | theorems | 648–660 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_besselGroup_proj`](38-exists_besselGroup_proj.md) | lemma | 663–676 | — | — | ⬜ | *not described yet* |
| 39 | [`exists_unipotent_mul_inclX`](39-exists_unipotent_mul_inclX.md) | lemma | 679–688 | — | — | ⬜ | *not described yet* |
| 40 | [`ratCoordMatrixFin`](40-ratCoordMatrixFin.md) | def | 691–714 | — | — | ⬜ | *not described yet* |
| 41 | [Short theorems: `ratCoordMatrix_eq`, `ratCoordMatrixFin_snd`](41-ratCoordMatrix_eq-and-1-more.md) | theorems | 717–726 | — | — | ⬜ | *not described yet* |
| 42 | [`ratCoordMatrix_inr`](42-ratCoordMatrix_inr.md) | lemma | 729–738 | — | — | ⬜ | *not described yet* |
| 43 | [`gram_xFin`](43-gram_xFin.md) | lemma | 741–748 | — | — | ⬜ | *not described yet* |
| 44 | [Short definitions: `besselFin`, `inclXFin`](44-besselFin-and-1-more.md) | definitions | 751–760 | — | — | ⬜ | *not described yet* |
| 45 | [Short theorems: `ratCoordMatrixFin_inclXFin`, `inclX_inr`](45-ratCoordMatrixFin_inclXFin-and-1-more.md) | theorems | 763–776 | — | — | ⬜ | *not described yet* |
| 46 | [`snd_mem_besselFin`](46-snd_mem_besselFin.md) | lemma | 779–785 | — | — | ⬜ | *not described yet* |
| 47 | [`instance : IsClosed (Y.besselFin : Set (Gf E ι))`](47-instance-IsClosed-Y.besselFin-Set-Gf-E.md) | instance | 788–796 | — | — | ⬜ | *not described yet* |
| 48 | [Short definitions: `DiscreteSeries.SignFrame`, `DiscreteSeries.frameEquiv`, `HCParam.dsCoeffInFrame`](48-DiscreteSeries.SignFrame-and-2-more.md) | definitions | 799–834 | — | — | ⬜ | *not described yet* |
| 49 | [Short theorems: `continuous_dsCoeffInFrame`, `DiscreteSeries.measurePreserving_frameEquiv`, `DiscreteSeries.integral_comp_frameEquiv`](49-continuous_dsCoeffInFrame-and-2-more.md) | theorems | 837–853 | — | — | ⬜ | *not described yet* |
| 50 | [`isIdempotentKernel_dsCoeffInFrame`](50-isIdempotentKernel_dsCoeffInFrame.md) | theorem | 856–875 | — | — | ⬜ | *not described yet* |
| 51 | [`hasDegreeGe_neg_one_stringMap`](51-hasDegreeGe_neg_one_stringMap.md) | lemma | 878–893 | — | — | ⬜ | *not described yet* |
| 52 | [`hasDegreeGe_zero_mul_stringMap_mul_sub`](52-hasDegreeGe_zero_mul_stringMap_mul_sub.md) | lemma | 896–925 | — | — | ⬜ | *not described yet* |
| 53 | [`formAdjoint_stringMap`](53-formAdjoint_stringMap.md) | lemma | 928–952 | — | — | ⬜ | *not described yet* |
| 54 | [`formAdjoint_stringMap_mul_stringMap_eq_shift`](54-formAdjoint_stringMap_mul_stringMap_eq_shift.md) | lemma | 955–983 | — | — | ⬜ | *not described yet* |
| 55 | [`stringMap_mul_formAdjoint_stringMap_eq_shift`](55-stringMap_mul_formAdjoint_stringMap_eq_shift.md) | lemma | 986–1010 | — | — | ⬜ | *not described yet* |
| 56 | [`formAdjoint_stringMap_mul_stringMap`](56-formAdjoint_stringMap_mul_stringMap.md) | lemma | 1013–1029 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/RationalPoints.lean`](../../../Adelic/Unitary/RationalPoints.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/KernelFixes.lean`](../../../DiscreteSeries/Rigidity/KernelFixes.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/OrbitalUnfolding.lean`](../../../Adelic/TraceFormula/OrbitalUnfolding.lean/README.md) · [`src/Lib/Weil/DualPair/WeilAction.lean`](../../DualPair/WeilAction.lean/README.md) · [`src/Lib/Weil/Periods/Equivariant.lean`](../Equivariant.lean/README.md) · [`src/Lib/Weil/Periods/PointLattice.lean`](../PointLattice.lean/README.md) · [`src/New/Spanning/Bessel/Average.lean`](../../../../New/Spanning/Bessel/Average.lean/README.md)
<!-- /frag:index -->
