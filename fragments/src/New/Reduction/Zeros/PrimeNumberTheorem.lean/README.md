<!-- frag:readme file src/New/Reduction/Zeros/PrimeNumberTheorem.lean -->
# `src/New/Reduction/Zeros/PrimeNumberTheorem.lean`

<!-- frag:description -->
A prime number theorem for the remainder $R_q$. For an odd prime $d$ not dividing $q$ and every $B\in\mathbb{N}$,

$$|R_q(y)|\leq\frac{1}{(\log y)^B}\qquad\text{for all large }y .$$

It is proved with a Tauberian theorem from a zero-free region slightly to the left of $\operatorname{Re}s=1$. How large $y$ must be is not specified and may depend on $B$, $d$ and $q$. This is a classical bound, much weaker than the final theorem; it is used only at the very large cut-off $x_1$.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 260 · **Fragments:** 13 · **Reviewed:** 0/13 · **Source:** [PrimeNumberTheorem.lean](../../../../../../src/New/Reduction/Zeros/PrimeNumberTheorem.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–38 | 9/10 | low | ⬜ | Set-up of the file proving that R_q(y) tends to 0 faster than every power of 1/log y. |
| 2 | [`sum_Icc_vonMangoldt_le_six_mul`](02-sum_Icc_vonMangoldt_le_six_mul.md) | lemma | 41–45 | 10/10 | low | ⬜ | Chebyshev's bound with a round constant: the sum of Λ(n) over n ≤ z is at most 6z. |
| 3 | [`countError`](03-countError.md) | def | 48–52 | 10/10 | medium | ⬜ | Defines the error 𝓔_q(t): the sum of λ(n) over n ≤ t, minus t/φ(q). |
| 4 | [`abs_countError_le`](04-abs_countError_le.md) | lemma | 55–64 | 10/10 | low | ⬜ | Chebyshev-type bound \|𝓔_q(t)\| ≤ 13t for t ≥ 0. |
| 5 | [`intervalIntegrable_countError_div_sq`](05-intervalIntegrable_countError_div_sq.md) | lemma | 67–82 | 9/10 | low | ⬜ | 𝓔_q(t)/t² is integrable on every interval [y, z] with 1 ≤ y ≤ z. |
| 6 | [`primeRemainder_eq_integral_countError_sub`](06-primeRemainder_eq_integral_countError_sub.md) | lemma | 85–119 | 8/10 | medium | ⬜ | Integral formula: R_q(y) is the integral of 𝓔_q(t)/t² over [1, y], minus the constant re G_q(1). |
| 7 | [`abs_primeRemainder_sub_le`](07-abs_primeRemainder_sub_le.md) | lemma | 122–143 | 9/10 | low | ⬜ | R_q varies slowly: \|R_q(z) − R_q(y)\| ≤ 13(z − y)/y for 1 ≤ y ≤ z. |
| 8 | [`abs_primeRemainder_exp_sub_le`](08-abs_primeRemainder_exp_sub_le.md) | lemma | 146–159 | 9/10 | low | ⬜ | In the variable v = log y the remainder is Lipschitz: steps v − u ≤ 1 change R_q by at most 26(v − u). |
| 9 | [`analyticAt_logDerivMean`](09-analyticAt_logDerivMean.md) | lemma | 162–170 | 9/10 | low | ⬜ | G_q is analytic at every point where none of the L-functions mod q and none of their twists vanish. |
| 10 | [`norm_logDerivMean_le`](10-norm_logDerivMean_le.md) | lemma | 173–188 | 9/10 | low | ⬜ | If all logarithmic derivatives at s have norm ≤ C, then ‖G_q(s)‖ ≤ 2CN + 1, N the number of characters. |
| 11 | [`eventually_norm_logDerivMean_div_le`](11-eventually_norm_logDerivMean_div_le.md) | lemma | 191–228 | 8/10 | medium | ⬜ | For large l, G_q(s)/s is holomorphic and at most l²⁶ on re s ≥ 1 − l⁻²⁶, \|s\| ≤ e^l. |
| 12 | [`eventually_abs_primeRemainder_le`](12-eventually_abs_primeRemainder_le.md) | theorem | 231–248 | 9/10 | medium | ⬜ | Prime number theorem for R_q: for every B, \|R_q(y)\| ≤ (log y)^(−B) for all large y. |
| 13 | [`tendsto_primeRemainder`](13-tendsto_primeRemainder.md) | theorem | 251–260 | 10/10 | medium | ⬜ | R_q(y) → 0 as y → ∞, so re G_q(1) is the limit of the smoothed prime sum minus log y/φ(q). |

**Uses files:** [`src/Lib/Analytic/PrimeNumberTheorem/Tauberian.lean`](../../../../Lib/Analytic/PrimeNumberTheorem/Tauberian.lean/README.md) · [`src/Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean`](../../../../Lib/Analytic/PrimeNumberTheorem/ZeroFreeRegion.lean/README.md) · [`src/New/Reduction/Zeros/PrimeError.lean`](../PrimeError.lean/README.md)

**Used by files:** [`src/New/Reduction/OneSidedBound.lean`](../../OneSidedBound.lean/README.md)
<!-- /frag:index -->
