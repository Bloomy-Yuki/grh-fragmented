<!-- frag:readme file src/Lib/PadicHodge/ArtinSchreierSequence.lean -->
# `src/Lib/PadicHodge/ArtinSchreierSequence.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 571 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [ArtinSchreierSequence.lean](../../../../../src/Lib/PadicHodge/ArtinSchreierSequence.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`wittOfMaxIdeal`](02-wittOfMaxIdeal.md) | def | 62–64 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `mem_wittOfMaxIdeal`, `teichmuller_mem_wittOfMaxIdeal`, `smul_oFlat_eq_tiltMap`, `coeff_oFlat_mul`, `coeff_oFlat_sub`](03-mem_wittOfMaxIdeal-and-4-more.md) | theorems | 67–99 | — | — | ⬜ | *not described yet* |
| 4 | [`eventually_coeff_smul_eq`](04-eventually_coeff_smul_eq.md) | lemma | 102–119 | — | — | ⬜ | *not described yet* |
| 5 | [`continuous_smul_cFlat`](05-continuous_smul_cFlat.md) | lemma | 122–159 | — | — | ⬜ | *not described yet* |
| 6 | [`WittCFlat.eventually_smul_sub_mem`](06-WittCFlat.eventually_smul_sub_mem.md) | lemma | 162–210 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `New.Lift.DiagTensor`, `instance : Module R (DiagTensor ρ)`](07-New.Lift.DiagTensor-and-1-more.md) | definitions | 213–238 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `instance : DistribMulAction (FrobGroup Γ) (DiagTensor ρ)`, `instance : SMulCommClass (FrobGroup Γ) ℤ_[p] (DiagTensor ρ)`, `map`, `pair`, `mk`](08-instance-DistribMulAction-FrobGroup-DiagTensor-and-4-more.md) | definitions | 241–267 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `induction`, `_root_.New.Lift.diagTensor_induction`, `smul_mk`](09-induction-and-2-more.md) | theorems | 270–291 | — | — | ⬜ | *not described yet* |
| 10 | [`instance [SMul (FrobGroup Γ) R] [SMulDistribClass (FrobGrou…`](10-instance-SMul-FrobGroup-R-SMulDistribClass-FrobGrou.md) | instance | 294–300 | — | — | ⬜ | *not described yet* |
| 11 | [`map_mk`](11-map_mk.md) | lemma | 303–304 | — | — | ⬜ | *not described yet* |
| 12 | [`pair_mk`](12-pair_mk.md) | lemma | 307–314 | — | — | ⬜ | *not described yet* |
| 13 | [`smallPart`](13-smallPart.md) | def | 317–339 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `FrobGroup.snd_inr`, `FrobGroup.snd_phi`, `FrobGroup.commute_phi`](14-FrobGroup.snd_inr-and-2-more.md) | theorems | 342–351 | — | — | ⬜ | *not described yet* |
| 15 | [`smul_mem_smallPart`](15-smul_mem_smallPart.md) | lemma | 354–367 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_const_of_frobenius_sub`](16-exists_const_of_frobenius_sub.md) | lemma | 370–397 | — | — | ⬜ | *not described yet* |
| 17 | [`pow_dvd_of_pow_dvd_algebraMap_sub`](17-pow_dvd_of_pow_dvd_algebraMap_sub.md) | lemma | 400–418 | — | — | ⬜ | *not described yet* |
| 18 | [`TateTwist.pow_smul_eq_zero`](18-TateTwist.pow_smul_eq_zero.md) | lemma | 421–426 | — | — | ⬜ | *not described yet* |
| 19 | [`TateTwist.oneTmul`](19-TateTwist.oneTmul.md) | def | 429–432 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `TateTwist.oneTmul_surjective`, `TateTwist.oneTmul_sub_oneTmul`, `TateTwist.phi_smul_oneTmul`, `TateTwist.mk_one_mk_eq_oneTmul`](20-TateTwist.oneTmul_surjective-and-3-more.md) | theorems | 435–455 | — | — | ⬜ | *not described yet* |
| 21 | [`TateTwist.oneTmul_mem_smallPart_iff`](21-TateTwist.oneTmul_mem_smallPart_iff.md) | lemma | 458–473 | — | — | ⬜ | *not described yet* |
| 22 | [`TateTwist.exists_eq_phi_smul_sub`](22-TateTwist.exists_eq_phi_smul_sub.md) | lemma | 476–483 | — | — | ⬜ | *not described yet* |
| 23 | [`TateTwist.exists_sub_mk_one_mem_smallPart_of_phi_smul_sub_mem`](23-TateTwist.exists_sub_mk_one_mem_smallPart_of_phi_smul_sub_me.md) | lemma | 486–500 | — | — | ⬜ | *not described yet* |
| 24 | [`TateTwist.eq_zero_of_mk_one_mem_smallPart`](24-TateTwist.eq_zero_of_mk_one_mem_smallPart.md) | lemma | 503–512 | — | — | ⬜ | *not described yet* |
| 25 | [`TateTwist.eventually_map_smul_sub_mem_smallPart`](25-TateTwist.eventually_map_smul_sub_mem_smallPart.md) | lemma | 515–540 | — | — | ⬜ | *not described yet* |
| 26 | [`TateTwist.smallPart_spec`](26-TateTwist.smallPart_spec.md) | lemma | 543–571 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Kisin/KummerChartExistence.lean`](../Kisin/KummerChartExistence.lean/README.md)

**Used by files:** [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../PadicComparison/Primitive/PeriodCoefficients.lean/README.md) · [`src/Lib/PadicHodge/Kisin/Modules.lean`](../Kisin/Modules.lean/README.md)
<!-- /frag:index -->
