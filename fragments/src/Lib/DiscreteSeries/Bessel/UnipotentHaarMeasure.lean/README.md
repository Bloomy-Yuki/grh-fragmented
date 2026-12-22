<!-- frag:readme file src/Lib/DiscreteSeries/Bessel/UnipotentHaarMeasure.lean -->
# `src/Lib/DiscreteSeries/Bessel/UnipotentHaarMeasure.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1020 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [UnipotentHaarMeasure.lean](../../../../../../src/Lib/DiscreteSeries/Bessel/UnipotentHaarMeasure.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–67 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `mem_besselU0_iff_apply`, `continuous_embedH`](02-mem_besselU0_iff_apply-and-1-more.md) | theorems | 70–85 | — | — | ⬜ | *not described yet* |
| 3 | [`IsUnimodularHaar`](03-IsUnimodularHaar.md) | class | 88–92 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_dilation`](04-exists_dilation.md) | theorem | 95–136 | — | — | ⬜ | *not described yet* |
| 5 | [`measurePreserving_conj_bessel`](05-measurePreserving_conj_bessel.md) | lemma | 139–203 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_measurePreserving_freeEntries`](06-exists_measurePreserving_freeEntries.md) | theorem | 206–272 | — | — | ⬜ | *not described yet* |
| 7 | [`IsUnimodularHaar.of_freeEntries`](07-IsUnimodularHaar.of_freeEntries.md) | theorem | 275–320 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `continuous_unipotentOf`, `continuous_liftUnitriangular`, `isFreeEntry_iff_level`, `isFreeEntry₀_iff_level`](08-continuous_unipotentOf-and-3-more.md) | theorems | 323–353 | — | — | ⬜ | *not described yet* |
| 9 | [`sum_isFreeEntry₀_add_sum_diag`](09-sum_isFreeEntry0_add_sum_diag.md) | lemma | 356–372 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_measurePreserving_linearEquiv_freeEntries`](10-exists_measurePreserving_linearEquiv_freeEntries.md) | lemma | 375–429 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_freeEntries_unipotentOf_eq_shear`](11-exists_freeEntries_unipotentOf_eq_shear.md) | lemma | 432–472 | — | — | ⬜ | *not described yet* |
| 12 | [`injective_freeEntries_besselU0`](12-injective_freeEntries_besselU0.md) | theorem | 475–491 | — | — | ⬜ | *not described yet* |
| 13 | [`measurePreserving_freeEntries_besselHaar₀`](13-measurePreserving_freeEntries_besselHaar0.md) | theorem | 494–511 | — | — | ⬜ | *not described yet* |
| 14 | [`injective_measurePreserving_freeEntries₀`](14-injective_measurePreserving_freeEntries0.md) | theorem | 514–523 | — | — | ⬜ | *not described yet* |
| 15 | [`isUnimodularHaar_besselHaar₀`](15-isUnimodularHaar_besselHaar0.md) | instance | 526–530 | — | — | ⬜ | *not described yet* |
| 16 | [`injective_freeEntries_besselU`](16-injective_freeEntries_besselU.md) | theorem | 533–573 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_measurableEquiv_freeEntries_eq_prod`](17-exists_measurableEquiv_freeEntries_eq_prod.md) | lemma | 576–615 | — | — | ⬜ | *not described yet* |
| 18 | [`measurePreserving_freeEntries_besselHaar`](18-measurePreserving_freeEntries_besselHaar.md) | theorem | 618–658 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `instance : IsUnimodularHaar 𝔰.besselHaar`, `eichlerMatrix`](19-instance-IsUnimodularHaar-s.besselHaar-and-1-more.md) | definitions | 661–682 | — | — | ⬜ | *not described yet* |
| 20 | [`eichlerMatrix_mul`](20-eichlerMatrix_mul.md) | lemma | 685–692 | — | — | ⬜ | *not described yet* |
| 21 | [`coe_unipotentOf_eq_eichlerMatrix`](21-coe_unipotentOf_eq_eichlerMatrix.md) | lemma | 695–700 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `eichlerVectors`, `eichlerScalars`](22-eichlerVectors-and-1-more.md) | definitions | 703–712 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `continuous_eichlerVectors`, `continuous_eichlerScalars`, `eichlerVectors_eq_of_coe_eq`, `eichlerScalars_eq_of_coe_eq`, `eichlerVectors_unipotentOf`, `eichlerScalars_unipotentOf`, `coe_eq_eichlerMatrix_of_mem_besselU0`, `coe_mul_eq_eichlerMatrix`](23-continuous_eichlerVectors-and-7-more.md) | theorems | 715–764 | — | — | ⬜ | *not described yet* |
| 24 | [`homogeneousBall`](24-homogeneousBall.md) | def | 767–771 | — | — | ⬜ | *not described yet* |
| 25 | [`isClosed_homogeneousBall`](25-isClosed_homogeneousBall.md) | lemma | 774–775 | — | — | ⬜ | *not described yet* |
| 26 | [`mul_mem_homogeneousBall`](26-mul_mem_homogeneousBall.md) | lemma | 778–795 | — | — | ⬜ | *not described yet* |
| 27 | [`besselHaar₀_homogeneousBall`](27-besselHaar0_homogeneousBall.md) | theorem | 798–830 | — | — | ⬜ | *not described yet* |
| 28 | [`besselHaar₀_homogeneousBall_ne_zero`](28-besselHaar0_homogeneousBall_ne_zero.md) | lemma | 833–840 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_homogeneousBall_of_norm_le`](29-mem_homogeneousBall_of_norm_le.md) | lemma | 843–853 | — | — | ⬜ | *not described yet* |
| 30 | [`norm_le_of_mem_homogeneousBall`](30-norm_le_of_mem_homogeneousBall.md) | lemma | 856–875 | — | — | ⬜ | *not described yet* |
| 31 | [`isCompact_homogeneousBall`](31-isCompact_homogeneousBall.md) | lemma | 878–881 | — | — | ⬜ | *not described yet* |
| 32 | [`besselHaar₀_homogeneousBall_add_le`](32-besselHaar0_homogeneousBall_add_le.md) | lemma | 884–904 | — | — | ⬜ | *not described yet* |
| 33 | [`mem_homogeneousBall_of_mul_mem_smul`](33-mem_homogeneousBall_of_mul_mem_smul.md) | lemma | 907–921 | — | — | ⬜ | *not described yet* |
| 34 | [`IsTube`](34-IsTube.md) | structure | 924–946 | — | — | ⬜ | *not described yet* |
| 35 | [`IsTube.lintegral_indicator_le`](35-IsTube.lintegral_indicator_le.md) | lemma | 949–956 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_tube`](36-exists_tube.md) | theorem | 959–1007 | — | — | ⬜ | *not described yet* |
| 37 | [`New.sigmaFinite_G₁`](37-New.sigmaFinite_G1.md) | instance | 1010–1020 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Bessel/Basic.lean`](../Basic.lean/README.md) · [`src/Lib/DiscreteSeries/FlenstedJensen/RightDerivatives.lean`](../../FlenstedJensen/RightDerivatives.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Bessel/FrameFibre.lean`](../FrameFibre.lean/README.md) · [`src/Lib/DiscreteSeries/Bruhat/ComplexPlace.lean`](../../Bruhat/ComplexPlace.lean/README.md) · [`src/New/Spanning/Bessel/Average.lean`](../../../../New/Spanning/Bessel/Average.lean/README.md) · [`src/New/Spanning/Bessel/Orthonormality.lean`](../../../../New/Spanning/Bessel/Orthonormality.lean/README.md) · [`src/New/Spanning/Unfolding/CutoffIntegral.lean`](../../../../New/Spanning/Unfolding/CutoffIntegral.lean/README.md)
<!-- /frag:index -->
