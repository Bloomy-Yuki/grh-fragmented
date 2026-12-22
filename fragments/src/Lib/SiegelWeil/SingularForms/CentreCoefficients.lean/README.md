<!-- frag:readme file src/Lib/SiegelWeil/SingularForms/CentreCoefficients.lean -->
# `src/Lib/SiegelWeil/SingularForms/CentreCoefficients.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 914 · **Fragments:** 41 · **Reviewed:** 0/41 · **Source:** [CentreCoefficients.lean](../../../../../../src/Lib/SiegelWeil/SingularForms/CentreCoefficients.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`_root_.New.Exchange.IsAutFunction`](02-_root_.New.Exchange.IsAutFunction.md) | def | 66–69 | — | — | ⬜ | *not described yet* |
| 3 | [`isContPeriodic_radicalCentre`](03-isContPeriodic_radicalCentre.md) | lemma | 72–81 | — | — | ⬜ | *not described yet* |
| 4 | [`centreCoeff_mul_right_sub_smul`](04-centreCoeff_mul_right_sub_smul.md) | lemma | 84–95 | — | — | ⬜ | *not described yet* |
| 5 | [`centreCoeff_add`](05-centreCoeff_add.md) | lemma | 98–103 | — | — | ⬜ | *not described yet* |
| 6 | [`continuous_centreCoeff`](06-continuous_centreCoeff.md) | lemma | 106–124 | — | — | ⬜ | *not described yet* |
| 7 | [`centreCoeff_radicalCentre_mul`](07-centreCoeff_radicalCentre_mul.md) | lemma | 127–138 | — | — | ⬜ | *not described yet* |
| 8 | [`centreCoeff_rat_mul`](08-centreCoeff_rat_mul.md) | lemma | 141–165 | — | — | ⬜ | *not described yet* |
| 9 | [`centreCoeff_rat_mul_of_actsOnFrame_one`](09-centreCoeff_rat_mul_of_actsOnFrame_one.md) | lemma | 168–175 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `componentsAt`, `_root_.New.atPlaces`](10-componentsAt-and-1-more.md) | definitions | 178–201 | — | — | ⬜ | *not described yet* |
| 11 | [`IsEquivariantLift`](11-IsEquivariantLift.md) | structure | 204–229 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `atRealPlace`, `RepresentedBy`](12-atRealPlace-and-1-more.md) | definitions | 232–245 | — | — | ⬜ | *not described yet* |
| 13 | [`gram_atRealPlace`](13-gram_atRealPlace.md) | lemma | 248–257 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `symm_kAdelic`, `symm_iAdelic`, `symm_lCoord`, `symm_iCoord`, `symm_symm`, `comp_lCoord`](14-symm_kAdelic-and-5-more.md) | theorems | 260–309 | — | — | ⬜ | *not described yet* |
| 15 | [`frameStabilizer`](15-frameStabilizer.md) | def | 312–341 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `mem_frameStabilizer`, `ActsOnFrame.mul`, `ActsOnFrame.mem_frameStabilizer`](16-mem_frameStabilizer-and-2-more.md) | theorems | 344–357 | — | — | ⬜ | *not described yet* |
| 17 | [`lineShift`](17-lineShift.md) | def | 360–366 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `lineShift_add`, `lineShift_zero`, `continuous_lineShift`, `lineShift_mem`, `actsOnFrame_lineShift`](18-lineShift_add-and-4-more.md) | theorems | 369–396 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `partialMean`, `shiftedMean`](19-partialMean-and-1-more.md) | definitions | 399–412 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `shiftedMean_apply_zero`, `exists_centreCoeff_ne_zero`, `lCoord_eq_lCoord_mul_iCoord`, `actsOnFrame_lineShift_one`](20-shiftedMean_apply_zero-and-3-more.md) | theorems | 415–441 | — | — | ⬜ | *not described yet* |
| 21 | [`lineShift_mul_lineShift_symm`](21-lineShift_mul_lineShift_symm.md) | lemma | 444–458 | — | — | ⬜ | *not described yet* |
| 22 | [`centreCoeff_lineShift_symm_mul_lineShift`](22-centreCoeff_lineShift_symm_mul_lineShift.md) | lemma | 461–469 | — | — | ⬜ | *not described yet* |
| 23 | [`isContPeriodic_centreCoeff_lineShift`](23-isContPeriodic_centreCoeff_lineShift.md) | lemma | 472–481 | — | — | ⬜ | *not described yet* |
| 24 | [`continuous_partialMean`](24-continuous_partialMean.md) | lemma | 484–496 | — | — | ⬜ | *not described yet* |
| 25 | [`partialMean_add`](25-partialMean_add.md) | lemma | 499–507 | — | — | ⬜ | *not described yet* |
| 26 | [`partialMean_lineShift_symm_mul`](26-partialMean_lineShift_symm_mul.md) | lemma | 510–516 | — | — | ⬜ | *not described yet* |
| 27 | [`partialMean_radicalCentre_mul`](27-partialMean_radicalCentre_mul.md) | lemma | 519–529 | — | — | ⬜ | *not described yet* |
| 28 | [`shiftedMean_lineShift_mul`](28-shiftedMean_lineShift_mul.md) | lemma | 532–535 | — | — | ⬜ | *not described yet* |
| 29 | [`shiftedMean_symm_lineShift_mul`](29-shiftedMean_symm_lineShift_mul.md) | lemma | 538–551 | — | — | ⬜ | *not described yet* |
| 30 | [`shiftedMean_rat_add`](30-shiftedMean_rat_add.md) | lemma | 554–573 | — | — | ⬜ | *not described yet* |
| 31 | [`centreCoeff_eq_mul_of_shiftedMean_eq_smul`](31-centreCoeff_eq_mul_of_shiftedMean_eq_smul.md) | lemma | 576–604 | — | — | ⬜ | *not described yet* |
| 32 | [`shiftedMean_symm_eq_smul`](32-shiftedMean_symm_eq_smul.md) | lemma | 607–624 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `centreCoeff_eq_zero_of_shiftedMean_eq_zero`, `shiftedMean_symm_eq_zero`](33-centreCoeff_eq_zero_of_shiftedMean_eq_zero-and-1-more.md) | theorems | 627–643 | — | — | ⬜ | *not described yet* |
| 34 | [Short definitions: `ShearInvariant`, `borderedCentreCoeff`](34-ShearInvariant-and-1-more.md) | definitions | 646–678 | — | — | ⬜ | *not described yet* |
| 35 | [`radicalCentre_comp_fromBlocks`](35-radicalCentre_comp_fromBlocks.md) | lemma | 681–695 | — | — | ⬜ | *not described yet* |
| 36 | [`borderedCentreCoeff_eq_quotMean`](36-borderedCentreCoeff_eq_quotMean.md) | lemma | 698–763 | — | — | ⬜ | *not described yet* |
| 37 | [`actsOnFrame_radicalCentre_one`](37-actsOnFrame_radicalCentre_one.md) | lemma | 766–769 | — | — | ⬜ | *not described yet* |
| 38 | [`ShearInvariant.partialMean_radicalCentre_mul`](38-ShearInvariant.partialMean_radicalCentre_mul.md) | lemma | 772–811 | — | — | ⬜ | *not described yet* |
| 39 | [`ShearInvariant.borderedCentreCoeff_eq`](39-ShearInvariant.borderedCentreCoeff_eq.md) | lemma | 814–821 | — | — | ⬜ | *not described yet* |
| 40 | [`borderedCentreCoeff_radicalElement_mul`](40-borderedCentreCoeff_radicalElement_mul.md) | lemma | 824–887 | — | — | ⬜ | *not described yet* |
| 41 | [`partialMean_radicalElement_mul`](41-partialMean_radicalElement_mul.md) | lemma | 890–914 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Witt/IwasawaDecomposition.lean`](../../../Adelic/Witt/IwasawaDecomposition.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`](../../../ClassField/HeckeCharacter/SplitTameCharacters.lean/README.md) · [`src/Lib/Weil/MixedModel/ZeroTerm.lean`](../../../Weil/MixedModel/ZeroTerm.lean/README.md)

**Used by files:** [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean`](../UnimodularCoefficients.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaIntegrals.lean`](../../../Weil/DualPair/ThetaIntegrals.lean/README.md)
<!-- /frag:index -->
