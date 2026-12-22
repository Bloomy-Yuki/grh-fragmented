<!-- frag:readme file src/Lib/Shimura/TraceFormula/DefiniteTrace.lean -->
# `src/Lib/Shimura/TraceFormula/DefiniteTrace.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 649 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [DefiniteTrace.lean](../../../../../../src/Lib/Shimura/TraceFormula/DefiniteTrace.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–60 | — | — | ⬜ | *not described yet* |
| 2 | [`New.pi_sum_apply_mem_coindV_inf_levelSpace`](02-New.pi_sum_apply_mem_coindV_inf_levelSpace.md) | lemma | 63–83 | — | — | ⬜ | *not described yet* |
| 3 | [`New.trace_mul_comp_proj_comp_eq_finsum_cosetFn`](03-New.trace_mul_comp_proj_comp_eq_finsum_cosetFn.md) | lemma | 86–126 | — | — | ⬜ | *not described yet* |
| 4 | [`New.trace_eq_weighted_sum`](04-New.trace_eq_weighted_sum.md) | lemma | 129–189 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Variety.exists_star_mul_mul_mem_unitary`](05-New.Variety.exists_star_mul_mul_mem_unitary.md) | lemma | 192–221 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Variety.exists_isCompact_gram_mkAdelicGL_mem`](06-New.Variety.exists_isCompact_gram_mkAdelicGL_mem.md) | lemma | 224–261 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Variety.doubleCoset_mk_eq_of_isFrameFor`](07-New.Variety.doubleCoset_mk_eq_of_isFrameFor.md) | lemma | 264–274 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Variety.finite_isSignedFrame_classes`](08-New.Variety.finite_isSignedFrame_classes.md) | lemma | 277–333 | — | — | ⬜ | *not described yet* |
| 9 | [`definiteForms`](09-definiteForms.md) | abbrev | 336–365 | — | — | ⬜ | *not described yet* |
| 10 | [`definiteForms.rep`](10-definiteForms.rep.md) | def | 368–386 | — | — | ⬜ | *not described yet* |
| 11 | [`DefiniteClass`](11-DefiniteClass.md) | abbrev | 389–395 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `mem_GU_of_mem_levelGU`, `finite_definiteClass`](12-mem_GU_of_mem_levelGU-and-1-more.md) | theorems | 398–413 | — | — | ⬜ | *not described yet* |
| 13 | [`frame`](13-frame.md) | def | 416–419 | — | — | ⬜ | *not described yet* |
| 14 | [`isSignedFrame_frame`](14-isSignedFrame_frame.md) | lemma | 422–423 | — | — | ⬜ | *not described yet* |
| 15 | [`coset`](15-coset.md) | def | 426–428 | — | — | ⬜ | *not described yet* |
| 16 | [`coset_eq_mk_iff`](16-coset_eq_mk_iff.md) | lemma | 431–434 | — | — | ⬜ | *not described yet* |
| 17 | [`eq_and_eq_of_coset_eq`](17-eq_and_eq_of_coset_eq.md) | lemma | 437–448 | — | — | ⬜ | *not described yet* |
| 18 | [`isSignedFrame_one_iff`](18-isSignedFrame_one_iff.md) | lemma | 451–466 | — | — | ⬜ | *not described yet* |
| 19 | [`orbit`](19-orbit.md) | def | 469–474 | — | — | ⬜ | *not described yet* |
| 20 | [`orbit_injective`](20-orbit_injective.md) | lemma | 477–488 | — | — | ⬜ | *not described yet* |
| 21 | [`countTerm_orbit`](21-countTerm_orbit.md) | lemma | 491–498 | — | — | ⬜ | *not described yet* |
| 22 | [`support_countTerm_subset_range_orbit`](22-support_countTerm_subset_range_orbit.md) | lemma | 501–514 | — | — | ⬜ | *not described yet* |
| 23 | [`finite_support_countTerm_definite`](23-finite_support_countTerm_definite.md) | lemma | 517–538 | — | — | ⬜ | *not described yet* |
| 24 | [`finite_definiteForms_and_trace_eq_finsum_definiteClass`](24-finite_definiteForms_and_trace_eq_finsum_definiteClass.md) | lemma | 541–593 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `finite_definiteForms`, `trace_definiteForms_eq_finsum_definiteClass`](25-finite_definiteForms-and-1-more.md) | theorems | 596–608 | — | — | ⬜ | *not described yet* |
| 26 | [`trace_definiteForms_eq_finsum_countTerm`](26-trace_definiteForms_eq_finsum_countTerm.md) | lemma | 611–649 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/FiniteVolume.lean`](../../../Adelic/Reduction/FiniteVolume.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Basic.lean`](../../AbelianScheme/Basic.lean/README.md) · [`src/Lib/Shimura/Transfer/MarkedPairs.lean`](../../Transfer/MarkedPairs.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/BaseChange/TwistedTraceIdentity.lean`](../../../GaloisRep/BaseChange/TwistedTraceIdentity.lean/README.md) · [`src/Lib/Shimura/IntegralModel/BallImmersion.lean`](../../IntegralModel/BallImmersion.lean/README.md) · [`src/Lib/Shimura/Transfer/WeightOccurs.lean`](../../Transfer/WeightOccurs.lean/README.md)
<!-- /frag:index -->
