<!-- frag:readme file src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean -->
# `src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 819 · **Fragments:** 41 · **Reviewed:** 0/41 · **Source:** [AppellHumbertData.lean](../../../../../../src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `instance : SMulCommClass ℂ ℝ ℂ`, `instance : ContinuousAdd ℂ`](02-instance-SMulCommClass-C-R-C-and-1-more.md) | definitions | 54–57 | — | — | ⬜ | *not described yet* |
| 3 | [`coe_fourierChar_eq_exp`](03-coe_fourierChar_eq_exp.md) | lemma | 60–62 | — | — | ⬜ | *not described yet* |
| 4 | [`FinComplexSpace`](04-FinComplexSpace.md) | class | 65–66 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `instance : FinComplexSpace ℂ`, `instance {ι V : Type*} [Fintype ι] [FinComplexSpace V] : Fi…`, `RealComplexForm`, `instance {V V' : Type*} [FinComplexSpace V] [FinComplexSpac…`, `abbrev`, `ThetaTori.LatticeForm`, `RealComplexForm.pullForm`](05-instance-FinComplexSpace-C-and-6-more.md) | definitions | 69–107 | — | — | ⬜ | *not described yet* |
| 6 | [`RealComplexForm.thetaSpace`](06-RealComplexForm.thetaSpace.md) | def | 110–119 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `RealComplexForm.riemannForm`, `RealComplexForm.riemannPhase`](07-RealComplexForm.riemannForm-and-1-more.md) | definitions | 122–134 | — | — | ⬜ | *not described yet* |
| 8 | [`riemannForm_def`](08-riemannForm_def.md) | lemma | 137–137 | — | — | ⬜ | *not described yet* |
| 9 | [`IsAppellHumbert`](09-IsAppellHumbert.md) | class | 140–150 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `IsPosRiemann`, `RealComplexForm.thetaShift`, `RealComplexForm.dualLattice`](10-IsPosRiemann-and-2-more.md) | definitions | 153–173 | — | — | ⬜ | *not described yet* |
| 11 | [`differentiable_of_symm`](11-differentiable_of_symm.md) | lemma | 176–187 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `differentiable_thetaShift`, `riemannForm_pullForm`, `riemannForm_swap`, `riemannForm_self`, `thetaShift_apply_apply`](12-differentiable_thetaShift-and-4-more.md) | theorems | 190–211 | — | — | ⬜ | *not described yet* |
| 13 | [`eq_zero_of_forall_fourierChar_eq_one`](13-eq_zero_of_forall_fourierChar_eq_one.md) | lemma | 214–223 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `thetaShift_zero`, `thetaShift_mul`, `thetaShift_pow`, `isPosRiemann_of_re_pos`, `IsPosRiemann.nsmul`](14-thetaShift_zero-and-4-more.md) | theorems | 226–251 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `instance [h : IsPosRiemann B] [NeZero n] : IsPosRiemann (n…`, `IsAppellHumbert.poincareTerm`, `IsAppellHumbert.poincareSeries`](15-instance-h-IsPosRiemann-B-NeZero-n-IsPosRiemann-n-and-2-more.md) | definitions | 254–268 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `mem_thetaSpace_iff`, `differentiable_of_mem_thetaSpace`, `apply_add_of_mem_thetaSpace`, `ThetaTori.mem_dualLattice_nsmul`, `IsAppellHumbert.sub_eq_riemannForm`](16-mem_thetaSpace_iff-and-4-more.md) | theorems | 271–305 | — | — | ⬜ | *not described yet* |
| 17 | [`IsAppellHumbert.thetaShift_thetaShift`](17-IsAppellHumbert.thetaShift_thetaShift.md) | lemma | 308–325 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `IsAppellHumbert.add`, `IsAppellHumbert.neg`](18-IsAppellHumbert.add-and-1-more.md) | theorems | 328–342 | — | — | ⬜ | *not described yet* |
| 19 | [`IsAppellHumbert.nsmul`](19-IsAppellHumbert.nsmul.md) | instance | 345–350 | — | — | ⬜ | *not described yet* |
| 20 | [`IsAppellHumbert.mul_riemannPhase`](20-IsAppellHumbert.mul_riemannPhase.md) | instance | 353–361 | — | — | ⬜ | *not described yet* |
| 21 | [`IsAppellHumbert.thetaShift_comm`](21-IsAppellHumbert.thetaShift_comm.md) | lemma | 364–376 | — | — | ⬜ | *not described yet* |
| 22 | [`IsAppellHumbert.ne_zero`](22-IsAppellHumbert.ne_zero.md) | lemma | 379–380 | — | — | ⬜ | *not described yet* |
| 23 | [`IsAppellHumbert.le_dualLattice`](23-IsAppellHumbert.le_dualLattice.md) | lemma | 383–398 | — | — | ⬜ | *not described yet* |
| 24 | [`IsAppellHumbert.exp_riemannForm_pow_eq_one`](24-IsAppellHumbert.exp_riemannForm_pow_eq_one.md) | lemma | 401–415 | — | — | ⬜ | *not described yet* |
| 25 | [`IsAppellHumbert.exp_mul_mem_thetaSpace`](25-IsAppellHumbert.exp_mul_mem_thetaSpace.md) | lemma | 418–451 | — | — | ⬜ | *not described yet* |
| 26 | [`thetaShift_of_mem`](26-thetaShift_of_mem.md) | lemma | 454–458 | — | — | ⬜ | *not described yet* |
| 27 | [`IsAppellHumbert.thetaShift_add_eq_smul_of_mem`](27-IsAppellHumbert.thetaShift_add_eq_smul_of_mem.md) | lemma | 461–472 | — | — | ⬜ | *not described yet* |
| 28 | [`IsAppellHumbert.thetaShift_mem`](28-IsAppellHumbert.thetaShift_mem.md) | lemma | 475–493 | — | — | ⬜ | *not described yet* |
| 29 | [`IsAppellHumbert.thetaShift_mem_of_mem_dualLattice`](29-IsAppellHumbert.thetaShift_mem_of_mem_dualLattice.md) | lemma | 496–510 | — | — | ⬜ | *not described yet* |
| 30 | [`IsAppellHumbert.thetaShiftEnd`](30-IsAppellHumbert.thetaShiftEnd.md) | abbrev | 513–517 | — | — | ⬜ | *not described yet* |
| 31 | [`thetaSpace.mul`](31-thetaSpace.mul.md) | lemma | 520–534 | — | — | ⬜ | *not described yet* |
| 32 | [`thetaSpace.pow`](32-thetaSpace.pow.md) | lemma | 537–547 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_factor_of_automorphy`](33-exists_factor_of_automorphy.md) | lemma | 550–633 | — | — | ⬜ | *not described yet* |
| 34 | [`instance : CompactSpace (V ⧸ L.toAddSubgroup)`](34-instance-CompactSpace-V-L.toAddSubgroup.md) | instance | 636–641 | — | — | ⬜ | *not described yet* |
| 35 | [`IsPosRiemann.nondegenerate`](35-IsPosRiemann.nondegenerate.md) | lemma | 644–649 | — | — | ⬜ | *not described yet* |
| 36 | [`IsPosRiemann.eventually_add_neg`](36-IsPosRiemann.eventually_add_neg.md) | lemma | 652–671 | — | — | ⬜ | *not described yet* |
| 37 | [`IsAppellHumbert.isFullRankLattice_dualLattice`](37-IsAppellHumbert.isFullRankLattice_dualLattice.md) | instance | 674–681 | — | — | ⬜ | *not described yet* |
| 38 | [`IsPosRiemann.isDualFamily`](38-IsPosRiemann.isDualFamily.md) | lemma | 684–716 | — | — | ⬜ | *not described yet* |
| 39 | [`IsAppellHumbert.isCompact_range_norm_thetaShift`](39-IsAppellHumbert.isCompact_range_norm_thetaShift.md) | lemma | 719–739 | — | — | ⬜ | *not described yet* |
| 40 | [`IsAppellHumbert.apply_smul_of_nonpos`](40-IsAppellHumbert.apply_smul_of_nonpos.md) | lemma | 742–777 | — | — | ⬜ | *not described yet* |
| 41 | [`IsAppellHumbert.eq_exp_of_ne_zero`](41-IsAppellHumbert.eq_exp_of_ne_zero.md) | lemma | 780–819 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/AdditiveCharacter.lean`](../../../Adelic/Adeles/AdditiveCharacter.lean/README.md) · [`src/Lib/General/Analysis/FourierTransforms.lean`](../../../General/Analysis/FourierTransforms.lean/README.md) · [`src/Lib/General/Topology.lean`](../../../General/Topology.lean/README.md)

**Used by files:** [`src/Lib/GLn/SchurModule/WeylKernel.lean`](../../../GLn/SchurModule/WeylKernel.lean/README.md) · [`src/Lib/General/LinearAlgebra/MatricesNearIdentity.lean`](../../../General/LinearAlgebra/MatricesNearIdentity.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/DimensionFormula.lean`](../DimensionFormula.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../Uniformisation/AdelicFrames.lean/README.md) · [`src/Lib/Shimura/Uniformisation/HolomorphicFamilies.lean`](../../Uniformisation/HolomorphicFamilies.lean/README.md)
<!-- /frag:index -->
