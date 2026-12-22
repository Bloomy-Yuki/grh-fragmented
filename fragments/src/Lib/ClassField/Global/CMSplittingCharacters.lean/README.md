<!-- frag:readme file src/Lib/ClassField/Global/CMSplittingCharacters.lean -->
# `src/Lib/ClassField/Global/CMSplittingCharacters.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 991 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [CMSplittingCharacters.lean](../../../../../../src/Lib/ClassField/Global/CMSplittingCharacters.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–73 | — | — | ⬜ | *not described yet* |
| 2 | [`finAdeleIncl_adeleNorm_eq_mul_star`](02-finAdeleIncl_adeleNorm_eq_mul_star.md) | lemma | 76–88 | — | — | ⬜ | *not described yet* |
| 3 | [`gal_maximalReal_induction`](03-gal_maximalReal_induction.md) | lemma | 91–100 | — | — | ⬜ | *not described yet* |
| 4 | [`map_finAdeleIncl_principalIdele_mul_adeleNorm`](04-map_finAdeleIncl_principalIdele_mul_adeleNorm.md) | lemma | 103–109 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_map_finAdeleIncl_eq_of_star_eq`](05-exists_map_finAdeleIncl_eq_of_star_eq.md) | lemma | 112–133 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_char_isProGalois_ker`](06-exists_char_isProGalois_ker.md) | lemma | 136–140 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_abelianLift_artinAt_ne_one`](07-exists_abelianLift_artinAt_ne_one.md) | lemma | 143–162 | — | — | ⬜ | *not described yet* |
| 8 | [`bijective_cmType_restrict`](08-bijective_cmType_restrict.md) | lemma | 165–186 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_maximalRealSubfield_sign_eq`](09-exists_maximalRealSubfield_sign_eq.md) | lemma | 189–213 | — | — | ⬜ | *not described yet* |
| 10 | [`abelianLift_artinMap_eq_one_iff_prod_pos`](10-abelianLift_artinMap_eq_one_iff_prod_pos.md) | lemma | 216–238 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_sign_eq_principalIdele_mul_adeleNorm`](11-exists_sign_eq_principalIdele_mul_adeleNorm.md) | lemma | 241–278 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_eq_principalIdele_mul_adeleNorm`](12-exists_eq_principalIdele_mul_adeleNorm.md) | lemma | 281–295 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_eq_principalIdele_mul_mul_star_of_star_eq`](13-exists_eq_principalIdele_mul_mul_star_of_star_eq.md) | lemma | 298–305 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_sign_principalIdele_mul_norm_eq_one`](14-exists_sign_principalIdele_mul_norm_eq_one.md) | lemma | 308–324 | — | — | ⬜ | *not described yet* |
| 15 | [`prod_Φ_pos_of_principalIdele_mul_norm_eq_one`](15-prod_-_pos_of_principalIdele_mul_norm_eq_one.md) | lemma | 327–346 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `IsRealTimesNorm`, `quadraticIdeleChar`](16-IsRealTimesNorm-and-1-more.md) | definitions | 349–373 | — | — | ⬜ | *not described yet* |
| 17 | [`val_fst_apply_ne_zero`](17-val_fst_apply_ne_zero.md) | lemma | 376–379 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_quadraticIdeleChar_eq_neg_one`](18-exists_quadraticIdeleChar_eq_neg_one.md) | lemma | 382–437 | — | — | ⬜ | *not described yet* |
| 19 | [`star_eq_of_star_principalIdele_mul_norm`](19-star_eq_of_star_principalIdele_mul_norm.md) | lemma | 440–448 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `upsilon_eq_one_of_isRealTimesNorm`, `ofReal_div_norm_eq_of_sign`](20-upsilon_eq_one_of_isRealTimesNorm-and-1-more.md) | theorems | 451–464 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_signs_of_upsilon_eq_one`](21-exists_signs_of_upsilon_eq_one.md) | lemma | 467–496 | — | — | ⬜ | *not described yet* |
| 22 | [`isRealTimesNorm_of_finPart_eq_one`](22-isRealTimesNorm_of_finPart_eq_one.md) | lemma | 499–539 | — | — | ⬜ | *not described yet* |
| 23 | [`isRealTimesNorm_of_upsilon_eq_one`](23-isRealTimesNorm_of_upsilon_eq_one.md) | lemma | 542–578 | — | — | ⬜ | *not described yet* |
| 24 | [`upsilon_eq_quadraticIdeleChar`](24-upsilon_eq_quadraticIdeleChar.md) | theorem | 581–597 | — | — | ⬜ | *not described yet* |
| 25 | [`upsilon_locFullIdele_eq_neg_one_of_star_eq`](25-upsilon_locFullIdele_eq_neg_one_of_star_eq.md) | theorem | 600–624 | — | — | ⬜ | *not described yet* |
| 26 | [`upsilon_atUniformizer_eq_neg_one`](26-upsilon_atUniformizer_eq_neg_one.md) | lemma | 627–630 | — | — | ⬜ | *not described yet* |
| 27 | [`υ_star_eq_inv_and_apply_eq`](27-_star_eq_inv_and_apply_eq.md) | theorem | 633–653 | — | — | ⬜ | *not described yet* |
| 28 | [`New.prod_div_norm_eq_one_of_mem_idelesUnitOff`](28-New.prod_div_norm_eq_one_of_mem_idelesUnitOff.md) | lemma | 656–730 | — | — | ⬜ | *not described yet* |
| 29 | [`New.nonempty_splittingChar`](29-New.nonempty_splittingChar.md) | lemma | 733–787 | — | — | ⬜ | *not described yet* |
| 30 | [`star_mem_placesDividing`](30-star_mem_placesDividing.md) | lemma | 790–800 | — | — | ⬜ | *not described yet* |
| 31 | [`idOrConjInv`](31-idOrConjInv.md) | def | 803–806 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `idOrConjInv_true`, `idOrConjInv_false`, `conjGal_conjGal`, `cmConj_conjGal_smul`, `continuous_conjGal`, `cyclotomicChar_conjGal`](32-idOrConjInv_true-and-5-more.md) | theorems | 809–834 | — | — | ⬜ | *not described yet* |
| 33 | [`artinMap_star`](33-artinMap_star.md) | lemma | 837–854 | — | — | ⬜ | *not described yet* |
| 34 | [`conjPlace`](34-conjPlace.md) | def | 857–859 | — | — | ⬜ | *not described yet* |
| 35 | [Short theorems: `conjPlace_conjPlace`, `IsPlaceOver.conjPlace_star`, `IsFrob.conjPlace_conjGal`](35-conjPlace_conjPlace-and-2-more.md) | theorems | 862–885 | — | — | ⬜ | *not described yet* |
| 36 | [`conjGal_mem_inertiaGroup_iff`](36-conjGal_mem_inertiaGroup_iff.md) | lemma | 888–898 | — | — | ⬜ | *not described yet* |
| 37 | [`Selmer.cyclotomicChar_eq_one_of_mem_inertiaAbove`](37-Selmer.cyclotomicChar_eq_one_of_mem_inertiaAbove.md) | lemma | 901–909 | — | — | ⬜ | *not described yet* |
| 38 | [`IsFromU1.apply_idOrConjInv`](38-IsFromU1.apply_idOrConjInv.md) | lemma | 912–930 | — | — | ⬜ | *not described yet* |
| 39 | [`IsFromU1.eq_one_of_mem_decompGroup`](39-IsFromU1.eq_one_of_mem_decompGroup.md) | lemma | 933–963 | — | — | ⬜ | *not described yet* |
| 40 | [`IsFromU1.eq_one_of_mem_inertiaAbove`](40-IsFromU1.eq_one_of_mem_inertiaAbove.md) | lemma | 966–991 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/NormTheorems.lean`](../NormTheorems.lean/README.md) · [`src/Lib/GaloisRep/Main/SelmerModules.lean`](../../../GaloisRep/Main/SelmerModules.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Landherr.lean`](../../../Adelic/Landherr.lean/README.md) · [`src/Lib/Adelic/TraceFormula/ChangingSigns.lean`](../../../Adelic/TraceFormula/ChangingSigns.lean/README.md) · [`src/Lib/ClassField/GaloisCohomology/TameSelmerCocycles.lean`](../../GaloisCohomology/TameSelmerCocycles.lean/README.md) · [`src/Lib/ClassField/Grunwald.lean`](../../Grunwald.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/GlobalRoot.lean`](../../../GaloisRep/BaseChange/GlobalRoot.lean/README.md) · [`src/New/Congruences/Selmer/AuxiliaryPrimes.lean`](../../../../New/Congruences/Selmer/AuxiliaryPrimes.lean/README.md) · [`src/New/Derivatives/Field/WeilData.lean`](../../../../New/Derivatives/Field/WeilData.lean/README.md)
<!-- /frag:index -->
