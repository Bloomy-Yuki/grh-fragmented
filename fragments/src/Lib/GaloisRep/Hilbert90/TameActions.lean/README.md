<!-- frag:readme file src/Lib/GaloisRep/Hilbert90/TameActions.lean -->
# `src/Lib/GaloisRep/Hilbert90/TameActions.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 783 · **Fragments:** 29 · **Reviewed:** 0/29 · **Source:** [TameActions.lean](../../../../../../src/Lib/GaloisRep/Hilbert90/TameActions.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `IsTameAtLevel.apply_eq_self`, `IsTameAtLevel.exists_dvd_sum_sub_one`, `IsTameAtLevel.pow_eq_one`, `IsTameAtLevel.pos`, `IsTameAtLevel.mem_of_forall_sub_mem`](02-IsTameAtLevel.apply_eq_self-and-4-more.md) | theorems | 49–74 | — | — | ⬜ | *not described yet* |
| 3 | [`map_prod_range_eq_self_of_periodic`](03-map_prod_range_eq_self_of_periodic.md) | lemma | 77–95 | — | — | ⬜ | *not described yet* |
| 4 | [`iterate_mul_apply`](04-iterate_mul_apply.md) | lemma | 98–111 | — | — | ⬜ | *not described yet* |
| 5 | [`isTameAtLevel_gal`](05-isTameAtLevel_gal.md) | lemma | 114–130 | — | — | ⬜ | *not described yet* |
| 6 | [`isTameAtLevel_one`](06-isTameAtLevel_one.md) | lemma | 133–134 | — | — | ⬜ | *not described yet* |
| 7 | [`IsTameAtLevel.of_sq_eq_one_of_isUnit_sub`](07-IsTameAtLevel.of_sq_eq_one_of_isUnit_sub.md) | lemma | 137–155 | — | — | ⬜ | *not described yet* |
| 8 | [`isFixedPt_prod_range_pow_apply`](08-isFixedPt_prod_range_pow_apply.md) | lemma | 158–160 | — | — | ⬜ | *not described yet* |
| 9 | [`isProfiniteRing_intAdeles`](09-isProfiniteRing_intAdeles.md) | lemma | 163–185 | — | — | ⬜ | *not described yet* |
| 10 | [`IsProfiniteRing.of_retract`](10-IsProfiniteRing.of_retract.md) | lemma | 188–210 | — | — | ⬜ | *not described yet* |
| 11 | [`IsProfiniteRing.of_addEquiv_pi`](11-IsProfiniteRing.of_addEquiv_pi.md) | lemma | 213–233 | — | — | ⬜ | *not described yet* |
| 12 | [`IsProfiniteRing.eqLocus`](12-IsProfiniteRing.eqLocus.md) | lemma | 236–258 | — | — | ⬜ | *not described yet* |
| 13 | [`IsTameAtLevel.of_semiconj`](13-IsTameAtLevel.of_semiconj.md) | lemma | 261–276 | — | — | ⬜ | *not described yet* |
| 14 | [`span_natCast_le_comap`](14-span_natCast_le_comap.md) | lemma | 279–280 | — | — | ⬜ | *not described yet* |
| 15 | [`quotientNatMap`](15-quotientNatMap.md) | def | 283–285 | — | — | ⬜ | *not described yet* |
| 16 | [`quotientNatMap_mk`](16-quotientNatMap_mk.md) | lemma | 288–289 | — | — | ⬜ | *not described yet* |
| 17 | [`IsProfiniteRing.exists_algHom_semiconj`](17-IsProfiniteRing.exists_algHom_semiconj.md) | lemma | 292–331 | — | — | ⬜ | *not described yet* |
| 18 | [`IsProfiniteRing.finite_quotient_natCast`](18-IsProfiniteRing.finite_quotient_natCast.md) | lemma | 334–345 | — | — | ⬜ | *not described yet* |
| 19 | [`isTameAtLevel_quotientNatMap`](19-isTameAtLevel_quotientNatMap.md) | lemma | 348–359 | — | — | ⬜ | *not described yet* |
| 20 | [`IsTameAtLevel.exists_algHom_semiconj_quotientNatMap`](20-IsTameAtLevel.exists_algHom_semiconj_quotientNatMap.md) | lemma | 362–374 | — | — | ⬜ | *not described yet* |
| 21 | [`IsTameAtLevel.exists_smul_mem_span_fixedPoints`](21-IsTameAtLevel.exists_smul_mem_span_fixedPoints.md) | lemma | 377–426 | — | — | ⬜ | *not described yet* |
| 22 | [`IsTameAtLevel.exists_fixed_separating`](22-IsTameAtLevel.exists_fixed_separating.md) | lemma | 429–461 | — | — | ⬜ | *not described yet* |
| 23 | [`IsTameAtLevel.exists_fixed_det_notMem`](23-IsTameAtLevel.exists_fixed_det_notMem.md) | lemma | 464–499 | — | — | ⬜ | *not described yet* |
| 24 | [`IsTameAtLevel.exists_fixed_eq_one_add_smul`](24-IsTameAtLevel.exists_fixed_eq_one_add_smul.md) | lemma | 502–539 | — | — | ⬜ | *not described yet* |
| 25 | [`IsTameAtLevel.hilbert90_gl_of_isArtinianRing`](25-IsTameAtLevel.hilbert90_gl_of_isArtinianRing.md) | lemma | 542–602 | — | — | ⬜ | *not described yet* |
| 26 | [`IsTameAtLevel.hilbert90_gl`](26-IsTameAtLevel.hilbert90_gl.md) | lemma | 605–653 | — | — | ⬜ | *not described yet* |
| 27 | [`IsTameAtLevel.hilbert90_unit`](27-IsTameAtLevel.hilbert90_unit.md) | lemma | 656–681 | — | — | ⬜ | *not described yet* |
| 28 | [`IsTameAtLevel.exists_norm_of_finite`](28-IsTameAtLevel.exists_norm_of_finite.md) | lemma | 684–741 | — | — | ⬜ | *not described yet* |
| 29 | [`IsTameAtLevel.exists_prod_range_pow_apply_eq`](29-IsTameAtLevel.exists_prod_range_pow_apply_eq.md) | lemma | 744–783 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/LinearAlgebra/MatrixPolynomials.lean`](../../../General/LinearAlgebra/MatrixPolynomials.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Hilbert90/UnitaryGroups.lean`](../UnitaryGroups.lean/README.md) · [`src/Lib/LocalGL/Shintani/CosetRootChoice.lean`](../../../LocalGL/Shintani/CosetRootChoice.lean/README.md)
<!-- /frag:index -->
