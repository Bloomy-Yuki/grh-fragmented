<!-- frag:readme file src/Lib/Weil/MixedModel/IsotropicSplitting.lean -->
# `src/Lib/Weil/MixedModel/IsotropicSplitting.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1315 · **Fragments:** 65 · **Reviewed:** 0/65 · **Source:** [IsotropicSplitting.lean](../../../../../../src/Lib/Weil/MixedModel/IsotropicSplitting.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–61 | — | — | ⬜ | *not described yet* |
| 2 | [`hyperbolicSigns`](02-hyperbolicSigns.md) | abbrev | 64–65 | — | — | ⬜ | *not described yet* |
| 3 | [`hyperbolicSpace`](03-hyperbolicSpace.md) | def | 68–107 | — | — | ⬜ | *not described yet* |
| 4 | [`signs_comp_refl`](04-signs_comp_refl.md) | lemma | 110–112 | — | — | ⬜ | *not described yet* |
| 5 | [`Exchange.IsOrthoIntegral`](05-Exchange.IsOrthoIntegral.md) | def | 115–121 | — | — | ⬜ | *not described yet* |
| 6 | [`Exchange.isOrthoIntegral_hyperbolicSpace_x`](06-Exchange.isOrthoIntegral_hyperbolicSpace_x.md) | lemma | 124–133 | — | — | ⬜ | *not described yet* |
| 7 | [`Exchange.isOrthoIntegral_hyperbolicSpace_x_inv`](07-Exchange.isOrthoIntegral_hyperbolicSpace_x_inv.md) | lemma | 136–145 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `Exchange.isOrthoIntegral_hyperbolicSpace`, `of_stdForm`, `one`, `conjTranspose_map_mul_map`, `snd_mem_Ô`](08-Exchange.isOrthoIntegral_hyperbolicSpace-and-4-more.md) | theorems | 148–186 | — | — | ⬜ | *not described yet* |
| 9 | [`mul`](09-mul.md) | lemma | 189–197 | — | — | ⬜ | *not described yet* |
| 10 | [`block_diag`](10-block_diag.md) | lemma | 200–209 | — | — | ⬜ | *not described yet* |
| 11 | [`of_eq_submatrix_mul_of_injective`](11-of_eq_submatrix_mul_of_injective.md) | lemma | 212–225 | — | — | ⬜ | *not described yet* |
| 12 | [`of_eq_submatrix_mul`](12-of_eq_submatrix_mul.md) | lemma | 228–239 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `G.conjTranspose_adeleMatrix_mul_stdForm_mul_adeleMatrix`, `stdForm_mul_stdForm_mul`, `G.adeleMatrix_inv`, `Space.ratMap_mulVec_vecAtPoint`, `Space.gram_at_point_eq_map`, `Space.map_conjTranspose_mul_map_J_mul_map`, `Space.map_conjTranspose_mul_map_J_mul_map_mul`](13-G.conjTranspose_adeleMatrix_mul_stdForm_mul_adeleM-and-6-more.md) | theorems | 242–306 | — | — | ⬜ | *not described yet* |
| 14 | [`Space.Splitting`](14-Space.Splitting.md) | structure | 309–336 | — | — | ⬜ | *not described yet* |
| 15 | [`Exchange.hyperbolicSum`](15-Exchange.hyperbolicSum.md) | def | 339–342 | — | — | ⬜ | *not described yet* |
| 16 | [`Exchange.splittingOfGram`](16-Exchange.splittingOfGram.md) | def | 345–365 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `kAdelic`, `lAdelic`, `iAdelic`](17-kAdelic-and-2-more.md) | definitions | 368–394 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `gram_kl`, `gram_ki`](18-gram_kl-and-1-more.md) | theorems | 397–406 | — | — | ⬜ | *not described yet* |
| 19 | [`symm`](19-symm.md) | def | 409–421 | — | — | ⬜ | *not described yet* |
| 20 | [`gram_li`](20-gram_li.md) | lemma | 424–427 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `kCoord`, `iCoord`, `lCoord`](21-kCoord-and-2-more.md) | definitions | 430–446 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `kCoord_mul_kAdelic`, `kCoord_mul_lAdelic`, `kCoord_mul_iAdelic`, `lCoord_mul_kAdelic`, `lCoord_mul_lAdelic`, `lCoord_mul_iAdelic`, `iCoord_mul_kAdelic`, `iCoord_mul_lAdelic`, `iCoord_mul_iAdelic`](22-kCoord_mul_kAdelic-and-8-more.md) | theorems | 449–498 | — | — | ⬜ | *not described yet* |
| 23 | [`coord_mul_frame`](23-coord_mul_frame.md) | lemma | 501–510 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `conjTranspose_kCoord`, `conjTranspose_lCoord`, `conjTranspose_iCoord`](24-conjTranspose_kCoord-and-2-more.md) | theorems | 513–522 | — | — | ⬜ | *not described yet* |
| 25 | [`conjTranspose_coord`](25-conjTranspose_coord.md) | lemma | 525–533 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `kCoord_mul_kAdelic_mul`, `iCoord_mul_kAdelic_mul`, `lCoord_mul_kAdelic_mul`, `kCoord_mul_lAdelic_mul`, `iCoord_mul_lAdelic_mul`, `lCoord_mul_lAdelic_mul`, `kCoord_mul_iAdelic_mul`, `iCoord_mul_iAdelic_mul`, `lCoord_mul_iAdelic_mul`, `conjTranspose_kAdelic_mul_stdForm_mul`](26-kCoord_mul_kAdelic_mul-and-9-more.md) | theorems | 536–584 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `conjTranspose_lAdelic_mul_stdForm_mul`, `conjTranspose_iAdelic_mul_stdForm_mul`](27-conjTranspose_lAdelic_mul_stdForm_mul-and-1-more.md) | theorems | 587–596 | — | — | ⬜ | *not described yet* |
| 28 | [`coord_mul_frame_mul`](28-coord_mul_frame_mul.md) | lemma | 599–625 | — | — | ⬜ | *not described yet* |
| 29 | [`sum_frame_mul_coord_eq_one`](29-sum_frame_mul_coord_eq_one.md) | lemma | 628–642 | — | — | ⬜ | *not described yet* |
| 30 | [`ActsOnFrame`](30-ActsOnFrame.md) | abbrev | 645–649 | — | — | ⬜ | *not described yet* |
| 31 | [`lCoord_mul_adeleMatrix`](31-lCoord_mul_adeleMatrix.md) | lemma | 652–666 | — | — | ⬜ | *not described yet* |
| 32 | [`ActsOnFrame.isUnit`](32-ActsOnFrame.isUnit.md) | lemma | 669–678 | — | — | ⬜ | *not described yet* |
| 33 | [`levi`](33-levi.md) | def | 681–698 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `levi_mul_lAdelic`, `levi_mul_iAdelic`, `actsOnFrame_levi`](34-levi_mul_lAdelic-and-2-more.md) | theorems | 701–721 | — | — | ⬜ | *not described yet* |
| 35 | [`comp`](35-comp.md) | def | 724–734 | — | — | ⬜ | *not described yet* |
| 36 | [`gram_eq_hyperbolicSum`](36-gram_eq_hyperbolicSum.md) | lemma | 737–743 | — | — | ⬜ | *not described yet* |
| 37 | [`radicalElement`](37-radicalElement.md) | def | 746–764 | — | — | ⬜ | *not described yet* |
| 38 | [`continuous_radicalElement`](38-continuous_radicalElement.md) | lemma | 767–774 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `actsOnFrame_radicalElement`, `radicalElement_mul_iAdelic`](39-actsOnFrame_radicalElement-and-1-more.md) | theorems | 777–787 | — | — | ⬜ | *not described yet* |
| 40 | [`radicalElement_mul`](40-radicalElement_mul.md) | lemma | 790–801 | — | — | ⬜ | *not described yet* |
| 41 | [`radicalElement_inv`](41-radicalElement_inv.md) | lemma | 804–805 | — | — | ⬜ | *not described yet* |
| 42 | [`levi_conj_radicalElement`](42-levi_conj_radicalElement.md) | lemma | 808–817 | — | — | ⬜ | *not described yet* |
| 43 | [`exists_levi_mul_radicalElement_eq`](43-exists_levi_mul_radicalElement_eq.md) | lemma | 820–839 | — | — | ⬜ | *not described yet* |
| 44 | [`radicalElement_zero_mul`](44-radicalElement_zero_mul.md) | lemma | 842–845 | — | — | ⬜ | *not described yet* |
| 45 | [`eq_of_mul_kAdelic_of_mul_iAdelic_of_mul_lAdelic`](45-eq_of_mul_kAdelic_of_mul_iAdelic_of_mul_lAdelic.md) | lemma | 848–856 | — | — | ⬜ | *not described yet* |
| 46 | [`exists_eq_radicalElement_mul_levi`](46-exists_eq_radicalElement_mul_levi.md) | lemma | 859–912 | — | — | ⬜ | *not described yet* |
| 47 | [`exists_eq_radicalElement_iff`](47-exists_eq_radicalElement_iff.md) | lemma | 915–931 | — | — | ⬜ | *not described yet* |
| 48 | [`IsMixedLaw`](48-IsMixedLaw.md) | abbrev | 934–947 | — | — | ⬜ | *not described yet* |
| 49 | [`IsMixedLaw.apply_rho_lAdelic_mulVec`](49-IsMixedLaw.apply_rho_lAdelic_mulVec.md) | lemma | 950–956 | — | — | ⬜ | *not described yet* |
| 50 | [`frameAt`](50-frameAt.md) | def | 959–964 | — | — | ⬜ | *not described yet* |
| 51 | [`gram_frameAt`](51-gram_frameAt.md) | lemma | 967–976 | — | — | ⬜ | *not described yet* |
| 52 | [`IsAdapted`](52-IsAdapted.md) | def | 979–981 | — | — | ⬜ | *not described yet* |
| 53 | [`exists_isAdapted_and_frame_eq`](53-exists_isAdapted_and_frame_eq.md) | lemma | 984–1038 | — | — | ⬜ | *not described yet* |
| 54 | [`levi_mem_Gamma`](54-levi_mem_Gamma.md) | lemma | 1041–1062 | — | — | ⬜ | *not described yet* |
| 55 | [`radicalElement_mem_Gamma`](55-radicalElement_mem_Gamma.md) | lemma | 1065–1081 | — | — | ⬜ | *not described yet* |
| 56 | [`exists_isCompact_rat_mul_radicalElement_mem`](56-exists_isCompact_rat_mul_radicalElement_mem.md) | lemma | 1084–1114 | — | — | ⬜ | *not described yet* |
| 57 | [`kAdelic_mulVec_mem_ratVectors`](57-kAdelic_mulVec_mem_ratVectors.md) | lemma | 1117–1129 | — | — | ⬜ | *not described yet* |
| 58 | [`eq_zero_of_star_dotProduct_self`](58-eq_zero_of_star_dotProduct_self.md) | lemma | 1132–1149 | — | — | ⬜ | *not described yet* |
| 59 | [`exists_skew_isUnit_add_smul`](59-exists_skew_isUnit_add_smul.md) | lemma | 1152–1191 | — | — | ⬜ | *not described yet* |
| 60 | [`siegelParabolic`](60-siegelParabolic.md) | def | 1194–1213 | — | — | ⬜ | *not described yet* |
| 61 | [`exists_mem_siegelParabolic_mul_l_eq`](61-exists_mem_siegelParabolic_mul_l_eq.md) | lemma | 1216–1228 | — | — | ⬜ | *not described yet* |
| 62 | [`conjTranspose_mul_add_eq_zero`](62-conjTranspose_mul_add_eq_zero.md) | lemma | 1231–1241 | — | — | ⬜ | *not described yet* |
| 63 | [`exists_mul_mem_siegelParabolic`](63-exists_mul_mem_siegelParabolic.md) | lemma | 1244–1264 | — | — | ⬜ | *not described yet* |
| 64 | [`k_mul_add_l_mul_eq_one`](64-k_mul_add_l_mul_eq_one.md) | lemma | 1267–1274 | — | — | ⬜ | *not described yet* |
| 65 | [`siegelParabolic_sup_symm_eq_top`](65-siegelParabolic_sup_symm_eq_top.md) | lemma | 1277–1315 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/Eigenvalues.lean`](../../../General/LinearAlgebra/Eigenvalues.lean/README.md) · [`src/Lib/Weil/Construction/AdelicRepresentation.lean`](../../Construction/AdelicRepresentation.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Witt/IwasawaDecomposition.lean`](../../../Adelic/Witt/IwasawaDecomposition.lean/README.md) · [`src/Lib/Weil/MixedModel/RealTheta.lean`](../RealTheta.lean/README.md)
<!-- /frag:index -->
