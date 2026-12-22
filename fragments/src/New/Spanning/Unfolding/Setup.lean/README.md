<!-- frag:readme file src/New/Spanning/Unfolding/Setup.lean -->
# `src/New/Spanning/Unfolding/Setup.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 855 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [Setup.lean](../../../../../../src/New/Spanning/Unfolding/Setup.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–48 | — | — | ⬜ | *not described yet* |
| 2 | [`Filling`](02-Filling.md) | structure | 51–150 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `M`, `ratMiddle`, `latticeMiddle`, `G`, `GFin`, `ResidueGL`, `BesselCoord`, `Classes`, `frameProducts`, `latticeStabilizer`](03-M-and-9-more.md) | definitions | 153–216 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `reduction`, `principalLevel`, `reducedImage`, `realM`, `basisScale`](04-reduction-and-4-more.md) | definitions | 219–250 | — | — | ⬜ | *not described yet* |
| 5 | [`map_splitGram_ratMiddle`](05-map_splitGram_ratMiddle.md) | lemma | 253–259 | — | — | ⬜ | *not described yet* |
| 6 | [`selfDualChar`](06-selfDualChar.md) | def | 262–265 | — | — | ⬜ | *not described yet* |
| 7 | [`deltaE_ne_zero`](07-deltaE_ne_zero.md) | lemma | 268–270 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `frameScaleSq`, `frameScaleProd`, `unipotentCovolume`, `siegelConst`, `termDisc`](08-frameScaleSq-and-4-more.md) | definitions | 273–303 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `basisScale_besselFrame`, `coe_realM`, `realM_ne_zero`, `frameScaleSq_pos`, `frameScaleProd_pos`, `basisScale_ne_zero`](09-basisScale_besselFrame-and-5-more.md) | theorems | 306–342 | — | — | ⬜ | *not described yet* |
| 10 | [`basisScaleGL`](10-basisScaleGL.md) | def | 345–348 | — | — | ⬜ | *not described yet* |
| 11 | [`conjTranspose_basisScaleGL_mul_splitGram_mul`](11-conjTranspose_basisScaleGL_mul_splitGram_mul.md) | lemma | 351–359 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `latticeBasis`, `toLatticeBasis`, `ratToAdelic`, `adelicToInf`, `adelicToFin`, `ratToInf`, `ratToFin`, `inclHFin`, `instance : Fintype S.Classes`, `classRep`](12-latticeBasis-and-9-more.md) | definitions | 362–419 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `translateByClassReps`, `termsOver`, `classUnipotent`, `classUnipotent₀`, `frameBoxRadius`, `levelMultiples`](13-translateByClassReps-and-5-more.md) | definitions | 422–454 | — | — | ⬜ | *not described yet* |
| 14 | [`IsResidueDomain`](14-IsResidueDomain.md) | structure | 457–465 | — | — | ⬜ | *not described yet* |
| 15 | [Short definitions: `ratTriangle`, `reducedPoints`, `reducedIndicator`](15-ratTriangle-and-2-more.md) | definitions | 468–484 | — | — | ⬜ | *not described yet* |
| 16 | [`IsBoxPartitionOfUnity`](16-IsBoxPartitionOfUnity.md) | structure | 487–509 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `besselFn`, `besselKernel`, `sourceDim`, `besselDegree`](17-besselFn-and-3-more.md) | definitions | 512–531 | — | — | ⬜ | *not described yet* |
| 18 | [`besselDegree_pos`](18-besselDegree_pos.md) | lemma | 534–535 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `mainSecondMoment`, `unipotentOrder`, `scaledSiegelConst`, `identitySecondMoment`, `tailScale`](19-mainSecondMoment-and-4-more.md) | definitions | 538–561 | — | — | ⬜ | *not described yet* |
| 20 | [`IsAdmissible`](20-IsAdmissible.md) | class | 564–602 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `adelicToInf_apply`, `ratToInf_apply`, `coe_ratToFin`](21-adelicToInf_apply-and-2-more.md) | theorems | 605–629 | — | — | ⬜ | *not described yet* |
| 22 | [`instance : Countable (S.G E)`](22-instance-Countable-S.G-E.md) | instance | 632–633 | — | — | ⬜ | *not described yet* |
| 23 | [`finite_classUnipotent_inter_compact`](23-finite_classUnipotent_inter_compact.md) | lemma | 636–668 | — | — | ⬜ | *not described yet* |
| 24 | [`discreteTopology_map_ratToInf`](24-discreteTopology_map_ratToInf.md) | lemma | 671–690 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_cutoff_classUnipotent`](25-exists_cutoff_classUnipotent.md) | lemma | 693–720 | — | — | ⬜ | *not described yet* |
| 26 | [`classCutoff`](26-classCutoff.md) | def | 723–729 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_classCutoff_eq_mul`](27-exists_classCutoff_eq_mul.md) | lemma | 732–745 | — | — | ⬜ | *not described yet* |
| 28 | [Short definitions: `amplitude`, `amplitudeMajorant`, `amplitudeSum`](28-amplitude-and-2-more.md) | definitions | 748–765 | — | — | ⬜ | *not described yet* |
| 29 | [`abs_realM_eq`](29-abs_realM_eq.md) | lemma | 768–773 | — | — | ⬜ | *not described yet* |
| 30 | [`realFrameGram_ratToInf`](30-realFrameGram_ratToInf.md) | lemma | 776–785 | — | — | ⬜ | *not described yet* |
| 31 | [`det_submatrix_realFrameGram_ratToInf`](31-det_submatrix_realFrameGram_ratToInf.md) | lemma | 788–801 | — | — | ⬜ | *not described yet* |
| 32 | [`unipotentCovolume_pos`](32-unipotentCovolume_pos.md) | lemma | 804–815 | — | — | ⬜ | *not described yet* |
| 33 | [Short definitions: `ideleM`, `unipotentChar`, `Agrees`, `IsStable`, `termsOfLink`](33-ideleM-and-4-more.md) | definitions | 818–855 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/DefiniteClassSums.lean`](../../../../Lib/Adelic/Reduction/DefiniteClassSums.lean/README.md) · [`src/New/Spanning/Bessel/Basic.lean`](../../Bessel/Basic.lean/README.md)

**Used by files:** [`src/New/Spanning/RemainingTerms/Box.lean`](../../RemainingTerms/Box.lean/README.md) · [`src/New/Spanning/RemainingTerms/SiegelLemma.lean`](../../RemainingTerms/SiegelLemma.lean/README.md) · [`src/New/Spanning/Unfolding/BesselLevelStructure.lean`](../BesselLevelStructure.lean/README.md)
<!-- /frag:index -->
