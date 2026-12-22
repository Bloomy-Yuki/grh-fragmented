<!-- frag:readme file src/New/Reduction/Data/AdmissibleData.lean -->
# `src/New/Reduction/Data/AdmissibleData.lean`

<!-- frag:description -->
Defines the data `New.Data P` over fixed parameters $P=(q_0,d)$: the scales $x\ll x_1\ll b$, the number $m\approx\sqrt{x}$ of lifts, the ranks, the field $E$, the weights $\kappa$, and the primes $p_0,p_1,N$. Almost every later statement is about such a datum `D`. The file also bounds the lower end $N_-$ of the range for the level,

$$m\log b\leq\log N_-\leq 24\,m\log b .$$
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 406 · **Fragments:** 11 · **Reviewed:** 0/11 · **Source:** [AdmissibleData.lean](../../../../../../src/New/Reduction/Data/AdmissibleData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | 8/10 | low | ⬜ | Header of the file on admissible data: a dictionary of letters, the main definitions and the notions used from other fi… |
| 2 | [Short definitions: `New.Parameters.constantBound`, `New.Parameters.IsSparse`, `New.Parameters.logLevelMin`](02-New.Parameters.constantBound-and-2-more.md) | definitions | 49–74 | 7/10 | medium | ⬜ | Defines the constant depending on q₀ and d, the sparseness of a set of places, and log N₋, the lower end of the level r… |
| 3 | [`New.Data`](03-New.Data.md) | structure | 77–172 | 7/10 | medium | ⬜ | The structure of admissible data: scales x ≪ x₁ ≪ b, ranks m and r, the field E, sparse b-places, weights, primes p₀, p… |
| 4 | [Short definitions: `x`, `x₁`, `b`, `E`, `Φ`, `q₁`, `f`, `cyclotomicConductor`, `rootDisc`, `k`](04-x-and-9-more.md) | definitions | 175–217 | 9/10 | low | ⬜ | Short names for a datum D: x, x₁, b, the field E and its infinite places, q₁, f, q₁d, the root discriminant and the ran… |
| 5 | [Short definitions: `t`, `halfGap`, `gap`, `reducedHalfGap`, `a`, `offWeight`, `placeOfInt`, `n`, `posRank`, `instance (j : Fin 2) : Fact (D.levelPrime j).Prime`](05-t-and-9-more.md) | definitions | 220–259 | 8/10 | low | ⬜ | Numerical quantities of a datum: t = 5r, gap Δ = 2r⁸, order a = xb, off-weight a/x₁, ranks nⱼ = k + j(t+1), and related… |
| 6 | [Short definitions: `M`, `aPlaces`, `shiftedWeight`, `liftWeight`, `primeSum`, `errorUnit`, `jetSize`, `directionAmount`](06-M-and-7-more.md) | definitions | 262–301 | 8/10 | medium | ⬜ | Level M = p₀p₁, a-places, lift weights κⱼ = κ + (j+½)Δ, the prime sum, jet size and the direction amount Σ(s∞ − s_fin). |
| 7 | [`one_le_rootDiscr`](07-one_le_rootDiscr.md) | lemma | 304–316 | 10/10 | low | ⬜ | The root discriminant of any number field is at least 1. |
| 8 | [`rootDiscr_mem_Icc`](08-rootDiscr_mem_Icc.md) | lemma | 319–334 | 9/10 | low | ⬜ | If a positive integer c lies in the different of K, then 1 ≤ root discriminant of K ≤ c. |
| 9 | [`sum_log_div_card_mem_Icc`](09-sum_log_div_card_mem_Icc.md) | lemma | 337–349 | 10/10 | low | ⬜ | If all κᵢ lie in [1, e^L] on a nonempty finite index set, the mean of log κᵢ lies in [0, L]. |
| 10 | [`log_mul_div_two_pi_mem_Icc`](10-log_mul_div_two_pi_mem_Icc.md) | lemma | 352–371 | 10/10 | low | ⬜ | If L ≥ 7, M ∈ [e^{20L}, e^{22L}] and R ∈ [1, e^L], then log(MR/2π) lies in [19L, 23L]. |
| 11 | [`Parameters.logLevelMin_mem_Icc`](11-Parameters.logLevelMin_mem_Icc.md) | lemma | 374–406 | 9/10 | medium | ⬜ | Under size bounds on weights, M and q₁d, with b = e^L, L ≥ 7 and m ≥ 2: m·log b ≤ log N₋ ≤ 24·m·log b. |

**Uses files:** [`src/New/Derivatives/Vacuum/IntegralVacuum.lean`](../../../Derivatives/Vacuum/IntegralVacuum.lean/README.md) · [`src/New/Reduction/Zeros/PrimeError.lean`](../../Zeros/PrimeError.lean/README.md)

**Used by files:** [`src/New/Congruences/LocalLoss/Basic.lean`](../../../Congruences/LocalLoss/Basic.lean/README.md) · [`src/New/Reduction/Data/Existence.lean`](../Existence.lean/README.md) · [`src/New/Reduction/Data/Magnitudes.lean`](../Magnitudes.lean/README.md)
<!-- /frag:index -->
