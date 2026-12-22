<!-- frag:readme file src/Lib/GaloisRep/BaseChange/PrimeDegreeTransfer.lean -->
# `src/Lib/GaloisRep/BaseChange/PrimeDegreeTransfer.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 971 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [PrimeDegreeTransfer.lean](../../../../../../src/Lib/GaloisRep/BaseChange/PrimeDegreeTransfer.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [`IsWeakBaseChange`](02-IsWeakBaseChange.md) | def | 55–69 | — | — | ⬜ | *not described yet* |
| 3 | [`IsLocalMatching`](03-IsLocalMatching.md) | def | 72–97 | — | — | ⬜ | *not described yet* |
| 4 | [`isLocalMatching_empty`](04-isLocalMatching_empty.md) | lemma | 100–123 | — | — | ⬜ | *not described yet* |
| 5 | [`exists_mem_inf_galoisGf_eq_inv_mul_of_cocyclesSplit`](05-exists_mem_inf_galoisGf_eq_inv_mul_of_cocyclesSplit.md) | lemma | 126–169 | — | — | ⬜ | *not described yet* |
| 6 | [`map_heckeSplit_comap`](06-map_heckeSplit_comap.md) | lemma | 172–198 | — | — | ⬜ | *not described yet* |
| 7 | [`heckeGenEigenspace`](07-heckeGenEigenspace.md) | def | 201–209 | — | — | ⬜ | *not described yet* |
| 8 | [`mem_heckeGenEigenspace`](08-mem_heckeGenEigenspace.md) | lemma | 212–217 | — | — | ⬜ | *not described yet* |
| 9 | [`HasNonzeroTraceAround`](09-HasNonzeroTraceAround.md) | def | 220–225 | — | — | ⬜ | *not described yet* |
| 10 | [`IsHeckeEigenvector`](10-IsHeckeEigenvector.md) | structure | 228–236 | — | — | ⬜ | *not described yet* |
| 11 | [`localFormTranslation`](11-localFormTranslation.md) | abbrev | 239–243 | — | — | ⬜ | *not described yet* |
| 12 | [`inf_supportedOn_le_inf_localLevel`](12-inf_supportedOn_le_inf_localLevel.md) | lemma | 246–272 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_isEigenform_of_hasHeckePolyAt`](13-exists_isEigenform_of_hasHeckePolyAt.md) | lemma | 275–296 | — | — | ⬜ | *not described yet* |
| 14 | [`baseChangeGf_mem_localLevel_univ`](14-baseChangeGf_mem_localLevel_univ.md) | lemma | 299–314 | — | — | ⬜ | *not described yet* |
| 15 | [`IsMatchingPairAbove.mul_mul`](15-IsMatchingPairAbove.mul_mul.md) | lemma | 317–346 | — | — | ⬜ | *not described yet* |
| 16 | [`IsMatched.isStepUnramifiedAt`](16-IsMatched.isStepUnramifiedAt.md) | lemma | 349–362 | — | — | ⬜ | *not described yet* |
| 17 | [`FinPlace.induction_on_comap`](17-FinPlace.induction_on_comap.md) | lemma | 365–381 | — | — | ⬜ | *not described yet* |
| 18 | [`trace_restrict_heckeFamily_ne_zero_of_hasNonzeroTraceAround`](18-trace_restrict_heckeFamily_ne_zero_of_hasNonzeroTraceAround.md) | lemma | 384–425 | — | — | ⬜ | *not described yet* |
| 19 | [`mem_levelSpace_formTranslation_iff`](19-mem_levelSpace_formTranslation_iff.md) | lemma | 428–434 | — | — | ⬜ | *not described yet* |
| 20 | [`isWeakBaseChange_of_forall_heckeSplit_eq_smul`](20-isWeakBaseChange_of_forall_heckeSplit_eq_smul.md) | lemma | 437–467 | — | — | ⬜ | *not described yet* |
| 21 | [`IsBaseChangeLevel.eq_localIntGL_of_mem_sphericalAt`](21-IsBaseChangeLevel.eq_localIntGL_of_mem_sphericalAt.md) | lemma | 470–480 | — | — | ⬜ | *not described yet* |
| 22 | [`IsTransferLevel`](22-IsTransferLevel.md) | structure | 483–536 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_isTransferLevel`](23-exists_isTransferLevel.md) | lemma | 539–622 | — | — | ⬜ | *not described yet* |
| 24 | [Short theorems: `IsTransferLevel.isSplit_of_below_mem`, `IsTransferLevel.maxCompactAt_le_of_below_mem`, `IsTransferLevel.supportedOn_le_comap`, `IsTransferLevel.supportedOn_le_of_below_mem`](24-IsTransferLevel.isSplit_of_below_mem-and-3-more.md) | theorems | 625–657 | — | — | ⬜ | *not described yet* |
| 25 | [`IsTransferLevel.exists_isCommutingHeckeFamily_comap`](25-IsTransferLevel.exists_isCommutingHeckeFamily_comap.md) | lemma | 660–692 | — | — | ⬜ | *not described yet* |
| 26 | [`apply_eq_of_twist_heckeSplit`](26-apply_eq_of_twist_heckeSplit.md) | lemma | 695–735 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_eigenvector_of_isTransferLevel`](27-exists_eigenvector_of_isTransferLevel.md) | lemma | 738–901 | — | — | ⬜ | *not described yet* |
| 28 | [`exists_isWeakBaseChange_of_matching`](28-exists_isWeakBaseChange_of_matching.md) | lemma | 904–971 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/BaseChange/CongruenceLevelMatching.lean`](../CongruenceLevelMatching.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/StepMatchingPairs.lean`](../StepMatchingPairs.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/TwistedTraceIdentity.lean`](../TwistedTraceIdentity.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/BaseChange/IwahoriEigenforms.lean`](../IwahoriEigenforms.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/ShintaniLift.lean`](../ShintaniLift.lean/README.md) · [`src/Lib/GaloisRep/Main/OddRank.lean`](../../Main/OddRank.lean/README.md)
<!-- /frag:index -->
