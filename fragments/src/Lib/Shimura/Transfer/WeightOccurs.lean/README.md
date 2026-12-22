<!-- frag:readme file src/Lib/Shimura/Transfer/WeightOccurs.lean -->
# `src/Lib/Shimura/Transfer/WeightOccurs.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 746 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [WeightOccurs.lean](../../../../../../src/Lib/Shimura/Transfer/WeightOccurs.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Variety.isNilpotent_of_trace_pow_succ_eq_zero`](02-New.Variety.isNilpotent_of_trace_pow_succ_eq_zero.md) | lemma | 50–65 | — | — | ⬜ | *not described yet* |
| 3 | [`New.Variety.rootCoeffEval_X_zero_of_odd`](03-New.Variety.rootCoeffEval_X_zero_of_odd.md) | lemma | 68–72 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Variety.prod_map_tauHecke_mem_spanOn`](04-New.Variety.prod_map_tauHecke_mem_spanOn.md) | lemma | 75–116 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Variety.asAlgebraHom_prod_map_tauHecke_apply`](05-New.Variety.asAlgebraHom_prod_map_tauHecke_apply.md) | lemma | 119–132 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Variety.sum_basis_comp_mul_prod_rootCoeffEval_eq`](06-New.Variety.sum_basis_comp_mul_prod_rootCoeffEval_eq.md) | lemma | 135–208 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Variety.trace_definiteForms_rep_eq_zero_of_isNullHecke`](07-New.Variety.trace_definiteForms_rep_eq_zero_of_isNullHecke.md) | lemma | 211–288 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Variety.IsTestEigenform`](08-New.Variety.IsTestEigenform.md) | structure | 291–306 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Variety.occursInWeight_of_isTestEigenform`](09-New.Variety.occursInWeight_of_isTestEigenform.md) | lemma | 309–367 | — | — | ⬜ | *not described yet* |
| 10 | [`New.Variety.det_inv_rev_zpow`](10-New.Variety.det_inv_rev_zpow.md) | lemma | 370–379 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Variety.rootCoeffEval_genericSchur_mul_det_zpow`](11-New.Variety.rootCoeffEval_genericSchur_mul_det_zpow.md) | lemma | 382–396 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Variety.mul_trace_weylRep_eq_prod_rootCoeffEval`](12-New.Variety.mul_trace_weylRep_eq_prod_rootCoeffEval.md) | lemma | 399–476 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Variety.weylRep_of_scalar`](13-New.Variety.weylRep_of_scalar.md) | lemma | 479–490 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `New.Variety.pair_star_eq_univ`, `New.Variety.eq_star_or_eq`, `New.Variety.conjugate_eq_iff_ne`](14-New.Variety.pair_star_eq_univ-and-2-more.md) | theorems | 493–510 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Variety.apply_eq_ite_comp_eq`](15-New.Variety.apply_eq_ite_comp_eq.md) | lemma | 513–522 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Variety.extendedEmbedding`](16-New.Variety.extendedEmbedding.md) | def | 525–531 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `New.Variety.twistedWeylMatrix`, `New.Variety.twistedWeylRep`](17-New.Variety.twistedWeylMatrix-and-1-more.md) | definitions | 534–548 | — | — | ⬜ | *not described yet* |
| 18 | [`New.Variety.weightRep_entryConj_eq_twistedWeylRep`](18-New.Variety.weightRep_entryConj_eq_twistedWeylRep.md) | lemma | 551–568 | — | — | ⬜ | *not described yet* |
| 19 | [`New.Variety.exists_twistedWeylRep_scalar`](19-New.Variety.exists_twistedWeylRep_scalar.md) | lemma | 571–615 | — | — | ⬜ | *not described yet* |
| 20 | [`New.Variety.IsCoefficientSystem`](20-New.Variety.IsCoefficientSystem.md) | structure | 618–645 | — | — | ⬜ | *not described yet* |
| 21 | [`New.Variety.trace_twistedWeylRep_inv`](21-New.Variety.trace_twistedWeylRep_inv.md) | lemma | 648–661 | — | — | ⬜ | *not described yet* |
| 22 | [`New.Variety.exists_isCoefficientSystem`](22-New.Variety.exists_isCoefficientSystem.md) | lemma | 664–746 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Character/WeylCharacterFormula.lean`](../../../DiscreteSeries/Character/WeylCharacterFormula.lean/README.md) · [`src/Lib/GLn/SchurModule/SchurNorm.lean`](../../../GLn/SchurModule/SchurNorm.lean/README.md) · [`src/Lib/Shimura/TraceFormula/DefiniteTrace.lean`](../../TraceFormula/DefiniteTrace.lean/README.md) · [`src/Lib/Shimura/TraceFormula/MarkedDefiniteSums.lean`](../../TraceFormula/MarkedDefiniteSums.lean/README.md) · [`src/Lib/Shimura/TraceFormula/TestFunction.lean`](../../TraceFormula/TestFunction.lean/README.md) · [`src/Lib/Shimura/Transfer/Lefschetz.lean`](../Lefschetz.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/SeedRepresentation.lean`](../../../GaloisRep/Main/SeedRepresentation.lean/README.md)
<!-- /frag:index -->
