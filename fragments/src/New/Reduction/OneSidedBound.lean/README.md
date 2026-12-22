<!-- frag:readme file src/New/Reduction/OneSidedBound.lean -->
# `src/New/Reduction/OneSidedBound.lean`

<!-- frag:description -->
From the main inequality to the theorem. With the prime number theorem at the much larger cut-off $x_1$, the main inequality gives, for every $\varepsilon\gt 0$ and all sufficiently large $x$,

$$R_{q_0}(x)\leq x^{-1/2+\varepsilon},$$

and the one-sided criterion turns this into `New.grh`: no $L(s,\chi)$ vanishes for $\operatorname{Re}s\gt\tfrac12$, the pole excepted.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 289 · **Fragments:** 10 · **Reviewed:** 0/10 · **Source:** [OneSidedBound.lean](../../../../../src/New/Reduction/OneSidedBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–27 | 9/10 | low | ⬜ | Imports and header of the file deducing non-vanishing for Re s > 1/2 from a one-sided bound on a prime-sum remainder. |
| 2 | [`Data.primeRemainder_le`](02-Data.primeRemainder_le.md) | lemma | 30–71 | 9/10 | medium | ⬜ | For admissible data, R_q₀(x) ≤ φ(q₀) log⁶b / m + \|R_q₀(x₁)\| + log b · \|R₁(x₁)\|. |
| 3 | [`eventually_exists_data_scales`](03-eventually_exists_data_scales.md) | lemma | 74–95 | 9/10 | medium | ⬜ | For all large integers x there is admissible data at x with log b ≤ 2x^ε, m ≥ √x and log x₁ ≥ x^(ε/12). |
| 4 | [`eventually_abs_primeRemainder_exp_le`](04-eventually_abs_primeRemainder_exp_le.md) | lemma | 98–125 | 9/10 | low | ⬜ | For large x and l ≥ x^(ε/12), both \|R_q₀(e^l)\| and \|R₁(e^l)\| are at most x⁻², by the prime number theorem. |
| 5 | [`eventually_primeRemainder_natCast_le`](05-eventually_primeRemainder_natCast_le.md) | lemma | 128–165 | 9/10 | medium | ⬜ | For 0 < ε < 1/100 and large integers x, R_q₀(x) ≤ (64 φ(q₀) + 3) · x^(−1/2 + 6ε). |
| 6 | [`primeRemainder_sub_primeRemainder_floor_le`](06-primeRemainder_sub_primeRemainder_floor_le.md) | lemma | 168–179 | 9/10 | low | ⬜ | Passing from y ≥ 2 to its floor raises the remainder by at most 26/y. |
| 7 | [`natFloor_rpow_le_two_mul_rpow`](07-natFloor_rpow_le_two_mul_rpow.md) | lemma | 182–195 | 10/10 | low | ⬜ | For y ≥ 2 and −1 ≤ t ≤ 0, ⌊y⌋^t ≤ 2 y^t. |
| 8 | [`dvd_two_mul_succ_and_not_dvd_succ`](08-dvd_two_mul_succ_and_not_dvd_succ.md) | lemma | 198–211 | 10/10 | low | ⬜ | If q₀ > 0 is even and d ≡ q₀/2 − 1 (mod q₀), then q₀ divides 2(d+1) but not d+1. |
| 9 | [`eventually_primeRemainder_le_rpow`](09-eventually_primeRemainder_le_rpow.md) | theorem | 214–253 | 9/10 | high | ⬜ | For 18480 \| q₀ and a prime d ≡ q₀/2 − 1 (mod q₀), R_q₀(y) ≤ y^(−1/2+ε) for all large real y. |
| 10 | [`grh`](10-grh.md) | theorem | 256–289 | 9/10 | high | ⬜ | For every Dirichlet character χ, L(s, χ) ≠ 0 when Re s > 1/2, excluding s = 1 for trivial χ. |

**Uses files:** [`src/New/Reduction/Data/Existence.lean`](../Data/Existence.lean/README.md) · [`src/New/Reduction/MainInequality.lean`](../MainInequality.lean/README.md) · [`src/New/Reduction/Zeros/Criterion.lean`](../Zeros/Criterion.lean/README.md) · [`src/New/Reduction/Zeros/PrimeNumberTheorem.lean`](../Zeros/PrimeNumberTheorem.lean/README.md) · [`src/Statements.lean`](../../../Statements.lean/README.md)

**Used by files:** [`src/New/Main.lean`](../../Main.lean/README.md)
<!-- /frag:index -->
