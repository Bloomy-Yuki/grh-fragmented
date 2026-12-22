<!-- frag:readme file src/Lib/Adelic/AutomorphicForms/HeckeEigenforms.lean -->
# `src/Lib/Adelic/AutomorphicForms/HeckeEigenforms.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 548 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [HeckeEigenforms.lean](../../../../../../src/Lib/Adelic/AutomorphicForms/HeckeEigenforms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–64 | — | — | ⬜ | *not described yet* |
| 2 | [`levelSpace_smoothFormRep_apply`](02-levelSpace_smoothFormRep_apply.md) | lemma | 67–73 | — | — | ⬜ | *not described yet* |
| 3 | [`levelSpace_ext_doubleCosets`](03-levelSpace_ext_doubleCosets.md) | lemma | 76–88 | — | — | ⬜ | *not described yet* |
| 4 | [`evalClassReps`](04-evalClassReps.md) | def | 91–96 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `evalClassReps_apply`, `evalClassReps_injective`](05-evalClassReps_apply-and-1-more.md) | theorems | 99–110 | — | — | ⬜ | *not described yet* |
| 6 | [`instance : Fact ((1 : K →* ℂ) =ᶠ[nhds 1] 1)`](06-instance-Fact-1-K-C-f-nhds-1-1.md) | instance | 113–114 | — | — | ⬜ | *not described yet* |
| 7 | [`mem_smoothFunctions_of_eigen`](07-mem_smoothFunctions_of_eigen.md) | lemma | 117–134 | — | — | ⬜ | *not described yet* |
| 8 | [`transporter`](08-transporter.md) | def | 137–143 | — | — | ⬜ | *not described yet* |
| 9 | [`mem_transporter_iff_and_card`](09-mem_transporter_iff_and_card.md) | lemma | 146–154 | — | — | ⬜ | *not described yet* |
| 10 | [`mem_transporter`](10-mem_transporter.md) | lemma | 157–159 | — | — | ⬜ | *not described yet* |
| 11 | [`card_transporter`](11-card_transporter.md) | lemma | 162–170 | — | — | ⬜ | *not described yet* |
| 12 | [`deltaFun`](12-deltaFun.md) | def | 173–178 | — | — | ⬜ | *not described yet* |
| 13 | [`deltaFun_apply`](13-deltaFun_apply.md) | lemma | 181–187 | — | — | ⬜ | *not described yet* |
| 14 | [`rightRegular_deltaFun`](14-rightRegular_deltaFun.md) | lemma | 190–206 | — | — | ⬜ | *not described yet* |
| 15 | [`deltaFun_map_mul`](15-deltaFun_map_mul.md) | lemma | 209–216 | — | — | ⬜ | *not described yet* |
| 16 | [`deltaForm`](16-deltaForm.md) | def | 219–230 | — | — | ⬜ | *not described yet* |
| 17 | [`deltaForm_apply`](17-deltaForm_apply.md) | lemma | 233–240 | — | — | ⬜ | *not described yet* |
| 18 | [`sum_deltaForm_apply_rep`](18-sum_deltaForm_apply_rep.md) | lemma | 243–260 | — | — | ⬜ | *not described yet* |
| 19 | [`freeLevelEquiv`](19-freeLevelEquiv.md) | def | 263–276 | — | — | ⬜ | *not described yet* |
| 20 | [`freeLevelEquiv_apply`](20-freeLevelEquiv_apply.md) | lemma | 279–285 | — | — | ⬜ | *not described yet* |
| 21 | [`freeLevelEquiv_symm_apply`](21-freeLevelEquiv_symm_apply.md) | lemma | 288–296 | — | — | ⬜ | *not described yet* |
| 22 | [`classSum_deltaForm`](22-classSum_deltaForm.md) | lemma | 299–325 | — | — | ⬜ | *not described yet* |
| 23 | [`finite_levelSpace_smoothFormRep`](23-finite_levelSpace_smoothFormRep.md) | instance | 328–334 | — | — | ⬜ | *not described yet* |
| 24 | [`finrank_levelSpace_smoothFormRep`](24-finrank_levelSpace_smoothFormRep.md) | lemma | 337–348 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_isUnitary_formTranslation`](25-exists_isUnitary_formTranslation.md) | lemma | 351–385 | — | — | ⬜ | *not described yet* |
| 26 | [`finite_formTranslation_levelSpace`](26-finite_formTranslation_levelSpace.md) | lemma | 388–408 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_inf_trivialOn_le`](27-exists_inf_trivialOn_le.md) | lemma | 411–464 | — | — | ⬜ | *not described yet* |
| 28 | [`eventually_maxCompactAt_le`](28-eventually_maxCompactAt_le.md) | lemma | 467–478 | — | — | ⬜ | *not described yet* |
| 29 | [`hasHeckePolyAt_iff`](29-hasHeckePolyAt_iff.md) | lemma | 481–497 | — | — | ⬜ | *not described yet* |
| 30 | [`offPartComap`](30-offPartComap.md) | def | 500–508 | — | — | ⬜ | *not described yet* |
| 31 | [`le_span_isSphericalOff`](31-le_span_isSphericalOff.md) | lemma | 511–548 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GLn/SchurModule/SchurNorm.lean`](../../../GLn/SchurModule/SchurNorm.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/PAdicGauge.lean`](../PAdicGauge.lean/README.md) · [`src/Lib/Adelic/TraceFormula/CuspidalComparison.lean`](../../TraceFormula/CuspidalComparison.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/CongruenceLevelMatching.lean`](../../../GaloisRep/BaseChange/CongruenceLevelMatching.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/TwistedTraceIdentity.lean`](../../../GaloisRep/BaseChange/TwistedTraceIdentity.lean/README.md) · [`src/Lib/GaloisRep/LocalGlobal/LocalFormTypes.lean`](../../../GaloisRep/LocalGlobal/LocalFormTypes.lean/README.md)
<!-- /frag:index -->
