<!-- frag:readme file src/Lib/GaloisRep/BaseChange/TwistedTraceIdentity.lean -->
# `src/Lib/GaloisRep/BaseChange/TwistedTraceIdentity.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1070 · **Fragments:** 24 · **Reviewed:** 0/24 · **Source:** [TwistedTraceIdentity.lean](../../../../../../src/Lib/GaloisRep/BaseChange/TwistedTraceIdentity.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`New.IsSampleTotal`](02-New.IsSampleTotal.md) | def | 50–57 | — | — | ⬜ | *not described yet* |
| 3 | [`New.IsSampleTotal.mul_eq_mul_of_bijOn`](03-New.IsSampleTotal.mul_eq_mul_of_bijOn.md) | lemma | 60–117 | — | — | ⬜ | *not described yet* |
| 4 | [`New.Space.compLeft_comp_funLeft_mem_forms`](04-New.Space.compLeft_comp_funLeft_mem_forms.md) | lemma | 120–156 | — | — | ⬜ | *not described yet* |
| 5 | [`New.Space.restrict_compLeft_comp_funLeft_mem_levelSpace`](05-New.Space.restrict_compLeft_comp_funLeft_mem_levelSpace.md) | lemma | 159–177 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Space.sum_inv_card_classAut_mul_card_eq_relIndex`](06-New.Space.sum_inv_card_classAut_mul_card_eq_relIndex.md) | lemma | 180–208 | — | — | ⬜ | *not described yet* |
| 7 | [`New.Space.range_domRestrict_levelSpace_eq_coindV_inf`](07-New.Space.range_domRestrict_levelSpace_eq_coindV_inf.md) | lemma | 211–225 | — | — | ⬜ | *not described yet* |
| 8 | [`New.Space.isSampleTotal_twisted_trace`](08-New.Space.isSampleTotal_twisted_trace.md) | lemma | 228–327 | — | — | ⬜ | *not described yet* |
| 9 | [`New.Weight.baseChange`](09-New.Weight.baseChange.md) | def | 330–348 | — | — | ⬜ | *not described yet* |
| 10 | [`New.exists_trace_mul_weightRep_eq_of_twistedNorm_eq`](10-New.exists_trace_mul_weightRep_eq_of_twistedNorm_eq.md) | lemma | 351–455 | — | — | ⬜ | *not described yet* |
| 11 | [`New.twistedNorm_inv_mul_mul_galoisGf`](11-New.twistedNorm_inv_mul_mul_galoisGf.md) | lemma | 458–491 | — | — | ⬜ | *not described yet* |
| 12 | [`New.exists_isUnit_aeval_and_isRootQuotient_le`](12-New.exists_isUnit_aeval_and_isRootQuotient_le.md) | lemma | 494–520 | — | — | ⬜ | *not described yet* |
| 13 | [`New.exists_isRootQuotient_of_isNormRoot`](13-New.exists_isRootQuotient_of_isNormRoot.md) | lemma | 523–601 | — | — | ⬜ | *not described yet* |
| 14 | [`New.IsBaseChangeMaps`](14-New.IsBaseChangeMaps.md) | structure | 604–633 | — | — | ⬜ | *not described yet* |
| 15 | [`New.IsMatchingRoots`](15-New.IsMatchingRoots.md) | structure | 636–665 | — | — | ⬜ | *not described yet* |
| 16 | [`New.smul_charpoly_eq_of_semiconjBy`](16-New.smul_charpoly_eq_of_semiconjBy.md) | lemma | 668–683 | — | — | ⬜ | *not described yet* |
| 17 | [`New.isBaseChangeMaps`](17-New.isBaseChangeMaps.md) | lemma | 686–726 | — | — | ⬜ | *not described yet* |
| 18 | [`New.IsBaseChangeMaps.twistedNorm_conj`](18-New.IsBaseChangeMaps.twistedNorm_conj.md) | lemma | 729–735 | — | — | ⬜ | *not described yet* |
| 19 | [`New.IsBaseChangeMaps.semiconjBy_twistedNorm`](19-New.IsBaseChangeMaps.semiconjBy_twistedNorm.md) | lemma | 738–749 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `New.IsMatchingRoots.commute_inv`, `New.IsMatchingRoots.semiconjBy_inv`, `New.IsMatchingRoots.commute_map`, `New.IsMatchingRoots.twistedNorm_inv`](20-New.IsMatchingRoots.commute_inv-and-3-more.md) | theorems | 752–782 | — | — | ⬜ | *not described yet* |
| 21 | [`New.IsMatchingRoots.apply_inv_mul_embFin_mul_eq`](21-New.IsMatchingRoots.apply_inv_mul_embFin_mul_eq.md) | lemma | 785–808 | — | — | ⬜ | *not described yet* |
| 22 | [`New.exists_isMatchingRoots`](22-New.exists_isMatchingRoots.md) | lemma | 811–888 | — | — | ⬜ | *not described yet* |
| 23 | [`New.IsMatchingRoots.exists_bijOn_of_ne_zero`](23-New.IsMatchingRoots.exists_bijOn_of_ne_zero.md) | lemma | 891–970 | — | — | ⬜ | *not described yet* |
| 24 | [`New.twisted_trace_identity`](24-New.twisted_trace_identity.md) | lemma | 973–1070 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/AutomorphicForms/HeckeEigenforms.lean`](../../../Adelic/AutomorphicForms/HeckeEigenforms.lean/README.md) · [`src/Lib/Adelic/Landherr.lean`](../../../Adelic/Landherr.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/GlobalRoot.lean`](../GlobalRoot.lean/README.md) · [`src/Lib/Shimura/TraceFormula/DefiniteTrace.lean`](../../../Shimura/TraceFormula/DefiniteTrace.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/BaseChange/PrimeDegreeTransfer.lean`](../PrimeDegreeTransfer.lean/README.md)
<!-- /frag:index -->
