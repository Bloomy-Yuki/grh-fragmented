<!-- frag:readme file src/Lib/SiegelWeil/Tower/ConstantTerm.lean -->
# `src/Lib/SiegelWeil/Tower/ConstantTerm.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 788 · **Fragments:** 38 · **Reviewed:** 0/38 · **Source:** [ConstantTerm.lean](../../../../../../src/Lib/SiegelWeil/Tower/ConstantTerm.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [`radicalMeasure`](02-radicalMeasure.md) | abbrev | 65–69 | — | — | ⬜ | *not described yet* |
| 3 | [`constTermAt`](03-constTermAt.md) | def | 72–80 | — | — | ⬜ | *not described yet* |
| 4 | [`thetaTerm_lineRadical`](04-thetaTerm_lineRadical.md) | lemma | 83–97 | — | — | ⬜ | *not described yet* |
| 5 | [`constTermAt_eq_integral`](05-constTermAt_eq_integral.md) | lemma | 100–116 | — | — | ⬜ | *not described yet* |
| 6 | [`hasSum_constTermAt`](06-hasSum_constTermAt.md) | lemma | 119–144 | — | — | ⬜ | *not described yet* |
| 7 | [`constTermAt_zero`](07-constTermAt_zero.md) | lemma | 147–151 | — | — | ⬜ | *not described yet* |
| 8 | [`constTermAt_smul_k`](08-constTermAt_smul_k.md) | lemma | 154–190 | — | — | ⬜ | *not described yet* |
| 9 | [`integral_thetaIntegral_lineRadical`](09-integral_thetaIntegral_lineRadical.md) | lemma | 193–221 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `RadicalCoord`, `hermitianPart`, `radicalPoint`](10-RadicalCoord-and-2-more.md) | definitions | 224–235 | — | — | ⬜ | *not described yet* |
| 11 | [`coe_hermitianPart`](11-coe_hermitianPart.md) | lemma | 238–241 | — | — | ⬜ | *not described yet* |
| 12 | [`radicalPoint_hermitianPart`](12-radicalPoint_hermitianPart.md) | lemma | 244–255 | — | — | ⬜ | *not described yet* |
| 13 | [`isClosedEmbedding_radicalPoint`](13-isClosedEmbedding_radicalPoint.md) | lemma | 258–281 | — | — | ⬜ | *not described yet* |
| 14 | [`radicalPoint_mul`](14-radicalPoint_mul.md) | lemma | 284–295 | — | — | ⬜ | *not described yet* |
| 15 | [`radicalSubgroup`](15-radicalSubgroup.md) | def | 298–304 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `mem_radicalSubgroup_iff`, `radicalElement_mem_radicalSubgroup`, `isClosed_radicalSubgroup`](16-mem_radicalSubgroup_iff-and-2-more.md) | theorems | 307–322 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `radicalHomeomorph`, `radicalHaar`](17-radicalHomeomorph-and-1-more.md) | definitions | 325–332 | — | — | ⬜ | *not described yet* |
| 18 | [`isHaarMeasure_radicalHaar`](18-isHaarMeasure_radicalHaar.md) | instance | 335–350 | — | — | ⬜ | *not described yet* |
| 19 | [`lintegral_radicalHaar`](19-lintegral_radicalHaar.md) | lemma | 353–357 | — | — | ⬜ | *not described yet* |
| 20 | [`lintegral_radicalHaar_conj_lineLevi`](20-lintegral_radicalHaar_conj_lineLevi.md) | lemma | 360–394 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_one_of_levi_mem_radical`](21-eq_one_of_levi_mem_radical.md) | lemma | 397–418 | — | — | ⬜ | *not described yet* |
| 22 | [`lintegral_levi_unfold`](22-lintegral_levi_unfold.md) | lemma | 421–444 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `splittingLine`, `lineStabilizer`](23-splittingLine-and-1-more.md) | definitions | 447–454 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_lineStabilizer_iff`](24-mem_lineStabilizer_iff.md) | lemma | 457–479 | — | — | ⬜ | *not described yet* |
| 25 | [`instance : DiscreteTopology (lineStabilizer X)`](25-instance-DiscreteTopology-lineStabilizer-X.md) | instance | 482–485 | — | — | ⬜ | *not described yet* |
| 26 | [`continuous_lineLevi`](26-continuous_lineLevi.md) | lemma | 488–502 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_eq_radicalElement_mul_lineLevi_mul`](27-exists_eq_radicalElement_mul_lineLevi_mul.md) | lemma | 505–514 | — | — | ⬜ | *not described yet* |
| 28 | [`lineLevi_mem_lineStabilizer`](28-lineLevi_mem_lineStabilizer.md) | lemma | 517–529 | — | — | ⬜ | *not described yet* |
| 29 | [`exists_radicalElement_eq_mul_lineLevi`](29-exists_radicalElement_eq_mul_lineLevi.md) | lemma | 532–551 | — | — | ⬜ | *not described yet* |
| 30 | [`isCocompact_lineStabilizer_subgroupOf`](30-isCocompact_lineStabilizer_subgroupOf.md) | lemma | 554–565 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_integral_lineStabilizer`](31-exists_integral_lineStabilizer.md) | lemma | 568–611 | — | — | ⬜ | *not described yet* |
| 32 | [`lineSum`](32-lineSum.md) | def | 614–622 | — | — | ⬜ | *not described yet* |
| 33 | [`lineSum_splittingLine`](33-lineSum_splittingLine.md) | lemma | 625–643 | — | — | ⬜ | *not described yet* |
| 34 | [`lineSum_smul`](34-lineSum_smul.md) | lemma | 646–665 | — | — | ⬜ | *not described yet* |
| 35 | [`measurable_lineSum`](35-measurable_lineSum.md) | lemma | 668–673 | — | — | ⬜ | *not described yet* |
| 36 | [`lineTerm_pairWeil_radicalElement`](36-lineTerm_pairWeil_radicalElement.md) | lemma | 676–704 | — | — | ⬜ | *not described yet* |
| 37 | [`splittingLine_mem_orbit`](37-splittingLine_mem_orbit.md) | lemma | 707–727 | — | — | ⬜ | *not described yet* |
| 38 | [`exists_unfold_constant_term`](38-exists_unfold_constant_term.md) | lemma | 730–788 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/SiegelWeil/SingularForms/UnimodularCoefficients.lean`](../../SingularForms/UnimodularCoefficients.lean/README.md) · [`src/Lib/SiegelWeil/Tower/LineTerms.lean`](../LineTerms.lean/README.md) · [`src/Lib/SiegelWeil/Tower/PrincipalIdeles.lean`](../PrincipalIdeles.lean/README.md) · [`src/Lib/Weil/DualPair/ThetaIntegrals.lean`](../../../Weil/DualPair/ThetaIntegrals.lean/README.md)

**Used by files:** [`src/Lib/SiegelWeil/Tower/LargeSideConstantTerm.lean`](../LargeSideConstantTerm.lean/README.md)
<!-- /frag:index -->
