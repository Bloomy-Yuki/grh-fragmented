<!-- frag:readme file src/New/Reduction/Data/Existence.lean -->
# `src/New/Reduction/Data/Existence.lean`

<!-- frag:description -->
Shows that the data `New.Data P` exist at every large integer $x$, so that statements about "every datum $D$" are not empty. For $0\lt\varepsilon\lt\tfrac{1}{100}$ the scales can be chosen with

$$x_1=\bigl\lfloor e^{x^{\varepsilon/6}}\bigr\rfloor,\qquad x^\varepsilon\leq\log b\leq x^\varepsilon+1 .$$

The sparse set of places comes from a construction of Behrend's type, the primes $p_0,p_1,N$ from primes in progressions in short logarithmic windows, and the element of norm $p_0p_1$ from a pigeonhole argument in the class group of $K$. Several lemmas take the primes in windows as a hypothesis; the last theorem, `New.eventually_exists_data`, supplies them.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 987 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [Existence.lean](../../../../../../src/New/Reduction/Data/Existence.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | 9/10 | low | ⬜ | Header of the file that constructs, for every large integer x, the ranks, field, places, scales and primes used in the… |
| 2 | [`eq_of_add_mul_eq_of_sum_sq_eq`](02-eq_of_add_mul_eq_of_sum_sq_eq.md) | lemma | 60–79 | 9/10 | low | ⬜ | Strict convexity of a sphere: if a weighted mean of u and w equals v and all three have equal length, then u = v = w. |
| 3 | [`exists_three_term_free`](03-exists_three_term_free.md) | lemma | 82–119 | 9/10 | medium | ⬜ | Behrend sets: many integers in [0, o) with no nontrivial solution of (α+α')e₂ ≡ αe₁+α'e₃ mod o for all weights α+α' ≤ L. |
| 4 | [`Parameters.exists_orderOf_placeClass_eq`](04-Parameters.exists_orderOf_placeClass_eq.md) | lemma | 122–144 | 9/10 | low | ⬜ | The place of g = 1 + 3l₀q₀ has order exactly 2^s modulo a suitable power 2^(s+v) dividing q₁. |
| 5 | [`Parameters.placeClass_sq_eq`](05-Parameters.placeClass_sq_eq.md) | lemma | 147–160 | 9/10 | low | ⬜ | If a place is ±ℓ^i modulo the prime-to-ℓ part of q₁, its square is ℓ^(2i) modulo every divisor q of q₁ prime to ℓ. |
| 6 | [`modEq_orderOf_of_div_pow_eq`](06-modEq_orderOf_of_div_pow_eq.md) | lemma | 163–172 | 9/10 | low | ⬜ | In an abelian group, (g^e₂/g^e₁)^(a+b) = (g^e₃/g^e₁)^b forces (a+b)e₂ ≡ ae₁ + be₃ modulo the order of g. |
| 7 | [`Parameters.exists_large_isSparse`](07-Parameters.exists_large_isSparse.md) | lemma | 175–250 | 8/10 | medium | ⬜ | Constructs at least H^n/(nH²) places ≡ -1 mod q₀ that are sparse for all primes ℓ ≤ L, from Behrend's set of exponents. |
| 8 | [`Parameters.exists_isSparse`](08-Parameters.exists_isSparse.md) | lemma | 253–285 | 9/10 | medium | ⬜ | A sparse set of at least towerDeg(s)/W⁶ places ≡ -1 mod q₀ exists when W ≤ 2^s ≤ W^n and W is large against l₀ and n. |
| 9 | [`exists_ne_isPrincipal_mul`](09-exists_ne_isPrincipal_mul.md) | lemma | 288–302 | 9/10 | low | ⬜ | Pigeonhole in the class group: among h+1 pairs of primes with I_i J_i principal, some I_i J_j with i ≠ j is principal. |
| 10 | [`Parameters.IsPrincipalLevelPrime`](10-Parameters.IsPrincipalLevelPrime.md) | structure | 305–314 | 10/10 | medium | ⬜ | Conditions on p₀ and p₁: prime, ≡ 1 mod q₂², and between b¹⁰ and b¹¹ with b = exp L. |
| 11 | [`Parameters.IsPrincipalLevelPrime.mul_mem_Icc`](11-Parameters.IsPrincipalLevelPrime.mul_mem_Icc.md) | lemma | 317–323 | 10/10 | low | ⬜ | The product M = p₀p₁ of two primes of the principal level lies in [b²⁰, b²²]. |
| 12 | [`Parameters.exists_prime_pair_norm`](12-Parameters.exists_prime_pair_norm.md) | lemma | 326–373 | 9/10 | medium | ⬜ | Finds distinct primes p₀, p₁ ≡ 1 mod q₂² in [b¹⁰, b¹¹] whose product is a norm αᾱ from K = ℚ(√-d). |
| 13 | [`Parameters.exists_mul_star_eq_prime`](13-Parameters.exists_mul_star_eq_prime.md) | lemma | 376–387 | 10/10 | low | ⬜ | Every prime N ≡ 1 mod 4 is y·ȳ for an integer y of E, by Fermat's two-square theorem and i ∈ E. |
| 14 | [`exists_isLeast_pow`](14-exists_isLeast_pow.md) | lemma | 390–401 | 10/10 | low | ⬜ | For q > 1 and z > 1 the least power of q that is ≥ z has the form q^(e+1) with q^e < z. |
| 15 | [`exists_isLeast_two_pow_three_pow`](15-exists_isLeast_two_pow_three_pow.md) | lemma | 404–426 | 9/10 | low | ⬜ | Fixes the ranks: least power m of 2 with m ≥ √x, least power r of 3 with r ≥ x⁵, and s = 22 log₂ m ≤ 32 log x. |
| 16 | [`mul_rank_lt_two_pow`](16-mul_rank_lt_two_pow.md) | lemma | 429–450 | 8/10 | low | ⬜ | Checks 2l₀(kt+1) < 2^s for k = r+1-m, t = 5r, the room needed for sparseness at all primes ℓ ≤ kt. |
| 17 | [`Parameters.q₂_sq_le`](17-Parameters.q2_sq_le.md) | lemma | 453–462 | 8/10 | low | ⬜ | The modulus q₂² = (q₀d)^(2(s+6)) is at most W^n if s ≤ 32y and 99q₀dy ≤ n log W. |
| 18 | [`log_floor_exp_mem_Icc`](18-log_floor_exp_mem_Icc.md) | lemma | 465–471 | 10/10 | low | ⬜ | For W ≥ 0, log⌊exp W⌋ lies in [W-1, W]. |
| 19 | [`exists_isLeast_dvd_and_exp_lt`](19-exists_isLeast_dvd_and_exp_lt.md) | lemma | 474–487 | 9/10 | low | ⬜ | The least multiple of q above exp U exists and has logarithm in [U, U+1], provided 0 < q ≤ exp U. |
| 20 | [`pow_mul_exp_le_exp_pow_six`](20-pow_mul_exp_le_exp_pow_six.md) | lemma | 490–497 | 10/10 | low | ⬜ | Elementary bound W^n · exp W ≤ exp(W⁶) for W ≥ 1 and n+1 ≤ W. |
| 21 | [`exists_isLeast_dvd_log_log_mem_Icc`](21-exists_isLeast_dvd_log_log_mem_Icc.md) | lemma | 500–516 | 9/10 | low | ⬜ | The scale b, least multiple of q⌊exp W⌋ above exp(W⁶), has log b in [W⁶, W⁶+1] and log log b in [6 log W, 6 log W+1]. |
| 22 | [`Parameters.exists_isSparse_of_ranks`](22-Parameters.exists_isSparse_of_ranks.md) | lemma | 519–544 | 8/10 | medium | ⬜ | The large sparse set of places exists for the ranks m, r at x = exp y, sparse for all primes ℓ ≤ kt. |
| 23 | [`Parameters.exists_prime_log_mem_Icc_mul_star_eq`](23-Parameters.exists_prime_log_mem_Icc_mul_star_eq.md) | lemma | 547–569 | 9/10 | medium | ⬜ | Finds the level: a prime N ≡ 1 mod q₂² with log N within √L above log N₋ and N = yȳ in E. |
| 24 | [Short theorems: `ite_mul_div_mem_Icc`, `exp_five_mul_log`, `rpow_div_six_pow_six`](24-ite_mul_div_mem_Icc-and-2-more.md) | theorems | 572–586 | 9/10 | low | ⬜ | Three small facts: the weights lie in [1, b]; exp(5 log x) = x⁵; (x^(ε/6))⁶ = x^ε. |
| 25 | [`Parameters.IsAdmissibleData`](25-Parameters.IsAdmissibleData.md) | structure | 589–632 | 9/10 | medium | ⬜ | Defines admissible data at (x, W): ranks m, r, exponent s, scale b, sparse places T, primes p₀, p₁, N, elements α, β. |
| 26 | [`Data.HasFields`](26-Data.HasFields.md) | structure | 635–661 | 9/10 | low | ⬜ | Says that a data term D has the given x, x₁ = ⌊exp W⌋, b, m, r, s, T, p₀, p₁, α, N, β as its fields. |
| 27 | [`Parameters.IsLargeScale`](27-Parameters.IsLargeScale.md) | structure | 664–686 | 9/10 | medium | ⬜ | Defines a large scale W for y = log x: W^600 ≲ x, but W exceeds all needed multiples of y, yⁿ, n, h and constants. |
| 28 | [`Parameters.exists_eventually_isLargeScale`](28-Parameters.exists_eventually_isLargeScale.md) | lemma | 689–722 | 9/10 | medium | ⬜ | For 0 < ε < 1/100 there is n such that W = x^(ε/6) is a large scale for log x at every large integer x. |
| 29 | [Short theorems: `one_le`, `hundred_le`, `q₂_sq_le`, `q₁_mul_d_le`, `two_pow_le`, `q₁_mul_d_le_exp`](29-one_le-and-5-more.md) | theorems | 725–763 | 9/10 | low | ⬜ | Consequences of a large scale W: W ≥ 1, y ≥ 100, and q₂², q₁d, 2^s ≤ W^n, q₁d ≤ exp L for s ≤ 32y, L ≥ W⁶. |
| 30 | [`exists_isLeast_dvd_log_log_mem_Icc`](30-exists_isLeast_dvd_log_log_mem_Icc.md) | lemma | 766–782 | 9/10 | low | ⬜ | At a large scale W, the scale b exists: least multiple of q₁⌊exp W⌋ above exp(W⁶), with log b and log log b located. |
| 31 | [`Parameters.IsAdmissibleData.exists_hasFields`](31-Parameters.IsAdmissibleData.exists_hasFields.md) | lemma | 785–851 | 8/10 | medium | ⬜ | At a large scale W, any admissible data at x and W are the fields of a data term D, with log b in [W⁶, W⁶+1]. |
| 32 | [`eventually_exists_data_of_isAdmissibleData`](32-eventually_exists_data_of_isAdmissibleData.md) | theorem | 854–868 | 9/10 | medium | ⬜ | For 0 < ε < 1/100 and every large integer x, all admissible data at W = x^(ε/6) are the fields of some data term D. |
| 33 | [`Parameters.IsLargeScale.exists_isAdmissibleData`](33-Parameters.IsLargeScale.exists_isAdmissibleData.md) | lemma | 871–948 | 8/10 | medium | ⬜ | At a large scale W, if short windows contain logs of primes ≡ 1 mod (q₀d)^k, then admissible data exist at x and W. |
| 34 | [`eventually_exists_data`](34-eventually_exists_data.md) | theorem | 951–987 | 9/10 | medium | ⬜ | For 0 < ε < 1/100 and every large integer x, data D exist with x₁ = ⌊exp(x^(ε/6))⌋, log b ∈ [x^ε, x^ε+1], explicit m an… |

**Uses files:** [`src/Lib/Analytic/Primes.lean`](../../../../Lib/Analytic/Primes.lean/README.md) · [`src/New/Reduction/Data/AdmissibleData.lean`](../AdmissibleData.lean/README.md)

**Used by files:** [`src/New/Reduction/OneSidedBound.lean`](../../OneSidedBound.lean/README.md)
<!-- /frag:index -->
