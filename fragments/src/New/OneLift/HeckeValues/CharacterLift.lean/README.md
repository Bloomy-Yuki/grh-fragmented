<!-- frag:readme file src/New/OneLift/HeckeValues/CharacterLift.lean -->
# `src/New/OneLift/HeckeValues/CharacterLift.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 868 · **Fragments:** 32 · **Reviewed:** 0/32 · **Source:** [CharacterLift.lean](../../../../../../src/New/OneLift/HeckeValues/CharacterLift.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–74 | — | — | ⬜ | *not described yet* |
| 2 | [`LevelPlaces.LevelForm.inner_eq_petersson`](02-LevelPlaces.LevelForm.inner_eq_petersson.md) | lemma | 77–104 | — | — | ⬜ | *not described yet* |
| 3 | [`nonempty_unit_embedding`](03-nonempty_unit_embedding.md) | lemma | 107–111 | — | — | ⬜ | *not described yet* |
| 4 | [`arbitraryIndexEmbedding`](04-arbitraryIndexEmbedding.md) | def | 114–116 | — | — | ⬜ | *not described yet* |
| 5 | [`LValueData`](05-LValueData.md) | structure | 119–139 | — | — | ⬜ | *not described yet* |
| 6 | [`descentPair`](06-descentPair.md) | abbrev | 142–156 | — | — | ⬜ | *not described yet* |
| 7 | [`descentPair_colsPlus_apply`](07-descentPair_colsPlus_apply.md) | lemma | 159–168 | — | — | ⬜ | *not described yet* |
| 8 | [`kernelValue`](08-kernelValue.md) | def | 171–176 | — | — | ⬜ | *not described yet* |
| 9 | [`isLiftWeight`](09-isLiftWeight.md) | lemma | 179–188 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `charW_hasWeight`, `charV_hasWeight`, `liftKernel`](10-charW_hasWeight-and-2-more.md) | definitions | 191–214 | — | — | ⬜ | *not described yet* |
| 11 | [`conjWeylRep_eq_one`](11-conjWeylRep_eq_one.md) | lemma | 217–226 | — | — | ⬜ | *not described yet* |
| 12 | [`kernelForm`](12-kernelForm.md) | def | 229–255 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `chosenLevel`, `trivialLift`](13-chosenLevel-and-1-more.md) | definitions | 258–268 | — | — | ⬜ | *not described yet* |
| 14 | [`kernelForm_invariant`](14-kernelForm_invariant.md) | lemma | 271–293 | — | — | ⬜ | *not described yet* |
| 15 | [`trivialLift_eq_stdClassSum_translate`](15-trivialLift_eq_stdClassSum_translate.md) | lemma | 296–321 | — | — | ⬜ | *not described yet* |
| 16 | [`toPoly_eq_rename_fockPoly`](16-toPoly_eq_rename_fockPoly.md) | lemma | 324–349 | — | — | ⬜ | *not described yet* |
| 17 | [`fockPoly_eq_schurCoeffPoly`](17-fockPoly_eq_schurCoeffPoly.md) | lemma | 352–382 | — | — | ⬜ | *not described yet* |
| 18 | [`theta_pairThetaKernel_omega_fockDatum`](18-theta_pairThetaKernel_omega_fockDatum.md) | lemma | 385–414 | — | — | ⬜ | *not described yet* |
| 19 | [`kernelForm_of_rowLength_eq_zero`](19-kernelForm_of_rowLength_eq_zero.md) | lemma | 417–451 | — | — | ⬜ | *not described yet* |
| 20 | [`kernelForm_eq_vectorKernelForm`](20-kernelForm_eq_vectorKernelForm.md) | lemma | 454–462 | — | — | ⬜ | *not described yet* |
| 21 | [`normalizedDescent_eq_inner_kernelForm`](21-normalizedDescent_eq_inner_kernelForm.md) | lemma | 465–470 | — | — | ⬜ | *not described yet* |
| 22 | [`inner_trivialLift`](22-inner_trivialLift.md) | lemma | 473–482 | — | — | ⬜ | *not described yet* |
| 23 | [`hookNumber_eq_prod_factorial`](23-hookNumber_eq_prod_factorial.md) | lemma | 485–498 | — | — | ⬜ | *not described yet* |
| 24 | [`schurJet_jetSeries_eq_kernelForm`](24-schurJet_jetSeries_eq_kernelForm.md) | lemma | 501–523 | — | — | ⬜ | *not described yet* |
| 25 | [`LValueData.isHCParam_zero`](25-LValueData.isHCParam_zero.md) | lemma | 526–539 | — | — | ⬜ | *not described yet* |
| 26 | [`LValueData.fitsParams_descentPair`](26-LValueData.fitsParams_descentPair.md) | lemma | 542–566 | — | — | ⬜ | *not described yet* |
| 27 | [`DescentPair.heckePolyOnForms_liftHeckeRoot_eq_zero`](27-DescentPair.heckePolyOnForms_liftHeckeRoot_eq_zero.md) | lemma | 569–592 | — | — | ⬜ | *not described yet* |
| 28 | [`schurJet_rename_perm`](28-schurJet_rename_perm.md) | lemma | 595–626 | — | — | ⬜ | *not described yet* |
| 29 | [`onHom_mul_scalarFin_inv`](29-onHom_mul_scalarFin_inv.md) | lemma | 629–637 | — | — | ⬜ | *not described yet* |
| 30 | [`stdLineHom`](30-stdLineHom.md) | abbrev | 640–643 | — | — | ⬜ | *not described yet* |
| 31 | [`LValueData.map_pairWeilFinite_blockDatum`](31-LValueData.map_pairWeilFinite_blockDatum.md) | lemma | 646–758 | — | — | ⬜ | *not described yet* |
| 32 | [`LValueData.map_trivialLift`](32-LValueData.map_trivialLift.md) | lemma | 761–868 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/CompactLift/DefiniteThetaLift.lean`](../../../../Lib/Weil/CompactLift/DefiniteThetaLift.lean/README.md) · [`src/New/Determinant/Norms/VectorKernel.lean`](../../../Determinant/Norms/VectorKernel.lean/README.md) · [`src/New/UpperBound/Kernels/JetConjugatesAndBounds.lean`](../../../UpperBound/Kernels/JetConjugatesAndBounds.lean/README.md)

**Used by files:** [`src/New/Determinant/Norms/AdjointThetaLift.lean`](../../../Determinant/Norms/AdjointThetaLift.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ExchangeData.lean`](../../ComparisonOperator/ExchangeData.lean/README.md)
<!-- /frag:index -->
