<!-- frag:readme file src/Lib/PadicHodge/Crystalline/Regularity.lean -->
# `src/Lib/PadicHodge/Crystalline/Regularity.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 835 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [Regularity.lean](../../../../../../src/Lib/PadicHodge/Crystalline/Regularity.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports](01-imports.md) | imports | 2–2 | — | — | ⬜ | *not described yet* |
| 2 | [Commands: `namespace New.Period`, `open TensorProduct Filter Submodule Finsupp Module LinearMa…`, `attribute [local instance low] Fintype.ofFinite` …](02-commands.md) | commands | 5–82 | — | — | ⬜ | *not described yet* |
| 3 | [`eventually_tensorAction_eq`](03-eventually_tensorAction_eq.md) | lemma | 85–96 | — | — | ⬜ | *not described yet* |
| 4 | [`coeffEnd_tmul`](04-coeffEnd_tmul.md) | lemma | 99–100 | — | — | ⬜ | *not described yet* |
| 5 | [`map_eq_zero_of_roots`](05-map_eq_zero_of_roots.md) | lemma | 103–123 | — | — | ⬜ | *not described yet* |
| 6 | [`IsWeilPair.inv`](06-IsWeilPair.inv.md) | lemma | 126–129 | — | — | ⬜ | *not described yet* |
| 7 | [`exists_leftInverse_baseChange`](07-exists_leftInverse_baseChange.md) | lemma | 132–153 | — | — | ⬜ | *not described yet* |
| 8 | [`fontaine_regularity`](08-fontaine_regularity.md) | lemma | 156–187 | — | — | ⬜ | *not described yet* |
| 9 | [`le_of_fixed_mem_of_saturated`](09-le_of_fixed_mem_of_saturated.md) | lemma | 190–218 | — | — | ⬜ | *not described yet* |
| 10 | [`IsAdmissible.exists_basis`](10-IsAdmissible.exists_basis.md) | lemma | 221–258 | — | — | ⬜ | *not described yet* |
| 11 | [`IsAdmissible.of_retraction`](11-IsAdmissible.of_retraction.md) | lemma | 261–311 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `IsAdmissible.of_jointly_injective`, `tensorAction_gp_eq_tensorAction_frobGal`](12-IsAdmissible.of_jointly_injective-and-1-more.md) | theorems | 314–335 | — | — | ⬜ | *not described yet* |
| 13 | [`IsWeilPair.smul_eq_of_fixed_nearOne`](13-IsWeilPair.smul_eq_of_fixed_nearOne.md) | lemma | 338–367 | — | — | ⬜ | *not described yet* |
| 14 | [`linearFrob_apply`](14-linearFrob_apply.md) | lemma | 370–396 | — | — | ⬜ | *not described yet* |
| 15 | [`linearFrob_zero_apply`](15-linearFrob_zero_apply.md) | lemma | 399–405 | — | — | ⬜ | *not described yet* |
| 16 | [`linearFrob_mul`](16-linearFrob_mul.md) | lemma | 408–434 | — | — | ⬜ | *not described yet* |
| 17 | [`linearFrob_pow`](17-linearFrob_pow.md) | lemma | 437–449 | — | — | ⬜ | *not described yet* |
| 18 | [`baseChange_linearFrob`](18-baseChange_linearFrob.md) | lemma | 452–475 | — | — | ⬜ | *not described yet* |
| 19 | [`commute_coeffEnd_linearFrob`](19-commute_coeffEnd_linearFrob.md) | lemma | 478–482 | — | — | ⬜ | *not described yet* |
| 20 | [`linearFrob_twist_cyclotomicGp`](20-linearFrob_twist_cyclotomicGp.md) | lemma | 485–509 | — | — | ⬜ | *not described yet* |
| 21 | [`IsKilledBy.of_jointly_injective`](21-IsKilledBy.of_jointly_injective.md) | lemma | 512–550 | — | — | ⬜ | *not described yet* |
| 22 | [`IsCrystalline.linearFrob_eq_one`](22-IsCrystalline.linearFrob_eq_one.md) | lemma | 553–565 | — | — | ⬜ | *not described yet* |
| 23 | [`IsPotentiallyCrystalline.eventually_linearFrob_eq_one`](23-IsPotentiallyCrystalline.eventually_linearFrob_eq_one.md) | lemma | 568–605 | — | — | ⬜ | *not described yet* |
| 24 | [`baseChangePairing_mem_fixedPeriods`](24-baseChangePairing_mem_fixedPeriods.md) | lemma | 608–624 | — | — | ⬜ | *not described yet* |
| 25 | [`IsAdmissible.of_bilinear`](25-IsAdmissible.of_bilinear.md) | lemma | 627–648 | — | — | ⬜ | *not described yet* |
| 26 | [`linearFrob_baseChangePairing`](26-linearFrob_baseChangePairing.md) | lemma | 651–669 | — | — | ⬜ | *not described yet* |
| 27 | [`IsAdmissible.of_pairing`](27-IsAdmissible.of_pairing.md) | lemma | 672–750 | — | — | ⬜ | *not described yet* |
| 28 | [`New.Period.IsPotentiallyCrystalline.isCrystalline_of_inertia_fixes`](28-New.Period.IsPotentiallyCrystalline.isCrystalline_of_inertia.md) | lemma | 753–835 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Crystalline/FixedRatios.lean`](../FixedRatios.lean/README.md)

**Used by files:** [`src/Lib/ClassField/LocalDuality/CrystallineDuality.lean`](../../../ClassField/LocalDuality/CrystallineDuality.lean/README.md) · [`src/Lib/GaloisRep/Main/LocalConditions.lean`](../../../GaloisRep/Main/LocalConditions.lean/README.md) · [`src/Lib/PadicHodge/Kisin/PeriodMatrixBasis.lean`](../../Kisin/PeriodMatrixBasis.lean/README.md)
<!-- /frag:index -->
