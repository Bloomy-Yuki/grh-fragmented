<!-- frag:readme file src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean -->
# `src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1244 · **Fragments:** 64 · **Reviewed:** 0/64 · **Source:** [FloorMeasures.lean](../../../../../../src/Lib/DiscreteSeries/Bruhat/FloorMeasures.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.New.Floors.TraceOne.heisenbergElem`](02-_root_.New.Floors.TraceOne.heisenbergElem.md) | def | 68–89 | — | — | ⬜ | *not described yet* |
| 3 | [`heisenbergElem_mulVec`](03-heisenbergElem_mulVec.md) | lemma | 92–110 | — | — | ⬜ | *not described yet* |
| 4 | [`heisenbergElem_mem_floorUnipotent`](04-heisenbergElem_mem_floorUnipotent.md) | lemma | 113–128 | — | — | ⬜ | *not described yet* |
| 5 | [`mul_heisenbergElem`](05-mul_heisenbergElem.md) | lemma | 131–155 | — | — | ⬜ | *not described yet* |
| 6 | [`heisenbergElem_mul`](06-heisenbergElem_mul.md) | lemma | 158–186 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_heisenbergElem_mulVec_eq`](07-exists_heisenbergElem_mulVec_eq.md) | lemma | 189–212 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_col_eq_heisenbergElem`](08-exists_col_eq_heisenbergElem.md) | lemma | 215–233 | — | — | ⬜ | *not described yet* |
| 9 | [`inv_mul_mem_floorGroup_succ`](09-inv_mul_mem_floorGroup_succ.md) | lemma | 236–250 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_heisenbergElem_mem_floorGroup`](10-exists_heisenbergElem_mem_floorGroup.md) | lemma | 253–271 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_floorGroup_mul_floorUnipotent`](11-exists_floorGroup_mul_floorUnipotent.md) | lemma | 274–283 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_floorGroup_mul_unipotentBelow`](12-exists_floorGroup_mul_unipotentBelow.md) | lemma | 286–299 | — | — | ⬜ | *not described yet* |
| 13 | [`_root_.New.mem_besselS`](13-_root_.New.mem_besselS.md) | lemma | 302–317 | — | — | ⬜ | *not described yet* |
| 14 | [`besselS_le_normalizer_besselU0`](14-besselS_le_normalizer_besselU0.md) | lemma | 320–334 | — | — | ⬜ | *not described yet* |
| 15 | [`unipotentBelow_induction`](15-unipotentBelow_induction.md) | lemma | 337–357 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_eq_heisenbergElem_of_mem`](16-exists_eq_heisenbergElem_of_mem.md) | lemma | 360–378 | — | — | ⬜ | *not described yet* |
| 17 | [`bijOn_mulVec_eStar`](17-bijOn_mulVec_eStar.md) | lemma | 381–418 | — | — | ⬜ | *not described yet* |
| 18 | [`prod_ofFn_mem_unipotentBelow`](18-prod_ofFn_mem_unipotentBelow.md) | lemma | 421–430 | — | — | ⬜ | *not described yet* |
| 19 | [`existsUnique_prod_of_mem_unipotentBelow`](19-existsUnique_prod_of_mem_unipotentBelow.md) | lemma | 433–478 | — | — | ⬜ | *not described yet* |
| 20 | [`existsUnique_prod_of_mem_besselU`](20-existsUnique_prod_of_mem_besselU.md) | lemma | 481–485 | — | — | ⬜ | *not described yet* |
| 21 | [`heisenbergElem_inv`](21-heisenbergElem_inv.md) | lemma | 488–502 | — | — | ⬜ | *not described yet* |
| 22 | [`frameMatrix_heisenbergElem`](22-frameMatrix_heisenbergElem.md) | lemma | 505–521 | — | — | ⬜ | *not described yet* |
| 23 | [`simpleRootSum_conj_heisenbergElem`](23-simpleRootSum_conj_heisenbergElem.md) | lemma | 524–542 | — | — | ⬜ | *not described yet* |
| 24 | [`FloorGroups.floorVolume`](24-FloorGroups.floorVolume.md) | abbrev | 545–555 | — | — | ⬜ | *not described yet* |
| 25 | [`HyperbolicBasis`](25-HyperbolicBasis.md) | structure | 558–573 | — | — | ⬜ | *not described yet* |
| 26 | [`Place.weylLaw`](26-Place.weylLaw.md) | abbrev | 576–582 | — | — | ⬜ | *not described yet* |
| 27 | [`measurePreserving_inclMatrix`](27-measurePreserving_inclMatrix.md) | lemma | 585–592 | — | — | ⬜ | *not described yet* |
| 28 | [`gram_inclMatrix`](28-gram_inclMatrix.md) | lemma | 595–600 | — | — | ⬜ | *not described yet* |
| 29 | [`map_inclMatrix_eq_floorVolume`](29-map_inclMatrix_eq_floorVolume.md) | lemma | 603–616 | — | — | ⬜ | *not described yet* |
| 30 | [`map_inclMatrix_middle_eq_floorVolume`](30-map_inclMatrix_middle_eq_floorVolume.md) | lemma | 619–623 | — | — | ⬜ | *not described yet* |
| 31 | [Short definitions: `FloorPairs`, `HyperbolicBasis.middleVector`](31-FloorPairs-and-1-more.md) | definitions | 626–636 | — | — | ⬜ | *not described yet* |
| 32 | [`HyperbolicBasis.floorBasis`](32-HyperbolicBasis.floorBasis.md) | def | 639–654 | — | — | ⬜ | *not described yet* |
| 33 | [`HyperbolicBasis.col_floorBasis`](33-HyperbolicBasis.col_floorBasis.md) | lemma | 657–674 | — | — | ⬜ | *not described yet* |
| 34 | [`HyperbolicBasis.gram_floorBasis`](34-HyperbolicBasis.gram_floorBasis.md) | lemma | 677–689 | — | — | ⬜ | *not described yet* |
| 35 | [`HyperbolicBasis.measurePreserving_mulVec`](35-HyperbolicBasis.measurePreserving_mulVec.md) | lemma | 692–713 | — | — | ⬜ | *not described yet* |
| 36 | [`HyperbolicBasis.map_floorBasis_volume`](36-HyperbolicBasis.map_floorBasis_volume.md) | lemma | 716–738 | — | — | ⬜ | *not described yet* |
| 37 | [`Place.heisenbergMeasure`](37-Place.heisenbergMeasure.md) | def | 741–749 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `measurableSet_floorGroup`, `heisenbergMeasure_eq_dirac_one`, `continuous_orbitPoint`](38-measurableSet_floorGroup-and-2-more.md) | theorems | 752–765 | — | — | ⬜ | *not described yet* |
| 39 | [`instance : SFinite (heisenbergMeasure l : Measure T.G)`](39-instance-SFinite-heisenbergMeasure-l-Measure-T.G.md) | instance | 768–770 | — | — | ⬜ | *not described yet* |
| 40 | [Short theorems: `isClosedEmbedding_unitary_coe`, `measurable_unitary_of_coe`](40-isClosedEmbedding_unitary_coe-and-1-more.md) | theorems | 773–783 | — | — | ⬜ | *not described yet* |
| 41 | [`continuous_weylElem`](41-continuous_weylElem.md) | lemma | 786–794 | — | — | ⬜ | *not described yet* |
| 42 | [`measurable_floorWeyl`](42-measurable_floorWeyl.md) | lemma | 797–809 | — | — | ⬜ | *not described yet* |
| 43 | [`continuous_heisenbergElem`](43-continuous_heisenbergElem.md) | lemma | 812–818 | — | — | ⬜ | *not described yet* |
| 44 | [`measurePreserving_floor_block_mulVec`](44-measurePreserving_floor_block_mulVec.md) | lemma | 821–840 | — | — | ⬜ | *not described yet* |
| 45 | [`ae_mem_floorUnipotent`](45-ae_mem_floorUnipotent.md) | lemma | 843–850 | — | — | ⬜ | *not described yet* |
| 46 | [`heisenbergMeasure_mconv_dirac`](46-heisenbergMeasure_mconv_dirac.md) | lemma | 853–883 | — | — | ⬜ | *not described yet* |
| 47 | [`dirac_mconv_heisenbergMeasure_comm`](47-dirac_mconv_heisenbergMeasure_comm.md) | lemma | 886–902 | — | — | ⬜ | *not described yet* |
| 48 | [Short definitions: `descConv`, `ascConv`, `instance (a i : ℕ) : SFinite (descConv σ a i)`, `instance : SFinite (ascConv σ j)`](48-descConv-and-3-more.md) | definitions | 905–924 | — | — | ⬜ | *not described yet* |
| 49 | [Short theorems: `lintegral_mconv_dirac`, `lintegral_dirac_mconv`, `lintegral_eq_of_dirac_mconv_eq`, `lintegral_mconv_symm`, `mconv_apply_eq_lintegral`](49-lintegral_mconv_dirac-and-4-more.md) | theorems | 927–956 | — | — | ⬜ | *not described yet* |
| 50 | [`ae_mem_mconv`](50-ae_mem_mconv.md) | lemma | 959–965 | — | — | ⬜ | *not described yet* |
| 51 | [`mconv_comm_of_ae`](51-mconv_comm_of_ae.md) | lemma | 968–976 | — | — | ⬜ | *not described yet* |
| 52 | [`descConv_add`](52-descConv_add.md) | lemma | 979–986 | — | — | ⬜ | *not described yet* |
| 53 | [`descConv_succ`](53-descConv_succ.md) | lemma | 989–991 | — | — | ⬜ | *not described yet* |
| 54 | [`exists_ne_zero_of_ae`](54-exists_ne_zero_of_ae.md) | lemma | 994–1000 | — | — | ⬜ | *not described yet* |
| 55 | [`HyperbolicBasis.floorQuadricMeasure`](55-HyperbolicBasis.floorQuadricMeasure.md) | abbrev | 1003–1009 | — | — | ⬜ | *not described yet* |
| 56 | [`HyperbolicBasis.isDisintegration_floorVolume`](56-HyperbolicBasis.isDisintegration_floorVolume.md) | lemma | 1012–1033 | — | — | ⬜ | *not described yet* |
| 57 | [`exists_factor_orbitPoint`](57-exists_factor_orbitPoint.md) | lemma | 1036–1063 | — | — | ⬜ | *not described yet* |
| 58 | [`ae_descConv_mem`](58-ae_descConv_mem.md) | lemma | 1066–1072 | — | — | ⬜ | *not described yet* |
| 59 | [`ascConv_heisenbergMeasure_dirac_comm`](59-ascConv_heisenbergMeasure_dirac_comm.md) | lemma | 1075–1091 | — | — | ⬜ | *not described yet* |
| 60 | [`ascConv_heisenbergMeasure_succ`](60-ascConv_heisenbergMeasure_succ.md) | lemma | 1094–1099 | — | — | ⬜ | *not described yet* |
| 61 | [`ascConv_heisenbergMeasure_invariant`](61-ascConv_heisenbergMeasure_invariant.md) | lemma | 1102–1128 | — | — | ⬜ | *not described yet* |
| 62 | [`ae_ascConv_mem_unipotentBelow`](62-ae_ascConv_mem_unipotentBelow.md) | lemma | 1131–1138 | — | — | ⬜ | *not described yet* |
| 63 | [`Place.lintegral_damped_fourier_le`](63-Place.lintegral_damped_fourier_le.md) | lemma | 1141–1201 | — | — | ⬜ | *not described yet* |
| 64 | [`Place.plancherel_inequality`](64-Place.plancherel_inequality.md) | lemma | 1203–1244 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean`](../FloorGroups.lean/README.md) · [`src/Lib/General/Measure/IntegralOperators.lean`](../../../General/Measure/IntegralOperators.lean/README.md) · [`src/Lib/General/Measure/QuadricDisintegration.lean`](../../../General/Measure/QuadricDisintegration.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Bessel/Basic.lean`](../../Bessel/Basic.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/BigCell.lean`](../BigCell.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/FourierKernels.lean`](../FourierKernels.lean/README.md) · [`src/Lib/SiegelWeil/OneVector/FinitePlaceDensity.lean`](../../../SiegelWeil/OneVector/FinitePlaceDensity.lean/README.md) · [`src/New/Spanning/Frames/Levels.lean`](../../../../New/Spanning/Frames/Levels.lean/README.md)
<!-- /frag:index -->
