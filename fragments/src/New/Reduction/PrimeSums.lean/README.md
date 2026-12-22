<!-- frag:readme file src/New/Reduction/PrimeSums.lean -->
# `src/New/Reduction/PrimeSums.lean`

<!-- frag:description -->
Defines the main amount, the expected value of the prime sums and the total remainder $\mathrm{rem}$, the three quantities of the main inequality. It expresses $\mathrm{rem}$ through remainders $R_q$ of sums over prime powers $n\equiv 1$ mod $q$ (`totalRemainder_eq`), which is how the main inequality becomes a statement about primes.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 332 · **Fragments:** 20 · **Reviewed:** 0/20 · **Source:** [PrimeSums.lean](../../../../../src/New/Reduction/PrimeSums.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–36 | 9/10 | low | ⬜ | Imports, header and setup of the file defining the main amount, expected prime sum and total remainder. |
| 2 | [`lambdaKResidueClass_eq_ite`](02-lambdaKResidueClass_eq_ite.md) | lemma | 39–44 | 9/10 | low | ⬜ | Λ_K restricted to n ≡ 1 mod q equals Λ_K (the case q = 1) on that class and 0 elsewhere. |
| 3 | [`sum_lambdaKResidueClass_mul_posPart`](03-sum_lambdaKResidueClass_mul_posPart.md) | lemma | 47–55 | 9/10 | low | ⬜ | For 0 < z ≤ A (A ∈ ℕ), ∑ Λ_K(n)(A/n − A/z)₊ over n ≤ A equals A·(R_q(z) + log z/φ(q) + c_q). |
| 4 | [Short definitions: `mainAmount`, `mainPrimeSum`, `totalRemainder`](04-mainAmount-and-2-more.md) | definitions | 58–80 | 9/10 | medium | ⬜ | Defines the main amount m·k·h_dir, the expected prime sum s_main and the total remainder over the a-places. |
| 5 | [Short theorems: `card_aPlaces`, `f_eq_card_aPlaces_mul`](05-card_aPlaces-and-1-more.md) | theorems | 83–94 | 9/10 | low | ⬜ | The number of places ≡ 1 mod q₀ is towerDeg, and the total number of places is f = #Φ_a · φ(q₀). |
| 6 | [`mem_aPlaces_iff_of_mul_mem_bPlaces`](06-mem_aPlaces_iff_of_mul_mem_bPlaces.md) | lemma | 97–107 | 9/10 | low | ⬜ | If −nτ is a b-place, then τ is an a-place exactly when n ≡ 1 mod q₀. |
| 7 | [`card_filter_mem_bPlaces`](07-card_filter_mem_bPlaces.md) | lemma | 110–119 | 9/10 | low | ⬜ | The number of a-places τ with −nτ a b-place is #Φ_b if n ≡ 1 mod q₀, and 0 otherwise. |
| 8 | [`sum_aPlaces_lambdaKResidueClass_mul_posPart`](08-sum_aPlaces_lambdaKResidueClass_mul_posPart.md) | lemma | 122–143 | 9/10 | low | ⬜ | Evaluates, for one integer n, the sum over a-places τ of Λ_K(n)(a/n − κ(−nτ))₊. |
| 9 | [`sum_aPlaces_primeSum`](09-sum_aPlaces_primeSum.md) | lemma | 146–163 | 9/10 | medium | ⬜ | The sum over a-places of the prime sums s_fin(a, τ) equals a times explicit remainders R_q plus a times main terms. |
| 10 | [`sum_log_weight`](10-sum_log_weight.md) | lemma | 166–175 | 10/10 | low | ⬜ | Sum of log κ(τ) over all places is f·log(a/x₁) − #Φ_b·log(x/x₁). |
| 11 | [`card_aPlaces_mul_mainPrimeSum`](11-card_aPlaces_mul_mainPrimeSum.md) | lemma | 178–190 | 9/10 | low | ⬜ | #Φ_a · s_main equals the main term of the sum of the prime sums over the a-places. |
| 12 | [`totalRemainder_eq`](12-totalRemainder_eq.md) | lemma | 193–200 | 10/10 | medium | ⬜ | The total remainder equals a·(#Φ_b(R_q₀(x) − R_q₀(x₁)) + #Φ_a R₁(x₁)). |
| 13 | [`lambdaKResidueClass_mul_posPart_le_ite`](13-lambdaKResidueClass_mul_posPart_le_ite.md) | lemma | 203–222 | 9/10 | low | ⬜ | Each term Λ_K(n)(y/n − κ(σ))₊ with y ≤ a is at most 2yΛ(n)/n for n ≤ x₁ and vanishes beyond. |
| 14 | [`primeSum_le`](14-primeSum_le.md) | lemma | 225–241 | 9/10 | low | ⬜ | For 0 ≤ y ≤ a, the prime sum s_fin(y, τ) is at most 4y·log x₁. |
| 15 | [`primeSum_mem_Icc`](15-primeSum_mem_Icc.md) | lemma | 244–252 | 9/10 | low | ⬜ | For 0 ≤ y ≤ a, the prime sum s_fin(y, τ) lies between 0 and y·log b. |
| 16 | [`jetSize_mem_Icc`](16-jetSize_mem_Icc.md) | lemma | 255–274 | 8/10 | low | ⬜ | For integers y ≤ a, the size s_∞(y) = log y! + y log(M/Ω) lies between 20y·log b and 25y·log b. |
| 17 | [`jetSize_sub_primeSum_mem_Icc`](17-jetSize_sub_primeSum_mem_Icc.md) | lemma | 277–290 | 9/10 | low | ⬜ | At y = κ(τ), the difference s_∞(y) − s_fin(y, τ) lies between y·log b and 25y·log b. |
| 18 | [`directionAmount_mem_Icc`](18-directionAmount_mem_Icc.md) | lemma | 293–312 | 9/10 | medium | ⬜ | The direction amount lies between b·#Φ_a and 25·f·b·log b. |
| 19 | [`le_mainAmount`](19-le_mainAmount.md) | lemma | 315–322 | 8/10 | medium | ⬜ | The main amount m·k·h_dir is at least x⁴·f·a. |
| 20 | [`mainAmount_nonneg`](20-mainAmount_nonneg.md) | lemma | 325–332 | 10/10 | low | ⬜ | The main amount is nonnegative. |

**Uses files:** [`src/New/Reduction/Data/Sizes.lean`](../Data/Sizes.lean/README.md)

**Used by files:** [`src/New/UpperBound/Size/ArchimedeanSize.lean`](../../UpperBound/Size/ArchimedeanSize.lean/README.md)
<!-- /frag:index -->
