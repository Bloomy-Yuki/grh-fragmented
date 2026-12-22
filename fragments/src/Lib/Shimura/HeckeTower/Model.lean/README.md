<!-- frag:readme file src/Lib/Shimura/HeckeTower/Model.lean -->
# `src/Lib/Shimura/HeckeTower/Model.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 992 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [Model.lean](../../../../../../src/Lib/Shimura/HeckeTower/Model.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Variety.Model`](02-New.Variety.Model.md) | structure | 72–158 | — | — | ⬜ | *not described yet* |
| 3 | [`entryConj`](03-entryConj.md) | def | 161–195 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `conjAtSplit_unitary`, `conjAtSplit_mem_GU`, `evalAt_conjAtSplit`, `evalAt_conjAtSplit_of_ne`, `dualComponent_conjAtSplit`](04-conjAtSplit_unitary-and-4-more.md) | theorems | 198–222 | — | — | ⬜ | *not described yet* |
| 5 | [`conj_conjAtSplit`](05-conj_conjAtSplit.md) | lemma | 225–241 | — | — | ⬜ | *not described yet* |
| 6 | [`commute_conjAtSplit`](06-commute_conjAtSplit.md) | lemma | 244–252 | — | — | ⬜ | *not described yet* |
| 7 | [`conjAtSplit_mem_intGL_iff`](07-conjAtSplit_mem_intGL_iff.md) | lemma | 255–261 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_levelGU_of_map_evalAt_eq`](08-mem_levelGU_of_map_evalAt_eq.md) | lemma | 264–284 | — | — | ⬜ | *not described yet* |
| 9 | [`isOpen_comap_conjAtSplit`](09-isOpen_comap_conjAtSplit.md) | lemma | 287–293 | — | — | ⬜ | *not described yet* |
| 10 | [`conjAtSplit_dualComponent_mem_levelGU`](10-conjAtSplit_dualComponent_mem_levelGU.md) | lemma | 296–312 | — | — | ⬜ | *not described yet* |
| 11 | [`commute_inv_conjAtSplit_dualComponent_mul`](11-commute_inv_conjAtSplit_dualComponent_mul.md) | lemma | 315–324 | — | — | ⬜ | *not described yet* |
| 12 | [`conjAtSplit_dualComponent`](12-conjAtSplit_dualComponent.md) | lemma | 327–336 | — | — | ⬜ | *not described yet* |
| 13 | [`mem_heckeAlgebra_of_mem_fixedToEigen`](13-mem_heckeAlgebra_of_mem_fixedToEigen.md) | lemma | 339–370 | — | — | ⬜ | *not described yet* |
| 14 | [`commute_scalar_GL`](14-commute_scalar_GL.md) | lemma | 373–377 | — | — | ⬜ | *not described yet* |
| 15 | [`conjTranspose_centralScalar_mul_centralScalar`](15-conjTranspose_centralScalar_mul_centralScalar.md) | lemma | 380–396 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `mem_GU_centralScalar`, `isScalarFrame_centralScalar`, `centralScalar_mem_GU`, `heckeSum_mem_spanOn`](16-mem_GU_centralScalar-and-3-more.md) | theorems | 399–426 | — | — | ⬜ | *not described yet* |
| 17 | [`evalAt_centralScalar_of_ne`](17-evalAt_centralScalar_of_ne.md) | lemma | 429–440 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `val_inv_centralScalar`, `val_inv_conjAtSplit`](18-val_inv_centralScalar-and-1-more.md) | theorems | 443–456 | — | — | ⬜ | *not described yet* |
| 19 | [`invHeckeIsogeny_mem_GUPlus`](19-invHeckeIsogeny_mem_GUPlus.md) | lemma | 459–506 | — | — | ⬜ | *not described yet* |
| 20 | [`SafePlace.mem_levelSpace_conjAtSplit`](20-SafePlace.mem_levelSpace_conjAtSplit.md) | lemma | 509–522 | — | — | ⬜ | *not described yet* |
| 21 | [`asAlgebraHom_heckeSum`](21-asAlgebraHom_heckeSum.md) | lemma | 525–542 | — | — | ⬜ | *not described yet* |
| 22 | [`heckeSum_mem_heckeAlgebra`](22-heckeSum_mem_heckeAlgebra.md) | lemma | 545–572 | — | — | ⬜ | *not described yet* |
| 23 | [`tauHecke`](23-tauHecke.md) | def | 575–578 | — | — | ⬜ | *not described yet* |
| 24 | [`asAlgebraHom_tauHecke_mem_levelSpace`](24-asAlgebraHom_tauHecke_mem_levelSpace.md) | lemma | 581–584 | — | — | ⬜ | *not described yet* |
| 25 | [`asAlgebraHom_tauHecke_comm`](25-asAlgebraHom_tauHecke_comm.md) | lemma | 587–625 | — | — | ⬜ | *not described yet* |
| 26 | [`Model.legPullback`](26-Model.legPullback.md) | def | 628–640 | — | — | ⬜ | *not described yet* |
| 27 | [`Model.IsHeckeAction`](27-Model.IsHeckeAction.md) | structure | 643–662 | — | — | ⬜ | *not described yet* |
| 28 | [`Model.eventually_cosetSum_mul_prod_of_legPullback_comp`](28-Model.eventually_cosetSum_mul_prod_of_legPullback_comp.md) | lemma | 665–730 | — | — | ⬜ | *not described yet* |
| 29 | [`Model.exists_isHeckeAction`](29-Model.exists_isHeckeAction.md) | lemma | 733–791 | — | — | ⬜ | *not described yet* |
| 30 | [`card_torsionBySet_adelicTorsion`](30-card_torsionBySet_adelicTorsion.md) | lemma | 794–857 | — | — | ⬜ | *not described yet* |
| 31 | [`ThetaObject.isIsogeny_smul_id`](31-ThetaObject.isIsogeny_smul_id.md) | lemma | 860–885 | — | — | ⬜ | *not described yet* |
| 32 | [`ThetaObject.exists_apply_eq_of_torsion`](32-ThetaObject.exists_apply_eq_of_torsion.md) | lemma | 888–915 | — | — | ⬜ | *not described yet* |
| 33 | [`levelGU_inf_one`](33-levelGU_inf_one.md) | lemma | 918–933 | — | — | ⬜ | *not described yet* |
| 34 | [`exists_level_conj_mem`](34-exists_level_conj_mem.md) | lemma | 936–962 | — | — | ⬜ | *not described yet* |
| 35 | [Short definitions: `NonzeroTorsion`, `finite_torsionBy`](35-NonzeroTorsion-and-1-more.md) | definitions | 965–974 | — | — | ⬜ | *not described yet* |
| 36 | [`instance : ((levelGU n 𝔪).subgroupOf (levelGU n 𝔑)).FiniteI…`](36-instance-levelGU-n-m-.subgroupOf-levelGU-n-N-.FiniteI.md) | instance | 977–992 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/AbelianScheme/IsogenyFlatness.lean`](../../AbelianScheme/IsogenyFlatness.lean/README.md) · [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../HeckeData.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/ThetaFamilyRigidity.lean`](../../ThetaModuli/ThetaFamilyRigidity.lean/README.md) · [`src/Lib/Shimura/Uniformisation/LieExponential.lean`](../../Uniformisation/LieExponential.lean/README.md) · [`src/Lib/Weil/Unramified/SplitHecke.lean`](../../../Weil/Unramified/SplitHecke.lean/README.md)

**Used by files:** [`src/Lib/Shimura/CongruenceRelation/KernelReduction.lean`](../../CongruenceRelation/KernelReduction.lean/README.md) · [`src/Lib/Shimura/IntegralModel/PELDataExistence.lean`](../../IntegralModel/PELDataExistence.lean/README.md) · [`src/Lib/Shimura/IntegralModel/UniversalFamily.lean`](../../IntegralModel/UniversalFamily.lean/README.md) · [`src/Lib/Shimura/TraceFormula/MarkedDefiniteSums.lean`](../../TraceFormula/MarkedDefiniteSums.lean/README.md) · [`src/Lib/Shimura/TraceFormula/TestFunction.lean`](../../TraceFormula/TestFunction.lean/README.md) · [`src/Lib/Shimura/Transfer/Lefschetz.lean`](../../Transfer/Lefschetz.lean/README.md) · [`src/Lib/Shimura/Uniformisation/ModelExists.lean`](../../Uniformisation/ModelExists.lean/README.md)
<!-- /frag:index -->
