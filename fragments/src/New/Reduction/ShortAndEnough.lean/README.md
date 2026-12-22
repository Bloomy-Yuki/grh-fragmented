<!-- frag:readme file src/New/Reduction/ShortAndEnough.lean -->
# `src/New/Reduction/ShortAndEnough.lean`

<!-- frag:description -->
Theorems A and B, the upper bound for the covolume. Theorem A: integral source forms $\varphi$ with short images span the source, and these images have small index in the target lattice. Theorem B: few translates of the source fill almost all of the target,

$$\dim\sum_{s\in t}s\mathfrak{p}(\text{source})\geq\Bigl(1-\frac{4}{b^2}\Bigr)\dim(\text{target}).$$

The inputs are the seesaw identity, the divisibility and size of the composite lift, and a second moment, all from other folders.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 498 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [ShortAndEnough.lean](../../../../../src/New/Reduction/ShortAndEnough.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–37 | 9/10 | low | ⬜ | Header of the file proving Theorem A (integral source forms with short lifts, small index) and Theorem B (few translate… |
| 2 | [`divisibilityError`](02-divisibilityError.md) | def | 40–44 | 7/10 | medium | ⬜ | Fixes numbers err_l, one for each l, allowed as errors in the divisibility of the composite lift. |
| 3 | [Short theorems: `divisibilityError_nonneg`, `divisibilityError_eq_zero`, `sum_divisibilityError_mul_log_le`](03-divisibilityError_nonneg-and-2-more.md) | theorems | 47–65 | 9/10 | medium | ⬜ | Properties of err_l: nonnegative; zero for l ≠ N that split in K or are ≥ x₁; and Σ err_l log l ≤ f·a·log³b over finite… |
| 4 | [`exists_colengthDvd_gaugeLe_divisibilityError`](04-exists_colengthDvd_gaugeLe_divisibilityError.md) | lemma | 68–90 | 8/10 | medium | ⬜ | At each prime l, up to colength l^j with j ≤ err_l·dim(source), the composite lift of integral forms is divisible by l^… |
| 5 | [Short definitions: `gainExponent`, `invGainFactor`](05-gainExponent-and-1-more.md) | definitions | 93–102 | 9/10 | medium | ⬜ | Defines the integer exponent g_l = ⌊gain_l − err_l⌋ and the rational number c_B = ∏ l^(−g_l) over non-split primes belo… |
| 6 | [`prime_of_mem_smallNonsplitPrimes_union`](06-prime_of_mem_smallNonsplitPrimes_union.md) | lemma | 105–114 | 9/10 | low | ⬜ | All indices in the product defining c_B are prime: the non-split primes below x₁ and the level N. |
| 7 | [`invGainFactor_pos`](07-invGainFactor_pos.md) | lemma | 117–118 | 10/10 | low | ⬜ | The rational number c_B is positive. |
| 8 | [`sum_log_smallNonsplitPrimes_union_le`](08-sum_log_smallNonsplitPrimes_union_le.md) | lemma | 121–136 | 9/10 | low | ⬜ | Σ log l over the non-split primes below x₁ and l = N is at most b. |
| 9 | [`log_invGainFactor_le`](09-log_invGainFactor_le.md) | lemma | 139–164 | 9/10 | medium | ⬜ | log c_B ≤ −Σ gain_l·log l + f·a·log³b + b, summed over the non-split primes l below x₁. |
| 10 | [`norm_invGainFactor`](10-norm_invGainFactor.md) | lemma | 167–183 | 9/10 | low | ⬜ | For every prime l, the l-adic absolute value of c_B equals that of l^(−g_l). |
| 11 | [Short definitions: `seesawConst`, `scaledInclusion`, `projectedPoincare`, `normalizedPoincare`](11-seesawConst-and-3-more.md) | definitions | 186–207 | 8/10 | high | ⬜ | Defines the seesaw constant c_ss and the translates s𝔭 = c_B·c_ss⁻¹·#Ḡ·e₀ s 𝒫 of the normalised map from source to targ… |
| 12 | [`coe_normalizedPoincare`](12-coe_normalizedPoincare.md) | lemma | 210–227 | 9/10 | low | ⬜ | The map `normalizedPoincare s` is the translate by s of the map for s = 1, as forms on Y₀. |
| 13 | [`integralRamified`](13-integralRamified.md) | def | 230–234 | 9/10 | medium | ⬜ | Defines the set of ramified source forms that are integral at every prime l and every l-adic place of ℂ. |
| 14 | [`exists_lowerChain_poincare_eq`](14-exists_lowerChain_poincare_eq.md) | lemma | 237–250 | 9/10 | medium | ⬜ | Seesaw identity, normalised: the lower chain of lifts of c_ss⁻¹𝒫φ equals a composite lift B_ϑφ, for one chain datum per… |
| 15 | [`normSqAt_normalizedPoincare`](15-normSqAt_normalizedPoincare.md) | lemma | 253–264 | 9/10 | low | ⬜ | Scaling: the squared norm of Θ₁(s𝔭φ) at σ is exp(2·log c_B) times that of Θ₁ of the unnormalised map. |
| 16 | [`span_short_integralRamified_eq_top`](16-span_short_integralRamified_eq_top.md) | theorem | 267–314 | 8/10 | high | ⬜ | Theorem A (a): the source is spanned by integral forms φ with ‖Θ₁(s𝔭φ)‖²_σ ≤ exp(main − m·rem + f·a·log⁴b) for all s an… |
| 17 | [`finrank_sourceForm_le_two_mul`](17-finrank_sourceForm_le_two_mul.md) | lemma | 317–325 | 9/10 | low | ⬜ | The ramified source forms have at least half the dimension of all source forms. |
| 18 | [`normalizedPoincare_mem_integralVectors`](18-normalizedPoincare_mem_integralVectors.md) | lemma | 328–367 | 8/10 | medium | ⬜ | If all composite lifts of φ are divisible by l^(gain_l − err_l) at ι ∣ l, then s𝔭φ is an integral vector of the target… |
| 19 | [`indexLe_of_mem_image_normalizedPoincare`](19-indexLe_of_mem_image_normalizedPoincare.md) | lemma | 370–401 | 8/10 | medium | ⬜ | A finite family of images s𝔭φ_i of integral forms, for one fixed s, has index at most dim(source)·2·f·a·log³b. |
| 20 | [`indexLe_normalizedPoincare`](20-indexLe_normalizedPoincare.md) | theorem | 404–413 | 9/10 | high | ⬜ | Theorem A (b): a finite family of images s𝔭φ of integral forms, with s in a set t, has index at most #t·dim(source)·2·f… |
| 21 | [`range_normalizedPoincare`](21-range_normalizedPoincare.md) | lemma | 416–424 | 9/10 | low | ⬜ | The scalars in s𝔭 do not change its image: it equals the image of the ramified forms under #Ḡ·e₀ s 𝒫. |
| 22 | [`five_halves_mul_one_add_log_le`](22-five_halves_mul_one_add_log_le.md) | lemma | 427–438 | 8/10 | low | ⬜ | Numerical bound: (5/2)(1 + log(b²/2)) ≤ 5·log(1 + 2b²). |
| 23 | [`targetDim_pos`](23-targetDim_pos.md) | lemma | 441–441 | 9/10 | low | ⬜ | The space of target forms has positive dimension. |
| 24 | [`exists_le_finrank_iSup_range_normalizedPoincare`](24-exists_le_finrank_iSup_range_normalizedPoincare.md) | theorem | 444–481 | 8/10 | high | ⬜ | Few translates suffice: some t with #t·dim(source) ≤ 5·d_T·log(1+2b²) has images s𝔭 spanning ≥ (1 − 4/b²)·d_T dimension… |
| 25 | [`enough_forms`](25-enough_forms.md) | theorem | 484–498 | 9/10 | high | ⬜ | Theorem B: the target is nonzero, and few translates of the source span at least the share 1 − 4/b² of it. |

**Uses files:** [`src/New/Reduction/IntegralTargetForms.lean`](../IntegralTargetForms.lean/README.md) · [`src/New/Spanning/SecondMoment/SpanningTheorem.lean`](../../Spanning/SecondMoment/SpanningTheorem.lean/README.md) · [`src/New/UpperBound/Divisibility/LocalDivisibility.lean`](../../UpperBound/Divisibility/LocalDivisibility.lean/README.md) · [`src/New/UpperBound/Seesaw/SeesawIdentity.lean`](../../UpperBound/Seesaw/SeesawIdentity.lean/README.md) · [`src/New/UpperBound/Size/ArchimedeanSize.lean`](../../UpperBound/Size/ArchimedeanSize.lean/README.md)

**Used by files:** [`src/New/Reduction/MainInequality.lean`](../MainInequality.lean/README.md)
<!-- /frag:index -->
