<!-- frag:readme file src/New/Spanning/Unfolding/PoincareSeries.lean -->
# `src/New/Spanning/Unfolding/PoincareSeries.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1113 · **Fragments:** 51 · **Reviewed:** 0/51 · **Source:** [PoincareSeries.lean](../../../../../../src/New/Spanning/Unfolding/PoincareSeries.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`Fits`](02-Fits.md) | structure | 67–89 | — | — | ⬜ | *not described yet* |
| 3 | [`stdPrincipalLevel`](03-stdPrincipalLevel.md) | def | 92–95 | — | — | ⬜ | *not described yet* |
| 4 | [`J_eq_ratGram`](04-J_eq_ratGram.md) | theorem | 98–121 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `ratEquiv`, `adelicEquiv`](05-ratEquiv-and-1-more.md) | definitions | 124–134 | — | — | ⬜ | *not described yet* |
| 6 | [`adelicEquiv_ratEquiv`](06-adelicEquiv_ratEquiv.md) | theorem | 137–146 | — | — | ⬜ | *not described yet* |
| 7 | [`gram_map_evalInf_point`](07-gram_map_evalInf_point.md) | theorem | 149–160 | — | — | ⬜ | *not described yet* |
| 8 | [`realHomeomorph`](08-realHomeomorph.md) | def | 163–176 | — | — | ⬜ | *not described yet* |
| 9 | [`realHomeomorph_mul`](09-realHomeomorph_mul.md) | theorem | 179–191 | — | — | ⬜ | *not described yet* |
| 10 | [`finiteEquiv`](10-finiteEquiv.md) | def | 194–199 | — | — | ⬜ | *not described yet* |
| 11 | [`finiteEquiv_eq_conj_adelicToFin`](11-finiteEquiv_eq_conj_adelicToFin.md) | theorem | 202–213 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_coe_finiteEquiv_eq_conj`](12-exists_coe_finiteEquiv_eq_conj.md) | theorem | 216–224 | — | — | ⬜ | *not described yet* |
| 13 | [`finiteEquiv_mem_latticeStabilizer_iff`](13-finiteEquiv_mem_latticeStabilizer_iff.md) | theorem | 227–233 | — | — | ⬜ | *not described yet* |
| 14 | [`reduction_finiteEquiv_iff`](14-reduction_finiteEquiv_iff.md) | theorem | 236–260 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_stdPrincipalLevel_iff`](15-mem_stdPrincipalLevel_iff.md) | theorem | 263–268 | — | — | ⬜ | *not described yet* |
| 16 | [`cutBessel`](16-cutBessel.md) | def | 271–281 | — | — | ⬜ | *not described yet* |
| 17 | [`cutBessel_ratEquiv_mul`](17-cutBessel_ratEquiv_mul.md) | theorem | 284–305 | — | — | ⬜ | *not described yet* |
| 18 | [`enorm_cutBessel_ratEquiv_mul_le`](18-enorm_cutBessel_ratEquiv_mul_le.md) | theorem | 308–329 | — | — | ⬜ | *not described yet* |
| 19 | [`poincareSeries`](19-poincareSeries.md) | def | 332–336 | — | — | ⬜ | *not described yet* |
| 20 | [`measurable_cutBessel`](20-measurable_cutBessel.md) | theorem | 339–345 | — | — | ⬜ | *not described yet* |
| 21 | [`tsum_cutBessel_classUnipotent`](21-tsum_cutBessel_classUnipotent.md) | theorem | 348–373 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_tsum_enorm_cutBessel_le`](22-exists_tsum_enorm_cutBessel_le.md) | theorem | 376–415 | — | — | ⬜ | *not described yet* |
| 23 | [`integrable_cutBessel`](23-integrable_cutBessel.md) | theorem | 418–432 | — | — | ⬜ | *not described yet* |
| 24 | [`mul_tsum_cutBessel`](24-mul_tsum_cutBessel.md) | theorem | 435–441 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `integrable_mul_cutBessel`, `integrable_mul_tsum_cutBessel`, `integral_mul_tsum_cutBessel`, `mul_poincareSeries_eq_sum`, `integrable_mul_poincareSeries`, `integral_mul_poincareSeries`, `integrable_and_integral_mul_poincareSeries`](25-integrable_mul_cutBessel-and-6-more.md) | theorems | 444–509 | — | — | ⬜ | *not described yet* |
| 26 | [`integral_typeKernel_mul_besselFn`](26-integral_typeKernel_mul_besselFn.md) | theorem | 512–533 | — | — | ⬜ | *not described yet* |
| 27 | [`realConv_tsum_cutBessel_classUnipotent`](27-realConv_tsum_cutBessel_classUnipotent.md) | theorem | 536–556 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_levelSpace_tsum_cutBessel_eq`](28-exists_levelSpace_tsum_cutBessel_eq.md) | theorem | 559–593 | — | — | ⬜ | *not described yet* |
| 29 | [`poincareMap`](29-poincareMap.md) | def | 596–606 | — | — | ⬜ | *not described yet* |
| 30 | [`coe_poincareMap`](30-coe_poincareMap.md) | theorem | 609–636 | — | — | ⬜ | *not described yet* |
| 31 | [`measurePreserving_realHomeomorph`](31-measurePreserving_realHomeomorph.md) | theorem | 639–643 | — | — | ⬜ | *not described yet* |
| 32 | [`classPoint`](32-classPoint.md) | def | 646–651 | — | — | ⬜ | *not described yet* |
| 33 | [`cutBessel_eq_mul_indicator`](33-cutBessel_eq_mul_indicator.md) | theorem | 654–666 | — | — | ⬜ | *not described yet* |
| 34 | [`integral_mul_poincareSeries_eq_sum_classes`](34-integral_mul_poincareSeries_eq_sum_classes.md) | theorem | 669–711 | — | — | ⬜ | *not described yet* |
| 35 | [`hasLevel_mul_right`](35-hasLevel_mul_right.md) | theorem | 714–727 | — | — | ⬜ | *not described yet* |
| 36 | [`mem_principalLevel_iff_mem_termsOver`](36-mem_principalLevel_iff_mem_termsOver.md) | theorem | 730–762 | — | — | ⬜ | *not described yet* |
| 37 | [`amplitudeSum_apply_eq_integral_tsum`](37-amplitudeSum_apply_eq_integral_tsum.md) | theorem | 765–786 | — | — | ⬜ | *not described yet* |
| 38 | [`petersson_poincare`](38-petersson_poincare.md) | theorem | 789–864 | — | — | ⬜ | *not described yet* |
| 39 | [`New.Shape.submatrix_fromBlocks_besselIndexEquiv`](39-New.Shape.submatrix_fromBlocks_besselIndexEquiv.md) | lemma | 867–883 | — | — | ⬜ | *not described yet* |
| 40 | [`New.kroneckerPi_mulVec_prod`](40-New.kroneckerPi_mulVec_prod.md) | lemma | 886–893 | — | — | ⬜ | *not described yet* |
| 41 | [`gradeOf_eq_two_mul_sub_level`](41-gradeOf_eq_two_mul_sub_level.md) | lemma | 896–910 | — | — | ⬜ | *not described yet* |
| 42 | [`mem_unipotent_iff_mem_besselU`](42-mem_unipotent_iff_mem_besselU.md) | lemma | 913–924 | — | — | ⬜ | *not described yet* |
| 43 | [`mem_besselGroup_iff_mem_besselS`](43-mem_besselGroup_iff_mem_besselS.md) | lemma | 927–941 | — | — | ⬜ | *not described yet* |
| 44 | [Short theorems: `coe_adelicEquiv_inclX`, `adelicToFin_adelicEquiv_inclX`, `finiteEquiv_inclX`, `finiteEquiv_inclXFin`, `inclXFin_mem_stdLevel_iff`, `inclXFin_mem_stdPrincipalLevel_iff`](44-coe_adelicEquiv_inclX-and-5-more.md) | theorems | 944–991 | — | — | ⬜ | *not described yet* |
| 45 | [`adelicToInf_inclX`](45-adelicToInf_inclX.md) | lemma | 994–1005 | — | — | ⬜ | *not described yet* |
| 46 | [`exists_weylBesselEquiv`](46-exists_weylBesselEquiv.md) | lemma | 1008–1054 | — | — | ⬜ | *not described yet* |
| 47 | [`weylBesselEquiv`](47-weylBesselEquiv.md) | def | 1057–1060 | — | — | ⬜ | *not described yet* |
| 48 | [`weylBesselEquiv_vecMul`](48-weylBesselEquiv_vecMul.md) | lemma | 1063–1072 | — | — | ⬜ | *not described yet* |
| 49 | [`sourceFormCoords`](49-sourceFormCoords.md) | def | 1075–1083 | — | — | ⬜ | *not described yet* |
| 50 | [`sourceDim_eq_card_mul_finrank`](50-sourceDim_eq_card_mul_finrank.md) | lemma | 1086–1090 | — | — | ⬜ | *not described yet* |
| 51 | [`finrank_levelSpace_eq_sourceDim`](51-finrank_levelSpace_eq_sourceDim.md) | theorem | 1093–1113 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Bessel/LargeFunction.lean`](../../Bessel/LargeFunction.lean/README.md) · [`src/New/Spanning/Unfolding/AmplitudeSums.lean`](../AmplitudeSums.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../../../UpperBound/Objects/Rows.lean/README.md)

**Used by files:** [`src/New/Spanning/Unfolding/BesselFormula.lean`](../BesselFormula.lean/README.md) · [`src/New/Spanning/Unfolding/FillingAdmissible.lean`](../FillingAdmissible.lean/README.md)
<!-- /frag:index -->
