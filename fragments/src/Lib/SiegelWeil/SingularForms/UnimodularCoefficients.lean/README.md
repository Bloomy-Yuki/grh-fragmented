<!-- frag:readme file src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean -->
# `src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 926 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [UnimodularCoefficients.lean](../../../../../../src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–71 | — | — | ⬜ | *not described yet* |
| 2 | [`instance : CompactSpace (maxCompact E t)`](02-instance-CompactSpace-maxCompact-E-t.md) | instance | 74–74 | — | — | ⬜ | *not described yet* |
| 3 | [`map_conjugate_selfAdjoint`](03-map_conjugate_selfAdjoint.md) | lemma | 77–120 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `closureIntegers`, `closurePart`](04-closureIntegers-and-1-more.md) | definitions | 123–154 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `mem_closureIntegers_iff`, `idemAdele_conjClosure_mul_self`, `star_idemAdele_conjClosure`, `snd_idemAdele_conjClosure_mul_mul`](05-mem_closureIntegers_iff-and-3-more.md) | theorems | 157–177 | — | — | ⬜ | *not described yet* |
| 6 | [`instance {E : Type} [Field E] [NumberField E] [IsCMField E]…`](06-instance-E-Type-Field-E-NumberField-E-IsCMField-E.md) | instance | 180–182 | — | — | ⬜ | *not described yet* |
| 7 | [`adeleMatrix_closurePart`](07-adeleMatrix_closurePart.md) | lemma | 185–192 | — | — | ⬜ | *not described yet* |
| 8 | [`invDifferentIdele`](08-invDifferentIdele.md) | def | 195–199 | — | — | ⬜ | *not described yet* |
| 9 | [`snd_invDifferentIdele`](09-snd_invDifferentIdele.md) | lemma | 202–204 | — | — | ⬜ | *not described yet* |
| 10 | [`siegelBracket`](10-siegelBracket.md) | def | 207–210 | — | — | ⬜ | *not described yet* |
| 11 | [`star_invDifferentIdele_inv`](11-star_invDifferentIdele_inv.md) | lemma | 213–215 | — | — | ⬜ | *not described yet* |
| 12 | [`closurePart_radicalElement`](12-closurePart_radicalElement.md) | lemma | 218–228 | — | — | ⬜ | *not described yet* |
| 13 | [`closurePart_radicalCentre`](13-closurePart_radicalCentre.md) | lemma | 231–241 | — | — | ⬜ | *not described yet* |
| 14 | [`stdAddChar_idemAdele_mul`](14-stdAddChar_idemAdele_mul.md) | lemma | 244–252 | — | — | ⬜ | *not described yet* |
| 15 | [`centreCoeff_mul_radicalCentre`](15-centreCoeff_mul_radicalCentre.md) | lemma | 255–282 | — | — | ⬜ | *not described yet* |
| 16 | [`denomIndex_lt_of_mul_mem_of_mul_notMem`](16-denomIndex_lt_of_mul_mem_of_mul_notMem.md) | lemma | 285–304 | — | — | ⬜ | *not described yet* |
| 17 | [`dualIndex`](17-dualIndex.md) | def | 307–312 | — | — | ⬜ | *not described yet* |
| 18 | [`dualIndex_lt_dualIndex_mul_of_det_inv_notMem`](18-dualIndex_lt_dualIndex_mul_of_det_inv_notMem.md) | lemma | 315–347 | — | — | ⬜ | *not described yet* |
| 19 | [`AgreesOnClosure`](19-AgreesOnClosure.md) | structure | 350–358 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `AgreesOnClosure.closurePart_self`, `mem_frameStabilizer_of_mem_supportedOn`, `AgreesOnClosure.mul`, `AgreesOnClosure.lineShift_mul`](20-AgreesOnClosure.closurePart_self-and-3-more.md) | theorems | 361–396 | — | — | ⬜ | *not described yet* |
| 21 | [`AgreesOnClosure.actsOnFrame`](21-AgreesOnClosure.actsOnFrame.md) | lemma | 399–411 | — | — | ⬜ | *not described yet* |
| 22 | [`isUnit_det_siegelBracket`](22-isUnit_det_siegelBracket.md) | lemma | 414–419 | — | — | ⬜ | *not described yet* |
| 23 | [`invDifferentIdele_mul_siegelBracket_apply`](23-invDifferentIdele_mul_siegelBracket_apply.md) | lemma | 422–432 | — | — | ⬜ | *not described yet* |
| 24 | [`centreCoeff_mul_closurePart`](24-centreCoeff_mul_closurePart.md) | lemma | 435–442 | — | — | ⬜ | *not described yet* |
| 25 | [`isIntMatrix_siegelBracket`](25-isIntMatrix_siegelBracket.md) | lemma | 445–490 | — | — | ⬜ | *not described yet* |
| 26 | [`isIntMatrix_closureIntegers_of_actsOnFrame`](26-isIntMatrix_closureIntegers_of_actsOnFrame.md) | lemma | 493–507 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_mem_stdLevel_actsOnFrame_fromBlocks`](27-exists_mem_stdLevel_actsOnFrame_fromBlocks.md) | lemma | 510–522 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_eq_radicalElement_mul_actsOnFrame`](28-exists_eq_radicalElement_mul_actsOnFrame.md) | lemma | 525–551 | — | — | ⬜ | *not described yet* |
| 29 | [`dualIndex_lt_of_actsOnFrame`](29-dualIndex_lt_of_actsOnFrame.md) | lemma | 554–590 | — | — | ⬜ | *not described yet* |
| 30 | [`StraightPoint`](30-StraightPoint.md) | structure | 593–620 | — | — | ⬜ | *not described yet* |
| 31 | [`symm`](31-symm.md) | def | 623–637 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `actsOnFrame`, `isUnit_det`](32-actsOnFrame-and-1-more.md) | theorems | 640–650 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_centreCoeff_ne_zero`](33-exists_centreCoeff_ne_zero.md) | lemma | 653–668 | — | — | ⬜ | *not described yet* |
| 34 | [`isIntMatrix_siegelBracket`](34-isIntMatrix_siegelBracket.md) | lemma | 671–682 | — | — | ⬜ | *not described yet* |
| 35 | [`exists_straightPoint`](35-exists_straightPoint.md) | lemma | 685–723 | — | — | ⬜ | *not described yet* |
| 36 | [`isIntMatrix_of_shiftedMean_ne_zero`](36-isIntMatrix_of_shiftedMean_ne_zero.md) | lemma | 726–762 | — | — | ⬜ | *not described yet* |
| 37 | [`shiftedMean_add_of_isIntMatrix`](37-shiftedMean_add_of_isIntMatrix.md) | lemma | 765–819 | — | — | ⬜ | *not described yet* |
| 38 | [`isIntMatrix_inv_siegelBracket`](38-isIntMatrix_inv_siegelBracket.md) | lemma | 822–857 | — | — | ⬜ | *not described yet* |
| 39 | [`centreCoeff_eq_zero_of_unimodular`](39-centreCoeff_eq_zero_of_unimodular.md) | theorem | 860–926 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/SingularForms/CentreCoefficients.lean`](../CentreCoefficients.lean/README.md) · [`src/Lib/Weil/MixedModel/AdaptedSplitting.lean`](../../../Weil/MixedModel/AdaptedSplitting.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Formula/StrongApproximation.lean`](../../Formula/StrongApproximation.lean/README.md) · [`src/Lib/SiegelWeil/Tower/ConstantTerm.lean`](../../Tower/ConstantTerm.lean/README.md) · [`src/Lib/SiegelWeil/Tower/LineGaussSums.lean`](../../Tower/LineGaussSums.lean/README.md) · [`src/Lib/SiegelWeil/Tower/RealConeIntegral.lean`](../../Tower/RealConeIntegral.lean/README.md) · [`src/Lib/Weil/Periods/DescentVanishing.lean`](../../../Weil/Periods/DescentVanishing.lean/README.md)
<!-- /frag:index -->
