<!-- frag:readme file src/Lib/Adelic/Unitary/WeakApproximation.lean -->
# `src/Lib/Adelic/Unitary/WeakApproximation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 437 · **Fragments:** 19 · **Reviewed:** 0/19 · **Source:** [WeakApproximation.lean](../../../../../../src/Lib/Adelic/Unitary/WeakApproximation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–54 | — | — | ⬜ | *not described yet* |
| 2 | [`G.isClosedEmbedding_adeleMatrix`](02-G.isClosedEmbedding_adeleMatrix.md) | lemma | 57–69 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `G.ext_adeleMatrix`, `G.continuous_iff`](03-G.ext_adeleMatrix-and-1-more.md) | theorems | 72–80 | — | — | ⬜ | *not described yet* |
| 4 | [`instance {E : Type*} [Field E] [CMType E] (W : Space E n 1)…`](04-instance-E-Type-Field-E-CMType-E-W-Space-E-n-1.md) | instance | 83–98 | — | — | ⬜ | *not described yet* |
| 5 | [`instance : Infinite (unitary E)`](05-instance-Infinite-unitary-E.md) | instance | 101–132 | — | — | ⬜ | *not described yet* |
| 6 | [`_root_.New.cayleyTransform`](06-_root_.New.cayleyTransform.md) | def | 135–138 | — | — | ⬜ | *not described yet* |
| 7 | [`_root_.New.cayleyTransform_cayleyTransform`](07-_root_.New.cayleyTransform_cayleyTransform.md) | lemma | 141–155 | — | — | ⬜ | *not described yet* |
| 8 | [`_root_.New.cayleyTransform_eq_inv_mul`](08-_root_.New.cayleyTransform_eq_inv_mul.md) | lemma | 158–165 | — | — | ⬜ | *not described yet* |
| 9 | [`_root_.New.cayleyTransform_mul_eq_neg`](09-_root_.New.cayleyTransform_mul_eq_neg.md) | lemma | 168–184 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `_root_.New.map_nonsing_inv`, `_root_.New.cayleyTransform_map`](10-_root_.New.map_nonsing_inv-and-1-more.md) | theorems | 187–197 | — | — | ⬜ | *not described yet* |
| 11 | [`_root_.New.continuousAt_cayleyTransform`](11-_root_.New.continuousAt_cayleyTransform.md) | lemma | 200–208 | — | — | ⬜ | *not described yet* |
| 12 | [`formSkewPart`](12-formSkewPart.md) | def | 211–214 | — | — | ⬜ | *not described yet* |
| 13 | [`conjTranspose_formSkewPart_mul`](13-conjTranspose_formSkewPart_mul.md) | lemma | 217–222 | — | — | ⬜ | *not described yet* |
| 14 | [`smul_cayleyTransform_isometry`](14-smul_cayleyTransform_isometry.md) | lemma | 225–240 | — | — | ⬜ | *not described yet* |
| 15 | [`cayleyMap`](15-cayleyMap.md) | def | 243–253 | — | — | ⬜ | *not described yet* |
| 16 | [`eventually_tendsto_cayleyMap`](16-eventually_tendsto_cayleyMap.md) | lemma | 256–338 | — | — | ⬜ | *not described yet* |
| 17 | [`_root_.New.idem_mul_eq_sum_singleAdele`](17-_root_.New.idem_mul_eq_sum_singleAdele.md) | lemma | 341–351 | — | — | ⬜ | *not described yet* |
| 18 | [`_root_.New.G.tendsto_componentOn`](18-_root_.New.G.tendsto_componentOn.md) | lemma | 354–387 | — | — | ⬜ | *not described yet* |
| 19 | [`weak_approximation`](19-weak_approximation.md) | lemma | 390–437 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/GramMatrix.lean`](../GramMatrix.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Reduction/FiniteVolume.lean`](../../Reduction/FiniteVolume.lean/README.md) · [`src/Lib/Adelic/Unitary/RationalPoints.lean`](../RationalPoints.lean/README.md)
<!-- /frag:index -->
