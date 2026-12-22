<!-- frag:readme file src/Lib/General/Algebra/LongExactSequences.lean -->
# `src/Lib/General/Algebra/LongExactSequences.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 616 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [LongExactSequences.lean](../../../../../../src/Lib/General/Algebra/LongExactSequences.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`LongExactSeq`](02-LongExactSeq.md) | structure | 52–69 | — | — | ⬜ | *not described yet* |
| 3 | [`LongExactSeq.Hom`](03-LongExactSeq.Hom.md) | structure | 72–81 | — | — | ⬜ | *not described yet* |
| 4 | [`LongExactSeq.rotate`](04-LongExactSeq.rotate.md) | abbrev | 84–103 | — | — | ⬜ | *not described yet* |
| 5 | [`LongExactSeq.rotateMap`](05-LongExactSeq.rotateMap.md) | def | 106–111 | — | — | ⬜ | *not described yet* |
| 6 | [`LongExactSeq.Hom.rotate`](06-LongExactSeq.Hom.rotate.md) | lemma | 114–127 | — | — | ⬜ | *not described yet* |
| 7 | [`BijectiveUpTo`](07-BijectiveUpTo.md) | def | 130–149 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `BijectiveUpTo.injective`, `BijectiveUpTo.surjective`, `allBijective_iff_forall_bijectiveUpTo`](08-BijectiveUpTo.injective-and-2-more.md) | theorems | 152–165 | — | — | ⬜ | *not described yet* |
| 9 | [`BijectiveUpTo.congr`](09-BijectiveUpTo.congr.md) | lemma | 168–178 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `Comparison.bijective_iff_of_comm_sq`, `exact_of_shortComplex_exact`](10-Comparison.bijective_iff_of_comm_sq-and-1-more.md) | theorems | 181–194 | — | — | ⬜ | *not described yet* |
| 11 | [`contravariant`](11-contravariant.md) | def | 197–208 | — | — | ⬜ | *not described yet* |
| 12 | [`covariant`](12-covariant.md) | def | 211–220 | — | — | ⬜ | *not described yet* |
| 13 | [`bijective_succ_family`](13-bijective_succ_family.md) | lemma | 223–250 | — | — | ⬜ | *not described yet* |
| 14 | [`eq_zero_of_delta_eq_zero`](14-eq_zero_of_delta_eq_zero.md) | lemma | 253–265 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_preimage_mod_f`](15-exists_preimage_mod_f.md) | lemma | 268–279 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_preimage`](16-exists_preimage.md) | lemma | 282–291 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `rotateMap_injective`, `rotateMap_surjective`](17-rotateMap_injective-and-1-more.md) | theorems | 294–309 | — | — | ⬜ | *not described yet* |
| 18 | [`four_lemma`](18-four_lemma.md) | lemma | 312–336 | — | — | ⬜ | *not described yet* |
| 19 | [`five_lemma`](19-five_lemma.md) | lemma | 339–362 | — | — | ⬜ | *not described yet* |
| 20 | [`LongExactSeq.f_injective_of_g_surjective`](20-LongExactSeq.f_injective_of_g_surjective.md) | lemma | 365–378 | — | — | ⬜ | *not described yet* |
| 21 | [`Comparison.pull_apply`](21-Comparison.pull_apply.md) | lemma | 381–389 | — | — | ⬜ | *not described yet* |
| 22 | [`Comparison.pull_hom_contravariant`](22-Comparison.pull_hom_contravariant.md) | lemma | 392–407 | — | — | ⬜ | *not described yet* |
| 23 | [`Comparison.pull_hom_covariant`](23-Comparison.pull_hom_covariant.md) | lemma | 410–427 | — | — | ⬜ | *not described yet* |
| 24 | [`isCohomEquiv_iff_subsingleton`](24-isCohomEquiv_iff_subsingleton.md) | lemma | 430–450 | — | — | ⬜ | *not described yet* |
| 25 | [`isCohomEquiv_quotient_of_acyclic`](25-isCohomEquiv_quotient_of_acyclic.md) | lemma | 453–464 | — | — | ⬜ | *not described yet* |
| 26 | [`New.Variety.H.sigma_bijective`](26-New.Variety.H.sigma_bijective.md) | lemma | 467–512 | — | — | ⬜ | *not described yet* |
| 27 | [`kerComplex`](27-kerComplex.md) | def | 515–542 | — | — | ⬜ | *not described yet* |
| 28 | [`kerComplex_shortExact`](28-kerComplex_shortExact.md) | lemma | 545–547 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_acyclic_cover`](29-exists_acyclic_cover.md) | lemma | 550–576 | — | — | ⬜ | *not described yet* |
| 30 | [`piAbFunctor.lift`](30-piAbFunctor.lift.md) | def | 579–585 | — | — | ⬜ | *not described yet* |
| 31 | [`H.pi_bijective`](31-H.pi_bijective.md) | lemma | 588–616 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/Basic.lean`](../../../Cohomology/Etale/Basic.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/BijectiveComparisons.lean`](../../../Cohomology/Etale/BijectiveComparisons.lean/README.md)
<!-- /frag:index -->
