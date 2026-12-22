<!-- frag:readme file src/Lib/Cohomology/ProperBaseChange/SubringSplitting.lean -->
# `src/Lib/Cohomology/ProperBaseChange/SubringSplitting.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 599 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [SubringSplitting.lean](../../../../../../src/Lib/Cohomology/ProperBaseChange/SubringSplitting.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`absIntegrallyClosedSubrings`](02-absIntegrallyClosedSubrings.md) | def | 50–52 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `absIntegrallyClosedSubrings.range_le`, `absIntegrallyClosedSubrings.isAbsIntegrallyClosed`](03-absIntegrallyClosedSubrings.range_le-and-1-more.md) | theorems | 55–60 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `absIntegrallyClosedSubrings.toRingHom`, `absIntegrallyClosedSubrings.extendedIdeal`](04-absIntegrallyClosedSubrings.toRingHom-and-1-more.md) | definitions | 63–73 | — | — | ⬜ | *not described yet* |
| 5 | [`absIntegrallyClosedSubrings.extendedIdeal_eq_map_toRingHom`](05-absIntegrallyClosedSubrings.extendedIdeal_eq_map_toRingHom.md) | lemma | 76–79 | — | — | ⬜ | *not described yet* |
| 6 | [`absIntegrallyClosedSubrings.quotientFunctor`](06-absIntegrallyClosedSubrings.quotientFunctor.md) | def | 82–86 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `absIntegrallyClosedSubrings.quotientFunctor_map_mk`, `absIntegrallyClosedSubrings.map_extendedIdeal`](07-absIntegrallyClosedSubrings.quotientFunctor_map_mk-and-1-more.md) | theorems | 89–102 | — | — | ⬜ | *not described yet* |
| 8 | [`absIntegrallyClosedSubrings.exists_mem_extendedIdeal_dvd`](08-absIntegrallyClosedSubrings.exists_mem_extendedIdeal_dvd.md) | lemma | 105–114 | — | — | ⬜ | *not described yet* |
| 9 | [`absIntegrallyClosedSubrings.isUnit_natCast_of_isUnit`](09-absIntegrallyClosedSubrings.isUnit_natCast_of_isUnit.md) | lemma | 117–121 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `instance : Algebra S T`, `instance [Fact (T ≤ U)] [Fact (S ≤ U)] : IsScalarTower S T U`, `instance [a : IsAbsIntegrallyClosed S] : IsIntegrallyClosed…`](10-instance-Algebra-S-T-and-2-more.md) | definitions | 124–136 | — | — | ⬜ | *not described yet* |
| 11 | [`IsAbsIntegrallyClosed.isLocalization_away`](11-IsAbsIntegrallyClosed.isLocalization_away.md) | lemma | 139–166 | — | — | ⬜ | *not described yet* |
| 12 | [`_root_.Subring.isUnit_of_inv_mem`](12-_root_.Subring.isUnit_of_inv_mem.md) | lemma | 169–172 | — | — | ⬜ | *not described yet* |
| 13 | [`_root_.Subring.exists_notMem_and_inv_notMem_of_not_isUnit`](13-_root_.Subring.exists_notMem_and_inv_notMem_of_not_isUnit.md) | lemma | 175–190 | — | — | ⬜ | *not described yet* |
| 14 | [`IsAbsIntegrallyClosed.exists_notMem_and_inv_notMem`](14-IsAbsIntegrallyClosed.exists_notMem_and_inv_notMem.md) | lemma | 193–230 | — | — | ⬜ | *not described yet* |
| 15 | [`integralClosureAdjoin`](15-integralClosureAdjoin.md) | def | 233–235 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `integralClosureAdjoin_le_iff`, `isAbsIntegrallyClosed_integralClosureAdjoin`, `le_integralClosureAdjoin`, `mem_integralClosureAdjoin`](16-integralClosureAdjoin_le_iff-and-3-more.md) | theorems | 238–267 | — | — | ⬜ | *not described yet* |
| 17 | [`IsAbsIntegrallyClosed.isLocalization_away_integralClosureAdjoin`](17-IsAbsIntegrallyClosed.isLocalization_away_integralClosureAdj.md) | lemma | 270–280 | — | — | ⬜ | *not described yet* |
| 18 | [`isIntegral_adjoin_pair_of_le_sup`](18-isIntegral_adjoin_pair_of_le_sup.md) | lemma | 283–299 | — | — | ⬜ | *not described yet* |
| 19 | [`mem_range_algebraMap_prod_of_inf_eq`](19-mem_range_algebraMap_prod_of_inf_eq.md) | lemma | 302–311 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_locallyConstant_of_fibers`](20-exists_locallyConstant_of_fibers.md) | lemma | 314–334 | — | — | ⬜ | *not described yet* |
| 21 | [`IsMayerVietorisExact`](21-IsMayerVietorisExact.md) | structure | 337–349 | — | — | ⬜ | *not described yet* |
| 22 | [`absIntegrallyClosedSubrings.exists_valuationSubring_mem_range_comap`](22-absIntegrallyClosedSubrings.exists_valuationSubring_mem_rang.md) | lemma | 352–380 | — | — | ⬜ | *not described yet* |
| 23 | [`absIntegrallyClosedSubrings.IsSplitting`](23-absIntegrallyClosedSubrings.IsSplitting.md) | structure | 383–399 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `absIntegrallyClosedSubrings.IsSplitting.left_le`, `absIntegrallyClosedSubrings.IsSplitting.right_le`](24-absIntegrallyClosedSubrings.IsSplitting.left_le-and-1-more.md) | theorems | 402–409 | — | — | ⬜ | *not described yet* |
| 25 | [`absIntegrallyClosedSubrings.IsSplitting.inf_eq`](25-absIntegrallyClosedSubrings.IsSplitting.inf_eq.md) | lemma | 412–420 | — | — | ⬜ | *not described yet* |
| 26 | [`absIntegrallyClosedSubrings.IsSplitting.mem_range_comap_or`](26-absIntegrallyClosedSubrings.IsSplitting.mem_range_comap_or.md) | lemma | 423–430 | — | — | ⬜ | *not described yet* |
| 27 | [`absIntegrallyClosedSubrings.isSplitting_of_integralClosureAdjoin`](27-absIntegrallyClosedSubrings.isSplitting_of_integralClosureAd.md) | lemma | 433–450 | — | — | ⬜ | *not described yet* |
| 28 | [`absIntegrallyClosedSubrings.IsSplitting.eq_zero_of_map_eq_zero`](28-absIntegrallyClosedSubrings.IsSplitting.eq_zero_of_map_eq_ze.md) | lemma | 453–463 | — | — | ⬜ | *not described yet* |
| 29 | [`absIntegrallyClosedSubrings.IsSplitting.exists_map_eq_and_map_eq`](29-absIntegrallyClosedSubrings.IsSplitting.exists_map_eq_and_ma.md) | lemma | 466–494 | — | — | ⬜ | *not described yet* |
| 30 | [`absIntegrallyClosedSubrings.exists_isSplitting_isMayerVietorisExact`](30-absIntegrallyClosedSubrings.exists_isSplitting_isMayerVietor.md) | lemma | 497–599 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/ProperBaseChange/LineCharts.lean`](../LineCharts.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/ProperBaseChange/Theorem.lean`](../Theorem.lean/README.md)
<!-- /frag:index -->
