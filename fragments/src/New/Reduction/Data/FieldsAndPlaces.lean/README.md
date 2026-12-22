<!-- frag:readme file src/New/Reduction/Data/FieldsAndPlaces.lean -->
# `src/New/Reduction/Data/FieldsAndPlaces.lean`

<!-- frag:description -->
Fixes the parameters and the main field. The parameters are a multiple $q_0$ of $18480$ and a prime $d\equiv q_0/2-1$ mod $q_0$. The field is $E=K(\zeta)$, where $K=\mathbb{Q}(\sqrt{-d})$ and $\zeta$ is a root of unity of order $q_1=q_0\cdot 3^{\lfloor\log_3 s\rfloor+5}\,2^s$. The main facts are that the $q_1$-th cyclotomic polynomial is irreducible over $K$, and therefore

$$\lbrace\text{infinite places of }E\rbrace\cong\operatorname{Gal}(E/K)\cong(\mathbb{Z}/q_1)^\times .$$

Every later statement that treats a place as a residue class uses this dictionary. The file does not show that a prime $d$ exists for a given $q_0$; it assumes one.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 592 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [FieldsAndPlaces.lean](../../../../../../src/New/Reduction/Data/FieldsAndPlaces.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–58 | 8/10 | low | ⬜ | Imports and overview of the file on the parameters q₀, d, the field E = K(ζ), its infinite places and its roots of unit… |
| 2 | [`New.Parameters`](02-New.Parameters.md) | structure | 61–77 | 10/10 | medium | ⬜ | The fixed parameters: q₀ a multiple of 18480 and a prime d with q₀ ∣ 2(d+1) but q₀ ∤ d+1, i.e. d ≡ q₀/2 − 1 mod q₀. |
| 3 | [Short definitions: `instance : NeZero P.q₀`, `instPrimeSevenModEight`, `_root_.New.l₀`](03-instance-NeZero-P.q0-and-2-more.md) | definitions | 80–96 | 9/10 | low | ⬜ | Instances q₀ ≠ 0 and d ≡ 7 mod 8, and the definition l₀(s) = 3^(⌊log₃ s⌋ + 4). |
| 4 | [Short theorems: `_root_.New.mul_lt_l₀`, `_root_.New.l₀_le_mul`](04-_root_.New.mul_lt_l0-and-1-more.md) | theorems | 99–108 | 9/10 | low | ⬜ | Bounds for l₀: 27s < l₀(s) for all s, and l₀(s) ≤ 81s for s ≠ 0. |
| 5 | [`_root_.New.towerDeg`](05-_root_.New.towerDeg.md) | def | 111–113 | 9/10 | medium | ⬜ | Definition towerDeg(s) = 3^(⌊log₃ s⌋ + 5) · 2^s, the ratio q₁/q₀. |
| 6 | [`_root_.New.towerDeg_eq`](06-_root_.New.towerDeg_eq.md) | lemma | 116–117 | 10/10 | low | ⬜ | towerDeg(s) = 3 · l₀(s) · 2^s. |
| 7 | [`q₁`](07-q1.md) | abbrev | 120–121 | 10/10 | medium | ⬜ | Definition q₁ = q₀ · towerDeg(s), the order of the root of unity generating E over K. |
| 8 | [Short theorems: `two_dvd_q₀`, `three_dvd_q₀`](08-two_dvd_q0-and-1-more.md) | theorems | 124–127 | 10/10 | low | ⬜ | 2 and 3 divide q₀. |
| 9 | [`dvd_d_add_one_div_four_of_dvd_q₁`](09-dvd_d_add_one_div_four_of_dvd_q1.md) | lemma | 130–148 | 9/10 | low | ⬜ | Every prime dividing q₁ divides (d + 1)/4. |
| 10 | [`sixty_four_lt_d`](10-sixty_four_lt_d.md) | lemma | 151–155 | 9/10 | low | ⬜ | The prime d exceeds 64. |
| 11 | [`chiK_eq_one_of_dvd`](11-chiK_eq_one_of_dvd.md) | lemma | 158–177 | 9/10 | medium | ⬜ | Every prime p dividing q₁ has Legendre symbol (p/d) = 1, the criterion for p to split in K = ℚ(√−d). |
| 12 | [`thirteen_le_of_chiK_ne_one`](12-thirteen_le_of_chiK_ne_one.md) | lemma | 180–185 | 9/10 | low | ⬜ | A prime p with χ_K(p) ≠ 1 is at least 13. |
| 13 | [Short definitions: `K`, `q₂`](13-K-and-1-more.md) | definitions | 188–197 | 9/10 | medium | ⬜ | Definitions: the field K = ℚ(√−d) inside ℂ, and the number q₂ = (q₀d)^(s+6). |
| 14 | [Short theorems: `q₁_mul_d_dvd_q₂`, `coprime_q₁_d`](14-q1_mul_d_dvd_q2-and-1-more.md) | theorems | 200–214 | 9/10 | low | ⬜ | q₁d divides q₂ = (q₀d)^(s+6), and q₁ is coprime to d. |
| 15 | [Short definitions: `E`, `Φ`, `bigOmega`, `instance : IsCyclotomicExtension {P.q₁ s} P.K (P.E s)`](15-E-and-3-more.md) | definitions | 217–233 | 9/10 | medium | ⬜ | Definitions: E = K(ζ) with ζ of order q₁, its set Φ of infinite places, and Ω = exp(γ − Re L′/L(1, χ_K))·2π/rd_E. |
| 16 | [`irreducible_cyclotomic`](16-irreducible_cyclotomic.md) | lemma | 236–261 | 8/10 | medium | ⬜ | The q₁-th cyclotomic polynomial is irreducible over K = ℚ(√−d). |
| 17 | [`toCycloField`](17-toCycloField.md) | def | 264–272 | 8/10 | low | ⬜ | A chosen embedding of E = K(ζ_{q₁}) into the cyclotomic field ℚ(ζ_{q₁d}). |
| 18 | [Short definitions: `instance : IsAbelianGalois ℚ (P.E s)`, `instance : IsAbelianGalois P.K (P.E s)`, `instance : IsTotallyComplex (P.E s)`](18-instance-IsAbelianGalois-Q-P.E-s-and-2-more.md) | definitions | 275–281 | 9/10 | low | ⬜ | E is abelian over ℚ and over K, and E is totally complex. |
| 19 | [`algHom_eq_of_mk_eq`](19-algHom_eq_of_mk_eq.md) | lemma | 284–294 | 9/10 | low | ⬜ | Two K-embeddings of E in ℂ that induce the same infinite place are equal. |
| 20 | [`instance : CommGroup (P.Φ s)`](20-instance-CommGroup-P.-s.md) | instance | 297–309 | 8/10 | medium | ⬜ | The infinite places of E form a commutative group, transported from Gal(E/K) by g ↦ place of (fixed embedding ∘ g). |
| 21 | [Short definitions: `galOfPlace`, `placeMulEquiv`, `placeOfInt`, `placeClass`, `ζ`, `instance : CMType (P.E s)`](21-galOfPlace-and-5-more.md) | definitions | 312–343 | 9/10 | medium | ⬜ | The isomorphisms Φ ≅ Gal(E/K) ≅ (ℤ/q₁)ˣ, places named by integers, classes of places mod m, the root ζ and the CM type… |
| 22 | [`phi_algebraMap`](22-phi_algebraMap.md) | lemma | 346–354 | 10/10 | low | ⬜ | Every chosen embedding Φ_v of E in ℂ restricts to the inclusion K ⊂ ℂ. |
| 23 | [`expand_pow_cyclotomic`](23-expand_pow_cyclotomic.md) | lemma | 357–387 | 9/10 | low | ⬜ | If p ∣ N then Φ_N(X^(p^k)) = Φ_{N p^k}(X) over any commutative ring. |
| 24 | [Short theorems: `expand_towerDeg_cyclotomic`, `numInfPlaces_E`](24-expand_towerDeg_cyclotomic-and-1-more.md) | theorems | 390–403 | 9/10 | low | ⬜ | Φ_{q₀}(X^T) = Φ_{q₁}(X) with T = towerDeg(s), and E has T·φ(q₀) infinite places. |
| 25 | [`card_placeClass_eq_one_eq_towerDeg`](25-card_placeClass_eq_one_eq_towerDeg.md) | lemma | 406–416 | 9/10 | low | ⬜ | Exactly towerDeg(s) = q₁/q₀ infinite places of E have class 1 modulo q₀. |
| 26 | [Short theorems: `isPrimitiveRoot_zeta`, `phi_mul`, `star_zeta`, `galOfPlace_zeta`, `two_pow_dvd_q₁`, `placeOfInt_pow`](26-isPrimitiveRoot_zeta-and-5-more.md) | theorems | 419–455 | 9/10 | low | ⬜ | Basic rules for ζ and places: ζ is primitive, conj(ζ) = ζ⁻¹, σ_v(ζ) = ζ^a, Φ_{vv'} = Φ_v ∘ σ_{v'}, and powers of named… |
| 27 | [`placeMulEquiv_placeOfInt`](27-placeMulEquiv_placeOfInt.md) | lemma | 458–469 | 9/10 | low | ⬜ | For ν prime to q₀, the place named by ν corresponds to ν mod q₁ in (ℤ/q₁)ˣ. |
| 28 | [`placeClass_placeOfInt`](28-placeClass_placeOfInt.md) | lemma | 472–476 | 10/10 | low | ⬜ | For ν prime to q₀, the place named by ν has class ν modulo every divisor m of q₁. |
| 29 | [`galOfPlace_placeOfInt_zeta`](29-galOfPlace_placeOfInt_zeta.md) | lemma | 479–488 | 9/10 | low | ⬜ | For ν prime to q₀, the automorphism of the place named by ν sends ζ to ζ^ν. |
| 30 | [`d_pow_ne_neg_one`](30-d_pow_ne_neg_one.md) | lemma | 491–510 | 9/10 | low | ⬜ | No power of d is congruent to −1 modulo q₀. |
| 31 | [`placeClass_placeOfInt_eq_neg_one_iff`](31-placeClass_placeOfInt_eq_neg_one_iff.md) | lemma | 513–533 | 9/10 | low | ⬜ | The place named by ν has class −1 modulo q₀ if and only if ν ≡ −1 mod q₀, for every integer ν. |
| 32 | [`exists_zeta_pow_eq`](32-exists_zeta_pow_eq.md) | lemma | 536–567 | 9/10 | medium | ⬜ | Every root of unity in E is a power ζ^k with 0 ≤ k < q₁. |
| 33 | [`norm_zeta_eq_one`](33-norm_zeta_eq_one.md) | lemma | 570–573 | 10/10 | low | ⬜ | The norm of ζ from E to K is 1. |
| 34 | [`prod_phi_eq_norm`](34-prod_phi_eq_norm.md) | lemma | 576–592 | 9/10 | medium | ⬜ | The product over all infinite places v of Φ_v(y) is the norm of y from E to K. |

**Uses files:** [`src/Lib/ClassField/Places/DecompositionCyclotomic.lean`](../../../../Lib/ClassField/Places/DecompositionCyclotomic.lean/README.md) · [`src/Lib/General/NumberTheory/ImaginaryQuadraticField.lean`](../../../../Lib/General/NumberTheory/ImaginaryQuadraticField.lean/README.md)

**Used by files:** [`src/New/Derivatives/Field/PrimeDecomposition.lean`](../../../Derivatives/Field/PrimeDecomposition.lean/README.md)
<!-- /frag:index -->
