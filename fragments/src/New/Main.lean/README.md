<!-- frag:readme file src/New/Main.lean -->
# `src/New/Main.lean`

<!-- frag:description -->
The last step from half-plane to critical line. Assuming $L(s,\chi)\neq 0$ for $\operatorname{Re}s\gt\tfrac12$, the symmetry $s\mapsto 1-s$ of the functional equation shows that all zeros with $0\lt\operatorname{Re}s\lt 1$, and all nontrivial zeros of $\zeta$, satisfy

$$\operatorname{Re}s=\tfrac12 .$$
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 71 · **Fragments:** 3 · **Reviewed:** 0/3 · **Source:** [Main.lean](../../../../src/New/Main.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–25 | 9/10 | low | ⬜ | Header of the last step: from non-vanishing in Re s > 1/2 to zeros on the critical line by the symmetry s ↦ 1 − s. |
| 2 | [`New.zeros_on_line`](02-New.zeros_on_line.md) | lemma | 28–46 | 9/10 | high | ⬜ | If no Dirichlet L(s,χ) vanishes for Re s > 1/2 (pole excepted), every zero with 0 < Re s < 1 has Re s = 1/2. |
| 3 | [`New.zeta_zeros_on_line`](03-New.zeta_zeros_on_line.md) | lemma | 49–71 | 9/10 | high | ⬜ | If no Dirichlet L(s,χ) vanishes for Re s > 1/2 (pole excepted), zeros of ζ outside {1, −2, −4, …} have Re s = 1/2. |

**Uses files:** [`src/New/Reduction/OneSidedBound.lean`](../Reduction/OneSidedBound.lean/README.md)

**Used by files:** [`src/Main.lean`](../../Main.lean/README.md)
<!-- /frag:index -->
