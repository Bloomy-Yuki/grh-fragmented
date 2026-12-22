<!-- frag:readme file src/Lib/Shimura/ThetaModuli/PELThetaTori.lean -->
# `src/Lib/Shimura/ThetaModuli/PELThetaTori.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1243 · **Fragments:** 56 · **Reviewed:** 0/56 · **Source:** [PELThetaTori.lean](../../../../../../src/Lib/Shimura/ThetaModuli/PELThetaTori.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–68 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `Variety.xiForm`, `Variety.HasPadding`](02-Variety.xiForm-and-1-more.md) | definitions | 71–83 | — | — | ⬜ | *not described yet* |
| 3 | [`PEL`](03-PEL.md) | structure | 86–152 | — | — | ⬜ | *not described yet* |
| 4 | [`xi_im_pos_and_re_eq_zero`](04-xi_im_pos_and_re_eq_zero.md) | lemma | 155–161 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `Index`, `levelTorsion`](05-Index-and-1-more.md) | definitions | 164–170 | — | — | ⬜ | *not described yet* |
| 6 | [`dualTorsion_le_levelTorsion`](06-dualTorsion_le_levelTorsion.md) | lemma | 173–175 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : Finite D.dualTorsion`](07-instance-Finite-D.dualTorsion.md) | instance | 178–182 | — | — | ⬜ | *not described yet* |
| 8 | [`IsGoodAt`](08-IsGoodAt.md) | def | 185–201 | — | — | ⬜ | *not described yet* |
| 9 | [`HasClassLaws`](09-HasClassLaws.md) | def | 204–217 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `parallelogramLaw`, `pairing_smul_beta`](10-parallelogramLaw-and-1-more.md) | theorems | 220–231 | — | — | ⬜ | *not described yet* |
| 11 | [`atPoint_eq`](11-atPoint_eq.md) | lemma | 234–244 | — | — | ⬜ | *not described yet* |
| 12 | [`polarisationForm`](12-polarisationForm.md) | def | 247–270 | — | — | ⬜ | *not described yet* |
| 13 | [`_root_.New.ThetaTori.PeriodMap`](13-_root_.New.ThetaTori.PeriodMap.md) | structure | 273–296 | — | — | ⬜ | *not described yet* |
| 14 | [`ψf_unit_mul_eq_one_iff`](14-f_unit_mul_eq_one_iff.md) | lemma | 299–319 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `polarisationForm_toRealVectors`, `frameCoords_eq_mulVec`](15-polarisationForm_toRealVectors-and-1-more.md) | theorems | 322–333 | — | — | ⬜ | *not described yet* |
| 16 | [`fourierChar_polarisationForm`](16-fourierChar_polarisationForm.md) | lemma | 336–364 | — | — | ⬜ | *not described yet* |
| 17 | [`PEL.rescaledBeta`](17-PEL.rescaledBeta.md) | def | 367–387 | — | — | ⬜ | *not described yet* |
| 18 | [`PEL.lagrangian_le_dualTorsion`](18-PEL.lagrangian_le_dualTorsion.md) | lemma | 390–395 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `PEL.rTorsion`, `ratLift`](19-PEL.rTorsion-and-1-more.md) | definitions | 398–414 | — | — | ⬜ | *not described yet* |
| 20 | [`frameTorsionClass_ratLift`](20-frameTorsionClass_ratLift.md) | lemma | 417–420 | — | — | ⬜ | *not described yet* |
| 21 | [`PeriodMap.intAction`](21-PeriodMap.intAction.md) | def | 423–426 | — | — | ⬜ | *not described yet* |
| 22 | [`ThetaTorus`](22-ThetaTorus.md) | structure | 429–446 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `latticeOver`, `periodLattice`, `multiplier`, `periodPoint`, `torsionLift`](23-latticeOver-and-4-more.md) | definitions | 449–476 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `torsionLift_zero`, `mem_latticeOver`, `latticeOver_mono`](24-torsionLift_zero-and-2-more.md) | theorems | 479–496 | — | — | ⬜ | *not described yet* |
| 25 | [`dualLattice_inf_latticeOver_top`](25-dualLattice_inf_latticeOver_top.md) | lemma | 499–544 | — | — | ⬜ | *not described yet* |
| 26 | [`intAction_mem_periodLattice`](26-intAction_mem_periodLattice.md) | lemma | 547–560 | — | — | ⬜ | *not described yet* |
| 27 | [`nsmul_mem_latticeOver`](27-nsmul_mem_latticeOver.md) | lemma | 563–579 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `toAddSubgroup_latticeOver`, `relIndex_latticeOver`, `card_nsmul_mem_periodLattice`](28-toAddSubgroup_latticeOver-and-2-more.md) | theorems | 582–605 | — | — | ⬜ | *not described yet* |
| 29 | [`intAction_rescaledBeta_mem_latticeOver`](29-intAction_rescaledBeta_mem_latticeOver.md) | lemma | 608–621 | — | — | ⬜ | *not described yet* |
| 30 | [`riemannForm_intAction_rescaledBeta`](30-riemannForm_intAction_rescaledBeta.md) | lemma | 624–645 | — | — | ⬜ | *not described yet* |
| 31 | [`isAppellHumbert_of_le`](31-isAppellHumbert_of_le.md) | lemma | 648–659 | — | — | ⬜ | *not described yet* |
| 32 | [Short definitions: `isAppellHumbert_periodLattice`, `isAppellHumbert_latticeOver_lagrangian`](32-isAppellHumbert_periodLattice-and-1-more.md) | definitions | 662–670 | — | — | ⬜ | *not described yet* |
| 33 | [`dualLattice_le_latticeOver_top`](33-dualLattice_le_latticeOver_top.md) | lemma | 673–684 | — | — | ⬜ | *not described yet* |
| 34 | [`dualLattice_periodLattice`](34-dualLattice_periodLattice.md) | lemma | 687–692 | — | — | ⬜ | *not described yet* |
| 35 | [`discreteTopology_latticeOver_lagrangian`](35-discreteTopology_latticeOver_lagrangian.md) | instance | 695–700 | — | — | ⬜ | *not described yet* |
| 36 | [Short theorems: `sub_mem_periodLattice_iff`, `torsionLift_mem_latticeOver`](36-sub_mem_periodLattice_iff-and-1-more.md) | theorems | 703–712 | — | — | ⬜ | *not described yet* |
| 37 | [`riemannPhase_rescaledBeta_eq`](37-riemannPhase_rescaledBeta_eq.md) | lemma | 715–757 | — | — | ⬜ | *not described yet* |
| 38 | [`bicharacter`](38-bicharacter.md) | def | 760–770 | — | — | ⬜ | *not described yet* |
| 39 | [`bicharacter_neg_eq_swap`](39-bicharacter_neg_eq_swap.md) | lemma | 773–780 | — | — | ⬜ | *not described yet* |
| 40 | [`mem_lagrangian_of_bicharacter_sq`](40-mem_lagrangian_of_bicharacter_sq.md) | lemma | 783–831 | — | — | ⬜ | *not described yet* |
| 41 | [`exists_generator_thetaSpace`](41-exists_generator_thetaSpace.md) | lemma | 834–850 | — | — | ⬜ | *not described yet* |
| 42 | [`lagrangianTheta`](42-lagrangianTheta.md) | def | 853–856 | — | — | ⬜ | *not described yet* |
| 43 | [Short theorems: `lagrangianTheta_mem_thetaSpace_lagrangian`, `lagrangianTheta_ne_zero`, `exists_smul_lagrangianTheta_eq`](43-lagrangianTheta_mem_thetaSpace_lagrangian-and-2-more.md) | theorems | 859–877 | — | — | ⬜ | *not described yet* |
| 44 | [`thetaCoord`](44-thetaCoord.md) | def | 880–883 | — | — | ⬜ | *not described yet* |
| 45 | [`thetaCoord_mem_thetaSpace`](45-thetaCoord_mem_thetaSpace.md) | lemma | 886–897 | — | — | ⬜ | *not described yet* |
| 46 | [Short theorems: `thetaCoord_mem_thetaSpace_lagrangian`, `thetaCoord_ne_zero`](46-thetaCoord_mem_thetaSpace_lagrangian-and-1-more.md) | theorems | 900–913 | — | — | ⬜ | *not described yet* |
| 47 | [`thetaCoord_eq_of_mem_lagrangian`](47-thetaCoord_eq_of_mem_lagrangian.md) | lemma | 916–928 | — | — | ⬜ | *not described yet* |
| 48 | [`thetaCoord_eq_normalizedShift`](48-thetaCoord_eq_normalizedShift.md) | lemma | 931–970 | — | — | ⬜ | *not described yet* |
| 49 | [`periodPoint_mem_latticeOver_of_frameTorsionClass_eq`](49-periodPoint_mem_latticeOver_of_frameTorsionClass_eq.md) | lemma | 973–976 | — | — | ⬜ | *not described yet* |
| 50 | [`thetaShift_thetaCoord`](50-thetaShift_thetaCoord.md) | lemma | 979–1014 | — | — | ⬜ | *not described yet* |
| 51 | [`exists_thetaCoord_sign_smul`](51-exists_thetaCoord_sign_smul.md) | lemma | 1017–1056 | — | — | ⬜ | *not described yet* |
| 52 | [`valuation_multiplier_mul_bicharacter_eq_one`](52-valuation_multiplier_mul_bicharacter_eq_one.md) | lemma | 1059–1087 | — | — | ⬜ | *not described yet* |
| 53 | [`hasGoodReduction_one`](53-hasGoodReduction_one.md) | lemma | 1090–1139 | — | — | ⬜ | *not described yet* |
| 54 | [`thetaNorm_thetaCoord`](54-thetaNorm_thetaCoord.md) | lemma | 1142–1156 | — | — | ⬜ | *not described yet* |
| 55 | [`formSpan_eq_normBall`](55-formSpan_eq_normBall.md) | lemma | 1159–1200 | — | — | ⬜ | *not described yet* |
| 56 | [`thetaCoord_vector_ne_zero`](56-thetaCoord_vector_ne_zero.md) | lemma | 1203–1243 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/ThetaModuli/FlatClosure.lean`](../FlatClosure.lean/README.md) · [`src/Lib/Shimura/ThetaNormality/NormalGeneration.lean`](../../ThetaNormality/NormalGeneration.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../Uniformisation/AdelicFrames.lean/README.md)

**Used by files:** [`src/Lib/Shimura/GoodReduction/MultiplicativeNorm.lean`](../../GoodReduction/MultiplicativeNorm.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/ThetaFamilyRigidity.lean`](../ThetaFamilyRigidity.lean/README.md) · [`src/Lib/Shimura/ThetaNormality/RiemannRelation.lean`](../../ThetaNormality/RiemannRelation.lean/README.md) · [`src/Lib/Shimura/Uniformisation/BallModel.lean`](../../Uniformisation/BallModel.lean/README.md)
<!-- /frag:index -->
