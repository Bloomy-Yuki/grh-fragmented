<!-- frag:readme file src/Lib/GLn/Dual.lean -->
# `src/Lib/GLn/Dual.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1221 · **Fragments:** 41 · **Reviewed:** 0/41 · **Source:** [Dual.lean](../../../../../src/Lib/GLn/Dual.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–78 | — | — | ⬜ | *not described yet* |
| 2 | [`GL.sign_mul_det_complementary_minor`](02-GL.sign_mul_det_complementary_minor.md) | lemma | 81–109 | — | — | ⬜ | *not described yet* |
| 3 | [`GL.exists_squarePart_eq`](03-GL.exists_squarePart_eq.md) | lemma | 112–121 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `GL.diagramWeight_zero_eq_sum_min_mul`, `GL.map_intCast_mul`, `GL.complementary_columns_symm`](04-GL.diagramWeight_zero_eq_sum_min_mul-and-2-more.md) | theorems | 124–147 | — | — | ⬜ | *not described yet* |
| 5 | [`GL.prod_columns_eq_prod_complementary`](05-GL.prod_columns_eq_prod_complementary.md) | lemma | 150–169 | — | — | ⬜ | *not described yet* |
| 6 | [`columnComplement`](06-columnComplement.md) | def | 172–177 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `range_columnComplement`, `columnComplement_injective`](07-range_columnComplement-and-1-more.md) | theorems | 180–189 | — | — | ⬜ | *not described yet* |
| 8 | [`GL.exists_sign_minor_columnComplement`](08-GL.exists_sign_minor_columnComplement.md) | lemma | 192–228 | — | — | ⬜ | *not described yet* |
| 9 | [`fillingComplement`](09-fillingComplement.md) | def | 231–241 | — | — | ⬜ | *not described yet* |
| 10 | [`fillingComplement_apply`](10-fillingComplement_apply.md) | lemma | 244–256 | — | — | ⬜ | *not described yet* |
| 11 | [`fillingComplement_bijective`](11-fillingComplement_bijective.md) | lemma | 259–282 | — | — | ⬜ | *not described yet* |
| 12 | [`GL.exists_star_matrix`](12-GL.exists_star_matrix.md) | lemma | 285–360 | — | — | ⬜ | *not described yet* |
| 13 | [`GL.exists_int_duality_matrix`](13-GL.exists_int_duality_matrix.md) | lemma | 363–406 | — | — | ⬜ | *not described yet* |
| 14 | [`GL.IsDualIsometry`](14-GL.IsDualIsometry.md) | structure | 409–430 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_isDualIsometry`](15-exists_isDualIsometry.md) | lemma | 433–484 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_dual_isometry`](16-exists_dual_isometry.md) | lemma | 487–510 | — | — | ⬜ | *not described yet* |
| 17 | [`GL.exists_weylGram_mul_eq_hookNumber_dual_smul`](17-GL.exists_weylGram_mul_eq_hookNumber_dual_smul.md) | lemma | 513–533 | — | — | ⬜ | *not described yet* |
| 18 | [`GL.exists_toPoly_eq_hookNumber_dual_smul`](18-GL.exists_toPoly_eq_hookNumber_dual_smul.md) | lemma | 536–556 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `mixedWeight`, `GL.weylEvalAt`](19-mixedWeight-and-1-more.md) | definitions | 559–584 | — | — | ⬜ | *not described yet* |
| 20 | [`GL.MixedCartanEmbedding`](20-GL.MixedCartanEmbedding.md) | structure | 587–618 | — | — | ⬜ | *not described yet* |
| 21 | [`nonempty_mixedCartanEmbedding`](21-nonempty_mixedCartanEmbedding.md) | lemma | 621–675 | — | — | ⬜ | *not described yet* |
| 22 | [`mixedCartan`](22-mixedCartan.md) | def | 678–686 | — | — | ⬜ | *not described yet* |
| 23 | [`_root_.New.map_intCast_mul_mulVec`](23-_root_.New.map_intCast_mul_mulVec.md) | lemma | 689–714 | — | — | ⬜ | *not described yet* |
| 24 | [`mixedCartanLeftInv`](24-mixedCartanLeftInv.md) | def | 717–721 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `mixedCartanLeftInv_mul`, `mixedCartanLeftInv_mulVec_mixedCartan_mulVec`, `_root_.Matrix.kronecker_mulVec_vec_transpose_vecMulVec`, `_root_.Matrix.star_vec_transpose_vecMulVec_dotProduct`](25-mixedCartanLeftInv_mul-and-3-more.md) | theorems | 724–757 | — | — | ⬜ | *not described yet* |
| 26 | [`norm_schur_mulVec_le`](26-norm_schur_mulVec_le.md) | lemma | 760–774 | — | — | ⬜ | *not described yet* |
| 27 | [`HasColumnsBelow`](27-HasColumnsBelow.md) | abbrev | 777–781 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `HasColumnsBelow.fitsRanks`, `HasColumnsBelow.schurDetExp_eq_zero`](28-HasColumnsBelow.fitsRanks-and-1-more.md) | theorems | 784–797 | — | — | ⬜ | *not described yet* |
| 29 | [`cartanProduct`](29-cartanProduct.md) | def | 800–812 | — | — | ⬜ | *not described yet* |
| 30 | [Short theorems: `cartanProduct_apply`, `HasColumnsBelow.schur_mul_schur`](30-cartanProduct_apply-and-1-more.md) | theorems | 815–828 | — | — | ⬜ | *not described yet* |
| 31 | [`map_cartanProduct`](31-map_cartanProduct.md) | lemma | 831–839 | — | — | ⬜ | *not described yet* |
| 32 | [`mixedCartan_mulVec_cartanProduct`](32-mixedCartan_mulVec_cartanProduct.md) | lemma | 842–927 | — | — | ⬜ | *not described yet* |
| 33 | [`weylRep_mulVec_cartanProduct`](33-weylRep_mulVec_cartanProduct.md) | lemma | 930–961 | — | — | ⬜ | *not described yet* |
| 34 | [`weylNormSq_cartanProduct`](34-weylNormSq_cartanProduct.md) | lemma | 964–1008 | — | — | ⬜ | *not described yet* |
| 35 | [`hcParameter_sub_succ`](35-hcParameter_sub_succ.md) | lemma | 1011–1039 | — | — | ⬜ | *not described yet* |
| 36 | [`IsHCParam.hcParameter_rev`](36-IsHCParam.hcParameter_rev.md) | lemma | 1042–1063 | — | — | ⬜ | *not described yet* |
| 37 | [`IsHCParam.columns_eq_of_neg`](37-IsHCParam.columns_eq_of_neg.md) | lemma | 1066–1085 | — | — | ⬜ | *not described yet* |
| 38 | [`IsHCParam.add_eq_neg_sum_of_neg`](38-IsHCParam.add_eq_neg_sum_of_neg.md) | lemma | 1088–1104 | — | — | ⬜ | *not described yet* |
| 39 | [`IsDualPairing`](39-IsDualPairing.md) | structure | 1107–1132 | — | — | ⬜ | *not described yet* |
| 40 | [`IsDualPairing.ofAlgForm_apply`](40-IsDualPairing.ofAlgForm_apply.md) | lemma | 1135–1139 | — | — | ⬜ | *not described yet* |
| 41 | [`exists_isDualPairing_of_isHCParam`](41-exists_isDualPairing_of_isHCParam.md) | lemma | 1142–1221 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/SchurNorm.lean`](../SchurModule/SchurNorm.lean/README.md) · [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatrixNormBounds.lean`](../../General/LinearAlgebra/MatrixNormBounds.lean/README.md)

**Used by files:** [`src/New/UpperBound/Objects/AuxiliaryPair.lean`](../../../New/UpperBound/Objects/AuxiliaryPair.lean/README.md) · [`src/New/UpperBound/Size/ShortColumns.lean`](../../../New/UpperBound/Size/ShortColumns.lean/README.md)
<!-- /frag:index -->
