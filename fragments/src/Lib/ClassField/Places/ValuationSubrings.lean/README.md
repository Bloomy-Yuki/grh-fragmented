<!-- frag:readme file src/Lib/ClassField/Places/ValuationSubrings.lean -->
# `src/Lib/ClassField/Places/ValuationSubrings.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 699 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [ValuationSubrings.lean](../../../../../../src/Lib/ClassField/Places/ValuationSubrings.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`algebraMap_ringOfIntegers_mem`](02-algebraMap_ringOfIntegers_mem.md) | theorem | 68–74 | — | — | ⬜ | *not described yet* |
| 3 | [`centrePrime`](03-centrePrime.md) | def | 77–81 | — | — | ⬜ | *not described yet* |
| 4 | [`mem_centrePrime`](04-mem_centrePrime.md) | lemma | 84–85 | — | — | ⬜ | *not described yet* |
| 5 | [`instance {k : Type*} [Field k] [Algebra K k] [Algebra k Ω]…`](05-instance-k-Type-Field-k-Algebra-K-k-Algebra-k.md) | instance | 88–94 | — | — | ⬜ | *not described yet* |
| 6 | [`isUniformiser_iff_of_isEquiv`](06-isUniformiser_iff_of_isEquiv.md) | theorem | 97–118 | — | — | ⬜ | *not described yet* |
| 7 | [`instance : (centrePrime K A).IsPrime`](07-instance-centrePrime-K-A-.IsPrime.md) | instance | 121–121 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `of_le_centrePrime`, `isPlaceOver_below`, `centrePrime_liesOver`](08-of_le_centrePrime-and-2-more.md) | theorems | 124–146 | — | — | ⬜ | *not described yet* |
| 9 | [`isEquiv`](09-isEquiv.md) | lemma | 149–173 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `valuationVia_eq_one_iff`, `unique`, `valuation_natCast_lt_one_iff`, `valuation_natCast_eq_one_iff`, `valuation_q_lt_one`, `isUniformiser_iff`, `smul`](10-valuationVia_eq_one_iff-and-6-more.md) | theorems | 176–211 | — | — | ⬜ | *not described yet* |
| 11 | [`FinPlace.isPlaceOver_placeOver`](11-FinPlace.isPlaceOver_placeOver.md) | lemma | 214–227 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `absNorm_span_natCast_rat`, `prime_span_natCast_rat`](12-absNorm_span_natCast_rat-and-1-more.md) | theorems | 230–238 | — | — | ⬜ | *not described yet* |
| 13 | [`ratPlace`](13-ratPlace.md) | def | 241–242 | — | — | ⬜ | *not described yet* |
| 14 | [`q_ratPlace`](14-q_ratPlace.md) | lemma | 245–245 | — | — | ⬜ | *not described yet* |
| 15 | [`valuation_eq_one_of_ne_ratPlace`](15-valuation_eq_one_of_ne_ratPlace.md) | lemma | 248–255 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `valuation_ratPlace`, `isPlaceOver_ratPlace_of_valuation_lt_one`](16-valuation_ratPlace-and-1-more.md) | theorems | 258–270 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_rat_place_of_prime`](17-exists_rat_place_of_prime.md) | lemma | 273–285 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `instance : Algebra.IsAlgebraic (𝓞 K) Ω`, `instance : IsGaloisGroup Γ (𝓞 K) (𝓞 Ω)`](18-instance-Algebra.IsAlgebraic-O-K-and-1-more.md) | definitions | 288–299 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_isPlaceOver_of_val_ne_one`](19-exists_isPlaceOver_of_val_ne_one.md) | lemma | 302–316 | — | — | ⬜ | *not described yet* |
| 20 | [`finite_ramified`](20-finite_ramified.md) | lemma | 319–356 | — | — | ⬜ | *not described yet* |
| 21 | [`IsPlaceOver.exists_above`](21-IsPlaceOver.exists_above.md) | lemma | 359–376 | — | — | ⬜ | *not described yet* |
| 22 | [`IsPlaceOver.exists_smul`](22-IsPlaceOver.exists_smul.md) | lemma | 379–412 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `norm_le_one_of_isIntegral`, `norm_ringOfIntegers_le`](23-norm_le_one_of_isIntegral-and-1-more.md) | theorems | 415–441 | — | — | ⬜ | *not described yet* |
| 24 | [`placeOfEmb`](24-placeOfEmb.md) | def | 444–458 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `isEquiv_placeOfEmb`, `mem_placeOfEmb`](25-isEquiv_placeOfEmb-and-1-more.md) | theorems | 461–471 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `complexToCp`, `inducedPrime`](26-complexToCp-and-1-more.md) | definitions | 474–485 | — | — | ⬜ | *not described yet* |
| 27 | [`natCast_mem_placeOfEmb`](27-natCast_mem_placeOfEmb.md) | lemma | 488–491 | — | — | ⬜ | *not described yet* |
| 28 | [`instance : FiniteDimensional ℚ_[p] (adjoin ℚ_[p] (Set.range…`](28-instance-FiniteDimensional-Q_-p-adjoin-Q_-p-Set.range.md) | instance | 494–501 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_placeOfEmb_extension`](29-exists_placeOfEmb_extension.md) | lemma | 504–556 | — | — | ⬜ | *not described yet* |
| 30 | [`placeOfEmbExtension`](30-placeOfEmbExtension.md) | def | 559–561 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `continuous_placeOfEmbExtension`, `placeOfEmbExtension_algebraMap`, `placeOfEmbExtension_mem_adjoin`, `valuation_comap_placeOfEmbExtension_isEquiv`](31-continuous_placeOfEmbExtension-and-3-more.md) | theorems | 564–586 | — | — | ⬜ | *not described yet* |
| 32 | [`adeleExtension`](32-adeleExtension.md) | def | 589–592 | — | — | ⬜ | *not described yet* |
| 33 | [Short theorems: `adeleExtension_algebraMap`, `continuous_adeleExtension`, `norm_adeleExtension_eq_iff`, `norm_adeleExtension_le_one`](33-adeleExtension_algebraMap-and-3-more.md) | theorems | 595–617 | — | — | ⬜ | *not described yet* |
| 34 | [`placeOfEmb_comp_star`](34-placeOfEmb_comp_star.md) | lemma | 620–631 | — | — | ⬜ | *not described yet* |
| 35 | [`adeleExtension_star`](35-adeleExtension_star.md) | lemma | 634–641 | — | — | ⬜ | *not described yet* |
| 36 | [`weightEmbedding`](36-weightEmbedding.md) | abbrev | 644–652 | — | — | ⬜ | *not described yet* |
| 37 | [`instance : w.asIdeal.LiesOver (w.below K).asIdeal`](37-instance-w.asIdeal.LiesOver-w.below-K-.asIdeal.md) | instance | 655–671 | — | — | ⬜ | *not described yet* |
| 38 | [`New.FinPlace.ncard_mul_ramificationIdx_mul_inertiaDeg`](38-New.FinPlace.ncard_mul_ramificationIdx_mul_inertiaDeg.md) | lemma | 674–699 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/Basic.lean`](../../../Adelic/Adeles/Basic.lean/README.md) · [`src/Lib/ClassField/Places/ProfiniteGalois.lean`](../ProfiniteGalois.lean/README.md) · [`src/Lib/General/Algebra/AdicCompletion.lean`](../../../General/Algebra/AdicCompletion.lean/README.md) · [`src/Lib/General/Topology.lean`](../../../General/Topology.lean/README.md)

**Used by files:** [`src/Lib/CM/ChowlaSelberg.lean`](../../../CM/ChowlaSelberg.lean/README.md) · [`src/Lib/ClassField/Places/LocalFields.lean`](../LocalFields.lean/README.md) · [`src/New/Derivatives/Field/PrimeDecomposition.lean`](../../../../New/Derivatives/Field/PrimeDecomposition.lean/README.md)
<!-- /frag:index -->
