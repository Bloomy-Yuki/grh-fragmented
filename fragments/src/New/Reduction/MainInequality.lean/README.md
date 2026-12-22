<!-- frag:readme file src/New/Reduction/MainInequality.lean -->
# `src/New/Reduction/MainInequality.lean`

<!-- frag:description -->
Combines Theorems A, B and C into the central inequality of the proof: for every admissible datum,

$$m\cdot\mathrm{rem}\leq f\,a\,(\log b)^5 .$$

Its header page is the best short account of the strategy, with a list of what cancels and a table of errors.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 162 · **Fragments:** 2 · **Reviewed:** 0/2 · **Source:** [MainInequality.lean](../../../../../src/New/Reduction/MainInequality.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–82 | 9/10 | low | ⬜ | Header of the main inequality: Theorems A and B bound a covolume from above, Theorem C fr… |
| 2 | [`star_inequality`](02-star_inequality.md) | theorem | 85–162 | 8/10 | high | ⬜ | Main inequality (⋆): for every datum D, m·rem ≤ f·a·(log b)⁵, an upper bound for weighted… |

**Uses files:** [LongForms.lean](../../Determinant/Twist/LongForms.lean/README.md) · [ShortAndEnough.lean](../ShortAndEnough.lean/README.md)

**Used by files:** [OneSidedBound.lean](../OneSidedBound.lean/README.md)
<!-- /frag:index -->
