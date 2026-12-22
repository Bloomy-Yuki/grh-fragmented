<!-- frag:readme file src/Lib/GaloisRep/Pseudocharacter/Pseudorepresentations.lean -->
# `src/Lib/GaloisRep/Pseudocharacter/Pseudorepresentations.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 753 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [Pseudorepresentations.lean](../../../../../../src/Lib/GaloisRep/Pseudocharacter/Pseudorepresentations.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–63 | — | — | ⬜ | *not described yet* |
| 2 | [`Matrix.stdBasis_repr_apply`](02-Matrix.stdBasis_repr_apply.md) | lemma | 66–69 | — | — | ⬜ | *not described yet* |
| 3 | [`mul_pow_eq_pow_mul_pow_pow_of_pow_eq_inv_mul_mul`](03-mul_pow_eq_pow_mul_pow_pow_of_pow_eq_inv_mul_mul.md) | lemma | 72–82 | — | — | ⬜ | *not described yet* |
| 4 | [`commute_map_pow_mul_pow_map_inv_pow`](04-commute_map_pow_mul_pow_map_inv_pow.md) | lemma | 85–92 | — | — | ⬜ | *not described yet* |
| 5 | [`New.injective_residue_pow_pow_of_norm_sub_eq_one`](05-New.injective_residue_pow_pow_of_norm_sub_eq_one.md) | lemma | 95–106 | — | — | ⬜ | *not described yet* |
| 6 | [`Matrix.exists_eq_smul_one_of_commute_of_span_eq_top`](06-Matrix.exists_eq_smul_one_of_commute_of_span_eq_top.md) | lemma | 109–117 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Selmer.IsLatticeIn.span_range_eq_top_of_map_pow_eq_map_conj`](07-New.Selmer.IsLatticeIn.span_range_eq_top_of_map_pow_eq_map_c.md) | lemma | 120–204 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Selmer.eq_bot_or_eq_top_of_span_eq_top`](08-New.Selmer.eq_bot_or_eq_top_of_span_eq_top.md) | theorem | 207–239 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Selmer.exists_eq_smul_of_conj_eq`](09-New.Selmer.exists_eq_smul_of_conj_eq.md) | theorem | 242–304 | — | — | ⬜ | *not described yet* |
| 10 | [`uniformClosure`](10-uniformClosure.md) | def | 307–329 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_uniformClosure`](11-mem_uniformClosure.md) | lemma | 332–340 | — | — | ⬜ | *not described yet* |
| 12 | [`IsApproximatingMonoid`](12-IsApproximatingMonoid.md) | def | 343–351 | — | — | ⬜ | *not described yet* |
| 13 | [`IsApproximatingMonoid.isClosed_carrier`](13-IsApproximatingMonoid.isClosed_carrier.md) | lemma | 354–359 | — | — | ⬜ | *not described yet* |
| 14 | [`IsApproximatingMonoid.tendstoUniformly`](14-IsApproximatingMonoid.tendstoUniformly.md) | lemma | 362–370 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_isApproximatingMonoid_of_mem_uniformClosure`](15-exists_isApproximatingMonoid_of_mem_uniformClosure.md) | lemma | 373–424 | — | — | ⬜ | *not described yet* |
| 16 | [`IsApproximatingMonoid.tendstoUniformly_eval`](16-IsApproximatingMonoid.tendstoUniformly_eval.md) | lemma | 427–449 | — | — | ⬜ | *not described yet* |
| 17 | [`newtonPoly`](17-newtonPoly.md) | def | 452–456 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `newtonPoly_zero`, `newtonPoly_succ`](18-newtonPoly_zero-and-1-more.md) | theorems | 459–465 | — | — | ⬜ | *not described yet* |
| 19 | [`eval_newtonPoly`](19-eval_newtonPoly.md) | lemma | 468–506 | — | — | ⬜ | *not described yet* |
| 20 | [`eval_newtonPoly_eq_pow_mul_prod_of_pow_succ_eq_smul`](20-eval_newtonPoly_eq_pow_mul_prod_of_pow_succ_eq_smul.md) | lemma | 509–525 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_eq_nat_mul_of_eval_newtonPoly_eq_zero`](21-exists_eq_nat_mul_of_eval_newtonPoly_eq_zero.md) | lemma | 528–539 | — | — | ⬜ | *not described yet* |
| 22 | [`_root_.Matrix.not_linearIndependent_trace_mul_of_card_lt`](22-_root_.Matrix.not_linearIndependent_trace_mul_of_card_lt.md) | lemma | 542–555 | — | — | ⬜ | *not described yet* |
| 23 | [`linearExtension`](23-linearExtension.md) | def | 558–560 | — | — | ⬜ | *not described yet* |
| 24 | [`eval_linearExtension_eq_zero`](24-eval_linearExtension_eq_zero.md) | lemma | 563–575 | — | — | ⬜ | *not described yet* |
| 25 | [`pairingKernel`](25-pairingKernel.md) | def | 578–583 | — | — | ⬜ | *not described yet* |
| 26 | [`finite_quotient_pairingKernel`](26-finite_quotient_pairingKernel.md) | lemma | 586–613 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_rep_of_trace_identities`](27-exists_rep_of_trace_identities.md) | lemma | 616–688 | — | — | ⬜ | *not described yet* |
| 28 | [`GaloisRep.exists_continuous_isTraceNondeg_of_tendsto_trace`](28-GaloisRep.exists_continuous_isTraceNondeg_of_tendsto_trace.md) | lemma | 691–753 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean`](../SemisimpleRepresentations.lean/README.md) · [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../../../General/NumberTheory/PadicLimitsValuation.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/CuspidalTypes.lean`](../../Main/CuspidalTypes.lean/README.md) · [`src/Lib/GaloisRep/WeightCongruence.lean`](../../WeightCongruence.lean/README.md)
<!-- /frag:index -->
