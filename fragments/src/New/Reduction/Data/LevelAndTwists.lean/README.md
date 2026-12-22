<!-- frag:readme file src/New/Reduction/Data/LevelAndTwists.lean -->
# `src/New/Reduction/Data/LevelAndTwists.lean`

<!-- frag:description -->
Bounds the weights $\kappa_j$ of the lifts and the level $N$, and defines twists. A twist $\vartheta$ is a character of $U(1)$ of weight $0$ that is tamely ramified on a finite set of places; it is $m$-fold if $\vartheta,\vartheta^2,\dots,\vartheta^m$ are all twists. A chain of $m$ lifts uses the powers $\vartheta^j$.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 442 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [LevelAndTwists.lean](../../../../../../src/New/Reduction/Data/LevelAndTwists.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–55 | 9/10 | low | ⬜ | Imports and header: weight bounds, size and residue of the level N, tame characters, twists and m-fold twists. |
| 2 | [`weight_mem_Icc`](02-weight_mem_Icc.md) | lemma | 58–64 | 9/10 | low | ⬜ | Every weight κ of an infinite place of E satisfies a/x₁ ≤ κ ≤ a/x, where a = xb. |
| 3 | [`instance {u : Bool} : D.HasLogBound u (D.weight σ) (D.logB…`](03-instance-u-Bool-D.HasLogBound-u-D.weight-D.logB.md) | instance | 67–70 | 8/10 | low | ⬜ | Instance recording the size of the weight: b/x₁ ≤ κ ≤ b, in logarithmic form. |
| 4 | [Short theorems: `weight_le_b`, `weight_add_x_pow_le_two_mul_b`, `weight_le_liftWeight_sub`](04-weight_le_b-and-2-more.md) | theorems | 73–91 | 9/10 | low | ⬜ | Weight bounds: κ ≤ b, κ + x⁴² ≤ 2b, and κ ≤ κ_j − Δ/2. |
| 5 | [`shiftedWeight_mem_Icc`](05-shiftedWeight_mem_Icc.md) | lemma | 94–102 | 9/10 | low | ⬜ | For i ≤ 4m the shifted weight κ + (i+1)Δ/2 lies between κ and κ + x⁴². |
| 6 | [`log_shiftedWeight_le`](06-log_shiftedWeight_le.md) | lemma | 105–115 | 9/10 | low | ⬜ | For i ≤ 4m, log of the shifted weight is at most log κ + 1/x. |
| 7 | [Short theorems: `liftWeight_le_weight_add`, `liftWeight_le_two_mul_b`](07-liftWeight_le_weight_add-and-1-more.md) | theorems | 118–128 | 9/10 | low | ⬜ | For j ≤ 2m the shifted weight κ_j is at most κ + x⁴², hence at most 2b. |
| 8 | [Short definitions: `instance : D.HasLogUpper (D.liftWeight 0 σ) (2 + D.logB)`, `instance {l : ℝ} [D.HasLogLower (D.weight σ) l] : D.HasLogL…`](08-instance-D.HasLogUpper-D.liftWeight-0-2-D.logB-and-1-more.md) | definitions | 131–141 | 9/10 | low | ⬜ | Instances: κ₀ is at most exp(2 + log b), and a lower bound for κ is one for every κ_j. |
| 9 | [`log_liftWeight_le`](09-log_liftWeight_le.md) | lemma | 144–152 | 9/10 | low | ⬜ | For j ≤ 2m, log κ_j ≤ log κ + 1/x. |
| 10 | [`targetParameter`](10-targetParameter.md) | def | 155–178 | 8/10 | medium | ⬜ | The row parameter at an infinite place: (k/2−1, k/2−2, …) for k−1 entries, then −κ_{1/2}, −κ_{3/2}, …. |
| 11 | [`targetParameter_eq`](11-targetParameter_eq.md) | lemma | 181–196 | 9/10 | low | ⬜ | Closed formula for the row parameter: the later entry i equals Δ/2 − κ_j with j = i+2−k. |
| 12 | [`instance {u : Bool} : D.HasLogBound u (P.bigOmega D.towerEx…`](12-instance-u-Bool-D.HasLogBound-u-P.bigOmega-D.towerEx.md) | instance | 199–209 | 7/10 | low | ⬜ | Size of Ω = exp(γ − Re L′/L(1,χ_K))·2π/rd_E: x⁻¹³ ≤ Ω ≤ 1. |
| 13 | [`logLevelTarget`](13-logLevelTarget.md) | def | 212–220 | 9/10 | medium | ⬜ | Defines log N₋, the logarithm of κ̄^m (M rd_E/2π)^(m−1) b^(−15/2), lower end of the level range. |
| 14 | [Short theorems: `logLevelTarget_eq_logLevelMin`, `logLevelTarget_mem_Icc`, `N_modEq_one`, `log_N_mem_Icc_logLevelTarget`, `log_N_mem_Icc`](14-logLevelTarget_eq_logLevelMin-and-4-more.md) | theorems | 223–263 | 9/10 | medium | ⬜ | Range and residue of the level: log N lies within √(log b) above log N₋, in [m log b, 30 m log b]; N ≡ 1 mod q₁d. |
| 15 | [Short definitions: `instance {u : Bool} : D.HasLogBound u (Real.log D.N) (D.log…`, `instance : Fact D.N.Prime`, `instance : D.HasLogLower D.N (101 * D.logB)`](15-instance-u-Bool-D.HasLogBound-u-Real.log-D.N-D.log-and-2-more.md) | definitions | 266–281 | 8/10 | low | ⬜ | Size records for the level: √x·log b ≤ log N ≤ e³²·√x·log b, N is prime, and b¹⁰¹ ≤ N. |
| 16 | [`TameChar`](16-TameChar.md) | structure | 284–303 | 9/10 | medium | ⬜ | A tame character: a weight-0 automorphic character of U(1) with tame part supported on a finite set Q of places. |
| 17 | [Short definitions: `TameChar.normQ`, `Twist`](17-TameChar.normQ-and-1-more.md) | definitions | 306–314 | 9/10 | medium | ⬜ | The norm of the set Q, and twists: tame characters whose tame part is non-trivial at every place of Q. |
| 18 | [`instance : One D.Twist`](18-instance-One-D.Twist.md) | instance | 317–327 | 9/10 | low | ⬜ | The trivial character with empty set Q is a twist, serving as the unit twist. |
| 19 | [Short definitions: `instance : Coe D.Twist D.TameChar`, `TameChar.one`, `untwistedLiftChar`](19-instance-Coe-D.Twist-D.TameChar-and-2-more.md) | definitions | 330–343 | 8/10 | medium | ⬜ | Coercion from twists to tame characters, and the lift character μ_j⁰ = μ♭(υ^(−Δ)χ)^j. |
| 20 | [`untwistedLiftChar_hasWeight`](20-untwistedLiftChar_hasWeight.md) | lemma | 346–366 | 9/10 | medium | ⬜ | The character μ_j⁰ has weight −κ_j and tame part ω^j. |
| 21 | [Short definitions: `liftChar`, `liftTamePart`, `hasWeight_liftChar`, `LiftIndex`](21-liftChar-and-3-more.md) | definitions | 369–392 | 9/10 | medium | ⬜ | The twisted lift character μ_j⁰ϑ, of weight −κ_j and tame part ω^j·ψ, and the index set 1,…,m. |
| 22 | [`TameChar.pow`](22-TameChar.pow.md) | def | 395–410 | 9/10 | low | ⬜ | The n-th power of a tame character, with the same set Q and tame part ψ^n. |
| 23 | [Short definitions: `MFoldTwist`, `chainChar`, `instance : One D.MFoldTwist`, `instance : Coe D.MFoldTwist D.Twist`](23-MFoldTwist-and-3-more.md) | definitions | 413–430 | 9/10 | medium | ⬜ | m-fold twists (ψ_w^n ≠ 1 on Q for 1 ≤ n ≤ m) and the character μ_j⁰ϑ^j of lift j in a chain. |
| 24 | [`MFoldTwist.powTwist`](24-MFoldTwist.powTwist.md) | def | 433–442 | 9/10 | low | ⬜ | For an m-fold twist ϑ and 1 ≤ n ≤ m, the power ϑ^n is a twist. |

**Uses files:** [`src/Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean`](../../../../Lib/ClassField/HeckeCharacter/SplitTameCharacters.lean/README.md) · [`src/New/Derivatives/Field/ChosenPlaces.lean`](../../../Derivatives/Field/ChosenPlaces.lean/README.md)

**Used by files:** [`src/New/Reduction/Data/Sizes.lean`](../Sizes.lean/README.md) · [`src/New/UpperBound/Objects/LabelsAndIndexTypes.lean`](../../../UpperBound/Objects/LabelsAndIndexTypes.lean/README.md) · [`src/New/UpperBound/Objects/Weights.lean`](../../../UpperBound/Objects/Weights.lean/README.md)
<!-- /frag:index -->
