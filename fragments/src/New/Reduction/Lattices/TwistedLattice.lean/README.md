<!-- frag:readme file src/New/Reduction/Lattices/TwistedLattice.lean -->
# `src/New/Reduction/Lattices/TwistedLattice.lean`

<!-- frag:description -->
The abstract lower bound. A twisted lattice is a space $V$ with a map $\Theta_\xi$ to an inner product space for each twist $\xi$, and integral vectors at each prime. For a family $y$ in $V$ with covolume at most $c$ and index at most $\delta$, completed to a basis by $n'$ vectors, the final theorem says

$$c+2\delta+n'(b_{\mathrm{short}}+b_{\mathrm{denom}})+b_{\mathrm{volume}}\geq 0 .$$

A different twist may be used at every prime, which is the point of the construction. The file is linear algebra and heights only; no automorphic forms occur.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 564 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [TwistedLattice.lean](../../../../../../src/New/Reduction/Lattices/TwistedLattice.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | 9/10 | low | ⬜ | Header of the file on twisted lattices: families of maps Θ_ξ with integral vectors, index, covolume, and the volume Z(ξ… |
| 2 | [Short definitions: `conj`, `place`, `integers`](02-conj-and-2-more.md) | definitions | 54–63 | 9/10 | medium | ⬜ | For ι ∣ l: the conjugate isomorphism ῑ(z) = ι(z̄), the induced embedding ℂ → ℂ_l, and the valuation ring 𝒪_ι ⊂ ℂ. |
| 3 | [Short theorems: `conj_snd_apply`, `norm_place`, `inv_pow_le_norm_of_dvd`](03-conj_snd_apply-and-2-more.md) | theorems | 66–79 | 9/10 | low | ⬜ | Basic rules for ι: the formula for ῑ, equality of the two absolute values, and x ∣ l^j in 𝒪_ι implies \|ι(x)\| ≥ l^(−j). |
| 4 | [`Carries`](04-Carries.md) | structure | 82–89 | 9/10 | medium | ⬜ | Defines "u carries the family y into M with loss a": the combinations Σ u_ik y_k lie in M and \|ι(det u)\| ≥ l^(−a). |
| 5 | [`Carries.fromBlocks`](05-Carries.fromBlocks.md) | lemma | 92–111 | 9/10 | low | ⬜ | If u carries y and u′ carries y′ into M with losses a and a′, then diag(u, u′) carries the union into M with loss a + a… |
| 6 | [`conjAut`](06-conjAut.md) | abbrev | 114–115 | 10/10 | low | ⬜ | For an automorphism σ of ℂ, defines σ′(z) = conj(σ(conj z)). |
| 7 | [`TwistedLattice`](07-TwistedLattice.md) | structure | 118–147 | 8/10 | high | ⬜ | Defines a twisted lattice on V: maps Θ_ξ to inner product spaces, integral vectors at each ι, and rational Gram coordin… |
| 8 | [`integralVectors`](08-integralVectors.md) | def | 150–163 | 9/10 | medium | ⬜ | Defines the vectors of V integral at ι ∣ l: those y with Θ_ξ y integral at ι for every twist ξ allowed at l. |
| 9 | [`mem_integralVectors`](09-mem_integralVectors.md) | lemma | 166–168 | 9/10 | low | ⬜ | Membership rule: y is integral at ι ∣ l iff Θ_ξ y is integral at ι for all twists ξ allowed at l. |
| 10 | [`IndexLe`](10-IndexLe.md) | def | 171–181 | 9/10 | high | ⬜ | Defines "the family y has index at most δ": at each ι ∣ l a matrix makes y integral with loss δ_l, and Σ δ_l log l ≤ δ. |
| 11 | [`IndexLe.mono`](11-IndexLe.mono.md) | lemma | 184–188 | 10/10 | low | ⬜ | Monotonicity: index at most δ implies index at most δ′ for every δ′ ≥ δ. |
| 12 | [`IndexLe.of_comp_equiv`](12-IndexLe.of_comp_equiv.md) | lemma | 191–199 | 9/10 | low | ⬜ | The index does not depend on the numbering: if y ∘ f has index ≤ δ for a bijection f, so has y. |
| 13 | [`indexLe_of_colengthDvd`](13-indexLe_of_colengthDvd.md) | lemma | 202–224 | 8/10 | medium | ⬜ | Local criterion: if y lies in modules M of colength dividing l^j over the integral vectors, with j ≤ e(l), then y has i… |
| 14 | [`IndexLe.sumElim`](14-IndexLe.sumElim.md) | lemma | 227–238 | 10/10 | low | ⬜ | The index is subadditive: families of index ≤ δ and ≤ δ′ have a union of index ≤ δ + δ′. |
| 15 | [`indexLe_card_mul`](15-indexLe_card_mul.md) | lemma | 241–268 | 9/10 | medium | ⬜ | If finite families in each of #t sets have index ≤ δ, then a finite family in the union of these sets has index ≤ #t·δ. |
| 16 | [Short theorems: `toBlocks₁₁_formGram_sumElim`, `toBlocks₂₂_formGram_sumElim`](16-toBlocks11_formGram_sumElim-and-1-more.md) | theorems | 271–284 | 9/10 | low | ⬜ | The diagonal blocks of the Gram matrix of a union of two families are the Gram matrices of the two families. |
| 17 | [Short definitions: `conjCoord`, `normSqAt`, `CovolumeLe`](17-conjCoord-and-2-more.md) | definitions | 287–306 | 8/10 | high | ⬜ | Defines, for automorphisms σ of ℂ, conjugate coordinates and norms of Θ₁y, and "covolume at most c" for a family. |
| 18 | [`map_inner_lift_one`](18-map_inner_lift_one.md) | lemma | 309–317 | 9/10 | medium | ⬜ | Automorphisms and inner products: σ⟨Θ₁v, Θ₁w⟩ = ⟨σ′Θ₁v, σΘ₁w⟩, with σ′ the conjugate of σ by complex conjugation. |
| 19 | [`CovolumeLe.norm_map_det_gram_le`](19-CovolumeLe.norm_map_det_gram_le.md) | lemma | 320–342 | 9/10 | medium | ⬜ | If y has covolume ≤ c, then \|σ(det⟨Θ₁y_i, Θ₁y_k⟩)\| ≤ e^c for every automorphism σ of ℂ. |
| 20 | [`covolumeLe_of_normSqAt_le`](20-covolumeLe_of_normSqAt_le.md) | lemma | 345–354 | 9/10 | medium | ⬜ | Hadamard: if ‖Θ₁z_i‖²_σ ≤ e^h for all i and all σ, then z₁, …, z_n has covolume at most n·h. |
| 21 | [`CovolumeLe.sumElim`](21-CovolumeLe.sumElim.md) | lemma | 357–380 | 9/10 | medium | ⬜ | Fischer and Hadamard: adjoining n vectors of squared norm ≤ e^h at every σ raises the covolume bound from c to at most… |
| 22 | [`volume`](22-volume.md) | def | 383–390 | 8/10 | medium | ⬜ | Defines the volume Z(ξ) of the map Θ_ξ on a finite-dimensional inner product space V, as the square of its norm-determi… |
| 23 | [Short theorems: `volume_eq_det_adjoint_comp`, `volume_ne_zero`](23-volume_eq_det_adjoint_comp-and-1-more.md) | theorems | 393–403 | 9/10 | low | ⬜ | Z(ξ) = det(Θ_ξ* Θ_ξ) when the target space is finite-dimensional, and Z(ξ) ≠ 0 when Θ_ξ is injective. |
| 24 | [`norm_det_mul_det_gram_le_one`](24-norm_det_mul_det_gram_le_one.md) | lemma | 406–422 | 8/10 | medium | ⬜ | If u makes the Θ_ξ w_i integral at ι and u′ makes them integral at ῑ, then \|ῑ(det u′)\|·\|ι(Gram(ξ))\|·\|ι(det u)\| ≤ 1. |
| 25 | [`exists_matrix_elim_mem_lattice`](25-exists_matrix_elim_mem_lattice.md) | lemma | 425–446 | 9/10 | low | ⬜ | From u for y and a denominator γ for the Θ_ξ z_i, builds one matrix of determinant det(u)·γ^n′ that makes all the lifts… |
| 26 | [`norm_pow_mul_det_gram_le`](26-norm_pow_mul_det_gram_le.md) | lemma | 449–486 | 8/10 | medium | ⬜ | l-adic bound for a joint Gram determinant: \|ι(\|γ\|^(2n′)·Gram(ξ))\| ≤ l^(2a), with a the loss for y and γ a denominator f… |
| 27 | [`heightLe_pow_mul_det_gram`](27-heightLe_pow_mul_det_gram.md) | lemma | 489–511 | 8/10 | medium | ⬜ | If y has index ≤ δ, the numbers \|γ_ι\|^(2n′)·Gram(ξ_ι), with an allowed twist ξ_ι for each ι, have height at most 2δ. |
| 28 | [`covolume_add_index_nonneg`](28-covolume_add_index_nonneg.md) | theorem | 514–564 | 9/10 | high | ⬜ | Key lower bound: for a basis (y, z), c + 2δ + n′(b_short + b_denom) + b_volume ≥ 0, with a separate allowed twist at ea… |

**Uses files:** [`src/Lib/General/LinearAlgebra/GramDeterminant.lean`](../../../../Lib/General/LinearAlgebra/GramDeterminant.lean/README.md) · [`src/New/Reduction/Lattices/Colength.lean`](../Colength.lean/README.md) · [`src/New/Reduction/Lattices/Heights.lean`](../Heights.lean/README.md)

**Used by files:** [`src/New/Reduction/IntegralTargetForms.lean`](../../IntegralTargetForms.lean/README.md)
<!-- /frag:index -->
