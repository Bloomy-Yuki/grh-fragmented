<!-- frag:readme file src/Statements.lean -->
# `src/Statements.lean`

<!-- frag:description -->
The definitions that fix what is claimed. The file imports only Mathlib and defines four propositions: the Riemann hypothesis for $\zeta$, the non-vanishing

$$L(s,\chi)\neq 0\quad\text{for}\ \operatorname{Re}s\gt\tfrac12$$

for all Dirichlet characters $\chi$ (the pole excepted), the version for zeros with $0\lt\operatorname{Re}s\lt 1$, and its case of primitive characters. Anyone who wants to know what is claimed must read this file; all other definitions occur only inside the proof.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 21 · **Fragments:** 2 · **Reviewed:** 0/2 · **Source:** [Statements.lean](../../../src/Statements.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–2 | 10/10 | high | ⬜ | The statement file imports only Mathlib, so its definitions use no notion defined in this project. |
| 2 | [Short definitions: `RiemannZetaZerosOnLine`, `DirichletLNonvanishingRightOfHalf`, `DirichletLZerosOnLine`, `PrimitiveDirichletLZerosOnLine`](02-RiemannZetaZerosOnLine-and-3-more.md) | definitions | 5–21 | 9/10 | high | ⬜ | The four propositions: RH for ζ, L(s,χ) ≠ 0 for Re s > 1/2, zeros in the critical strip on Re s = 1/2, and the primitiv… |

**Used by files:** [`Challenge.lean`](../../Challenge.lean/README.md) · [`src/New/Reduction/OneSidedBound.lean`](../New/Reduction/OneSidedBound.lean/README.md)

**External packages:** `Mathlib`
<!-- /frag:index -->
