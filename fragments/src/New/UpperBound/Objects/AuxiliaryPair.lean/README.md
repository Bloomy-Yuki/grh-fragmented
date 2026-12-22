<!-- frag:readme file src/New/UpperBound/Objects/AuxiliaryPair.lean -->
# `src/New/UpperBound/Objects/AuxiliaryPair.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1233 · **Fragments:** 58 · **Reviewed:** 0/58 · **Source:** [AuxiliaryPair.lean](../../../../../../src/New/UpperBound/Objects/AuxiliaryPair.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–85 | — | — | ⬜ | *not described yet* |
| 2 | [`LevelPlaces.ChosenGL`](02-LevelPlaces.ChosenGL.md) | abbrev | 88–90 | — | — | ⬜ | *not described yet* |
| 3 | [`firstBlockHom`](03-firstBlockHom.md) | def | 93–105 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `firstBlockHom_apply_inl`, `firstBlockHom_apply_inr`](04-firstBlockHom_apply_inl-and-1-more.md) | theorems | 108–115 | — | — | ⬜ | *not described yet* |
| 5 | [`descentResidueLevel`](05-descentResidueLevel.md) | def | 118–125 | — | — | ⬜ | *not described yet* |
| 6 | [`mem_descentResidueLevel_iff`](06-mem_descentResidueLevel_iff.md) | lemma | 128–140 | — | — | ⬜ | *not described yet* |
| 7 | [`firstBlockHom_conj_apply_inr`](07-firstBlockHom_conj_apply_inr.md) | lemma | 143–148 | — | — | ⬜ | *not described yet* |
| 8 | [`firstBlockHom_conj_mem_descentResidueLevel`](08-firstBlockHom_conj_mem_descentResidueLevel.md) | lemma | 151–174 | — | — | ⬜ | *not described yet* |
| 9 | [`DescentPair`](09-DescentPair.md) | structure | 177–212 | — | — | ⬜ | *not described yet* |
| 10 | [`levelGroup`](10-levelGroup.md) | abbrev | 215–226 | — | — | ⬜ | *not described yet* |
| 11 | [`residueBlockDatum`](11-residueBlockDatum.md) | def | 229–237 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `columnCount`, `detExp`](12-columnCount-and-1-more.md) | definitions | 240–247 | — | — | ⬜ | *not described yet* |
| 13 | [`residueLevelChar`](13-residueLevelChar.md) | def | 250–262 | — | — | ⬜ | *not described yet* |
| 14 | [`residueLevelChar_apply`](14-residueLevelChar_apply.md) | lemma | 265–271 | — | — | ⬜ | *not described yet* |
| 15 | [`residueLevelChar_firstBlockHom_conj`](15-residueLevelChar_firstBlockHom_conj.md) | lemma | 274–283 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `levelChar`, `FormV`](16-levelChar-and-1-more.md) | definitions | 286–296 | — | — | ⬜ | *not described yet* |
| 17 | [`chosenGLRep`](17-chosenGLRep.md) | def | 299–311 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `formAction`, `tensorPoly`](18-formAction-and-1-more.md) | definitions | 314–331 | — | — | ⬜ | *not described yet* |
| 19 | [`tensorPoly_vecMulVec`](19-tensorPoly_vecMulVec.md) | lemma | 334–346 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `fockPoly`, `charW`, `charV`, `pairThetaKernel`, `blockDatum`, `fockDatum`, `conjKernel`](20-fockPoly-and-6-more.md) | definitions | 349–400 | — | — | ⬜ | *not described yet* |
| 21 | [`normalizedDescent`](21-normalizedDescent.md) | def | 403–412 | — | — | ⬜ | *not described yet* |
| 22 | [`heckePolyOnForms`](22-heckePolyOnForms.md) | def | 415–426 | — | — | ⬜ | *not described yet* |
| 23 | [`heckePolyOnForms_eq_smul`](23-heckePolyOnForms_eq_smul.md) | lemma | 429–443 | — | — | ⬜ | *not described yet* |
| 24 | [Short definitions: `rankDiff`, `liftHeckeRoot`](24-rankDiff-and-1-more.md) | definitions | 446–452 | — | — | ⬜ | *not described yet* |
| 25 | [`HasLiftHeckePolynomial`](25-HasLiftHeckePolynomial.md) | def | 455–469 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `LevelPlaces.TwistGL`, `instance : Fintype (S.TwistGL n)`, `LevelPlaces.twistResidue`](26-LevelPlaces.TwistGL-and-2-more.md) | definitions | 472–503 | — | — | ⬜ | *not described yet* |
| 27 | [Short theorems: `LevelPlaces.twistResidue_inl`, `LevelPlaces.twistResidue_inr`](27-LevelPlaces.twistResidue_inl-and-1-more.md) | theorems | 506–514 | — | — | ⬜ | *not described yet* |
| 28 | [`LevelPlaces.twistResidueLift`](28-LevelPlaces.twistResidueLift.md) | def | 517–519 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `LevelPlaces.reduceFamily_twistResidueLift`, `LevelPlaces.reduceAt_twistResidueLift_inl`, `LevelPlaces.reduceAt_twistResidueLift_inr`](29-LevelPlaces.reduceFamily_twistResidueLift-and-2-more.md) | theorems | 522–538 | — | — | ⬜ | *not described yet* |
| 30 | [`DescentPair.identityBlockIndicator`](30-DescentPair.identityBlockIndicator.md) | def | 541–552 | — | — | ⬜ | *not described yet* |
| 31 | [`DescentPair.charV_detFin_eq_prod`](31-DescentPair.charV_detFin_eq_prod.md) | lemma | 555–562 | — | — | ⬜ | *not described yet* |
| 32 | [`DescentPair.residueBlockDatum_eq_sum`](32-DescentPair.residueBlockDatum_eq_sum.md) | lemma | 565–591 | — | — | ⬜ | *not described yet* |
| 33 | [`DescentPair.blockDatum_eq_sum_modDatum`](33-DescentPair.blockDatum_eq_sum_modDatum.md) | lemma | 594–626 | — | — | ⬜ | *not described yet* |
| 34 | [`DescentPair.residueBlockDatum_inv_mul_mul`](34-DescentPair.residueBlockDatum_inv_mul_mul.md) | lemma | 629–671 | — | — | ⬜ | *not described yet* |
| 35 | [`DescentPair.omega_blockDatum_eq_smul`](35-DescentPair.omega_blockDatum_eq_smul.md) | lemma | 674–727 | — | — | ⬜ | *not described yet* |
| 36 | [`paramV`](36-paramV.md) | def | 730–752 | — | — | ⬜ | *not described yet* |
| 37 | [`isHCParam_paramV`](37-isHCParam_paramV.md) | lemma | 755–759 | — | — | ⬜ | *not described yet* |
| 38 | [`FitsParams`](38-FitsParams.md) | structure | 762–780 | — | — | ⬜ | *not described yet* |
| 39 | [`_root_.New.fockRowSubst`](39-_root_.New.fockRowSubst.md) | def | 783–792 | — | — | ⬜ | *not described yet* |
| 40 | [`_root_.New.realPairWeil_one_polyVector`](40-_root_.New.realPairWeil_one_polyVector.md) | lemma | 795–805 | — | — | ⬜ | *not described yet* |
| 41 | [`_root_.New.fockRowSubst_fockLetters`](41-_root_.New.fockRowSubst_fockLetters.md) | lemma | 808–829 | — | — | ⬜ | *not described yet* |
| 42 | [`_root_.New.realPairWeil_fockLetters`](42-_root_.New.realPairWeil_fockLetters.md) | lemma | 832–842 | — | — | ⬜ | *not described yet* |
| 43 | [`fockRowSubst_tensorPoly`](43-fockRowSubst_tensorPoly.md) | lemma | 845–862 | — | — | ⬜ | *not described yet* |
| 44 | [`realPairWeil_fockPoly`](44-realPairWeil_fockPoly.md) | lemma | 865–885 | — | — | ⬜ | *not described yet* |
| 45 | [`productOfMinors`](45-productOfMinors.md) | def | 888–899 | — | — | ⬜ | *not described yet* |
| 46 | [`decreasingPosition_paramV`](46-decreasingPosition_paramV.md) | lemma | 902–916 | — | — | ⬜ | *not described yet* |
| 47 | [`fockPoly_highestVector`](47-fockPoly_highestVector.md) | lemma | 919–938 | — | — | ⬜ | *not described yet* |
| 48 | [`FitsParams.isJointHighest_productOfMinors`](48-FitsParams.isJointHighest_productOfMinors.md) | lemma | 941–985 | — | — | ⬜ | *not described yet* |
| 49 | [`FitsParams.lowestKType_eq_staircaseWeight`](49-FitsParams.lowestKType_eq_staircaseWeight.md) | lemma | 988–1021 | — | — | ⬜ | *not described yet* |
| 50 | [`FitsParams.isJointHarmonic_productOfMinors`](50-FitsParams.isJointHarmonic_productOfMinors.md) | lemma | 1024–1033 | — | — | ⬜ | *not described yet* |
| 51 | [`FitsParams.exists_isJointHarmonic`](51-FitsParams.exists_isJointHarmonic.md) | lemma | 1036–1056 | — | — | ⬜ | *not described yet* |
| 52 | [`FitsParams.isEdge`](52-FitsParams.isEdge.md) | lemma | 1059–1074 | — | — | ⬜ | *not described yet* |
| 53 | [`omega_fockDatum_star`](53-omega_fockDatum_star.md) | lemma | 1077–1097 | — | — | ⬜ | *not described yet* |
| 54 | [`conjKernel_equivariant`](54-conjKernel_equivariant.md) | lemma | 1100–1126 | — | — | ⬜ | *not described yet* |
| 55 | [`normalizedDescent_eq_smul_star_lift_swap`](55-normalizedDescent_eq_smul_star_lift_swap.md) | lemma | 1129–1174 | — | — | ⬜ | *not described yet* |
| 56 | [`ker_reductionGL_eq`](56-ker_reductionGL_eq.md) | lemma | 1177–1203 | — | — | ⬜ | *not described yet* |
| 57 | [`card_levelModulus_residueRing`](57-card_levelModulus_residueRing.md) | lemma | 1206–1215 | — | — | ⬜ | *not described yet* |
| 58 | [`card_GL_levelModulus`](58-card_GL_levelModulus.md) | lemma | 1218–1233 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/AutomorphicAsAlgebraic.lean`](../../../../Lib/Adelic/AutomorphicForms/AutomorphicAsAlgebraic.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/TameModulus.lean`](../../../../Lib/ClassField/HeckeCharacter/TameModulus.lean/README.md) · [`src/Lib/GLn/Dual.lean`](../../../../Lib/GLn/Dual.lean/README.md) · [`src/Lib/General/Algebra/LevelModulus.lean`](../../../../Lib/General/Algebra/LevelModulus.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeTransfer.lean`](../../../../Lib/Weil/Unramified/HeckeTransfer.lean/README.md)

**Used by files:** [`src/New/Determinant/Norms/VectorKernel.lean`](../../../Determinant/Norms/VectorKernel.lean/README.md) · [`src/New/OneLift/FalseLifts/BottomOfTower.lean`](../../../OneLift/FalseLifts/BottomOfTower.lean/README.md) · [`src/New/OneLift/TestedForms.lean`](../../../OneLift/TestedForms.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../Rows.lean/README.md)
<!-- /frag:index -->
