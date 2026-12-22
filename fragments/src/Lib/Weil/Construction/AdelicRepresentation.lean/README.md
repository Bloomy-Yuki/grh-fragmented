<!-- frag:readme file src/Lib/Weil/Construction/AdelicRepresentation.lean -->
# `src/Lib/Weil/Construction/AdelicRepresentation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1179 · **Fragments:** 51 · **Reviewed:** 0/51 · **Source:** [AdelicRepresentation.lean](../../../../../../src/Lib/Weil/Construction/AdelicRepresentation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–70 | — | — | ⬜ | *not described yet* |
| 2 | [`WeilData.conj_scaleIdele_mul`](02-WeilData.conj_scaleIdele_mul.md) | lemma | 73–79 | — | — | ⬜ | *not described yet* |
| 3 | [`realSigns`](03-realSigns.md) | abbrev | 82–84 | — | — | ⬜ | *not described yet* |
| 4 | [`adelicSum`](04-adelicSum.md) | def | 87–120 | — | — | ⬜ | *not described yet* |
| 5 | [`adeleMatrix_mulVec_adelicSum`](05-adeleMatrix_mulVec_adelicSum.md) | lemma | 123–135 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `weilMultiplier`, `vacuumMeasure`, `isVacuum_vacuumFn`, `instance : DistribMulAction (G E s) (n → 𝔸 E)`](06-weilMultiplier-and-3-more.md) | definitions | 138–184 | — | — | ⬜ | *not described yet* |
| 7 | [`smul_eq_adeleMatrix_mulVec`](07-smul_eq_adeleMatrix_mulVec.md) | lemma | 187–188 | — | — | ⬜ | *not described yet* |
| 8 | [`instance : ContinuousSMul (G E s) (n → 𝔸 E)`](08-instance-ContinuousSMul-G-E-s-n-A-E.md) | instance | 191–196 | — | — | ⬜ | *not described yet* |
| 9 | [`adelicAction`](09-adelicAction.md) | def | 199–225 | — | — | ⬜ | *not described yet* |
| 10 | [`weilMultiplier_inv`](10-weilMultiplier_inv.md) | lemma | 228–230 | — | — | ⬜ | *not described yet* |
| 11 | [`weilMultiplier_ne_zero`](11-weilMultiplier_ne_zero.md) | lemma | 233–243 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `𝒮`, `heisenbergRep`, `ϱ`, `ω`, `dataInner`, `vacElem`, `realVec`, `realCoord`, `finCoord`, `finVec`](12-S-and-9-more.md) | definitions | 246–312 | — | — | ⬜ | *not described yet* |
| 13 | [`realVec_realCoord_add`](13-realVec_realCoord_add.md) | lemma | 315–321 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `adelicSum_real_eq_realVec`, `_root_.Circle.coe_prod`](14-adelicSum_real_eq_realVec-and-1-more.md) | theorems | 324–336 | — | — | ⬜ | *not described yet* |
| 15 | [`adelicHeisenberg_beta_eq_prod`](15-adelicHeisenberg_beta_eq_prod.md) | lemma | 339–347 | — | — | ⬜ | *not described yet* |
| 16 | [`vacuumFn_eq_prod`](16-vacuumFn_eq_prod.md) | lemma | 350–358 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `dataInner_apply`, `map_eq_integral_dataInner`, `continuous_omega`, `omega_rho`, `dataInner_rho`, `dataInner_omega`, `eq_zero_of_dataInner_self`, `dataInner_vacElem_vacElem`, `dataInner_vacElem_rho_vacElem`](17-dataInner_apply-and-8-more.md) | theorems | 361–425 | — | — | ⬜ | *not described yet* |
| 18 | [`dataInner_vacElem_omega_vacElem`](18-dataInner_vacElem_omega_vacElem.md) | lemma | 428–439 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `norm_omega_le`, `dataInner_omega_vacElem_rho`, `dataInner_omega_vacElem_omega`](19-norm_omega_le-and-2-more.md) | theorems | 442–466 | — | — | ⬜ | *not described yet* |
| 20 | [`ext_of_vacElem`](20-ext_of_vacElem.md) | lemma | 469–489 | — | — | ⬜ | *not described yet* |
| 21 | [`ratVectors`](21-ratVectors.md) | def | 492–509 | — | — | ⬜ | *not described yet* |
| 22 | [`mem_ratVectors_iff`](22-mem_ratVectors_iff.md) | lemma | 512–516 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : CompactSpace ((n → 𝔸 E) ⧸ V.ratVectors)`](23-instance-CompactSpace-n-A-E-V.ratVectors.md) | instance | 519–525 | — | — | ⬜ | *not described yet* |
| 24 | [`beta_vecAtPoint_eq_one`](24-beta_vecAtPoint_eq_one.md) | lemma | 528–532 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `IsRatInvariant`, `IsThetaFunctional`](25-IsRatInvariant-and-1-more.md) | definitions | 535–551 | — | — | ⬜ | *not described yet* |
| 26 | [Short theorems: `IsThetaFunctional.isRatInvariant`, `IsThetaFunctional.quotMean_eq_one`](26-IsThetaFunctional.isRatInvariant-and-1-more.md) | theorems | 554–564 | — | — | ⬜ | *not described yet* |
| 27 | [`isDualFamily_beta_sq`](27-isDualFamily_beta_sq.md) | lemma | 567–610 | — | — | ⬜ | *not described yet* |
| 28 | [`summable_modelInner`](28-summable_modelInner.md) | lemma | 613–639 | — | — | ⬜ | *not described yet* |
| 29 | [`isContPeriodic`](29-isContPeriodic.md) | lemma | 642–657 | — | — | ⬜ | *not described yet* |
| 30 | [`quotMean_eq_mul_modelInner`](30-quotMean_eq_mul_modelInner.md) | lemma | 660–679 | — | — | ⬜ | *not described yet* |
| 31 | [`hasSum_modelInner`](31-hasSum_modelInner.md) | lemma | 682–707 | — | — | ⬜ | *not described yet* |
| 32 | [`tendsto_sum_modelInner_heisenbergOp`](32-tendsto_sum_modelInner_heisenbergOp.md) | lemma | 710–721 | — | — | ⬜ | *not described yet* |
| 33 | [`ratSum`](33-ratSum.md) | def | 724–730 | — | — | ⬜ | *not described yet* |
| 34 | [Short theorems: `ratSum_apply`, `isRatInvariant_ratSum`](34-ratSum_apply-and-1-more.md) | theorems | 733–744 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_isThetaFunctional`](35-exists_isThetaFunctional.md) | lemma | 747–797 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_eq_apply_smul`](36-exists_eq_apply_smul.md) | lemma | 800–833 | — | — | ⬜ | *not described yet* |
| 37 | [`eq_smul`](37-eq_smul.md) | lemma | 836–841 | — | — | ⬜ | *not described yet* |
| 38 | [`injective_apply_heisenbergOp`](38-injective_apply_heisenbergOp.md) | lemma | 844–859 | — | — | ⬜ | *not described yet* |
| 39 | [`lineTheta`](39-lineTheta.md) | def | 862–885 | — | — | ⬜ | *not described yet* |
| 40 | [`exists_isThetaFunctional_signedSpace`](40-exists_isThetaFunctional_signedSpace.md) | lemma | 888–959 | — | — | ⬜ | *not described yet* |
| 41 | [`IsThetaFunctional.comp`](41-IsThetaFunctional.comp.md) | lemma | 962–993 | — | — | ⬜ | *not described yet* |
| 42 | [Short definitions: `rawTheta`, `θ`](42-rawTheta-and-1-more.md) | definitions | 996–1012 | — | — | ⬜ | *not described yet* |
| 43 | [`theta_eq_rawTheta`](43-theta_eq_rawTheta.md) | lemma | 1015–1017 | — | — | ⬜ | *not described yet* |
| 44 | [`isThetaFunctional_rawTheta`](44-isThetaFunctional_rawTheta.md) | lemma | 1020–1035 | — | — | ⬜ | *not described yet* |
| 45 | [Short definitions: `instance : FunLike (𝒮 V) (n → 𝔸 E) ℂ`, `integrated`, `finHeisenbergOp`, `projOn`, `projReal`, `ratMap`](45-instance-FunLike-S-V-n-A-E-C-and-5-more.md) | definitions | 1038–1076 | — | — | ⬜ | *not described yet* |
| 46 | [Short theorems: `apply_eq_rawTheta`, `rho_apply`, `theta_apply`, `add_apply`, `smul_apply`, `zero_apply`, `data_ext`](46-apply_eq_rawTheta-and-6-more.md) | theorems | 1079–1120 | — | — | ⬜ | *not described yet* |
| 47 | [`instance : ContinuousEval (𝒮 V) (n → 𝔸 E) ℂ`](47-instance-ContinuousEval-S-V-n-A-E-C.md) | instance | 1123–1123 | — | — | ⬜ | *not described yet* |
| 48 | [`apply_vecAtPoint_add`](48-apply_vecAtPoint_add.md) | lemma | 1126–1136 | — | — | ⬜ | *not described yet* |
| 49 | [`dataInner_eq_quotMean`](49-dataInner_eq_quotMean.md) | lemma | 1139–1146 | — | — | ⬜ | *not described yet* |
| 50 | [Short theorems: `theta_rho`, `norm_apply_le`](50-theta_rho-and-1-more.md) | theorems | 1149–1160 | — | — | ⬜ | *not described yet* |
| 51 | [`hasSum_dataInner`](51-hasSum_dataInner.md) | lemma | 1163–1179 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/RationalPoints.lean`](../../../Adelic/Unitary/RationalPoints.lean/README.md) · [`src/Lib/Weil/Construction/FiniteCocycle.lean`](../FiniteCocycle.lean/README.md) · [`src/Lib/Weil/Fock/Basic.lean`](../../Fock/Basic.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/Cuspidality.lean`](../../../Adelic/AutomorphicForms/Cuspidality.lean/README.md) · [`src/Lib/Weil/Construction/VacuumProjections.lean`](../VacuumProjections.lean/README.md) · [`src/Lib/Weil/MixedModel/IsotropicSplitting.lean`](../../MixedModel/IsotropicSplitting.lean/README.md)
<!-- /frag:index -->
