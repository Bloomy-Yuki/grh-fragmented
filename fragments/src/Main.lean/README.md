<!-- frag:readme file src/Main.lean -->
# `src/Main.lean`

<!-- frag:description -->
The five headline theorems, each a one-line consequence of `New.grh`, which is the non-vanishing of $L(s,\chi)$ for $\operatorname{Re}s\gt\tfrac12$. The first, `riemannHypothesis`, has the type `RiemannHypothesis` of Mathlib; the types of the other four are defined in `Statements.lean`.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 28 · **Fragments:** 2 · **Reviewed:** 0/2 · **Source:** [Main.lean](../../../src/Main.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–3 | 9/10 | low | ⬜ | Top-level file imports New.Main; a comment attributes the proof to Levent Alpöge, with Claude. |
| 2 | [Short theorems: `riemannHypothesis`, `riemannZeta_eq_zero_re`, `LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`](02-riemannHypothesis-and-4-more.md) | theorems | 6–28 | 9/10 | high | ⬜ | Headline theorems: RH and GRH; L(s,χ) ≠ 0 for Re s > 1/2 (pole excepted), and zeros with 0 < Re s < 1 have Re s = 1/2. |

**Uses files:** [`src/New/Main.lean`](../New/Main.lean/README.md)

**Used by files:** [`scripts/PrintAxioms.lean`](../../scripts/PrintAxioms.lean/README.md)
<!-- /frag:index -->
