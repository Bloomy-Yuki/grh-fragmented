<!-- frag:readme file src/New/Congruences/FirstOrder/DenominatorBound.lean -->
# `src/New/Congruences/FirstOrder/DenominatorBound.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1397 · **Fragments:** 39 · **Reviewed:** 0/39 · **Source:** [DenominatorBound.lean](../../../../../../src/New/Congruences/FirstOrder/DenominatorBound.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_isUnit_cyclotomicChar_pow_sub_one`](02-exists_isUnit_cyclotomicChar_pow_sub_one.md) | lemma | 62–95 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_cyclotomicChar_pow_sub_one_dvd_pow_padicValNat`](03-exists_cyclotomicChar_pow_sub_one_dvd_pow_padicValNat.md) | lemma | 98–124 | — | — | ⬜ | *not described yet* |
| 4 | [`exists_cyclotomicChar_pow_sub_one_dvd`](04-exists_cyclotomicChar_pow_sub_one_dvd.md) | lemma | 127–150 | — | — | ⬜ | *not described yet* |
| 5 | [`IsWeakLift`](05-IsWeakLift.md) | def | 153–158 | — | — | ⬜ | *not described yet* |
| 6 | [`IsNonzeroIn`](06-IsNonzeroIn.md) | structure | 161–168 | — | — | ⬜ | *not described yet* |
| 7 | [`IsLiftWithTwistedLattice`](07-IsLiftWithTwistedLattice.md) | abbrev | 170–183 | — | — | ⬜ | *not described yet* |
| 8 | [`liftValuationBound`](08-liftValuationBound.md) | def | 187–194 | — | — | ⬜ | *not described yet* |
| 9 | [`invAvatar_eq_one_of_mem_inertiaAbove`](09-invAvatar_eq_one_of_mem_inertiaAbove.md) | lemma | 197–217 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_eventually_hasRootChain_mostFrobeniiAt`](10-exists_eventually_hasRootChain_mostFrobeniiAt.md) | lemma | 220–293 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_taylorWilesPlaces_hasRootChain`](11-exists_taylorWilesPlaces_hasRootChain.md) | lemma | 296–405 | — | — | ⬜ | *not described yet* |
| 12 | [`norm_charpoly_coeff_le_one_of_continuous`](12-norm_charpoly_coeff_le_one_of_continuous.md) | lemma | 408–416 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_det_one_sub_ne_zero`](13-exists_det_one_sub_ne_zero.md) | lemma | 419–443 | — | — | ⬜ | *not described yet* |
| 14 | [`exists_prod_sub_det_one_sub_eq_zero`](14-exists_prod_sub_det_one_sub_eq_zero.md) | lemma | 446–468 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `exists_dvd_prime_pow_succ`, `normalizingAvatar_tameGenerator`](15-exists_dvd_prime_pow_succ-and-1-more.md) | theorems | 471–487 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_isCommonRibetElement_ellVal_le`](16-exists_isCommonRibetElement_ellVal_le.md) | lemma | 490–544 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_ellVal_le_and_diagOp_mem_ellIntegralForms`](17-exists_ellVal_le_and_diagOp_mem_ellIntegralForms.md) | lemma | 547–669 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_heckePolyOnForms_eq_zero`](18-exists_heckePolyOnForms_eq_zero.md) | lemma | 672–711 | — | — | ⬜ | *not described yet* |
| 19 | [`typeProjection_sub_starProjection_mem`](19-typeProjection_sub_starProjection_mem.md) | lemma | 714–771 | — | — | ⬜ | *not described yet* |
| 20 | [`IsLiftGenerator`](20-IsLiftGenerator.md) | structure | 774–794 | — | — | ⬜ | *not described yet* |
| 21 | [`IsLiftGenerator.mono`](21-IsLiftGenerator.mono.md) | lemma | 797–805 | — | — | ⬜ | *not described yet* |
| 22 | [`span_mem_invtSubmodule_heckePolyOnForms`](22-span_mem_invtSubmodule_heckePolyOnForms.md) | lemma | 808–820 | — | — | ⬜ | *not described yet* |
| 23 | [`IsLiftGenerator.typeProjection_eq_zero_or_mem_range`](23-IsLiftGenerator.typeProjection_eq_zero_or_mem_range.md) | lemma | 823–863 | — | — | ⬜ | *not described yet* |
| 24 | [`IsLiftGenerator.exists_isMainSummandLike`](24-IsLiftGenerator.exists_isMainSummandLike.md) | lemma | 866–889 | — | — | ⬜ | *not described yet* |
| 25 | [`span_isLiftGenerator_mem_invtSubmodule_heckePolyOnForms`](25-span_isLiftGenerator_mem_invtSubmodule_heckePolyOnForms.md) | lemma | 892–907 | — | — | ⬜ | *not described yet* |
| 26 | [`span_isLiftGenerator_mem_invtSubmodule_typeProjection`](26-span_isLiftGenerator_mem_invtSubmodule_typeProjection.md) | lemma | 910–928 | — | — | ⬜ | *not described yet* |
| 27 | [`span_isLiftGenerator_mem_invtSubmodule`](27-span_isLiftGenerator_mem_invtSubmodule.md) | lemma | 931–947 | — | — | ⬜ | *not described yet* |
| 28 | [`typeProjection_sub_starProjection_mem_of_isOrthogonalToFalseLifts`](28-typeProjection_sub_starProjection_mem_of_isOrthogonalToFalse.md) | lemma | 950–982 | — | — | ⬜ | *not described yet* |
| 29 | [`mem_integralForms_ofIso_iff`](29-mem_integralForms_ofIso_iff.md) | lemma | 985–999 | — | — | ⬜ | *not described yet* |
| 30 | [`IsLiftGenerator.exists_isMainSummandLike_hasTwistedLattice`](30-IsLiftGenerator.exists_isMainSummandLike_hasTwistedLattice.md) | lemma | 1002–1026 | — | — | ⬜ | *not described yet* |
| 31 | [`diagOp_toSmoothForm_typeProjection`](31-diagOp_toSmoothForm_typeProjection.md) | lemma | 1029–1041 | — | — | ⬜ | *not described yet* |
| 32 | [`diagOp_typeProjection_eq_zero_of_mem_span`](32-diagOp_typeProjection_eq_zero_of_mem_span.md) | lemma | 1044–1071 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_linearMap_eq_smul_mem_integralForms`](33-exists_linearMap_eq_smul_mem_integralForms.md) | lemma | 1074–1164 | — | — | ⬜ | *not described yet* |
| 34 | [`PreservesHeckeEigenspaces`](34-PreservesHeckeEigenspaces.md) | def | 1167–1174 | — | — | ⬜ | *not described yet* |
| 35 | [`preservesHeckeEigenspaces_toLin_diagonal`](35-preservesHeckeEigenspaces_toLin_diagonal.md) | lemma | 1177–1200 | — | — | ⬜ | *not described yet* |
| 36 | [`exists_operator_ellVal_le_liftValuationBound`](36-exists_operator_ellVal_le_liftValuationBound.md) | theorem | 1203–1274 | — | — | ⬜ | *not described yet* |
| 37 | [`exp_le_norm_det_smul_of_ellVal_le`](37-exp_le_norm_det_smul_of_ellVal_le.md) | lemma | 1277–1295 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_operator_det_clearingBound`](38-exists_operator_det_clearingBound.md) | theorem | 1298–1368 | — | — | ⬜ | *not described yet* |
| 39 | [`denominatorLe_clearingBound`](39-denominatorLe_clearingBound.md) | theorem | 1371–1397 | — | — | ⬜ | *not described yet* |

**Uses files:** [AuxiliaryPrimeTie.lean](../AuxiliaryPrimeTie.lean/README.md) · [HeckeStrings.lean](../HeckeStrings.lean/README.md) · [RibetElement.lean](../RibetElement.lean/README.md) · [TrianglePrimes.lean](../TrianglePrimes.lean/README.md) · [BaseLevelOfLabel.lean](../../GaloisRepresentations/BaseLevelOfLabel.lean/README.md)

**Used by files:** [FitTwistsExist.lean](../../FitTwistsExist.lean/README.md)
<!-- /frag:index -->
