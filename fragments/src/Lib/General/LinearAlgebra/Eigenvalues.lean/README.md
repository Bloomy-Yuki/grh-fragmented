<!-- frag:readme file src/Lib/General/LinearAlgebra/Eigenvalues.lean -->
# `src/Lib/General/LinearAlgebra/Eigenvalues.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 839 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [Eigenvalues.lean](../../../../../../src/Lib/General/LinearAlgebra/Eigenvalues.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–45 | — | — | ⬜ | *not described yet* |
| 2 | [`det_aeval_neg_eq_prod_roots`](02-det_aeval_neg_eq_prod_roots.md) | lemma | 48–63 | — | — | ⬜ | *not described yet* |
| 3 | [`trace_pow_eq_sum_roots`](03-trace_pow_eq_sum_roots.md) | lemma | 66–78 | — | — | ⬜ | *not described yet* |
| 4 | [`charpoly_eq_mul_of_trace_pow_add`](04-charpoly_eq_mul_of_trace_pow_add.md) | lemma | 81–108 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `New.det_one_sub_smul_eq_prod_roots_of_isAlgClosed`, `New.det_one_sub_smul_eq_prod_roots`, `New.trace_eq_rank_of_isIdempotentElem`](05-New.det_one_sub_smul_eq_prod_roots_of_isAlgClosed-and-2-more.md) | theorems | 111–136 | — | — | ⬜ | *not described yet* |
| 6 | [`New.exists_antitone_of_swap`](06-New.exists_antitone_of_swap.md) | lemma | 139–161 | — | — | ⬜ | *not described yet* |
| 7 | [`New.exists_eigenvector_of_commute`](07-New.exists_eigenvector_of_commute.md) | lemma | 164–203 | — | — | ⬜ | *not described yet* |
| 8 | [`New.exists_eigenvector_of_functional`](08-New.exists_eigenvector_of_functional.md) | lemma | 206–234 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Variety.exists_words_comb_eq_zero`](09-New.Variety.exists_words_comb_eq_zero.md) | lemma | 237–269 | — | — | ⬜ | *not described yet* |
| 10 | [`New.exists_eigencharacter_of_ne_bot`](10-New.exists_eigencharacter_of_ne_bot.md) | lemma | 272–287 | — | — | ⬜ | *not described yet* |
| 11 | [`New.exists_eigencharacter`](11-New.exists_eigencharacter.md) | lemma | 290–297 | — | — | ⬜ | *not described yet* |
| 12 | [`trace_restrict_ne_zero`](12-trace_restrict_ne_zero.md) | lemma | 300–322 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `eq_zero_of_pow_apply_eq_zero_of_mem_maxGenEigenspace`, `trace_mul_mul_eq_of_mul_eq_mul`](13-eq_zero_of_pow_apply_eq_zero_of_mem_maxGenEigenspa-and-1-more.md) | theorems | 325–337 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_pow_sub_smul_mul_eq_zero_of_commute`](14-exists_pow_sub_smul_mul_eq_zero_of_commute.md) | lemma | 340–367 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_eigenvector_mem_range_of_commute`](15-exists_eigenvector_mem_range_of_commute.md) | lemma | 370–383 | — | — | ⬜ | *not described yet* |
| 16 | [`apply_mem_iInf_maxGenEigenspace_of_commute`](16-apply_mem_iInf_maxGenEigenspace_of_commute.md) | lemma | 386–392 | — | — | ⬜ | *not described yet* |
| 17 | [`apply_mem_inf_iInf_maxGenEigenspace_of_commute_restrict`](17-apply_mem_inf_iInf_maxGenEigenspace_of_commute_restrict.md) | lemma | 395–407 | — | — | ⬜ | *not described yet* |
| 18 | [`trace_restrict_iInf_maxGenEigenspace_ne_zero`](18-trace_restrict_iInf_maxGenEigenspace_ne_zero.md) | lemma | 410–434 | — | — | ⬜ | *not described yet* |
| 19 | [`traceIdentityMultipliers`](19-traceIdentityMultipliers.md) | def | 437–453 | — | — | ⬜ | *not described yet* |
| 20 | [`mk_mul_mem_traceIdentityMultipliers`](20-mk_mul_mem_traceIdentityMultipliers.md) | lemma | 456–475 | — | — | ⬜ | *not described yet* |
| 21 | [`zero_sub_mul_mem_traceIdentityMultipliers`](21-zero_sub_mul_mem_traceIdentityMultipliers.md) | lemma | 478–493 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_eigenvector_and_forall_eigenvalue_eq`](22-exists_eigenvector_and_forall_eigenvalue_eq.md) | lemma | 496–509 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_eigenvector_of_trace_mul_eq`](23-exists_eigenvector_of_trace_mul_eq.md) | lemma | 512–607 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_eigenvector_of_trace_identity`](24-exists_eigenvector_of_trace_identity.md) | lemma | 610–649 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_adjugate_of_charpoly_mem`](25-exists_adjugate_of_charpoly_mem.md) | lemma | 652–691 | — | — | ⬜ | *not described yet* |
| 26 | [`amitsur_charpoly_mem_of_span`](26-amitsur_charpoly_mem_of_span.md) | lemma | 694–757 | — | — | ⬜ | *not described yet* |
| 27 | [`charpoly_smul_coeff`](27-charpoly_smul_coeff.md) | lemma | 760–777 | — | — | ⬜ | *not described yet* |
| 28 | [`isConj_diagonal_of_isRoot_charpoly`](28-isConj_diagonal_of_isRoot_charpoly.md) | lemma | 780–811 | — | — | ⬜ | *not described yet* |
| 29 | [`sylvester_law_of_inertia`](29-sylvester_law_of_inertia.md) | lemma | 814–839 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../../Groups/CongruenceSubgroups.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/ChangingSigns.lean`](../../../Adelic/TraceFormula/ChangingSigns.lean/README.md) · [`src/Lib/Adelic/TraceFormula/CoprimeFactors.lean`](../../../Adelic/TraceFormula/CoprimeFactors.lean/README.md) · [`src/Lib/DiscreteSeries/Character/WeylCharacterFormula.lean`](../../../DiscreteSeries/Character/WeylCharacterFormula.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/HighestVectorsAndFiltration.lean`](../../../DiscreteSeries/Rigidity/HighestVectorsAndFiltration.lean/README.md) · [`src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean`](../../../GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean/README.md) · [`src/Lib/LocalGL/Iwahori/QuadraticRelation.lean`](../../../LocalGL/Iwahori/QuadraticRelation.lean/README.md) · [`src/Lib/Weil/MixedModel/IsotropicSplitting.lean`](../../../Weil/MixedModel/IsotropicSplitting.lean/README.md) · [`src/Lib/Weil/Unramified/SplitHecke.lean`](../../../Weil/Unramified/SplitHecke.lean/README.md) · [`src/New/Congruences/FirstOrder/RibetMethod.lean`](../../../../New/Congruences/FirstOrder/RibetMethod.lean/README.md)
<!-- /frag:index -->
