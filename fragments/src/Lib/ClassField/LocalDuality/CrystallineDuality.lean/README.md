<!-- frag:readme file src/Lib/ClassField/LocalDuality/CrystallineDuality.lean -->
# `src/Lib/ClassField/LocalDuality/CrystallineDuality.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 916 · **Fragments:** 36 · **Reviewed:** 0/36 · **Source:** [CrystallineDuality.lean](../../../../../../src/Lib/ClassField/LocalDuality/CrystallineDuality.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–78 | — | — | ⬜ | *not described yet* |
| 2 | [`GalLattice`](02-GalLattice.md) | structure | 81–99 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `instance : CoeSort (GalLattice O Γ) Type`, `GalLattice.tateDual`, `InClass`](03-instance-CoeSort-GalLattice-O-Type-and-2-more.md) | definitions | 102–129 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `InClass.isAdmissible`, `InClass.mem_of_jump_ne_zero`, `InClass.isKilledBy_of_isWeilPair`, `InClass.isPotentiallyCrystalline`](04-InClass.isAdmissible-and-3-more.md) | theorems | 132–155 | — | — | ⬜ | *not described yet* |
| 5 | [`GalLattice.tensor`](05-GalLattice.tensor.md) | abbrev | 158–159 | — | — | ⬜ | *not described yet* |
| 6 | [`Pairing`](06-Pairing.md) | structure | 162–176 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `Pairing.modPairing`, `Pairing.IsCupCoboundary`](07-Pairing.modPairing-and-1-more.md) | definitions | 179–194 | — | — | ⬜ | *not described yet* |
| 8 | [`cupOrthogonal`](08-cupOrthogonal.md) | def | 197–210 | — | — | ⬜ | *not described yet* |
| 9 | [`dualDefect`](09-dualDefect.md) | def | 213–216 | — | — | ⬜ | *not described yet* |
| 10 | [`dualDefect_eq_zero_iff`](10-dualDefect_eq_zero_iff.md) | lemma | 219–222 | — | — | ⬜ | *not described yet* |
| 11 | [`HasCupExponent`](11-HasCupExponent.md) | def | 225–228 | — | — | ⬜ | *not described yet* |
| 12 | [`HasCupExponent.mono`](12-HasCupExponent.mono.md) | lemma | 231–236 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `instance : Free ℤ_[p] L`, `Pairing.extensionForm`](13-instance-Free-Z_-p-L-and-1-more.md) | definitions | 239–247 | — | — | ⬜ | *not described yet* |
| 14 | [`Pairing.extensionForm_equivariant`](14-Pairing.extensionForm_equivariant.md) | lemma | 250–261 | — | — | ⬜ | *not described yet* |
| 15 | [`Pairing.modPairing_rho`](15-Pairing.modPairing_rho.md) | lemma | 264–280 | — | — | ⬜ | *not described yet* |
| 16 | [`instance : Module.Finite ℤ_[p] L`](16-instance-Module.Finite-Z_-p-L.md) | instance | 283–290 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `InClass.of_cyclotomic_pow`, `jump_tateDual`](17-InClass.of_cyclotomic_pow-and-1-more.md) | theorems | 293–308 | — | — | ⬜ | *not described yet* |
| 18 | [`InClass.of_jointly_injective`](18-InClass.of_jointly_injective.md) | lemma | 311–328 | — | — | ⬜ | *not described yet* |
| 19 | [`InClass.dual`](19-InClass.dual.md) | lemma | 331–348 | — | — | ⬜ | *not described yet* |
| 20 | [`InClass.tensor`](20-InClass.tensor.md) | lemma | 351–385 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_isKilledBy_tateDual_tensor`](21-exists_isKilledBy_tateDual_tensor.md) | lemma | 388–433 | — | — | ⬜ | *not described yet* |
| 22 | [`Selmer.exists_perfect_pairing`](22-Selmer.exists_perfect_pairing.md) | lemma | 436–482 | — | — | ⬜ | *not described yet* |
| 23 | [`Period.IsPotentiallyCrystalline.index_mul_index_dual`](23-Period.IsPotentiallyCrystalline.index_mul_index_dual.md) | lemma | 485–528 | — | — | ⬜ | *not described yet* |
| 24 | [`Period.exists_dual_reduction`](24-Period.exists_dual_reduction.md) | lemma | 531–570 | — | — | ⬜ | *not described yet* |
| 25 | [`Period.exists_div_rootOfUnity`](25-Period.exists_div_rootOfUnity.md) | lemma | 573–591 | — | — | ⬜ | *not described yet* |
| 26 | [`Period.cupModPow`](26-Period.cupModPow.md) | def | 594–599 | — | — | ⬜ | *not described yet* |
| 27 | [`Period.IsCupOrthogonal`](27-Period.IsCupOrthogonal.md) | structure | 602–610 | — | — | ⬜ | *not described yet* |
| 28 | [`Period.IsPotentiallyCrystalline.exists_twist_jump_pos`](28-Period.IsPotentiallyCrystalline.exists_twist_jump_pos.md) | lemma | 613–653 | — | — | ⬜ | *not described yet* |
| 29 | [`Period.IsPotentiallyCrystalline.cup_mem_B2_of_jump_pos`](29-Period.IsPotentiallyCrystalline.cup_mem_B2_of_jump_pos.md) | lemma | 656–686 | — | — | ⬜ | *not described yet* |
| 30 | [`Period.IsPotentiallyCrystalline.card_range_reducedCocycle_mul`](30-Period.IsPotentiallyCrystalline.card_range_reducedCocycle_mu.md) | lemma | 689–710 | — | — | ⬜ | *not described yet* |
| 31 | [`Period.card_quotient_span_localFieldOf`](31-Period.card_quotient_span_localFieldOf.md) | lemma | 713–721 | — | — | ⬜ | *not described yet* |
| 32 | [`Period.card_range_dvd_card_map_mul_index`](32-Period.card_range_dvd_card_map_mul_index.md) | lemma | 724–731 | — | — | ⬜ | *not described yet* |
| 33 | [`instMulSemiringActionPadicAlgCl`](33-instMulSemiringActionPadicAlgCl.md) | instance | 734–736 | — | — | ⬜ | *not described yet* |
| 34 | [`Period.dual_reduction_equivariant`](34-Period.dual_reduction_equivariant.md) | lemma | 739–758 | — | — | ⬜ | *not described yet* |
| 35 | [`Period.IsPotentiallyCrystalline.card_pairingAnnihilator_mul_card_dvd`](35-Period.IsPotentiallyCrystalline.card_pairingAnnihilator_mul_.md) | lemma | 761–837 | — | — | ⬜ | *not described yet* |
| 36 | [`Period.IsPotentiallyCrystalline.relIndex_dvd_of_orthogonal`](36-Period.IsPotentiallyCrystalline.relIndex_dvd_of_orthogonal.md) | lemma | 840–916 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Main/Defs.lean`](../../../GaloisRep/Main/Defs.lean/README.md) · [`src/Lib/PadicComparison/Descent/TestCategory.lean`](../../../PadicComparison/Descent/TestCategory.lean/README.md) · [`src/Lib/PadicHodge/BlochKato.lean`](../../../PadicHodge/BlochKato.lean/README.md) · [`src/Lib/PadicHodge/Crystalline/Regularity.lean`](../../../PadicHodge/Crystalline/Regularity.lean/README.md)

**Used by files:** [`src/Lib/PadicHodge/Kisin/Modules.lean`](../../../PadicHodge/Kisin/Modules.lean/README.md)
<!-- /frag:index -->
