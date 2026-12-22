<!-- frag:readme file src/New/Reduction/Data/Magnitudes.lean -->
# `src/New/Reduction/Data/Magnitudes.lean`

<!-- frag:description -->
The bookkeeping of sizes. The class `HasLogBound` records statements $|F|\leq e^{l}$ or $e^{l}\leq F$, and instance search computes the exponent $l$ from the shape of $F$. An inequality $F\leq G$ between quantities of a datum is then proved by comparing exponents, with `le_of_hasLogBound`. This is why many proofs elsewhere end in a single unexplained step.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 704 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [Magnitudes.lean](../../../../../../src/New/Reduction/Data/Magnitudes.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–44 | 9/10 | low | ⬜ | Imports and header: logarithmic bounds \|F\| ≤ exp l and exp l ≤ F for the sizes of the dat… |
| 2 | [`HasLogBound`](02-HasLogBound.md) | class | 47–54 | 9/10 | medium | ⬜ | Class of logarithmic bounds: \|F\| ≤ exp l if the flag is true, exp l ≤ F if it is false. |
| 3 | [`le_constantBound`](03-le_constantBound.md) | lemma | 57–77 | 9/10 | low | ⬜ | The constant bounding the parameter-dependent constants is at least 64, q₀, d and φ(q₀). |
| 4 | [`scale_inequalities`](04-scale_inequalities.md) | lemma | 80–90 | 9/10 | medium | ⬜ | The five inequalities between the scales: constant ≪ log log b, (log b)¹⁰⁰ ≤ x, x^10⁶ ≤ x… |
| 5 | [Short theorems: `cast_a`, `q₁_mul_natX₁_dvd_a`, `cast_offWeight`, `cast_natB`, `weight_eq_ite`, `cast_weight`, `weight_le_natB_add_offWeight`, `q₁_dvd_weight`, `liftWeight_eq`, `levelPrime_modEq_one`](05-cast_a-and-9-more.md) | theorems | 93–161 | 9/10 | low | ⬜ | Basic identities: a = xb, weight b or a/x₁, weights divisible by q₁, κ_j = κ + jΔ + Δ/2,… |
| 6 | [Short theorems: `dvd_levelPrime_sub_one`, `r_odd`, `m_even`](06-dvd_levelPrime_sub_one-and-2-more.md) | theorems | 164–181 | 9/10 | low | ⬜ | q₂² divides p₀−1 and p₁−1; the rank r is odd and the number m of lifts is even. |
| 7 | [Short definitions: `HasLogUpper`, `HasLogLower`](07-HasLogUpper-and-1-more.md) | definitions | 184–194 | 9/10 | low | ⬜ | Automation attributes, and abbreviations for upper bounds \|F\| ≤ exp l and lower bounds ex… |
| 8 | [Short theorems: `hasLogUpper_iff`, `hasLogLower_iff`, `HasLogBound.pos`](08-hasLogUpper_iff-and-2-more.md) | theorems | 197–209 | 9/10 | low | ⬜ | The bound classes unfold to \|F\| ≤ exp l and exp l ≤ F; a number with a lower bound is pos… |
| 9 | [`HasLogBound.of_mem_Icc`](09-HasLogBound.of_mem_Icc.md) | lemma | 212–231 | 9/10 | low | ⬜ | If G ≤ F ≤ H with bounds on G and H, then F inherits a bound, weakened to any admissible… |
| 10 | [`HasLogBound.of_lower_of_upper`](10-HasLogBound.of_lower_of_upper.md) | lemma | 234–239 | 9/10 | low | ⬜ | If exp l ≤ F and \|F\| ≤ exp l', then the bounds may be weakened to any admissible exponent… |
| 11 | [`hasLogBound_natCast`](11-hasLogBound_natCast.md) | instance | 243–252 | 9/10 | low | ⬜ | A non-zero natural number A satisfies 1 ≤ A ≤ exp A, as a default low-priority size bound. |
| 12 | [Short definitions: `instance (priority`, `instance : HasLogBound D u 1 0`, `instance : HasLogBound D u (Real.exp c) c`](12-instance-priority-and-2-more.md) | definitions | 255–265 | 9/10 | low | ⬜ | Size bounds for constants: numerals A ≥ 2, the number 1, and exp c. |
| 13 | [`instance : HasLogBound D u (F ^ A) (A * l)`](13-instance-HasLogBound-D-u-F-A-A-l.md) | instance | 268–278 | 9/10 | low | ⬜ | Exponent rule for powers: the exponent of F^A is A times that of F. |
| 14 | [`instance : HasLogBound D u √F (l / 2)`](14-instance-HasLogBound-D-u-F-l-2.md) | instance | 281–289 | 9/10 | low | ⬜ | Exponent rule for square roots: the exponent of √F is half that of F. |
| 15 | [`hasLogBound_mul`](15-hasLogBound_mul.md) | instance | 292–307 | 9/10 | low | ⬜ | Exponent rule for products: exponents of the same kind add. |
| 16 | [`hasLogBound_add`](16-hasLogBound_add.md) | instance | 310–331 | 9/10 | low | ⬜ | Exponent rule for sums: max(l,l') as lower exponent of F+G, and max(l,l')+1 as upper expo… |
| 17 | [Short definitions: `instance [D.HasLogLower F l] : D.HasLogUpper F⁻¹ (-l)`, `instance [D.HasLogUpper F l] [D.HasLogLower F l'] : D.HasLo…`, `instance [HasLogBound D u G⁻¹ l'] : HasLogBound D u (F / G)…`, `instance [HasLogBound D u (A * B) l] : HasLogBound D u ↑(A…`, `instance [HasLogBound D u (A + B) l] : HasLogBound D u ↑(A…`, `instance [HasLogBound D u (A ^ B) l] : HasLogBound D u ↑(A…`, `instance [D.HasLogUpper (\|F\| + 1) c] : HasLogBound D u ⌈F⌉₊…`, `instance : HasLogBound D u D.logB (Real.log D.logB)`, `instance : HasLogBound D u D.logX₁ (Real.log D.logX₁)`, `instance : D.HasLogUpper D.towerExp (Real.log D.logX₁)`](17-instance-D.HasLogLower-F-l-D.HasLogUpper-F-1-l-and-9-more.md) | definitions | 334–384 | 8/10 | low | ⬜ | Exponent rules for inverses, quotients, casts, the ceiling ⌈F⌉₊, log b, log x₁ and the ex… |
| 18 | [Short theorems: `hasLogUpper_of_abs_le`, `hasLogUpper_of_le_of_nonneg`](18-hasLogUpper_of_abs_le-and-1-more.md) | theorems | 387–396 | 9/10 | low | ⬜ | An upper exponent of F is one of any G with \|G\| ≤ F, in particular with 0 ≤ G ≤ F. |
| 19 | [Short definitions: `instance [D.HasLogUpper F l] : D.HasLogUpper \|F\| l`, `instance [D.HasLogUpper F l] [D.HasLogUpper G l'] : D.HasLo…`](19-instance-D.HasLogUpper-F-l-D.HasLogUpper-F-l-and-1-more.md) | definitions | 399–405 | 9/10 | low | ⬜ | Upper exponent rules for absolute values and differences. |
| 20 | [`instance (priority`](20-instance-priority.md) | instance | 408–424 | 7/10 | low | ⬜ | Upper size bound for log F from two-sided bounds on F. |
| 21 | [Short theorems: `hasLogUpper_of_le`, `hasLogLower_of_le`, `lt_of_hasLogBound`, `le_of_hasLogBound`, `nat_lt_of_hasLogBound`, `nat_le_of_hasLogBound`](21-hasLogUpper_of_le-and-5-more.md) | theorems | 427–470 | 8/10 | medium | ⬜ | Monotonicity of bounds, and comparison: if \|F\| ≤ exp l, exp l' ≤ G and l < l', then F < G. |
| 22 | [Short definitions: `instance : HasLogBound D u π (if u then 4 else 0)`, `instance : HasLogBound D u D.m (D.logX / 2 + (if u then 2 e…`, `instance : HasLogBound D u D.r (5 * D.logX + (if u then 3 e…`, `instance : D.HasLogUpper P.constantBound (Real.log D.logB)`](22-instance-HasLogBound-D-u-if-u-then-4-else-0-and-3-more.md) | definitions | 473–492 | 8/10 | low | ⬜ | Size records: 1 ≤ π ≤ e⁴, √x ≤ m ≤ e²√x, x⁵ ≤ r ≤ e³x⁵, and the parameter constant is at… |
| 23 | [Short theorems: `ten_thousand_le_m`, `r_add_one`, `k_le_r`](23-ten_thousand_le_m-and-2-more.md) | theorems | 495–509 | 9/10 | low | ⬜ | m ≥ 10000, r + 1 = k + m, and k ≤ r. |
| 24 | [Short definitions: `instance : HasLogBound D u D.k (5 * D.logX + (if u then 3 e…`, `instance : HasLogBound D u D.t (5 * D.logX + (if u then 8 e…`, `instance [HasLogBound D u (D.m ^ 22) l] : HasLogBound D u (…`](24-instance-HasLogBound-D-u-D.k-5-D.logX-if-u-then-3-and-2-more.md) | definitions | 512–534 | 8/10 | low | ⬜ | Sizes of k and t = 5r (both of order x⁵), and transfer of bounds from m^22 to 2^s. |
| 25 | [`instance : HasLogBound D u (towerDeg D.towerExp) (11 * D.lo…`](25-instance-HasLogBound-D-u-towerDeg-D.towerExp-11-D.lo.md) | instance | 537–551 | 8/10 | low | ⬜ | The tower degree satisfies x¹¹ ≤ 3^(⌊log₃ s⌋+5)·2^s ≤ x¹¹(log b)^(1/5). |
| 26 | [Short definitions: `hasLogBound_f`, `instance {S : Finset D.Φ} [D.HasLogUpper D.f l] : D.HasLogU…`, `instance : HasLogBound D u (D.n D.m) (5.5 * D.logX + (if u…`, `instance (i : Fin 2) : HasLogBound D u (D.levelPrime i) ((i…`](26-hasLogBound_f-and-3-more.md) | definitions | 554–577 | 8/10 | low | ⬜ | Sizes of the number f of infinite places (about x¹¹), the last rank n_m (about x^5.5) and… |
| 27 | [`M_mem_Icc`](27-M_mem_Icc.md) | lemma | 580–585 | 9/10 | low | ⬜ | The principal level M = p₀p₁ lies between b²⁰ and b²². |
| 28 | [Short definitions: `instance : HasLogBound D u D.M ((if u then 22 else 20) * D.…`, `instance : HasLogBound D u D.halfGap (40 * D.logX + (if u t…`, `instance : HasLogBound D u D.gap (40 * D.logX + (if u then…`, `instance : HasLogBound D u D.a (D.logB + D.logX)`, `instance : HasLogBound D u D.natB D.logB`, `instance : HasLogBound D u D.offWeight (D.logB - D.logX₁ +…`](28-instance-HasLogBound-D-u-D.M-if-u-then-22-else-20-and-5-more.md) | definitions | 588–621 | 8/10 | low | ⬜ | Size records for M, Δ/2 = r⁸, Δ, a = xb and the two weight values b and a/x₁. |
| 29 | [`instance {κ : Type*} {S : Finset κ} {v : κ → ℝ} [D.HasLogUp…`](29-instance-Type-S-Finset-v-R-D.HasLogUp.md) | instance | 624–635 | 9/10 | low | ⬜ | Upper size of a finite sum: exponent of the number of terms plus a common exponent of the… |
| 30 | [Short definitions: `instance [D.HasLogUpper (\|log F\| + \|log G\|) l] : D.HasLogUp…`, `instance [D.HasLogUpper (A * log F) l] : D.HasLogUpper (Rea…`, `instance [D.HasLogUpper (A * Real.log A) l] : D.HasLogUpper…`](30-instance-D.HasLogUpper-log-F-log-G-l-D.HasLogUp-and-2-more.md) | definitions | 638–650 | 8/10 | low | ⬜ | Upper exponent rules for log(FG), log(F^A) and log A!. |
| 31 | [Short theorems: `hundred_mul_m_le_k`, `k_pos`, `n_mono`, `k_even`](31-hundred_mul_m_le_k-and-3-more.md) | theorems | 653–673 | 9/10 | low | ⬜ | Ranks: k ≥ 100m, k > 0, n_j = k + j(t+1) is increasing in j, and k is even. |
| 32 | [`t_odd`](32-t_odd.md) | lemma | 676–682 | 9/10 | low | ⬜ | The number t = 5r is odd. |
| 33 | [`r_add_six_le_t`](33-r_add_six_le_t.md) | lemma | 685–692 | 9/10 | low | ⬜ | r + 6 ≤ t, where t = 5r and r is a positive power of 3. |
| 34 | [`k_add_t_add_one_le_halfGap`](34-k_add_t_add_one_le_halfGap.md) | lemma | 695–704 | 9/10 | low | ⬜ | k + t + 1 ≤ r⁸, the half-gap. |

**Uses files:** [AdmissibleData.lean](../AdmissibleData.lean/README.md)

**Used by files:** [CrystallineDefect.lean](../../../Congruences/LocalLoss/CrystallineDefect.lean/README.md) · [ChosenPlaces.lean](../../../Derivatives/Field/ChosenPlaces.lean/README.md)
<!-- /frag:index -->
