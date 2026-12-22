<!-- frag:readme file src/Lib/Weil/DualPair/Defs.lean -->
# `src/Lib/Weil/DualPair/Defs.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 794 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [Defs.lean](../../../../../../src/Lib/Weil/DualPair/Defs.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–72 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `homSigns`, `matrixToVec`, `vecToMatrix`](02-homSigns-and-2-more.md) | definitions | 75–87 | — | — | ⬜ | *not described yet* |
| 3 | [`stdForm_homSigns`](03-stdForm_homSigns.md) | lemma | 90–100 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `G.onHom`, `G.det`, `detFin`](04-G.onHom-and-2-more.md) | definitions | 103–122 | — | — | ⬜ | *not described yet* |
| 5 | [`Space.hom`](05-Space.hom.md) | def | 125–141 | — | — | ⬜ | *not described yet* |
| 6 | [`WeilData.upsilonU1`](06-WeilData.upsilonU1.md) | def | 144–149 | — | — | ⬜ | *not described yet* |
| 7 | [`WeilData.upsilonU1_apply`](07-WeilData.upsilonU1_apply.md) | lemma | 152–156 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `AutChar.spaceChar`, `rankTwist`, `stdChar`](08-AutChar.spaceChar-and-2-more.md) | definitions | 159–174 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `stdChar_sum`, `stdChar_neg`](09-stdChar_sum-and-1-more.md) | theorems | 177–188 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `pairChar`, `pairWeil`, `pairTheta`](10-pairChar-and-2-more.md) | definitions | 191–209 | — | — | ⬜ | *not described yet* |
| 11 | [`Modulus`](11-Modulus.md) | structure | 212–234 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `ResidueRing`, `instance : Fintype 𝔪.ResidueRing`, `instance : DecidableEq 𝔪.ResidueRing`, `places`, `instance : Finite 𝔪.places`, `reduction`](12-ResidueRing-and-5-more.md) | definitions | 237–265 | — | — | ⬜ | *not described yet* |
| 13 | [`liftFn`](13-liftFn.md) | def | 268–283 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `modDatum`, `modKernel`](14-modDatum-and-1-more.md) | definitions | 286–307 | — | — | ⬜ | *not described yet* |
| 15 | [`stdKernel`](15-stdKernel.md) | abbrev | 310–318 | — | — | ⬜ | *not described yet* |
| 16 | [`IsGenerator`](16-IsGenerator.md) | structure | 321–354 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_generator`](17-exists_generator.md) | lemma | 357–361 | — | — | ⬜ | *not described yet* |
| 18 | [`generator`](18-generator.md) | def | 364–368 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `isGenerator_generator`, `isConjDisjoint_places`, `reduction_algebraMap`, `reduction_surjective`](19-isGenerator_generator-and-3-more.md) | theorems | 371–387 | — | — | ⬜ | *not described yet* |
| 20 | [`isValuationPair_residueRing`](20-isValuationPair_residueRing.md) | lemma | 390–401 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `generator_mem`, `generator_apply_of_notMem`, `reduction_eq_zero_iff_generator_inv_mul_mem`, `generator_spec`, `valued_generator`, `reduction_eq_zero_iff`](21-generator_mem-and-5-more.md) | theorems | 404–436 | — | — | ⬜ | *not described yet* |
| 22 | [`reduction_congr`](22-reduction_congr.md) | lemma | 439–451 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `reduction_idem_mul`, `liftFn_one`](23-reduction_idem_mul-and-1-more.md) | theorems | 454–472 | — | — | ⬜ | *not described yet* |
| 24 | [`liftFn_single`](24-liftFn_single.md) | lemma | 475–506 | — | — | ⬜ | *not described yet* |
| 25 | [`liftFn_reduction_add`](25-liftFn_reduction_add.md) | lemma | 509–527 | — | — | ⬜ | *not described yet* |
| 26 | [`apply_reduction_eq_of_algebraMap`](26-apply_reduction_eq_of_algebraMap.md) | lemma | 530–543 | — | — | ⬜ | *not described yet* |
| 27 | [`factor_reduction`](27-factor_reduction.md) | lemma | 546–553 | — | — | ⬜ | *not described yet* |
| 28 | [`isSchwartzBruhat_liftFn`](28-isSchwartzBruhat_liftFn.md) | instance | 556–578 | — | — | ⬜ | *not described yet* |
| 29 | [`localInner_liftFn`](29-localInner_liftFn.md) | lemma | 581–620 | — | — | ⬜ | *not described yet* |
| 30 | [`exists_isPrimitive_addChar`](30-exists_isPrimitive_addChar.md) | lemma | 623–635 | — | — | ⬜ | *not described yet* |
| 31 | [`primAddChar`](31-primAddChar.md) | def | 638–642 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `primAddChar_reduction`, `isPrimitive_primAddChar`](32-primAddChar_reduction-and-1-more.md) | theorems | 645–658 | — | — | ⬜ | *not described yet* |
| 33 | [`rho_star_idem_smul_projOn`](33-rho_star_idem_smul_projOn.md) | lemma | 661–682 | — | — | ⬜ | *not described yet* |
| 34 | [`schrodingerOp_char_eq_translate_projOn`](34-schrodingerOp_char_eq_translate_projOn.md) | lemma | 685–714 | — | — | ⬜ | *not described yet* |
| 35 | [`schrodingerOp_single_eq_mean_translate_projOn`](35-schrodingerOp_single_eq_mean_translate_projOn.md) | lemma | 717–755 | — | — | ⬜ | *not described yet* |
| 36 | [`hom_point_inv_mul_kronecker`](36-hom_point_inv_mul_kronecker.md) | lemma | 758–782 | — | — | ⬜ | *not described yet* |
| 37 | [`instance : Invertible V.J`](37-instance-Invertible-V.J.md) | instance | 785–794 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/MixedModel/NamedData.lean`](../../MixedModel/NamedData.lean/README.md)

**Used by files:** [`src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`](../../../ClassField/HeckeCharacter/SplitTameCharacters.lean/README.md) · [`src/Lib/General/LinearAlgebra/BlockEmbeddings.lean`](../../../General/LinearAlgebra/BlockEmbeddings.lean/README.md) · [`src/Lib/Weil/Construction/ThetaJets.lean`](../../Construction/ThetaJets.lean/README.md) · [`src/Lib/Weil/DualPair/ShortIsotropicVectors.lean`](../ShortIsotropicVectors.lean/README.md)
<!-- /frag:index -->
