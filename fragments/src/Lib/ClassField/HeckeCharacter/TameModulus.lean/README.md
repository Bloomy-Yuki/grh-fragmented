<!-- frag:readme file src/Lib/ClassField/HeckeCharacter/TameModulus.lean -->
# `src/Lib/ClassField/HeckeCharacter/TameModulus.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 470 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [TameModulus.lean](../../../../../../src/Lib/ClassField/HeckeCharacter/TameModulus.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`apply_det_eq_prod`](02-apply_det_eq_prod.md) | lemma | 60–82 | — | — | ⬜ | *not described yet* |
| 3 | [`apply_det_eq_one`](03-apply_det_eq_one.md) | lemma | 85–93 | — | — | ⬜ | *not described yet* |
| 4 | [`apply_det_eq_one_of_supportedOn`](04-apply_det_eq_one_of_supportedOn.md) | lemma | 96–113 | — | — | ⬜ | *not described yet* |
| 5 | [`upsilonU1_detFin_eq_one_of_mem_stdLevel`](05-upsilonU1_detFin_eq_one_of_mem_stdLevel.md) | lemma | 116–137 | — | — | ⬜ | *not described yet* |
| 6 | [`spaceChar_rankTwist`](06-spaceChar_rankTwist.md) | lemma | 140–146 | — | — | ⬜ | *not described yet* |
| 7 | [`atPlaces_eq_one_of_mem_trivialOn`](07-atPlaces_eq_one_of_mem_trivialOn.md) | lemma | 149–154 | — | — | ⬜ | *not described yet* |
| 8 | [`localChar_det`](08-localChar_det.md) | lemma | 157–180 | — | — | ⬜ | *not described yet* |
| 9 | [`SplitTameChar.exists_atPlaces_eq`](09-SplitTameChar.exists_atPlaces_eq.md) | lemma | 183–194 | — | — | ⬜ | *not described yet* |
| 10 | [`SplitTameChar.character_detFin_eq_of_mem_stdLevel`](10-SplitTameChar.character_detFin_eq_of_mem_stdLevel.md) | lemma | 197–206 | — | — | ⬜ | *not described yet* |
| 11 | [`Rows.exists_reductionGL_eq`](11-Rows.exists_reductionGL_eq.md) | lemma | 209–266 | — | — | ⬜ | *not described yet* |
| 12 | [`Rows.liftMod`](12-Rows.liftMod.md) | def | 269–271 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `Rows.reductionGL_liftMod`, `Rows.reductionGL_surjective`](13-Rows.reductionGL_liftMod-and-1-more.md) | theorems | 274–281 | — | — | ⬜ | *not described yet* |
| 14 | [`Modulus.levelOfSubgroup`](14-Modulus.levelOfSubgroup.md) | abbrev | 284–288 | — | — | ⬜ | *not described yet* |
| 15 | [`Modulus.principalLevel_le_levelOfSubgroup`](15-Modulus.principalLevel_le_levelOfSubgroup.md) | lemma | 291–300 | — | — | ⬜ | *not described yet* |
| 16 | [`instance : IsLevel (𝔪.levelOfSubgroup H)`](16-instance-IsLevel-m.levelOfSubgroup-H.md) | instance | 303–308 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `Modulus.stdLevelIndex_levelOfSubgroup`, `Modulus.mem_principalLevel_iff`](17-Modulus.stdLevelIndex_levelOfSubgroup-and-1-more.md) | theorems | 311–325 | — | — | ⬜ | *not described yet* |
| 18 | [`Modulus.charOfTamePart`](18-Modulus.charOfTamePart.md) | def | 328–347 | — | — | ⬜ | *not described yet* |
| 19 | [`Exchange.IsTameFor`](19-Exchange.IsTameFor.md) | def | 350–357 | — | — | ⬜ | *not described yet* |
| 20 | [`AutChar.HasWeight.apply_det_eq_charOfTamePart`](20-AutChar.HasWeight.apply_det_eq_charOfTamePart.md) | lemma | 360–375 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `inv`, `mul`](21-inv-and-1-more.md) | theorems | 378–392 | — | — | ⬜ | *not described yet* |
| 22 | [`apply_det`](22-apply_det.md) | lemma | 395–403 | — | — | ⬜ | *not described yet* |
| 23 | [`SplitTameChar.invOnUnits_mul_finPart_div_star_eq_one`](23-SplitTameChar.invOnUnits_mul_finPart_div_star_eq_one.md) | lemma | 406–443 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_idele_star_eq_uniformizer`](24-exists_idele_star_eq_uniformizer.md) | lemma | 446–470 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/HeckeCharacter/SplittingCharacters.lean`](../SplittingCharacters.lean/README.md) · [`src/Lib/SiegelWeil/SingularForms/CentreCoefficients.lean`](../../../SiegelWeil/SingularForms/CentreCoefficients.lean/README.md) · [`src/Lib/Weil/DualPair/KernelDecay.lean`](../../../Weil/DualPair/KernelDecay.lean/README.md) · [`src/Lib/Weil/DualPair/KernelLaws.lean`](../../../Weil/DualPair/KernelLaws.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Tower/FiniteTateIntegral.lean`](../../../SiegelWeil/Tower/FiniteTateIntegral.lean/README.md) · [`src/Lib/SiegelWeil/Tower/LineGaussSums.lean`](../../../SiegelWeil/Tower/LineGaussSums.lean/README.md) · [`src/Lib/SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean`](../../../SiegelWeil/UnramifiedSeries/VacuumCoefficients.lean/README.md) · [`src/Lib/Weil/DualPair/HolomorphicData.lean`](../../../Weil/DualPair/HolomorphicData.lean/README.md) · [`src/Lib/Weil/MixedModel/TargetZeroTerm.lean`](../../../Weil/MixedModel/TargetZeroTerm.lean/README.md) · [`src/New/UpperBound/Objects/AuxiliaryPair.lean`](../../../../New/UpperBound/Objects/AuxiliaryPair.lean/README.md) · [`src/New/UpperBound/Objects/Columns.lean`](../../../../New/UpperBound/Objects/Columns.lean/README.md)
<!-- /frag:index -->
