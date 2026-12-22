<!-- frag:readme file src/Lib/General/NumberTheory/CoefficientRings.lean -->
# `src/Lib/General/NumberTheory/CoefficientRings.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 240 · **Fragments:** 15 · **Reviewed:** 0/15 · **Source:** [CoefficientRings.lean](../../../../../../src/Lib/General/NumberTheory/CoefficientRings.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–33 | — | — | ⬜ | *not described yet* |
| 2 | [`card_eq_pow_length`](02-card_eq_pow_length.md) | lemma | 36–61 | — | — | ⬜ | *not described yet* |
| 3 | [`PadicIntegerRing.finite_residueField`](03-PadicIntegerRing.finite_residueField.md) | lemma | 64–67 | — | — | ⬜ | *not described yet* |
| 4 | [`length_eq_top_of_infinite`](04-length_eq_top_of_infinite.md) | lemma | 70–81 | — | — | ⬜ | *not described yet* |
| 5 | [`length_le_of_card_le`](05-length_le_of_card_le.md) | lemma | 84–99 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `length_le_of_card_dvd`, `length_le_of_card_dvd_or_le`](06-length_le_of_card_dvd-and-1-more.md) | theorems | 102–120 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `CoeffRing`, `instance : FaithfulSMul ℤ_[ℓ] (PadicAlgCl ℓ)`](07-CoeffRing-and-1-more.md) | definitions | 123–134 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `CoeffRing.exists_mem_iff`, `CoeffRing.norm_le_one`](08-CoeffRing.exists_mem_iff-and-1-more.md) | theorems | 137–149 | — | — | ⬜ | *not described yet* |
| 9 | [`isIntegral_padicInt_of_norm_le_one`](09-isIntegral_padicInt_of_norm_le_one.md) | lemma | 152–165 | — | — | ⬜ | *not described yet* |
| 10 | [`instance : Module.Finite ℤ_[ℓ] O`](10-instance-Module.Finite-Z_-l-O.md) | instance | 168–180 | — | — | ⬜ | *not described yet* |
| 11 | [`CoeffRing.dvd_iff_norm_le`](11-CoeffRing.dvd_iff_norm_le.md) | lemma | 183–195 | — | — | ⬜ | *not described yet* |
| 12 | [`instance : DVR O`](12-instance-DVR-O.md) | instance | 198–205 | — | — | ⬜ | *not described yet* |
| 13 | [`CoeffRing.exists_mem_of_mem_adjoin`](13-CoeffRing.exists_mem_of_mem_adjoin.md) | lemma | 208–213 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `instance : ContinuousSMul ℤ_[ℓ] (PadicAlgCl ℓ)`, `instance : CompactSpace O`, `instance : IsDirectedOrder (CoeffRing ℓ)`](14-instance-ContinuousSMul-Z_-l-PadicAlgCl-l-and-2-more.md) | definitions | 216–229 | — | — | ⬜ | *not described yet* |
| 15 | [`CoeffRing.eventually_mem`](15-CoeffRing.eventually_mem.md) | lemma | 232–240 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Algebra/AdicCompletion.lean`](../../Algebra/AdicCompletion.lean/README.md) · [`src/Lib/General/Algebra/FittingIdealsAndLengths.lean`](../../Algebra/FittingIdealsAndLengths.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean`](../../../GaloisRep/Pseudocharacter/SemisimpleRepresentations.lean/README.md) · [`src/Lib/General/NumberTheory/PadicLimitsValuation.lean`](../PadicLimitsValuation.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/HodgeTateForms.lean`](../../../PadicHodge/Crystalline/HodgeTateForms.lean/README.md) · [`src/New/Congruences/Selmer/SelmerData.lean`](../../../../New/Congruences/Selmer/SelmerData.lean/README.md)
<!-- /frag:index -->
