<!-- frag:readme file src/Lib/Weil/DualPair/ShortIsotropicVectors.lean -->
# `src/Lib/Weil/DualPair/ShortIsotropicVectors.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 640 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [ShortIsotropicVectors.lean](../../../../../../src/Lib/Weil/DualPair/ShortIsotropicVectors.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [`Space.coordMatrix`](02-Space.coordMatrix.md) | def | 54–59 | — | — | ⬜ | *not described yet* |
| 3 | [`Space.mul_coordMatrix_ne_zero`](03-Space.mul_coordMatrix_ne_zero.md) | lemma | 62–93 | — | — | ⬜ | *not described yet* |
| 4 | [`Space.coordMatrix_mul_ne_zero`](04-Space.coordMatrix_mul_ne_zero.md) | lemma | 96–108 | — | — | ⬜ | *not described yet* |
| 5 | [`Space.exists_short_isotropic`](05-Space.exists_short_isotropic.md) | lemma | 111–131 | — | — | ⬜ | *not described yet* |
| 6 | [`apply_vecAtPoint`](06-apply_vecAtPoint.md) | lemma | 134–139 | — | — | ⬜ | *not described yet* |
| 7 | [`Space.map_eq_zero_of_support_not_orthogonal`](07-Space.map_eq_zero_of_support_not_orthogonal.md) | theorem | 142–191 | — | — | ⬜ | *not described yet* |
| 8 | [`shiftMatrix`](08-shiftMatrix.md) | abbrev | 194–202 | — | — | ⬜ | *not described yet* |
| 9 | [`map_schrodingerOp_eq_zero_of_invariant`](09-map_schrodingerOp_eq_zero_of_invariant.md) | lemma | 205–229 | — | — | ⬜ | *not described yet* |
| 10 | [`Space.adelicPoints`](10-Space.adelicPoints.md) | def | 232–242 | — | — | ⬜ | *not described yet* |
| 11 | [`Space.ratPoints`](11-Space.ratPoints.md) | def | 245–255 | — | — | ⬜ | *not described yet* |
| 12 | [`Space.mem_adelicPoints_span_range_iff`](12-Space.mem_adelicPoints_span_range_iff.md) | lemma | 258–271 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_toAdele_add_eq_nsmul`](13-exists_toAdele_add_eq_nsmul.md) | lemma | 274–288 | — | — | ⬜ | *not described yet* |
| 14 | [`Space.adelicCombination`](14-Space.adelicCombination.md) | def | 291–297 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `Space.continuous_adelicCombination`, `Space.adelicCombination_surjective`](15-Space.continuous_adelicCombination-and-1-more.md) | theorems | 300–312 | — | — | ⬜ | *not described yet* |
| 16 | [`Space.ratVectors_le_comap_adelicCombination`](16-Space.ratVectors_le_comap_adelicCombination.md) | lemma | 315–322 | — | — | ⬜ | *not described yet* |
| 17 | [`Space.compactSpace_adelicPoints_quotient`](17-Space.compactSpace_adelicPoints_quotient.md) | lemma | 325–340 | — | — | ⬜ | *not described yet* |
| 18 | [`Space.subspaceMean`](18-Space.subspaceMean.md) | def | 343–348 | — | — | ⬜ | *not described yet* |
| 19 | [`Space.subspaceMean_span_range`](19-Space.subspaceMean_span_range.md) | lemma | 351–365 | — | — | ⬜ | *not described yet* |
| 20 | [`Space.rho_add_of_mem_adelicPoints`](20-Space.rho_add_of_mem_adelicPoints.md) | lemma | 368–387 | — | — | ⬜ | *not described yet* |
| 21 | [`Space.isContPeriodic_ratPoints`](21-Space.isContPeriodic_ratPoints.md) | lemma | 390–401 | — | — | ⬜ | *not described yet* |
| 22 | [`Space.exists_eq_subspaceMean`](22-Space.exists_eq_subspaceMean.md) | lemma | 404–418 | — | — | ⬜ | *not described yet* |
| 23 | [`Space.subspaceMean_rho`](23-Space.subspaceMean_rho.md) | lemma | 421–434 | — | — | ⬜ | *not described yet* |
| 24 | [`Space.exists_rho_nsmul_eq_self`](24-Space.exists_rho_nsmul_eq_self.md) | lemma | 437–459 | — | — | ⬜ | *not described yet* |
| 25 | [`Space.exists_rho_eq_realHeisenbergOp`](25-Space.exists_rho_eq_realHeisenbergOp.md) | lemma | 462–515 | — | — | ⬜ | *not described yet* |
| 26 | [`Space.rho_omega`](26-Space.rho_omega.md) | lemma | 518–522 | — | — | ⬜ | *not described yet* |
| 27 | [`Space.exists_norm_le_of_differences`](27-Space.exists_norm_le_of_differences.md) | lemma | 525–574 | — | — | ⬜ | *not described yet* |
| 28 | [`Space.exists_norm_sub_subspaceMean_le`](28-Space.exists_norm_sub_subspaceMean_le.md) | theorem | 577–640 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Reduction/FirstMinimumShortBases.lean`](../../../Adelic/Reduction/FirstMinimumShortBases.lean/README.md) · [`src/Lib/Weil/DualPair/Defs.lean`](../Defs.lean/README.md)

**Used by files:** [`src/Lib/Weil/DualPair/KernelDecay.lean`](../KernelDecay.lean/README.md)
<!-- /frag:index -->
