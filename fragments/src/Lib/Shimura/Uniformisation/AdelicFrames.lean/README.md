<!-- frag:readme file src/Lib/Shimura/Uniformisation/AdelicFrames.lean -->
# `src/Lib/Shimura/Uniformisation/AdelicFrames.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 742 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [AdelicFrames.lean](../../../../../../src/Lib/Shimura/Uniformisation/AdelicFrames.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`CMBase`](02-CMBase.md) | class | 61–66 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `AdelicTorsion`, `IsFrameFor`, `IsScalarFrame`](03-AdelicTorsion-and-2-more.md) | definitions | 69–98 | — | — | ⬜ | *not described yet* |
| 4 | [`IsFrameFor.mul_iff`](04-IsFrameFor.mul_iff.md) | lemma | 101–114 | — | — | ⬜ | *not described yet* |
| 5 | [`abelianDim`](05-abelianDim.md) | def | 117–121 | — | — | ⬜ | *not described yet* |
| 6 | [`GU`](06-GU.md) | def | 124–133 | — | — | ⬜ | *not described yet* |
| 7 | [`GUPlus`](07-GUPlus.md) | def | 136–146 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_GUPlus_iff`](08-mem_GUPlus_iff.md) | lemma | 149–156 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `torsionClass`, `instance : Algebra E ℂ`, `toFinGL`, `IsReflection`, `IsSignedFrameFor`, `IsSignedFrame`, `ratConj`](09-torsionClass-and-6-more.md) | definitions | 159–193 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `IsReflection.conj`, `IsFrameFor.conj_iff`](10-IsReflection.conj-and-1-more.md) | theorems | 196–209 | — | — | ⬜ | *not described yet* |
| 11 | [`IsSignedFrame.mul`](11-IsSignedFrame.mul.md) | lemma | 212–239 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `torsionClass_eq_iff`, `torsionClass_eq_zero`, `torsionClass_induction`, `exists_nsmul_adelicTorsion_eq_zero`, `isOpen_preimage_torsionClass`](12-torsionClass_eq_iff-and-4-more.md) | theorems | 242–282 | — | — | ⬜ | *not described yet* |
| 13 | [`torsionClass_mulVec_eq_zero`](13-torsionClass_mulVec_eq_zero.md) | lemma | 285–292 | — | — | ⬜ | *not described yet* |
| 14 | [`RealVectors`](14-RealVectors.md) | abbrev | 295–313 | — | — | ⬜ | *not described yet* |
| 15 | [`ModuliPoint`](15-ModuliPoint.md) | structure | 316–331 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `cmEmbedding`, `realVecAction`, `toRealVectors`, `frameCoords`, `frameTorsionClass`](16-cmEmbedding-and-4-more.md) | definitions | 334–375 | — | — | ⬜ | *not described yet* |
| 17 | [`classLattice`](17-classLattice.md) | def | 378–384 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `frameLattice`, `IsPeriodMap`](18-frameLattice-and-1-more.md) | definitions | 387–400 | — | — | ⬜ | *not described yet* |
| 19 | [`ModuliPoint.act`](19-ModuliPoint.act.md) | def | 403–415 | — | — | ⬜ | *not described yet* |
| 20 | [`ModuliPoint.IsLevelIso`](20-ModuliPoint.IsLevelIso.md) | structure | 418–433 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `ker_frameTorsionClass_one`, `denseRange_frameCoords`, `frameTorsionClass_surjective`, `toRealVectors_injective`, `toRealVectors_smul`, `mem_classLattice`, `realVecAction_toRealVectors`](21-ker_frameTorsionClass_one-and-6-more.md) | theorems | 436–506 | — | — | ⬜ | *not described yet* |
| 22 | [`realVecAction_mem_frameLattice`](22-realVecAction_mem_frameLattice.md) | lemma | 509–525 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `map_cmEmbedding_mulVec_apply`, `denseRange_toRealVectors`](23-map_cmEmbedding_mulVec_apply-and-1-more.md) | theorems | 528–538 | — | — | ⬜ | *not described yet* |
| 24 | [`instance : DiscreteTopology (classLattice g ⊥ Q)`](24-instance-DiscreteTopology-classLattice-g-Q.md) | instance | 541–561 | — | — | ⬜ | *not described yet* |
| 25 | [`instance [DiscreteTopology (classLattice g S Q)] : IsZLatti…`](25-instance-DiscreteTopology-classLattice-g-S-Q-IsZLatti.md) | instance | 564–585 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `BallBase`, `BallFibre`](26-BallBase-and-1-more.md) | definitions | 588–613 | — | — | ⬜ | *not described yet* |
| 27 | [`smul_eq_re_smul_add_im_smul`](27-smul_eq_re_smul_add_im_smul.md) | lemma | 616–621 | — | — | ⬜ | *not described yet* |
| 28 | [`finrank_eq_abelianDim`](28-finrank_eq_abelianDim.md) | lemma | 624–632 | — | — | ⬜ | *not described yet* |
| 29 | [`IsPeriodMap.finrank_eq_abelianDim`](29-IsPeriodMap.finrank_eq_abelianDim.md) | lemma | 635–638 | — | — | ⬜ | *not described yet* |
| 30 | [`IsPeriodMap.ratConj_eq`](30-IsPeriodMap.ratConj_eq.md) | lemma | 641–655 | — | — | ⬜ | *not described yet* |
| 31 | [`IsPeriodMap.complexMul`](31-IsPeriodMap.complexMul.md) | def | 658–678 | — | — | ⬜ | *not described yet* |
| 32 | [`New.Variety.exists_matrix_torsionClass_eq`](32-New.Variety.exists_matrix_torsionClass_eq.md) | lemma | 681–742 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/StrongApproximation.lean`](../../../Adelic/Adeles/StrongApproximation.lean/README.md) · [`src/Lib/Cohomology/Etale/Basic.lean`](../../../Cohomology/Etale/Basic.lean/README.md) · [`src/Lib/General/Measure/HaarModulus.lean`](../../../General/Measure/HaarModulus.lean/README.md) · [`src/Lib/Shimura/ComplexTheta/AppellHumbertData.lean`](../../ComplexTheta/AppellHumbertData.lean/README.md)

**Used by files:** [`src/Lib/General/NumberTheory/LatticeCovolumes.lean`](../../../General/NumberTheory/LatticeCovolumes.lean/README.md) · [`src/Lib/Shimura/HeckeTower/HeckeData.lean`](../../HeckeTower/HeckeData.lean/README.md) · [`src/Lib/Shimura/ThetaModuli/PELThetaTori.lean`](../../ThetaModuli/PELThetaTori.lean/README.md) · [`src/Lib/Weil/Construction/ThetaDictionary.lean`](../../../Weil/Construction/ThetaDictionary.lean/README.md)
<!-- /frag:index -->
