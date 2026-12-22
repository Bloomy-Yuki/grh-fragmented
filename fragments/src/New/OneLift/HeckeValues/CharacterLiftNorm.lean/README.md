<!-- frag:readme file src/New/OneLift/HeckeValues/CharacterLiftNorm.lean -->
# `src/New/OneLift/HeckeValues/CharacterLiftNorm.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 642 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [CharacterLiftNorm.lean](../../../../../../src/New/OneLift/HeckeValues/CharacterLiftNorm.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `HasLiftRank`, `HasEmptyRow`, `rowLengthSum`, `denomBound`](02-HasLiftRank-and-3-more.md) | definitions | 66–83 | — | — | ⬜ | *not described yet* |
| 3 | [`lValueData`](03-lValueData.md) | abbrev | 86–99 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `trivialLift`, `algPart`, `integralAlgebraicPart`](04-trivialLift-and-2-more.md) | definitions | 102–126 | — | — | ⬜ | *not described yet* |
| 5 | [`LValueData.isForm_const_one`](05-LValueData.isForm_const_one.md) | lemma | 129–164 | — | — | ⬜ | *not described yet* |
| 6 | [`LValueData.constForm`](06-LValueData.constForm.md) | def | 167–169 | — | — | ⬜ | *not described yet* |
| 7 | [`LValueData.trivialLift_eq_smul_thetaLift`](07-LValueData.trivialLift_eq_smul_thetaLift.md) | theorem | 172–200 | — | — | ⬜ | *not described yet* |
| 8 | [`LValueData.lift_fockDatum_const_one`](08-LValueData.lift_fockDatum_const_one.md) | lemma | 203–224 | — | — | ⬜ | *not described yet* |
| 9 | [`LValueData.hasLiftHeckePolynomial_trivialLift`](09-LValueData.hasLiftHeckePolynomial_trivialLift.md) | lemma | 227–251 | — | — | ⬜ | *not described yet* |
| 10 | [`LValueData.index_rangeParabolic_incl`](10-LValueData.index_rangeParabolic_incl.md) | lemma | 254–272 | — | — | ⬜ | *not described yet* |
| 11 | [`LValueData.index_stabilizer_inclMatrix_col`](11-LValueData.index_stabilizer_inclMatrix_col.md) | lemma | 275–284 | — | — | ⬜ | *not described yet* |
| 12 | [`fockPairing_rename_rename`](12-fockPairing_rename_rename.md) | lemma | 287–292 | — | — | ⬜ | *not described yet* |
| 13 | [`LValueData.fockPairing_fockPoly_highestVector`](13-LValueData.fockPairing_fockPoly_highestVector.md) | lemma | 295–324 | — | — | ⬜ | *not described yet* |
| 14 | [`natCard_GL_unit_resField`](14-natCard_GL_unit_resField.md) | lemma | 326–331 | — | — | ⬜ | *not described yet* |
| 15 | [`LValueData.stdLevelIndex_chosenLevel`](15-LValueData.stdLevelIndex_chosenLevel.md) | lemma | 334–340 | — | — | ⬜ | *not described yet* |
| 16 | [`LValueData.relIndex_descentResidueLevel`](16-LValueData.relIndex_descentResidueLevel.md) | lemma | 343–359 | — | — | ⬜ | *not described yet* |
| 17 | [`LValueData.blockMeanSquare`](17-LValueData.blockMeanSquare.md) | def | 362–368 | — | — | ⬜ | *not described yet* |
| 18 | [`LValueData.blockMass_eq_blockMeanSquare_div`](18-LValueData.blockMass_eq_blockMeanSquare_div.md) | lemma | 371–397 | — | — | ⬜ | *not described yet* |
| 19 | [`LValueData.isSharp_blockDatum`](19-LValueData.isSharp_blockDatum.md) | lemma | 400–412 | — | — | ⬜ | *not described yet* |
| 20 | [`LValueData.blockMeanSquare_mul_relIndex_mul_prod_eq_pow`](20-LValueData.blockMeanSquare_mul_relIndex_mul_prod_eq_pow.md) | lemma | 415–452 | — | — | ⬜ | *not described yet* |
| 21 | [`LValueData.integral_fockInner_realPairWeil`](21-LValueData.integral_fockInner_realPairWeil.md) | lemma | 455–488 | — | — | ⬜ | *not described yet* |
| 22 | [`LValueData.inner_thetaLift_constForm_self`](22-LValueData.inner_thetaLift_constForm_self.md) | theorem | 491–552 | — | — | ⬜ | *not described yet* |
| 23 | [`eulerProd_placeSign_ne_zero`](23-eulerProd_placeSign_ne_zero.md) | lemma | 555–560 | — | — | ⬜ | *not described yet* |
| 24 | [`LValueData.eulerProd_indicator_placeSign`](24-LValueData.eulerProd_indicator_placeSign.md) | lemma | 563–593 | — | — | ⬜ | *not described yet* |
| 25 | [`LValueData.inner_trivialLift_self_eq_L`](25-LValueData.inner_trivialLift_self_eq_L.md) | lemma | 596–642 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Determinant/Norms/AdjointThetaLift.lean`](../../../Determinant/Norms/AdjointThetaLift.lean/README.md)

**Used by files:** [`src/New/Determinant/Twist/FitTwists.lean`](../../../Determinant/Twist/FitTwists.lean/README.md) · [`src/New/OneLift/HeckeValues/CentralAction.lean`](../CentralAction.lean/README.md)
<!-- /frag:index -->
