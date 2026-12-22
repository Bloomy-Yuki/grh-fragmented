<!-- frag:readme file src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean -->
# `src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 469 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [SplitTameCharacters.lean](../../../../../../src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [`AutChar.HasWeight.of_weight_eq`](02-AutChar.HasWeight.of_weight_eq.md) | lemma | 61–65 | — | — | ⬜ | *not described yet* |
| 3 | [`AutChar.HasWeight.exists_baseChange_finPart_locIdele`](03-AutChar.HasWeight.exists_baseChange_finPart_locIdele.md) | lemma | 68–110 | — | — | ⬜ | *not described yet* |
| 4 | [`AutChar.HasWeight.baseChange_finPart_locIdele`](04-AutChar.HasWeight.baseChange_finPart_locIdele.md) | lemma | 113–126 | — | — | ⬜ | *not described yet* |
| 5 | [`AutChar.HasWeight.baseChange_finPart_locIdele_eq_one`](05-AutChar.HasWeight.baseChange_finPart_locIdele_eq_one.md) | lemma | 129–140 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `upsilonU1_hasWeight`, `hasWeight_upsilonU1_zpow`, `hasWeight_upsilonU1_pow`, `_root_.New.AutChar.HasWeight.mul_upsilonU1_pow`, `_root_.New.AutChar.HasWeight.hasWeight_rankTwist`](06-upsilonU1_hasWeight-and-4-more.md) | definitions | 143–186 | — | — | ⬜ | *not described yet* |
| 7 | [`baseChange_upsilonU1`](07-baseChange_upsilonU1.md) | lemma | 189–203 | — | — | ⬜ | *not described yet* |
| 8 | [`SplitTameChar`](08-SplitTameChar.md) | structure | 206–243 | — | — | ⬜ | *not described yet* |
| 9 | [`ReadsAt`](09-ReadsAt.md) | structure | 246–267 | — | — | ⬜ | *not described yet* |
| 10 | [`localChar`](10-localChar.md) | def | 270–279 | — | — | ⬜ | *not described yet* |
| 11 | [`ReadsAt.star`](11-ReadsAt.star.md) | lemma | 282–299 | — | — | ⬜ | *not described yet* |
| 12 | [`SplitTameChar.readsAt`](12-SplitTameChar.readsAt.md) | lemma | 302–309 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `residueAt`, `namedVector`, `localDatum`, `thetaIntegral`](13-residueAt-and-3-more.md) | definitions | 312–337 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `evalPlaces_mem_O`, `isUnit_iff_residueAt_ne_zero`, `residueAt_eq_zero`](14-evalPlaces_mem_O-and-2-more.md) | theorems | 340–359 | — | — | ⬜ | *not described yet* |
| 15 | [`isIntegralUnit_iff_v_eq_one`](15-isIntegralUnit_iff_v_eq_one.md) | lemma | 362–374 | — | — | ⬜ | *not described yet* |
| 16 | [`semilocalChar`](16-semilocalChar.md) | abbrev | 377–382 | — | — | ⬜ | *not described yet* |
| 17 | [`localChar_apply_of_isUnit`](17-localChar_apply_of_isUnit.md) | lemma | 385–408 | — | — | ⬜ | *not described yet* |
| 18 | [`character_apply_of_integral`](18-character_apply_of_integral.md) | lemma | 411–433 | — | — | ⬜ | *not described yet* |
| 19 | [`tameLocalChar`](19-tameLocalChar.md) | instance | 436–469 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/SemilocalProducts.lean`](../../../Adelic/Adeles/SemilocalProducts.lean/README.md) · [`src/Lib/Weil/DualPair/Defs.lean`](../../../Weil/DualPair/Defs.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Avatar/HeckeBaseChange.lean`](../../Avatar/HeckeBaseChange.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/SplittingCharacters.lean`](../SplittingCharacters.lean/README.md) · [`src/Lib/SiegelWeil/SingularForms/CentreCoefficients.lean`](../../../SiegelWeil/SingularForms/CentreCoefficients.lean/README.md) · [`src/Lib/SiegelWeil/Tower/LineTerms.lean`](../../../SiegelWeil/Tower/LineTerms.lean/README.md) · [`src/New/Reduction/Data/LevelAndTwists.lean`](../../../../New/Reduction/Data/LevelAndTwists.lean/README.md) · [`src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean`](../../../../New/UpperBound/Kernels/JetConjugatesAndBounds.lean/README.md) · [`src/New/UpperBound/Objects/LiftLawsModuloN.lean`](../../../../New/UpperBound/Objects/LiftLawsModuloN.lean/README.md)
<!-- /frag:index -->
