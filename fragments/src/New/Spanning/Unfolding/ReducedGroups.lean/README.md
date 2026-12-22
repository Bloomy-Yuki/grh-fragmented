<!-- frag:readme file src/New/Spanning/Unfolding/ReducedGroups.lean -->
# `src/New/Spanning/Unfolding/ReducedGroups.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 690 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [ReducedGroups.lean](../../../../../../src/New/Spanning/Unfolding/ReducedGroups.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–30 | — | — | ⬜ | *not described yet* |
| 2 | [`map_matrix_one_apply`](02-map_matrix_one_apply.md) | lemma | 33–37 | — | — | ⬜ | *not described yet* |
| 3 | [`mulEquivOfKerEq`](03-mulEquivOfKerEq.md) | def | 40–50 | — | — | ⬜ | *not described yet* |
| 4 | [`mulEquivOfKerEq_apply`](04-mulEquivOfKerEq_apply.md) | lemma | 53–62 | — | — | ⬜ | *not described yet* |
| 5 | [`FreeEntry`](05-FreeEntry.md) | abbrev | 65–70 | — | — | ⬜ | *not described yet* |
| 6 | [`unitriangularEquiv`](06-unitriangularEquiv.md) | def | 73–88 | — | — | ⬜ | *not described yet* |
| 7 | [Short theorems: `unitriangularEquiv_symm_apply_of_lt`, `card_unitriangular`](07-unitriangularEquiv_symm_apply_of_lt-and-1-more.md) | theorems | 91–102 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_unitriangular_map_eq`](08-exists_unitriangular_map_eq.md) | lemma | 105–120 | — | — | ⬜ | *not described yet* |
| 9 | [`card_freeEntry_level`](09-card_freeEntry_level.md) | lemma | 123–154 | — | — | ⬜ | *not described yet* |
| 10 | [`conjTranspose_one_add_smul_sub_one_mul_mul_eq`](10-conjTranspose_one_add_smul_sub_one_mul_mul_eq.md) | lemma | 157–176 | — | — | ⬜ | *not described yet* |
| 11 | [`splitGram_apply_eq_zero`](11-splitGram_apply_eq_zero.md) | lemma | 179–195 | — | — | ⬜ | *not described yet* |
| 12 | [`splitGram_mul_conjTranspose_mul_splitGram_apply_eq_zero`](12-splitGram_mul_conjTranspose_mul_splitGram_apply_eq_zero.md) | lemma | 198–214 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_invAdjoint_unitriangular`](13-exists_invAdjoint_unitriangular.md) | lemma | 217–239 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_idempotent_reduceAt_eq_ite`](14-exists_idempotent_reduceAt_eq_ite.md) | lemma | 242–272 | — | — | ⬜ | *not described yet* |
| 15 | [`exists_reduction_eq_of_invAdjoint`](15-exists_reduction_eq_of_invAdjoint.md) | lemma | 275–304 | — | — | ⬜ | *not described yet* |
| 16 | [`reduction_apply_eq_one_apply`](16-reduction_apply_eq_one_apply.md) | lemma | 307–315 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_reducedImage_besselU`](17-mem_reducedImage_besselU.md) | theorem | 318–344 | — | — | ⬜ | *not described yet* |
| 18 | [`card_freeEntry_besselIndex`](18-card_freeEntry_besselIndex.md) | lemma | 347–366 | — | — | ⬜ | *not described yet* |
| 19 | [`card_reducedImage_besselU`](19-card_reducedImage_besselU.md) | theorem | 369–388 | — | — | ⬜ | *not described yet* |
| 20 | [`mem_reducedImage_iff_forall_place`](20-mem_reducedImage_iff_forall_place.md) | theorem | 391–436 | — | — | ⬜ | *not described yet* |
| 21 | [`mem_reducedImage_besselS_iff_forall_place`](21-mem_reducedImage_besselS_iff_forall_place.md) | theorem | 439–445 | — | — | ⬜ | *not described yet* |
| 22 | [`inclHFin_mem_latticeStabilizer_of_supportedOn`](22-inclHFin_mem_latticeStabilizer_of_supportedOn.md) | lemma | 448–479 | — | — | ⬜ | *not described yet* |
| 23 | [`isConjApart_chosenPlaces`](23-isConjApart_chosenPlaces.md) | lemma | 482–487 | — | — | ⬜ | *not described yet* |
| 24 | [`latticeStabilizerH`](24-latticeStabilizerH.md) | abbrev | 490–493 | — | — | ⬜ | *not described yet* |
| 25 | [`reduction_inclHFin_mem_reducedImage_besselH`](25-reduction_inclHFin_mem_reducedImage_besselH.md) | lemma | 496–501 | — | — | ⬜ | *not described yet* |
| 26 | [`toReducedImageBesselH`](26-toReducedImageBesselH.md) | def | 504–511 | — | — | ⬜ | *not described yet* |
| 27 | [`toReducedImageBesselH_surjective`](27-toReducedImageBesselH_surjective.md) | lemma | 514–519 | — | — | ⬜ | *not described yet* |
| 28 | [`reduceLatticeStabilizerH`](28-reduceLatticeStabilizerH.md) | def | 522–527 | — | — | ⬜ | *not described yet* |
| 29 | [Short theorems: `reduceLatticeStabilizerH_surjective`, `ker_toReducedImageBesselH`](29-reduceLatticeStabilizerH_surjective-and-1-more.md) | theorems | 530–545 | — | — | ⬜ | *not described yet* |
| 30 | [`reducedImageBesselHEquiv`](30-reducedImageBesselHEquiv.md) | def | 548–555 | — | — | ⬜ | *not described yet* |
| 31 | [`reducedImageBesselHEquiv_reduction_inclHFin`](31-reducedImageBesselHEquiv_reduction_inclHFin.md) | lemma | 558–567 | — | — | ⬜ | *not described yet* |
| 32 | [`exists_mulEquiv_reducedImage_besselH`](32-exists_mulEquiv_reducedImage_besselH.md) | theorem | 570–581 | — | — | ⬜ | *not described yet* |
| 33 | [`coe_mem_principalLevel_iff_reduction_eq_one`](33-coe_mem_principalLevel_iff_reduction_eq_one.md) | lemma | 584–588 | — | — | ⬜ | *not described yet* |
| 34 | [`relIndex_comap_principalLevel`](34-relIndex_comap_principalLevel.md) | theorem | 591–613 | — | — | ⬜ | *not described yet* |
| 35 | [`relIndex_sourceLevel`](35-relIndex_sourceLevel.md) | theorem | 616–621 | — | — | ⬜ | *not described yet* |
| 36 | [`disjoint_reducedImage_besselU_besselH`](36-disjoint_reducedImage_besselU_besselH.md) | lemma | 624–636 | — | — | ⬜ | *not described yet* |
| 37 | [`mem_reducedImage_besselS`](37-mem_reducedImage_besselS.md) | lemma | 639–658 | — | — | ⬜ | *not described yet* |
| 38 | [`reducedImage_besselS_le_normalizer`](38-reducedImage_besselS_le_normalizer.md) | lemma | 661–667 | — | — | ⬜ | *not described yet* |
| 39 | [`card_reducedImage_besselS`](39-card_reducedImage_besselS.md) | theorem | 670–690 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/New/Spanning/Unfolding/Climbing.lean`](../Climbing.lean/README.md)

**Used by files:** [`src/New/Spanning/MainTerm/SiegelTopBound.lean`](../../MainTerm/SiegelTopBound.lean/README.md) · [`src/New/Spanning/Unfolding/FillingAdmissible.lean`](../FillingAdmissible.lean/README.md)
<!-- /frag:index -->
