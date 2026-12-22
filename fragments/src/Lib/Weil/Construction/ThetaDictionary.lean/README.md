<!-- frag:readme file src/Lib/Weil/Construction/ThetaDictionary.lean -->
# `src/Lib/Weil/Construction/ThetaDictionary.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 698 · **Fragments:** 41 · **Reviewed:** 0/41 · **Source:** [ThetaDictionary.lean](../../../../../../src/Lib/Weil/Construction/ThetaDictionary.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [`fockForm`](02-fockForm.md) | def | 55–60 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `fockForm_apply`, `re_fockForm_comm`, `isAppellHumbert_fockForm`](03-fockForm_apply-and-2-more.md) | theorems | 63–75 | — | — | ⬜ | *not described yet* |
| 4 | [`isPosRiemann_fockForm`](04-isPosRiemann_fockForm.md) | lemma | 78–85 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `realImage_apply`, `scaleIdele_fst_ne_zero`](05-realImage_apply-and-1-more.md) | theorems | 88–100 | — | — | ⬜ | *not described yet* |
| 6 | [`realImageHom`](06-realImageHom.md) | def | 103–105 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `realImage_add`, `realImage_neg`, `realImage_zero`, `injective_realImageHom`](07-realImage_add-and-3-more.md) | theorems | 108–122 | — | — | ⬜ | *not described yet* |
| 8 | [`idealLattice`](08-idealLattice.md) | def | 125–128 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `mem_idealLattice`, `smul_mem_idealLattice`, `mem_inv_smul_idealLattice`](09-mem_idealLattice-and-2-more.md) | theorems | 131–145 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `ratShift`, `ratRiemannForm`, `ratPhase`](10-ratShift-and-2-more.md) | definitions | 148–162 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `ratShift_zero`, `ratShift_ratShift`, `ratRiemannForm_swap`](11-ratShift_zero-and-2-more.md) | theorems | 165–184 | — | — | ⬜ | *not described yet* |
| 12 | [`ratShift_comm`](12-ratShift_comm.md) | lemma | 187–194 | — | — | ⬜ | *not described yet* |
| 13 | [`realHeisenberg_beta_mul_selfDualAddChar_eq_one`](13-realHeisenberg_beta_mul_selfDualAddChar_eq_one.md) | lemma | 197–210 | — | — | ⬜ | *not described yet* |
| 14 | [`exp_ratRiemannForm`](14-exp_ratRiemannForm.md) | lemma | 213–231 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `ratPhase_eq`, `ratPhase_add_right`, `ratPhase_add_left`, `ratPhase_smul_left`](15-ratPhase_eq-and-3-more.md) | theorems | 234–257 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_idealLattice_iff_ratPhase`](16-mem_idealLattice_iff_ratPhase.md) | lemma | 260–272 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_star_smul_idealLattice_iff`](17-mem_star_smul_idealLattice_iff.md) | lemma | 275–286 | — | — | ⬜ | *not described yet* |
| 18 | [`signedShift`](18-signedShift.md) | def | 289–293 | — | — | ⬜ | *not described yet* |
| 19 | [`signedShift_apply`](19-signedShift_apply.md) | lemma | 296–298 | — | — | ⬜ | *not described yet* |
| 20 | [`semichar_finiteImage_add`](20-semichar_finiteImage_add.md) | lemma | 301–331 | — | — | ⬜ | *not described yet* |
| 21 | [`signedShift_add`](21-signedShift_add.md) | lemma | 334–338 | — | — | ⬜ | *not described yet* |
| 22 | [`IsThetaFunction`](22-IsThetaFunction.md) | structure | 341–348 | — | — | ⬜ | *not described yet* |
| 23 | [`semichar_neg`](23-semichar_neg.md) | lemma | 351–353 | — | — | ⬜ | *not described yet* |
| 24 | [`canonicalMultiplier_realImage`](24-canonicalMultiplier_realImage.md) | lemma | 356–366 | — | — | ⬜ | *not described yet* |
| 25 | [`normalizedShift_realImage`](25-normalizedShift_realImage.md) | lemma | 369–377 | — | — | ⬜ | *not described yet* |
| 26 | [`im_traceOne_mul_normSq_realImage`](26-im_traceOne_mul_normSq_realImage.md) | lemma | 380–397 | — | — | ⬜ | *not described yet* |
| 27 | [`semichar_finiteImage_eq_exp`](27-semichar_finiteImage_eq_exp.md) | lemma | 400–423 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_semichar_finiteImage_eq_neg_one_zpow`](28-exists_semichar_finiteImage_eq_neg_one_zpow.md) | lemma | 426–447 | — | — | ⬜ | *not described yet* |
| 29 | [`realLattice`](29-realLattice.md) | def | 450–453 | — | — | ⬜ | *not described yet* |
| 30 | [`mem_realLattice`](30-mem_realLattice.md) | lemma | 456–458 | — | — | ⬜ | *not described yet* |
| 31 | [`instance : IsFullRankLattice (realLattice E n)`](31-instance-IsFullRankLattice-realLattice-E-n.md) | instance | 461–480 | — | — | ⬜ | *not described yet* |
| 32 | [`Space.entireThetaHom`](32-Space.entireThetaHom.md) | def | 483–492 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `Space.entireThetaHom_apply`, `Space.injective_entireThetaHom`, `Space.entireTheta_vacElem_ne_zero`, `Space.entireTheta_rho`](33-Space.entireThetaHom_apply-and-3-more.md) | theorems | 495–525 | — | — | ⬜ | *not described yet* |
| 34 | [`Space.range_apply_finVec_eq_range_ratShift_entireTheta`](34-Space.range_apply_finVec_eq_range_ratShift_entireTheta.md) | lemma | 528–552 | — | — | ⬜ | *not described yet* |
| 35 | [`Space.entireTheta_finHeisenbergOp`](35-Space.entireTheta_finHeisenbergOp.md) | lemma | 555–567 | — | — | ⬜ | *not described yet* |
| 36 | [`Space.isThetaFunction_vacElem`](36-Space.isThetaFunction_vacElem.md) | lemma | 570–575 | — | — | ⬜ | *not described yet* |
| 37 | [`mem_thetaSpace_iff_isThetaFunction`](37-mem_thetaSpace_iff_isThetaFunction.md) | lemma | 578–596 | — | — | ⬜ | *not described yet* |
| 38 | [`isAppellHumbert_realLattice`](38-isAppellHumbert_realLattice.md) | lemma | 599–619 | — | — | ⬜ | *not described yet* |
| 39 | [`dualLattice_fockForm_le_realLattice`](39-dualLattice_fockForm_le_realLattice.md) | lemma | 622–644 | — | — | ⬜ | *not described yet* |
| 40 | [`finrank_thetaSpace_realLattice`](40-finrank_thetaSpace_realLattice.md) | lemma | 647–666 | — | — | ⬜ | *not described yet* |
| 41 | [`Space.isThetaFunction_iff`](41-Space.isThetaFunction_iff.md) | theorem | 669–698 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../../Shimura/Uniformisation/AdelicFrames.lean/README.md) · [`src/Lib/Weil/Construction/ThetaJets.lean`](../ThetaJets.lean/README.md)

**Used by files:** [`src/Lib/Weil/Construction/FourierInversion.lean`](../FourierInversion.lean/README.md)
<!-- /frag:index -->
