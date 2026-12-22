<!-- frag:readme file src/Lib/ClassField/Places/LocalFields.lean -->
# `src/Lib/ClassField/Places/LocalFields.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 738 · **Fragments:** 22 · **Reviewed:** 0/22 · **Source:** [LocalFields.lean](../../../../../../src/Lib/ClassField/Places/LocalFields.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–56 | — | — | ⬜ | *not described yet* |
| 2 | [`New.isInvariantSubring_valRingBelow_of_forall_mem_decompGroup`](02-New.isInvariantSubring_valRingBelow_of_forall_mem_decompGrou.md) | lemma | 59–67 | — | — | ⬜ | *not described yet* |
| 3 | [`New.isFrob_iff_forall_smul_residue_eq_pow`](03-New.isFrob_iff_forall_smul_residue_eq_pow.md) | lemma | 70–98 | — | — | ⬜ | *not described yet* |
| 4 | [`New.IsLocalGalois.frobenius_spec`](04-New.IsLocalGalois.frobenius_spec.md) | lemma | 101–195 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `New.IsLocalGalois.exists_isFrob`, `New.IsLocalGalois.denseRange_frob_pow_mul_inertia`, `New.IsLocalGalois.isIntegral_valRingBelow`](05-New.IsLocalGalois.exists_isFrob-and-2-more.md) | theorems | 198–221 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `IsUniformiser.valuationVia_lt_one`, `dvd_iff_valuationVia_le`](06-IsUniformiser.valuationVia_lt_one-and-1-more.md) | theorems | 224–248 | — | — | ⬜ | *not described yet* |
| 7 | [`isUniformiser_iff_irreducible`](07-isUniformiser_iff_irreducible.md) | lemma | 251–267 | — | — | ⬜ | *not described yet* |
| 8 | [`Cohomology.exists_val_eq_pow_index`](08-Cohomology.exists_val_eq_pow_index.md) | lemma | 270–289 | — | — | ⬜ | *not described yet* |
| 9 | [`IsUniformiser.card_quotient_span_eq_pow`](09-IsUniformiser.card_quotient_span_eq_pow.md) | lemma | 292–316 | — | — | ⬜ | *not described yet* |
| 10 | [`IsUniformiser.exists_valuationVia_eq_zpow`](10-IsUniformiser.exists_valuationVia_eq_zpow.md) | lemma | 319–331 | — | — | ⬜ | *not described yet* |
| 11 | [`IsUniformiser.exists_addMonoidHom_valuation_pow_eq_iff`](11-IsUniformiser.exists_addMonoidHom_valuation_pow_eq_iff.md) | lemma | 334–389 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `IsUniformiser.valuation_pow_eq_zpow_iff_mul_ordRat_eq`, `IsUniformiser.ordRat_eq_one`, `IsLocalGalois.exists_isUniformiser`, `IsLocalGalois.ordRat_eq_zero`](12-IsUniformiser.valuation_pow_eq_zpow_iff_mul_ordRat-and-3-more.md) | theorems | 392–423 | — | — | ⬜ | *not described yet* |
| 13 | [`valuation_residueCard_lt_one`](13-valuation_residueCard_lt_one.md) | lemma | 426–445 | — | — | ⬜ | *not described yet* |
| 14 | [`IsRamificationData`](14-IsRamificationData.md) | structure | 448–457 | — | — | ⬜ | *not described yet* |
| 15 | [`IsLocalExtension`](15-IsLocalExtension.md) | structure | 460–472 | — | — | ⬜ | *not described yet* |
| 16 | [`ordRat_eq_nsmul_ordRat_of_valuationVia_eq_zpow`](16-ordRat_eq_nsmul_ordRat_of_valuationVia_eq_zpow.md) | lemma | 475–499 | — | — | ⬜ | *not described yet* |
| 17 | [`index_le_of_isFrob_pow_mem`](17-index_le_of_isFrob_pow_mem.md) | lemma | 502–522 | — | — | ⬜ | *not described yet* |
| 18 | [`IsLocalGalois.isLocalExtension`](18-IsLocalGalois.isLocalExtension.md) | lemma | 525–601 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `IsLocalGalois.of_finite`, `IsLocalGalois.isLocalExtension_fixedFieldOf`](19-IsLocalGalois.of_finite-and-1-more.md) | theorems | 604–618 | — | — | ⬜ | *not described yet* |
| 20 | [`IsLocalGalois.exists_ordRat_eq_intCast`](20-IsLocalGalois.exists_ordRat_eq_intCast.md) | lemma | 621–658 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_openNormalSubgroup_apply_eq`](21-exists_openNormalSubgroup_apply_eq.md) | lemma | 661–685 | — | — | ⬜ | *not described yet* |
| 22 | [`existsUnique_unramified_char`](22-existsUnique_unramified_char.md) | lemma | 688–738 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Places/DecompositionCyclotomic.lean`](../DecompositionCyclotomic.lean/README.md) · [`src/Lib/ClassField/Places/ValuationSubrings.lean`](../ValuationSubrings.lean/README.md) · [`src/Lib/General/Groups/ProfiniteCharacters.lean`](../../../General/Groups/ProfiniteCharacters.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GaloisCohomology/KummerCyclicClasses.lean`](../../GaloisCohomology/KummerCyclicClasses.lean/README.md) · [`src/Lib/ClassField/Places/DecompositionCompletion.lean`](../DecompositionCompletion.lean/README.md)
<!-- /frag:index -->
