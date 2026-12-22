<!-- frag:readme file src/Lib/General/Algebra/FittingIdealsAndLengths.lean -->
# `src/Lib/General/Algebra/FittingIdealsAndLengths.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 788 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [FittingIdealsAndLengths.lean](../../../../../../src/Lib/General/Algebra/FittingIdealsAndLengths.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `DVR`, `QuotSpan`, `PadicIntegerRing`, `instance [h : Ring.HasFiniteQuotients O] [NeZero a] : Finit…`, `relEval`, `obeying`, `mapRel`, `relationsOn`, `relLength`](02-DVR-and-8-more.md) | definitions | 61–106 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `relLength_ker`, `relLength_eq_length_map_mkQ`, `relLength_comap`](03-relLength_ker-and-2-more.md) | theorems | 109–119 | — | — | ⬜ | *not described yet* |
| 4 | [`relLength_iInf_le`](04-relLength_iInf_le.md) | lemma | 122–134 | — | — | ⬜ | *not described yet* |
| 5 | [`relLength_add_length_inf`](05-relLength_add_length_inf.md) | lemma | 137–144 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `relLength_bot`, `smul_quot_eq_zero_of_dvd`, `Selmer.nsmul_quot_eq_zero`, `relEval_apply`, `mem_obeying`, `comp_mem_obeying_iff`, `mkQ_mem_obeying_relationsOn`](06-relLength_bot-and-6-more.md) | theorems | 146–181 | — | — | ⬜ | *not described yet* |
| 7 | [`cocycleRelations`](07-cocycleRelations.md) | def | 184–187 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_obeying_cocycleRelations`](08-mem_obeying_cocycleRelations.md) | lemma | 190–197 | — | — | ⬜ | *not described yet* |
| 9 | [`relLength_le_of_mapsTo`](09-relLength_le_of_mapsTo.md) | lemma | 200–213 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `relLength_mono`, `relLength_eq_zero`, `length_mono`, `length_le_of_le_map`](10-relLength_mono-and-3-more.md) | theorems | 216–232 | — | — | ⬜ | *not described yet* |
| 11 | [`length_obeying_relationsOn_le`](11-length_obeying_relationsOn_le.md) | lemma | 235–272 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `length_quot_span_eq_addVal`, `addVal_prod`](12-length_quot_span_eq_addVal-and-1-more.md) | theorems | 275–282 | — | — | ⬜ | *not described yet* |
| 13 | [`length_ker_le_addVal_det`](13-length_ker_le_addVal_det.md) | lemma | 285–314 | — | — | ⬜ | *not described yet* |
| 14 | [`OddPart.length_le_of_detecting_points`](14-OddPart.length_le_of_detecting_points.md) | lemma | 317–336 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_matrix_addVal_det_le_length`](15-exists_matrix_addVal_det_le_length.md) | lemma | 339–400 | — | — | ⬜ | *not described yet* |
| 16 | [`relLength_trans`](16-relLength_trans.md) | lemma | 403–433 | — | — | ⬜ | *not described yet* |
| 17 | [`relLength_le_of_prime_smul_mem`](17-relLength_le_of_prime_smul_mem.md) | lemma | 436–469 | — | — | ⬜ | *not described yet* |
| 18 | [`relLength_le_of_relations`](18-relLength_le_of_relations.md) | lemma | 472–501 | — | — | ⬜ | *not described yet* |
| 19 | [`fittingIdeal`](19-fittingIdeal.md) | def | 504–522 | — | — | ⬜ | *not described yet* |
| 20 | [`fittingIdeal.sup_smul_top_le`](20-fittingIdeal.sup_smul_top_le.md) | lemma | 525–542 | — | — | ⬜ | *not described yet* |
| 21 | [`mul_det_mem_fittingIdeal`](21-mul_det_mem_fittingIdeal.md) | lemma | 545–563 | — | — | ⬜ | *not described yet* |
| 22 | [`fittingIdeal.mul_mem_of_smul_mem`](22-fittingIdeal.mul_mem_of_smul_mem.md) | lemma | 566–593 | — | — | ⬜ | *not described yet* |
| 23 | [`fittingIdeal.exists_ge_mul_prod_mem`](23-fittingIdeal.exists_ge_mul_prod_mem.md) | lemma | 596–629 | — | — | ⬜ | *not described yet* |
| 24 | [`formsMod`](24-formsMod.md) | def | 632–652 | — | — | ⬜ | *not described yet* |
| 25 | [`mem_formsMod`](25-mem_formsMod.md) | lemma | 655–663 | — | — | ⬜ | *not described yet* |
| 26 | [`formsMod_anti`](26-formsMod_anti.md) | lemma | 666–672 | — | — | ⬜ | *not described yet* |
| 27 | [`mem_of_forall_form_eq_zero`](27-mem_of_forall_form_eq_zero.md) | lemma | 675–693 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_pow_smul_notMem_and_succ_mem`](28-exists_pow_smul_notMem_and_succ_mem.md) | lemma | 696–704 | — | — | ⬜ | *not described yet* |
| 29 | [`map_mkQ_formsMod_lt`](29-map_mkQ_formsMod_lt.md) | lemma | 707–735 | — | — | ⬜ | *not described yet* |
| 30 | [`fittingIdeal.exists_addVal_le_relLength`](30-fittingIdeal.exists_addVal_le_relLength.md) | lemma | 738–788 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/HermiteForm.lean`](../../LinearAlgebra/HermiteForm.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/SelmerModules.lean`](../../../GaloisRep/Main/SelmerModules.lean/README.md) · [`src/Lib/General/Algebra/BlockFittingBound.lean`](../BlockFittingBound.lean/README.md) · [`src/Lib/General/Algebra/SharpMinors.lean`](../SharpMinors.lean/README.md) · [`src/Lib/General/NumberTheory/CoefficientRings.lean`](../../NumberTheory/CoefficientRings.lean/README.md) · [`src/New/Reduction/Lattices/Colength.lean`](../../../../New/Reduction/Lattices/Colength.lean/README.md)
<!-- /frag:index -->
