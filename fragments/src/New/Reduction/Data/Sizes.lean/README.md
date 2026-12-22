<!-- frag:readme file src/New/Reduction/Data/Sizes.lean -->
# `src/New/Reduction/Data/Sizes.lean`

<!-- frag:description -->
Concrete sizes for a datum, for example $x^{10}\leq\mathrm{rd}_E\leq x^{12}$ for the root discriminant of $E$ and $\log h_E\leq x^{30}$ for its class number. The table in the header page is a good reference while reading other files.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 268 · **Fragments:** 14 · **Reviewed:** 0/14 · **Source:** [Sizes.lean](../../../../../../src/New/Reduction/Data/Sizes.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–42 | 8/10 | low | ⬜ | Header for size estimates on admissible data: scales, ranks, field invariants, primes, level and the number Ω. |
| 2 | [Short theorems: `x_pow_le_x₁`, `x₁_pow_le_b`, `logX₁_pow_le_logB`, `logB_pow_le_x`](02-x_pow_le_x1-and-3-more.md) | theorems | 45–71 | 9/10 | low | ⬜ | The scales satisfy x^(10⁶) ≤ x₁, x₁^(10⁶) ≤ b, (log x₁)⁶ ≤ log b and (log b)¹⁰⁰ ≤ x. |
| 3 | [`m_sq_mem_Icc`](03-m_sq_mem_Icc.md) | lemma | 74–84 | 9/10 | low | ⬜ | The number m of lifts satisfies x ≤ m² ≤ 4x. |
| 4 | [`towerExp_ne_zero`](04-towerExp_ne_zero.md) | lemma | 87–92 | 9/10 | low | ⬜ | The tower exponent s, with 2^s = m^22, is nonzero. |
| 5 | [`x₁_pow_le_sqrt_b`](05-x1_pow_le_sqrt_b.md) | lemma | 95–105 | 8/10 | low | ⬜ | x₁^(3 l₀²) ≤ √b, where l₀ is the least power of 3 above 27s. |
| 6 | [Short theorems: `r_le_two_mul_k`, `m_pow_eq_two_pow_towerExp`, `m_pow_le_two_pow_l₀`](06-r_le_two_mul_k-and-2-more.md) | theorems | 108–133 | 9/10 | low | ⬜ | r ≤ 2k for the ranks, m²² = 2^s, and m^594 ≤ 2^(l₀). |
| 7 | [`f_mem_Icc`](07-f_mem_Icc.md) | lemma | 136–148 | 9/10 | low | ⬜ | The number f of infinite places of E satisfies m²² ≤ f ≤ q₁. |
| 8 | [Short theorems: `f_even`, `q₁_le`](08-f_even-and-1-more.md) | theorems | 151–159 | 8/10 | low | ⬜ | The number f of infinite places of E is even, and q₁ ≤ x¹². |
| 9 | [`q₂_le`](09-q2_le.md) | lemma | 162–177 | 9/10 | low | ⬜ | The modulus q₂ = (q₀d)^(s+6) is at most x^(33 q₀ d). |
| 10 | [`log_classNumber_le`](10-log_classNumber_le.md) | lemma | 180–194 | 8/10 | low | ⬜ | The class number h_E of the CM field satisfies log h_E ≤ x^30. |
| 11 | [`a_div_x₁_mem_Icc`](11-a_div_x1_mem_Icc.md) | lemma | 197–219 | 9/10 | low | ⬜ | With a = x·b, the quotient a/x₁ lies between x^999 and b/x^999. |
| 12 | [Short theorems: `levelPrime_mem_Ioo`, `bigOmega_le_one`](12-levelPrime_mem_Ioo-and-1-more.md) | theorems | 222–242 | 8/10 | low | ⬜ | Each prime p_i lies strictly between b² and the level N, and the number Ω is at most 1. |
| 13 | [`log_M_div_bigOmega_mem_Icc`](13-log_M_div_bigOmega_mem_Icc.md) | lemma | 245–255 | 8/10 | low | ⬜ | 20 log b ≤ log(M/Ω) ≤ 23 log b, where M = p₀p₁. |
| 14 | [`abs_log_M_mul_rootDisc_le`](14-abs_log_M_mul_rootDisc_le.md) | lemma | 258–268 | 8/10 | low | ⬜ | \|log(M·rd_E/2π)\| ≤ 23 log b. |

**Uses files:** [`src/New/Reduction/Data/LevelAndTwists.lean`](../LevelAndTwists.lean/README.md)

**Used by files:** [`src/New/Reduction/PrimeSums.lean`](../../PrimeSums.lean/README.md) · [`src/New/UpperBound/Objects/LiftChains.lean`](../../../UpperBound/Objects/LiftChains.lean/README.md)
<!-- /frag:index -->
