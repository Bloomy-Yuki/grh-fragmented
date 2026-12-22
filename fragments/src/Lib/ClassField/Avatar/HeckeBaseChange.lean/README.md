<!-- frag:readme file src/Lib/ClassField/Avatar/HeckeBaseChange.lean -->
# `src/Lib/ClassField/Avatar/HeckeBaseChange.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 480 · **Fragments:** 21 · **Reviewed:** 0/21 · **Source:** [HeckeBaseChange.lean](../../../../../../src/Lib/ClassField/Avatar/HeckeBaseChange.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`WeilData.charUnramifiedAt_upsilon`](02-WeilData.charUnramifiedAt_upsilon.md) | lemma | 68–70 | — | — | ⬜ | *not described yet* |
| 3 | [`AutChar.L`](03-AutChar.L.md) | def | 73–76 | — | — | ⬜ | *not described yet* |
| 4 | [`baseChange_mul_upsilon_zpow_inv_apply`](04-baseChange_mul_upsilon_zpow_inv_apply.md) | lemma | 79–109 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `spaceChar_apply_of_snd_eq_one`, `L_ne_zero`](05-spaceChar_apply_of_snd_eq_one-and-1-more.md) | theorems | 112–131 | — | — | ⬜ | *not described yet* |
| 6 | [`charUnramifiedAt`](06-charUnramifiedAt.md) | lemma | 134–143 | — | — | ⬜ | *not described yet* |
| 7 | [`atUniformizer_star`](07-atUniformizer_star.md) | lemma | 146–165 | — | — | ⬜ | *not described yet* |
| 8 | [`L_inv`](08-L_inv.md) | theorem | 168–198 | — | — | ⬜ | *not described yet* |
| 9 | [`toAlgebraic`](09-toAlgebraic.md) | def | 201–223 | — | — | ⬜ | *not described yet* |
| 10 | [`charUnramifiedAt_toAlgebraic`](10-charUnramifiedAt_toAlgebraic.md) | lemma | 226–237 | — | — | ⬜ | *not described yet* |
| 11 | [`prod_norm_zpow`](11-prod_norm_zpow.md) | lemma | 240–273 | — | — | ⬜ | *not described yet* |
| 12 | [`AlgHeckeChar.baseChange`](12-AlgHeckeChar.baseChange.md) | def | 276–291 | — | — | ⬜ | *not described yet* |
| 13 | [`Selmer.continuous_cyclotomicCharIn`](13-Selmer.continuous_cyclotomicCharIn.md) | lemma | 294–297 | — | — | ⬜ | *not described yet* |
| 14 | [`scalarRep`](14-scalarRep.md) | def | 300–302 | — | — | ⬜ | *not described yet* |
| 15 | [`decompRep_scalarRep_cyclotomicCharIn_pow_mul`](15-decompRep_scalarRep_cyclotomicCharIn_pow_mul.md) | lemma | 305–316 | — | — | ⬜ | *not described yet* |
| 16 | [`decompRep_scalarRep_eq_cyclotomicCharIn_pow_mul`](16-decompRep_scalarRep_eq_cyclotomicCharIn_pow_mul.md) | lemma | 319–328 | — | — | ⬜ | *not described yet* |
| 17 | [`isGoodAt_scalarRep_cyclotomicCharIn_pow_mul`](17-isGoodAt_scalarRep_cyclotomicCharIn_pow_mul.md) | lemma | 331–340 | — | — | ⬜ | *not described yet* |
| 18 | [`hasJumpsAt_scalarRep_cyclotomicCharIn_pow_mul`](18-hasJumpsAt_scalarRep_cyclotomicCharIn_pow_mul.md) | lemma | 343–354 | — | — | ⬜ | *not described yet* |
| 19 | [`polyKillsAt_scalarRep_cyclotomicCharIn_pow_mul`](19-polyKillsAt_scalarRep_cyclotomicCharIn_pow_mul.md) | lemma | 357–401 | — | — | ⬜ | *not described yet* |
| 20 | [`map_heckePoly`](20-map_heckePoly.md) | lemma | 404–408 | — | — | ⬜ | *not described yet* |
| 21 | [`Variety.exists_twist_algHeckeChar`](21-Variety.exists_twist_algHeckeChar.md) | lemma | 411–480 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/HeckeCharacter/AlgebraicValues.lean`](../../HeckeCharacter/AlgebraicValues.lean/README.md) · [`src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`](../../HeckeCharacter/SplitTameCharacters.lean/README.md) · [`src/Lib/PadicHodge/Characters.lean`](../../../PadicHodge/Characters.lean/README.md) · [`src/Lib/PadicHodge/Limit/CrystallineLimit.lean`](../../../PadicHodge/Limit/CrystallineLimit.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/SeedRepresentation.lean`](../../../GaloisRep/Main/SeedRepresentation.lean/README.md) · [`src/Lib/SiegelWeil/Tower/FiniteTateIntegral.lean`](../../../SiegelWeil/Tower/FiniteTateIntegral.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeTransfer.lean`](../../../Weil/Unramified/HeckeTransfer.lean/README.md) · [`src/New/UpperBound/Objects/Columns.lean`](../../../../New/UpperBound/Objects/Columns.lean/README.md)
<!-- /frag:index -->
