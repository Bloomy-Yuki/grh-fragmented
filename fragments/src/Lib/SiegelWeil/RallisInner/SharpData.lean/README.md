<!-- frag:readme file src/Lib/SiegelWeil/RallisInner/SharpData.lean -->
# `src/Lib/SiegelWeil/RallisInner/SharpData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1041 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [SharpData.lean](../../../../../../src/Lib/SiegelWeil/RallisInner/SharpData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–100 | — | — | ⬜ | *not described yet* |
| 2 | [`IsSharp.isOpen_level`](02-IsSharp.isOpen_level.md) | lemma | 103–114 | — | — | ⬜ | *not described yet* |
| 3 | [`IsSharp.mass_ne_zero`](03-IsSharp.mass_ne_zero.md) | lemma | 117–118 | — | — | ⬜ | *not described yet* |
| 4 | [`IsSharp.integral_ite_eq_mass`](04-IsSharp.integral_ite_eq_mass.md) | lemma | 121–132 | — | — | ⬜ | *not described yet* |
| 5 | [`weilMatrixCoeff_integrated`](05-weilMatrixCoeff_integrated.md) | lemma | 135–144 | — | — | ⬜ | *not described yet* |
| 6 | [`IsSharp.weilMatrixCoeff_integrated_mul`](06-IsSharp.weilMatrixCoeff_integrated_mul.md) | theorem | 147–163 | — | — | ⬜ | *not described yet* |
| 7 | [`IsSharp.inf_supportedOn_le`](07-IsSharp.inf_supportedOn_le.md) | lemma | 166–182 | — | — | ⬜ | *not described yet* |
| 8 | [`IsSharp.isUnramifiedOn`](08-IsSharp.isUnramifiedOn.md) | lemma | 185–206 | — | — | ⬜ | *not described yet* |
| 9 | [`_root_.New.hasSum_setIntegral_mul_coset`](09-_root_.New.hasSum_setIntegral_mul_coset.md) | lemma | 209–228 | — | — | ⬜ | *not described yet* |
| 10 | [`IsSharp.hasSum_integral_weilMatrixCoeff_mul`](10-IsSharp.hasSum_integral_weilMatrixCoeff_mul.md) | lemma | 231–267 | — | — | ⬜ | *not described yet* |
| 11 | [`IsSharp.petersson_lift_eq_integral`](11-IsSharp.petersson_lift_eq_integral.md) | theorem | 270–318 | — | — | ⬜ | *not described yet* |
| 12 | [`realConv_eq_zero_of_lift_eq_zero`](12-realConv_eq_zero_of_lift_eq_zero.md) | lemma | 321–378 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_petersson_formLift_eq_rallisSeries`](13-exists_petersson_formLift_eq_rallisSeries.md) | theorem | 381–444 | — | — | ⬜ | *not described yet* |
| 14 | [`rallis_inner_product_cosetTerm`](14-rallis_inner_product_cosetTerm.md) | lemma | 447–487 | — | — | ⬜ | *not described yet* |
| 15 | [`SiegelWeil.IsSharpFn`](15-SiegelWeil.IsSharpFn.md) | structure | 490–521 | — | — | ⬜ | *not described yet* |
| 16 | [`SiegelWeil.IsSharpFn.isPrimitiveMatrix`](16-SiegelWeil.IsSharpFn.isPrimitiveMatrix.md) | lemma | 524–541 | — | — | ⬜ | *not described yet* |
| 17 | [`SiegelWeil.IsSharpFn.eq_zero_or_eq_zero`](17-SiegelWeil.IsSharpFn.eq_zero_or_eq_zero.md) | lemma | 544–558 | — | — | ⬜ | *not described yet* |
| 18 | [`SiegelWeil.pairWeil_stdLevel_vacuumDatum`](18-SiegelWeil.pairWeil_stdLevel_vacuumDatum.md) | lemma | 561–568 | — | — | ⬜ | *not described yet* |
| 19 | [`SiegelWeil.IsSharpFn.weilMatrixCoeff_eq_zero_of_mem_stdLevel_of_notMem`](19-SiegelWeil.IsSharpFn.weilMatrixCoeff_eq_zero_of_mem_stdLevel.md) | lemma | 571–581 | — | — | ⬜ | *not described yet* |
| 20 | [`SiegelWeil.IsSharpFn.weilMatrixCoeff_eq_zero_of_notMem_stdLevel`](20-SiegelWeil.IsSharpFn.weilMatrixCoeff_eq_zero_of_notMem_stdLe.md) | lemma | 584–610 | — | — | ⬜ | *not described yet* |
| 21 | [`SiegelWeil.IsSharpFn.isSharp`](21-SiegelWeil.IsSharpFn.isSharp.md) | lemma | 613–652 | — | — | ⬜ | *not described yet* |
| 22 | [`SiegelWeil.isSharpFn_of_mul_eq_one`](22-SiegelWeil.isSharpFn_of_mul_eq_one.md) | lemma | 655–678 | — | — | ⬜ | *not described yet* |
| 23 | [`SiegelWeil.isSharp_vacuumDatum_of_mul_eq_one`](23-SiegelWeil.isSharp_vacuumDatum_of_mul_eq_one.md) | lemma | 681–694 | — | — | ⬜ | *not described yet* |
| 24 | [`AutChar.HasWeight.apply_eq_one`](24-AutChar.HasWeight.apply_eq_one.md) | lemma | 697–715 | — | — | ⬜ | *not described yet* |
| 25 | [`SiegelWeil.vacuumCoeff_eq_spaceChar`](25-SiegelWeil.vacuumCoeff_eq_spaceChar.md) | lemma | 718–777 | — | — | ⬜ | *not described yet* |
| 26 | [`placeSign`](26-placeSign.md) | def | 780–787 | — | — | ⬜ | *not described yet* |
| 27 | [`norm_placeSign_le`](27-norm_placeSign_le.md) | lemma | 790–792 | — | — | ⬜ | *not described yet* |
| 28 | [`placeSign_factor_mul`](28-placeSign_factor_mul.md) | lemma | 795–803 | — | — | ⬜ | *not described yet* |
| 29 | [`glMultiplier_singleGL_uniformizer_zpow`](29-glMultiplier_singleGL_uniformizer_zpow.md) | lemma | 806–824 | — | — | ⬜ | *not described yet* |
| 30 | [`mem_localIntGL_unit_iff`](30-mem_localIntGL_unit_iff.md) | lemma | 827–834 | — | — | ⬜ | *not described yet* |
| 31 | [`vacuumCoeff_ofSplitPlace_uniformizer_zpow`](31-vacuumCoeff_ofSplitPlace_uniformizer_zpow.md) | lemma | 837–887 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_hasSum_vacuumCoeff_at_place`](32-exists_hasSum_vacuumCoeff_at_place.md) | lemma | 890–963 | — | — | ⬜ | *not described yet* |
| 33 | [`vacuumSum_pair`](33-vacuumSum_pair.md) | lemma | 966–990 | — | — | ⬜ | *not described yet* |
| 34 | [`vacuumSum_eq_L_div_eulerProd`](34-vacuumSum_eq_L_div_eulerProd.md) | theorem | 993–1041 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/LevelModulus.lean`](../../../General/Algebra/LevelModulus.lean/README.md) · [`src/Lib/SiegelWeil/RallisInner/Doubling.lean`](../Doubling.lean/README.md) · [`src/Lib/SiegelWeil/UnramifiedSeries/RallisSeries.lean`](../../UnramifiedSeries/RallisSeries.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/ThetaLift.lean`](../../../GaloisRep/Main/ThetaLift.lean/README.md) · [`src/Lib/SiegelWeil/Reproduction.lean`](../../Reproduction.lean/README.md) · [`src/New/Determinant/Norms/AdjointThetaLift.lean`](../../../../New/Determinant/Norms/AdjointThetaLift.lean/README.md)
<!-- /frag:index -->
