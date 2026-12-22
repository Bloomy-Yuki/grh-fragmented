<!-- frag:readme file src/Lib/PadicHodge/Crystalline/HodgeTateJumps.lean -->
# `src/Lib/PadicHodge/Crystalline/HodgeTateJumps.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 940 · **Fragments:** 30 · **Reviewed:** 0/30 · **Source:** [HodgeTateJumps.lean](../../../../../../src/Lib/PadicHodge/Crystalline/HodgeTateJumps.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–79 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `hodgeMatrix`, `IsHodgeTateFrame`](02-hodgeMatrix-and-1-more.md) | definitions | 82–91 | — | — | ⬜ | *not described yet* |
| 3 | [`IsHodgeTateFrame.mulVec_twist`](03-IsHodgeTateFrame.mulVec_twist.md) | lemma | 94–110 | — | — | ⬜ | *not described yet* |
| 4 | [`IsHodgeFrame`](04-IsHodgeFrame.md) | structure | 113–129 | — | — | ⬜ | *not described yet* |
| 5 | [`isHodgeTateFrame_of_hodgeMatrix`](05-isHodgeTateFrame_of_hodgeMatrix.md) | lemma | 132–154 | — | — | ⬜ | *not described yet* |
| 6 | [`exists_eq_hodgeMatrix`](06-exists_eq_hodgeMatrix.md) | lemma | 157–171 | — | — | ⬜ | *not described yet* |
| 7 | [`_root_.Matrix.det_eq_mul_det_updateCol_of_mulVec_eq_smul_of_apply_eq_one`](07-_root_.Matrix.det_eq_mul_det_updateCol_of_mulVec_eq_smul_of_.md) | lemma | 174–185 | — | — | ⬜ | *not described yet* |
| 8 | [`hodgeMatrix_mul_map_updateCol`](08-hodgeMatrix_mul_map_updateCol.md) | lemma | 188–214 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_isHodgeFrame`](09-exists_isHodgeFrame.md) | lemma | 217–302 | — | — | ⬜ | *not described yet* |
| 10 | [`inv_mul_apply_of_isHodgeTateFrame`](10-inv_mul_apply_of_isHodgeTateFrame.md) | lemma | 305–339 | — | — | ⬜ | *not described yet* |
| 11 | [`hasJumps_of_rows`](11-hasJumps_of_rows.md) | lemma | 342–370 | — | — | ⬜ | *not described yet* |
| 12 | [`IsPotentiallyCrystalline.top_le_span_fixed`](12-IsPotentiallyCrystalline.top_le_span_fixed.md) | lemma | 373–416 | — | — | ⬜ | *not described yet* |
| 13 | [`IsPotentiallyCrystalline.exists_isHodgeTateFrame`](13-IsPotentiallyCrystalline.exists_isHodgeTateFrame.md) | lemma | 419–455 | — | — | ⬜ | *not described yet* |
| 14 | [`IsPotentiallyCrystalline.exists_hasJumps`](14-IsPotentiallyCrystalline.exists_hasJumps.md) | lemma | 458–473 | — | — | ⬜ | *not described yet* |
| 15 | [`hodgeTateMaps.pull`](15-hodgeTateMaps.pull.md) | def | 476–516 | — | — | ⬜ | *not described yet* |
| 16 | [`jump_baseChange`](16-jump_baseChange.md) | lemma | 519–549 | — | — | ⬜ | *not described yet* |
| 17 | [`jump_twist_of_period`](17-jump_twist_of_period.md) | lemma | 552–580 | — | — | ⬜ | *not described yet* |
| 18 | [`jump_eq_zero_iff`](18-jump_eq_zero_iff.md) | lemma | 583–590 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_jump_bound`](19-exists_jump_bound.md) | lemma | 593–609 | — | — | ⬜ | *not described yet* |
| 20 | [`jump_eq_of_pairing`](20-jump_eq_of_pairing.md) | lemma | 612–660 | — | — | ⬜ | *not described yet* |
| 21 | [`hasJumps_of_cyclotomicGp_zpow`](21-hasJumps_of_cyclotomicGp_zpow.md) | lemma | 663–677 | — | — | ⬜ | *not described yet* |
| 22 | [`jump_twist_cyclotomicGp`](22-jump_twist_cyclotomicGp.md) | lemma | 680–695 | — | — | ⬜ | *not described yet* |
| 23 | [Commands: `section`, `variable {p : ℕ} [ThePrime p] {Γ R T T' R' ι κ : Type*} [Gr…`](23-commands.md) | commands | 698–715 | — | — | ⬜ | *not described yet* |
| 24 | [`top_le_span_pullback`](24-top_le_span_pullback.md) | lemma | 718–740 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_jump_of_linearIndependent`](25-exists_jump_of_linearIndependent.md) | lemma | 743–771 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_jump_of_jointly_injective`](26-exists_jump_of_jointly_injective.md) | lemma | 774–793 | — | — | ⬜ | *not described yet* |
| 27 | [`linearIndependent_algHom_coord`](27-linearIndependent_algHom_coord.md) | lemma | 796–836 | — | — | ⬜ | *not described yet* |
| 28 | [Short definitions: `asSemilinear`, `instance : RingHomCompTriple (algebraMap (ℤ_[p]) R) (toRing…`, `instance : Fintype (R →ₐ[ℤ_[p]] ℂ_[p])`](28-asSemilinear-and-2-more.md) | definitions | 839–852 | — | — | ⬜ | *not described yet* |
| 29 | [`card_algHom_eq_finrank`](29-card_algHom_eq_finrank.md) | lemma | 855–862 | — | — | ⬜ | *not described yet* |
| 30 | [`IsPotentiallyCrystalline.sum_jump_eq_jump_overZp`](30-IsPotentiallyCrystalline.sum_jump_eq_jump_overZp.md) | lemma | 865–940 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicHodge/Crystalline/HodgeTateForms.lean`](../HodgeTateForms.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/LocalConditions.lean`](../../../GaloisRep/Main/LocalConditions.lean/README.md) · [`src/Lib/PadicHodge/BlochKato.lean`](../../BlochKato.lean/README.md) · [`src/Lib/PadicHodge/Kisin/PeriodMatrixBasis.lean`](../../Kisin/PeriodMatrixBasis.lean/README.md)
<!-- /frag:index -->
