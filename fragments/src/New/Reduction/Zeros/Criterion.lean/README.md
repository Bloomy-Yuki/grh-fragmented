<!-- frag:readme file src/New/Reduction/Zeros/Criterion.lean -->
# `src/New/Reduction/Zeros/Criterion.lean`

<!-- frag:description -->
The analytic bridge from primes to zeros. If the remainder satisfies $R_{q_0}(x)\leq x^{\beta-1}$ for large $x$, for all primes $d$ of one residue class, then

$$L(\rho,\psi)\neq 0\quad\text{for all}\ \psi\ \text{mod}\ q_0,\ \operatorname{Re}\rho\gt\beta,\ \rho\neq 1 .$$

The proof uses Landau's lemma, so an upper bound is enough. The choice of a $d$ whose twists have no zeros nearby replaces the usual assumption that there are no real zeros.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 95 · **Fragments:** 2 · **Reviewed:** 0/2 · **Source:** [Criterion.lean](../../../../../../src/New/Reduction/Zeros/Criterion.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–31 | 9/10 | low | ⬜ | Header of the one-sided criterion: upper bounds x^(β−1) for prime remainders exclude zeros of L(s, ψ) with Re s > β. |
| 2 | [`New.LFunction_ne_zero_of_primeRemainder_le`](02-New.LFunction_ne_zero_of_primeRemainder_le.md) | theorem | 34–95 | 8/10 | high | ⬜ | One-sided criterion: if R_{q₀}(x) ≤ x^(β−1) for large x and all primes d ≡ d₀ mod q₀, then L(ρ, ψ) ≠ 0 for Re ρ > β, ρ… |

**Uses files:** [`src/Lib/Analytic/Landau.lean`](../../../../Lib/Analytic/Landau.lean/README.md) · [`src/Lib/Analytic/QuadraticTwist.lean`](../../../../Lib/Analytic/QuadraticTwist.lean/README.md) · [`src/New/Reduction/Zeros/PrimeError.lean`](../PrimeError.lean/README.md)

**Used by files:** [`src/New/Reduction/OneSidedBound.lean`](../../OneSidedBound.lean/README.md)
<!-- /frag:index -->
