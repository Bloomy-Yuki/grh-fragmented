<!-- frag:readme file src/New/Spanning/Unfolding/BesselLevelStructure.lean -->
# `src/New/Spanning/Unfolding/BesselLevelStructure.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1038 · **Fragments:** 50 · **Reviewed:** 0/50 · **Source:** [BesselLevelStructure.lean](../../../../../../src/New/Spanning/Unfolding/BesselLevelStructure.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–74 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `map_splitGram_latticeMiddle`, `_root_.Membership.mem.map_mem_agreeWithOneOn`, `isUnit_natCast_N`](02-map_splitGram_latticeMiddle-and-2-more.md) | theorems | 77–97 | — | — | ⬜ | *not described yet* |
| 3 | [`instance : Floors.IsHermitianUnit (S.ratMiddle E)`](03-instance-Floors.IsHermitianUnit-S.ratMiddle-E.md) | instance | 100–103 | — | — | ⬜ | *not described yet* |
| 4 | [`toLatticeBasis_mem_besselU`](04-toLatticeBasis_mem_besselU.md) | lemma | 106–119 | — | — | ⬜ | *not described yet* |
| 5 | [`ratToFin_mem_besselU_iff`](05-ratToFin_mem_besselU_iff.md) | lemma | 122–135 | — | — | ⬜ | *not described yet* |
| 6 | [`inclHFin_mem_besselH`](06-inclHFin_mem_besselH.md) | lemma | 138–142 | — | — | ⬜ | *not described yet* |
| 7 | [`range_inclHFin`](07-range_inclHFin.md) | lemma | 145–157 | — | — | ⬜ | *not described yet* |
| 8 | [`ratToFin_toBesselH`](08-ratToFin_toBesselH.md) | lemma | 160–166 | — | — | ⬜ | *not described yet* |
| 9 | [`classBasis`](09-classBasis.md) | def | 169–174 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `classBasis_eq_latticeBasis_mul_classRep`, `coe_translateByClassReps`, `classRep_mem_besselS`, `_root_.Membership.mem.translateByClassReps_mem_besselU`, `termsOver.mul`, `termsOver.inv`](10-classBasis_eq_latticeBasis_mul_classRep-and-5-more.md) | theorems | 177–219 | — | — | ⬜ | *not described yet* |
| 11 | [`simpleRootSum_adelicToFin`](11-simpleRootSum_adelicToFin.md) | lemma | 222–238 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `simpleRootSum_ratToAdelic`, `norm_selfDualChar`, `_root_.Membership.mem.ratToInf_mem_agreeWithOneOn`](12-simpleRootSum_ratToAdelic-and-2-more.md) | theorems | 241–260 | — | — | ⬜ | *not described yet* |
| 13 | [`simpleRootSum_adelicToInf`](13-simpleRootSum_adelicToInf.md) | lemma | 263–280 | — | — | ⬜ | *not described yet* |
| 14 | [`prod_wave_simpleRootSum_adelicToInf`](14-prod_wave_simpleRootSum_adelicToInf.md) | lemma | 283–315 | — | — | ⬜ | *not described yet* |
| 15 | [`prod_wave_simpleRootSum_ratToInf`](15-prod_wave_simpleRootSum_ratToInf.md) | lemma | 318–334 | — | — | ⬜ | *not described yet* |
| 16 | [`besselFn_adelicToInf_mul_eq_prod_wave_smul`](16-besselFn_adelicToInf_mul_eq_prod_wave_smul.md) | lemma | 337–355 | — | — | ⬜ | *not described yet* |
| 17 | [`besselFn_ratToInf_mul`](17-besselFn_ratToInf_mul.md) | lemma | 358–370 | — | — | ⬜ | *not described yet* |
| 18 | [`finHeadWeight`](18-finHeadWeight.md) | def | 373–393 | — | — | ⬜ | *not described yet* |
| 19 | [`isUnimodular_latticeMiddleGram`](19-isUnimodular_latticeMiddleGram.md) | lemma | 396–419 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `frameImage_one_mulVec`, `frameImage_mulVec`, `exists_star_vecMul_eq`](20-frameImage_one_mulVec-and-2-more.md) | theorems | 422–442 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_mem_besselU_eq_eichlerMap`](21-exists_mem_besselU_eq_eichlerMap.md) | lemma | 445–504 | — | — | ⬜ | *not described yet* |
| 22 | [`isUnimodular_latticeMiddle`](22-isUnimodular_latticeMiddle.md) | lemma | 507–524 | — | — | ⬜ | *not described yet* |
| 23 | [`instance [StarRing F] : IsHermitianUnit (S.latticeMiddle F)`](23-instance-StarRing-F-IsHermitianUnit-S.latticeMiddle-F.md) | instance | 527–529 | — | — | ⬜ | *not described yet* |
| 24 | [`transpose_splitGram`](24-transpose_splitGram.md) | lemma | 532–536 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `invAdjoint`, `idOrInvAdjoint`](25-invAdjoint-and-1-more.md) | definitions | 539–549 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `idOrInvAdjoint_false`, `idOrInvAdjoint_true`](26-idOrInvAdjoint_false-and-1-more.md) | theorems | 552–555 | — | — | ⬜ | *not described yet* |
| 27 | [`reduceAboveM`](27-reduceAboveM.md) | def | 558–564 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `reduceAboveM_false`, `reduceAboveM_true`](28-reduceAboveM_false-and-1-more.md) | theorems | 567–572 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_map_eq_of_mem_latticeStabilizer`](29-exists_map_eq_of_mem_latticeStabilizer.md) | lemma | 575–584 | — | — | ⬜ | *not described yet* |
| 30 | [`intGL_map_reduceAboveM`](30-intGL_map_reduceAboveM.md) | lemma | 587–618 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `ideleM_val`, `ideleM_mem`](31-ideleM_val-and-1-more.md) | theorems | 621–624 | — | — | ⬜ | *not described yet* |
| 32 | [`forall_selfDualChar_mul_eq_one_iff`](32-forall_selfDualChar_mul_eq_one_iff.md) | lemma | 627–649 | — | — | ⬜ | *not described yet* |
| 33 | [`selfDualChar_eq_one_of_mem`](33-selfDualChar_eq_one_of_mem.md) | lemma | 652–653 | — | — | ⬜ | *not described yet* |
| 34 | [`inv_ideleM_smul_mem_iff`](34-inv_ideleM_smul_mem_iff.md) | lemma | 656–671 | — | — | ⬜ | *not described yet* |
| 35 | [`reduction_eq_one_iff`](35-reduction_eq_one_iff.md) | lemma | 674–693 | — | — | ⬜ | *not described yet* |
| 36 | [`principalLevel_eq_unitaryLevel`](36-principalLevel_eq_unitaryLevel.md) | lemma | 696–706 | — | — | ⬜ | *not described yet* |
| 37 | [`instance : TraceOne (𝔸f E)`](37-instance-TraceOne-Af-E.md) | instance | 709–729 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `New.continuous_heisenbergElem_finAdele`, `New.denseRange_skewPart_algebraMap`](38-New.continuous_heisenbergElem_finAdele-and-1-more.md) | theorems | 732–747 | — | — | ⬜ | *not described yet* |
| 39 | [`New.map_heisenbergElem_finAdele`](39-New.map_heisenbergElem_finAdele.md) | lemma | 750–766 | — | — | ⬜ | *not described yet* |
| 40 | [`New.besselU_dense`](40-New.besselU_dense.md) | lemma | 769–803 | — | — | ⬜ | *not described yet* |
| 41 | [`unipotentChar_one`](41-unipotentChar_one.md) | lemma | 806–812 | — | — | ⬜ | *not described yet* |
| 42 | [`exists_besselU_approx`](42-exists_besselU_approx.md) | lemma | 815–843 | — | — | ⬜ | *not described yet* |
| 43 | [`unipotentChar_eq_of_mem_principalLevel`](43-unipotentChar_eq_of_mem_principalLevel.md) | lemma | 846–874 | — | — | ⬜ | *not described yet* |
| 44 | [`mem_termsOver_reduction_iff`](44-mem_termsOver_reduction_iff.md) | lemma | 877–887 | — | — | ⬜ | *not described yet* |
| 45 | [`prod_wave_eq_star_unipotentChar`](45-prod_wave_eq_star_unipotentChar.md) | theorem | 890–902 | — | — | ⬜ | *not described yet* |
| 46 | [`eq_and_mem_classUnipotent_of_besselS`](46-eq_and_mem_classUnipotent_of_besselS.md) | lemma | 905–934 | — | — | ⬜ | *not described yet* |
| 47 | [`exists_rat_approx_unipotentChar_eq`](47-exists_rat_approx_unipotentChar_eq.md) | lemma | 937–955 | — | — | ⬜ | *not described yet* |
| 48 | [`mem_reducedImage_besselU_iff_exists_termsOver`](48-mem_reducedImage_besselU_iff_exists_termsOver.md) | theorem | 958–972 | — | — | ⬜ | *not described yet* |
| 49 | [`exists_besselS_mem_termsOver`](49-exists_besselS_mem_termsOver.md) | lemma | 975–1004 | — | — | ⬜ | *not described yet* |
| 50 | [`eq_one_of_reduceAt_eq_one`](50-eq_one_of_reduceAt_eq_one.md) | lemma | 1007–1038 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/LocalFactors.lean`](../../../../Lib/Adelic/Adeles/LocalFactors.lean/README.md) · [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../../../../Lib/Shimura/HeckeTower/HeckeData.lean/README.md) · [`src/New/Spanning/Unfolding/Setup.lean`](../Setup.lean/README.md)

**Used by files:** [`src/New/Spanning/Frames/StandardLevel.lean`](../../Frames/StandardLevel.lean/README.md) · [`src/New/Spanning/MainTerm/GlobalSieve.lean`](../../MainTerm/GlobalSieve.lean/README.md) · [`src/New/Spanning/Unfolding/Terms.lean`](../Terms.lean/README.md)
<!-- /frag:index -->
