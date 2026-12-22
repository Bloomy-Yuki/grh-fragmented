<!-- frag:readme file src/Lib/DiscreteSeries/Character/MultiplicityOrbitalIntegral.lean -->
# `src/Lib/DiscreteSeries/Character/MultiplicityOrbitalIntegral.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 958 · **Fragments:** 33 · **Reviewed:** 0/33 · **Source:** [MultiplicityOrbitalIntegral.lean](../../../../../../src/Lib/DiscreteSeries/Character/MultiplicityOrbitalIntegral.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`integral_mul_conj_kTypeChar`](02-integral_mul_conj_kTypeChar.md) | lemma | 60–78 | — | — | ⬜ | *not described yet* |
| 3 | [`integral_conj_kTypeChar`](03-integral_conj_kTypeChar.md) | lemma | 81–96 | — | — | ⬜ | *not described yet* |
| 4 | [`mean_coefficient_lowering`](04-mean_coefficient_lowering.md) | lemma | 99–140 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_isKHighest_inner_eq_mean_coefficient`](05-exists_isKHighest_inner_eq_mean_coefficient.md) | lemma | 143–187 | — | — | ⬜ | *not described yet* |
| 6 | [`mean_coefficient_eq_sum_norm_sq`](06-mean_coefficient_eq_sum_norm_sq.md) | lemma | 190–256 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_kType_multiplicity`](07-exists_kType_multiplicity.md) | lemma | 259–316 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Orbital.IsConeSeriesMultiple`](08-New.Orbital.IsConeSeriesMultiple.md) | def | 319–348 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Orbital.sq_norm_mul_norm_prod_sub_le`](09-New.Orbital.sq_norm_mul_norm_prod_sub_le.md) | lemma | 351–386 | — | — | ⬜ | *not described yet* |
| 10 | [`New.Orbital.integrable_mul_dsCoeff_conj`](10-New.Orbital.integrable_mul_dsCoeff_conj.md) | lemma | 389–435 | — | — | ⬜ | *not described yet* |
| 11 | [`New.Orbital.finite_support_inner_of_int`](11-New.Orbital.finite_support_inner_of_int.md) | lemma | 438–448 | — | — | ⬜ | *not described yet* |
| 12 | [`New.Orbital.kTypeChar_mul_mul_inv`](12-New.Orbital.kTypeChar_mul_mul_inv.md) | lemma | 451–457 | — | — | ⬜ | *not described yet* |
| 13 | [`New.Orbital.exists_alternant_eq_rootProd_mul`](13-New.Orbital.exists_alternant_eq_rootProd_mul.md) | lemma | 460–475 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Orbital.mem_closure_of_conj_eq`](14-New.Orbital.mem_closure_of_conj_eq.md) | lemma | 478–504 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Orbital.IsWeylFamily`](15-New.Orbital.IsWeylFamily.md) | structure | 507–516 | — | — | ⬜ | *not described yet* |
| 16 | [`torusEval_rootProd_mul`](16-torusEval_rootProd_mul.md) | lemma | 519–541 | — | — | ⬜ | *not described yet* |
| 17 | [`linearCombination_apply_conj`](17-linearCombination_apply_conj.md) | lemma | 544–559 | — | — | ⬜ | *not described yet* |
| 18 | [`linearCombination_rootProd_mul_apply_conj`](18-linearCombination_rootProd_mul_apply_conj.md) | lemma | 562–577 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_apply_conj_eq`](19-exists_apply_conj_eq.md) | lemma | 580–590 | — | — | ⬜ | *not described yet* |
| 20 | [`inner_toLp_mul`](20-inner_toLp_mul.md) | lemma | 593–629 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_linearCombination`](21-eq_linearCombination.md) | lemma | 632–664 | — | — | ⬜ | *not described yet* |
| 22 | [`torusEval_linearCombination_alternant`](22-torusEval_linearCombination_alternant.md) | lemma | 667–677 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `New.Orbital.IsStraightening`, `New.Orbital.virtualChar`](23-New.Orbital.IsStraightening-and-1-more.md) | definitions | 680–694 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `coeff_alternant`, `apply_add_lowerCount`, `exists_isWeylFamily`](24-coeff_alternant-and-2-more.md) | theorems | 697–724 | — | — | ⬜ | *not described yet* |
| 25 | [`inner_virtualChar`](25-inner_virtualChar.md) | lemma | 727–747 | — | — | ⬜ | *not described yet* |
| 26 | [`orthonormal_virtualChar`](26-orthonormal_virtualChar.md) | lemma | 750–758 | — | — | ⬜ | *not described yet* |
| 27 | [`virtualChar_mem_span`](27-virtualChar_mem_span.md) | lemma | 761–770 | — | — | ⬜ | *not described yet* |
| 28 | [`New.Orbital.integral_mul_dsCoeff_apply_conj`](28-New.Orbital.integral_mul_dsCoeff_apply_conj.md) | lemma | 773–786 | — | — | ⬜ | *not described yet* |
| 29 | [`New.Orbital.inner_virtualChar_formalDegree_smul_integral`](29-New.Orbital.inner_virtualChar_formalDegree_smul_integral.md) | lemma | 789–824 | — | — | ⬜ | *not described yet* |
| 30 | [`New.Orbital.exists_int_rootProd_pow`](30-New.Orbital.exists_int_rootProd_pow.md) | lemma | 827–831 | — | — | ⬜ | *not described yet* |
| 31 | [`New.Orbital.IsOrbitalLaurent`](31-New.Orbital.IsOrbitalLaurent.md) | structure | 834–845 | — | — | ⬜ | *not described yet* |
| 32 | [`New.Orbital.exists_classFun_orbital_integral`](32-New.Orbital.exists_classFun_orbital_integral.md) | lemma | 848–883 | — | — | ⬜ | *not described yet* |
| 33 | [`New.Orbital.exists_laurent_orbital_integral`](33-New.Orbital.exists_laurent_orbital_integral.md) | lemma | 886–958 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Character/WeylCharacterFormula.lean`](../WeylCharacterFormula.lean/README.md) · [`src/Lib/DiscreteSeries/Rigidity/KernelFixes.lean`](../../Rigidity/KernelFixes.lean/README.md)

**Used by files:** [`src/Lib/DiscreteSeries/Character/FormalDegree.lean`](../FormalDegree.lean/README.md)
<!-- /frag:index -->
