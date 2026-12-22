<!-- frag:readme file src/Lib/Adelic/Adeles/LocalFactors.lean -->
# `src/Lib/Adelic/Adeles/LocalFactors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 505 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [LocalFactors.lean](../../../../../../src/Lib/Adelic/Adeles/LocalFactors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_idele_v_eq_exp_neg_multiplicity`](02-exists_idele_v_eq_exp_neg_multiplicity.md) | lemma | 67–78 | — | — | ⬜ | *not described yet* |
| 3 | [`under_span_singleton_of_v_eq`](03-under_span_singleton_of_v_eq.md) | lemma | 81–95 | — | — | ⬜ | *not described yet* |
| 4 | [`forall_smul_mem_Ô_iff_of_map_eq_span`](04-forall_smul_mem_O-_iff_of_map_eq_span.md) | lemma | 98–114 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_reduction_and_idele_generator`](05-exists_reduction_and_idele_generator.md) | lemma | 117–153 | — | — | ⬜ | *not described yet* |
| 6 | [`upsilon_toAdele`](06-upsilon_toAdele.md) | lemma | 156–159 | — | — | ⬜ | *not described yet* |
| 7 | [`upsilon_eq_prod_mul_of_v_eq`](07-upsilon_eq_prod_mul_of_v_eq.md) | lemma | 162–175 | — | — | ⬜ | *not described yet* |
| 8 | [`upsilon_eq_atUniformizer_zpow`](08-upsilon_eq_atUniformizer_zpow.md) | lemma | 178–197 | — | — | ⬜ | *not described yet* |
| 9 | [`upsilon_atUniformizer_mul_star`](09-upsilon_atUniformizer_mul_star.md) | lemma | 200–216 | — | — | ⬜ | *not described yet* |
| 10 | [`Nat.Coprime.valuation_eq_one`](10-Nat.Coprime.valuation_eq_one.md) | lemma | 219–227 | — | — | ⬜ | *not described yet* |
| 11 | [`New.isAdelic_Ô`](11-New.isAdelic_O.md) | instance | 230–252 | — | — | ⬜ | *not described yet* |
| 12 | [`schwartzBruhat`](12-schwartzBruhat.md) | def | 255–281 | — | — | ⬜ | *not described yet* |
| 13 | [`schwartzBruhat.comp`](13-schwartzBruhat.comp.md) | lemma | 284–295 | — | — | ⬜ | *not described yet* |
| 14 | [`eventually_eqOn_of_isLocallyConstant_uncurry`](14-eventually_eqOn_of_isLocallyConstant_uncurry.md) | lemma | 298–307 | — | — | ⬜ | *not described yet* |
| 15 | [`schwartzBruhat.isLocallyConstant_curry`](15-schwartzBruhat.isLocallyConstant_curry.md) | lemma | 310–342 | — | — | ⬜ | *not described yet* |
| 16 | [`integral_mem_of_isLocallyConstant`](16-integral_mem_of_isLocallyConstant.md) | lemma | 345–366 | — | — | ⬜ | *not described yet* |
| 17 | [`SemilocalField`](17-SemilocalField.md) | class | 369–394 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `IsIntegralUnit`, `invOnUnits`](18-IsIntegralUnit-and-1-more.md) | definitions | 397–408 | — | — | ⬜ | *not described yet* |
| 19 | [`TameLocalChar`](19-TameLocalChar.md) | class | 411–430 | — | — | ⬜ | *not described yet* |
| 20 | [`isIntegralUnit_iff_isUnit`](20-isIntegralUnit_iff_isUnit.md) | lemma | 433–438 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `HasIntegralConductor`, `LocProd`](21-HasIntegralConductor-and-1-more.md) | definitions | 441–465 | — | — | ⬜ | *not described yet* |
| 22 | [`instance : SemilocalField (LocProd P)`](22-instance-SemilocalField-LocProd-P.md) | instance | 468–496 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_O_locProd`](23-mem_O_locProd.md) | lemma | 499–505 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/CongruenceLevels.lean`](../../Unitary/CongruenceLevels.lean/README.md) · [`src/Lib/General/Analysis/FiniteFourier.lean`](../../../General/Analysis/FiniteFourier.lean/README.md) · [`src/Lib/Weil/Construction/WeilData.lean`](../../../Weil/Construction/WeilData.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/TestFunction.lean`](../../TraceFormula/TestFunction.lean/README.md) · [`src/Lib/ClassField/Global/ArtinReciprocity.lean`](../../../ClassField/Global/ArtinReciprocity.lean/README.md) · [`src/Lib/GaloisRep/Main/SelmerModules.lean`](../../../GaloisRep/Main/SelmerModules.lean/README.md) · [`src/Lib/Weil/Construction/FiniteMultiplier.lean`](../../../Weil/Construction/FiniteMultiplier.lean/README.md) · [`src/Lib/Weil/TameGaussSum.lean`](../../../Weil/TameGaussSum.lean/README.md) · [`src/New/Spanning/RemainingTerms/SiegelLemma.lean`](../../../../New/Spanning/RemainingTerms/SiegelLemma.lean/README.md) · [`src/New/Spanning/Unfolding/BesselLevelStructure.lean`](../../../../New/Spanning/Unfolding/BesselLevelStructure.lean/README.md)
<!-- /frag:index -->
