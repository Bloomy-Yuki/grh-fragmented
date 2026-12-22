<!-- frag:readme file src/Lib/Adelic/Adeles/StrongApproximation.lean -->
# `src/Lib/Adelic/Adeles/StrongApproximation.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 826 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [StrongApproximation.lean](../../../../../../src/Lib/Adelic/Adeles/StrongApproximation.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`instance {E : Type*} [Field E] [NumberField E] : Nontrivial…`](02-instance-E-Type-Field-E-NumberField-E-Nontrivial.md) | instance | 72–76 | — | — | ⬜ | *not described yet* |
| 3 | [`adeleMatrix_ratEmbed`](03-adeleMatrix_ratEmbed.md) | lemma | 79–82 | — | — | ⬜ | *not described yet* |
| 4 | [`xFin`](04-xFin.md) | def | 85–87 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `coe_embFin`, `_root_.New.stdSpace_embFin`](05-coe_embFin-and-1-more.md) | theorems | 90–106 | — | — | ⬜ | *not described yet* |
| 6 | [`fact_embFin_injective`](06-fact_embFin_injective.md) | instance | 109–111 | — | — | ⬜ | *not described yet* |
| 7 | [`ratEmbed_injective`](07-ratEmbed_injective.md) | lemma | 114–115 | — | — | ⬜ | *not described yet* |
| 8 | [`discreteTopology_Gamma`](08-discreteTopology_Gamma.md) | instance | 118–128 | — | — | ⬜ | *not described yet* |
| 9 | [`instance {S : Subgroup (U V.J)} : DiscreteTopology (Subgrou…`](09-instance-S-Subgroup-U-V.J-DiscreteTopology-Subgrou.md) | instance | 131–137 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `isOfFinOrder_ψf`, `continuous_ψf`, `stdAddChar_eq_mul_ψf`, `continuous_stdAddChar`, `exists_ψf_eq_fourierChar`](10-isOfFinOrder_-f-and-4-more.md) | theorems | 140–188 | — | — | ⬜ | *not described yet* |
| 11 | [`forall_ψf_mul_eq_one_iff`](11-forall_-f_mul_eq_one_iff.md) | lemma | 191–223 | — | — | ⬜ | *not described yet* |
| 12 | [`eq_zero_of_forall_mul_integral`](12-eq_zero_of_forall_mul_integral.md) | lemma | 226–236 | — | — | ⬜ | *not described yet* |
| 13 | [`eq_of_forall_ψf_mul_eq`](13-eq_of_forall_-f_mul_eq.md) | lemma | 239–253 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `ψf_star`, `abs_norm_eq_prod_norm_sq`](14-f_star-and-1-more.md) | theorems | 256–274 | — | — | ⬜ | *not described yet* |
| 15 | [`one_le_prod_norm_Φ`](15-one_le_prod_norm_.md) | lemma | 277–286 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `trace_eq_sum_Φ`, `stdAddChar_toAdele`](16-trace_eq_sum_-and-1-more.md) | theorems | 289–304 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_eq_Φ_of_forall_sum_re_rat`](17-exists_eq_-_of_forall_sum_re_rat.md) | lemma | 307–334 | — | — | ⬜ | *not described yet* |
| 18 | [`mem_ratAdeles_of_stdAddChar_eq_one`](18-mem_ratAdeles_of_stdAddChar_eq_one.md) | lemma | 337–359 | — | — | ⬜ | *not described yet* |
| 19 | [`eq_zero_of_forall_stdAddChar_eq_one`](19-eq_zero_of_forall_stdAddChar_eq_one.md) | lemma | 362–373 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `ψf_inv_two_mul_add_star`, `stdAddChar_inv_two_mul_add_star`](20-f_inv_two_mul_add_star-and-1-more.md) | theorems | 376–401 | — | — | ⬜ | *not described yet* |
| 21 | [`isDualFamily_ratAdeles`](21-isDualFamily_ratAdeles.md) | instance | 404–420 | — | — | ⬜ | *not described yet* |
| 22 | [`isDualFamily_ratMatrices`](22-isDualFamily_ratMatrices.md) | instance | 423–451 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `instance : Infinite (FinPlace E)`, `Exchange.idemAdele`](23-instance-Infinite-FinPlace-E-and-1-more.md) | definitions | 454–476 | — | — | ⬜ | *not described yet* |
| 24 | [`eq_zero_of_forall_stdAddChar_mul_idemAdele`](24-eq_zero_of_forall_stdAddChar_mul_idemAdele.md) | lemma | 479–488 | — | — | ⬜ | *not described yet* |
| 25 | [`strong_approximation`](25-strong_approximation.md) | lemma | 491–524 | — | — | ⬜ | *not described yet* |
| 26 | [`denseRange_Φ`](26-denseRange_.md) | lemma | 527–544 | — | — | ⬜ | *not described yet* |
| 27 | [`New.Exchange.denseRange_rat_matrix_add`](27-New.Exchange.denseRange_rat_matrix_add.md) | lemma | 547–569 | — | — | ⬜ | *not described yet* |
| 28 | [`IsDualFamily.quotMean_stdAddChar_mul_integral`](28-IsDualFamily.quotMean_stdAddChar_mul_integral.md) | lemma | 572–618 | — | — | ⬜ | *not described yet* |
| 29 | [`IsDualFamily.integral_mul_le_of_sum_norm_le`](29-IsDualFamily.integral_mul_le_of_sum_norm_le.md) | lemma | 621–657 | — | — | ⬜ | *not described yet* |
| 30 | [`IsDualFamily.mul_le_integral_mul_of_le_sum`](30-IsDualFamily.mul_le_integral_mul_of_le_sum.md) | lemma | 660–703 | — | — | ⬜ | *not described yet* |
| 31 | [`IsDualFamily.sum_le_of_fourier`](31-IsDualFamily.sum_le_of_fourier.md) | lemma | 706–748 | — | — | ⬜ | *not described yet* |
| 32 | [`New.selfAdjointCodifferent`](32-New.selfAdjointCodifferent.md) | def | 751–772 | — | — | ⬜ | *not described yet* |
| 33 | [`New.isOpen_selfAdjointCodifferent`](33-New.isOpen_selfAdjointCodifferent.md) | lemma | 775–784 | — | — | ⬜ | *not described yet* |
| 34 | [`New.isCompact_selfAdjointCodifferent`](34-New.isCompact_selfAdjointCodifferent.md) | lemma | 787–803 | — | — | ⬜ | *not described yet* |
| 35 | [Short definitions: `instance : MeasureSpace (selfAdjoint (𝔸f E))`, `instance : IsAddHaarMeasure (volume : Measure (selfAdjoint…`](35-instance-MeasureSpace-selfAdjoint-Af-E-and-1-more.md) | definitions | 806–816 | — | — | ⬜ | *not described yet* |
| 36 | [`New.volume_selfAdjointCodifferent_one`](36-New.volume_selfAdjointCodifferent_one.md) | lemma | 819–826 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Unitary/Defs.lean`](../../Unitary/Defs.lean/README.md) · [`src/Lib/General/Analysis/FourierTransforms.lean`](../../../General/Analysis/FourierTransforms.lean/README.md) · [`src/Lib/General/NumberTheory/EmbeddingsAndDifferent.lean`](../../../General/NumberTheory/EmbeddingsAndDifferent.lean/README.md)

**Used by files:** [`src/Lib/ClassField/Places/Ideles.lean`](../../../ClassField/Places/Ideles.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../../Shimura/Uniformisation/AdelicFrames.lean/README.md)
<!-- /frag:index -->
