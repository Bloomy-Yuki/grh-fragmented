<!-- frag:readme file src/New/Spanning/Multiplicities/HeckeEigensystems.lean -->
# `src/New/Spanning/Multiplicities/HeckeEigensystems.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 540 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [HeckeEigensystems.lean](../../../../../../src/New/Spanning/Multiplicities/HeckeEigensystems.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`mem_levelSpace_iff_forall_apply_eq`](02-mem_levelSpace_iff_forall_apply_eq.md) | lemma | 50–53 | — | — | ⬜ | *not described yet* |
| 3 | [`commute_asAlgebraHom_mapDomain_trivialOn`](03-commute_asAlgebraHom_mapDomain_trivialOn.md) | lemma | 56–67 | — | — | ⬜ | *not described yet* |
| 4 | [`mapDomain_mem_universalLevelAlgebra`](04-mapDomain_mem_universalLevelAlgebra.md) | lemma | 70–100 | — | — | ⬜ | *not described yet* |
| 5 | [`IsSplitOffLevel`](05-IsSplitOffLevel.md) | structure | 103–116 | — | — | ⬜ | *not described yet* |
| 6 | [`IsSplitOffLevel.star`](06-IsSplitOffLevel.star.md) | lemma | 119–125 | — | — | ⬜ | *not described yet* |
| 7 | [`offLevelGroup`](07-offLevelGroup.md) | abbrev | 128–131 | — | — | ⬜ | *not described yet* |
| 8 | [`IsSplitOffLevel.ofSplitPlace_mem`](08-IsSplitOffLevel.ofSplitPlace_mem.md) | lemma | 134–144 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `principalForms_le_sphericalAt`, `heckeSplit_mem_principalForms`](09-principalForms_le_sphericalAt-and-1-more.md) | theorems | 147–160 | — | — | ⬜ | *not described yet* |
| 10 | [`principalHeckeSplit`](10-principalHeckeSplit.md) | def | 163–168 | — | — | ⬜ | *not described yet* |
| 11 | [`coe_principalHeckeSplit_apply`](11-coe_principalHeckeSplit_apply.md) | lemma | 171–174 | — | — | ⬜ | *not described yet* |
| 12 | [`sphericalAlgebra`](12-sphericalAlgebra.md) | def | 177–181 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `mem_sphericalAlgebra`, `mem_sphericalAlgebra_of_mem_universalLevelAlgebra`](13-mem_sphericalAlgebra-and-1-more.md) | theorems | 184–196 | — | — | ⬜ | *not described yet* |
| 14 | [`heckeAlgebra`](14-heckeAlgebra.md) | def | 199–216 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_heckeAlgebra`](15-mem_heckeAlgebra.md) | lemma | 219–229 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_heckeAlgebra_eq_asAlgebraHom`](16-exists_heckeAlgebra_eq_asAlgebraHom.md) | lemma | 232–250 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_asAlgebraHom_eq_heckeSplit`](17-exists_asAlgebraHom_eq_heckeSplit.md) | lemma | 253–269 | — | — | ⬜ | *not described yet* |
| 18 | [`principalHeckeSplit_mem_heckeAlgebra`](18-principalHeckeSplit_mem_heckeAlgebra.md) | lemma | 272–293 | — | — | ⬜ | *not described yet* |
| 19 | [`heckeOperator`](19-heckeOperator.md) | def | 296–302 | — | — | ⬜ | *not described yet* |
| 20 | [`coe_heckeOperator_apply`](20-coe_heckeOperator_apply.md) | lemma | 305–310 | — | — | ⬜ | *not described yet* |
| 21 | [`eigenPart`](21-eigenPart.md) | def | 313–316 | — | — | ⬜ | *not described yet* |
| 22 | [Short theorems: `mem_eigenPart`, `hasHeckePolynomial_of_mem_eigenPart`, `smul_mul_heckeOperator_sub_smul_apply`](22-mem_eigenPart-and-2-more.md) | theorems | 319–343 | — | — | ⬜ | *not described yet* |
| 23 | [`exists_hecke_proj_eigenPart`](23-exists_hecke_proj_eigenPart.md) | lemma | 346–369 | — | — | ⬜ | *not described yet* |
| 24 | [`coe_principalRep_apply`](24-coe_principalRep_apply.md) | lemma | 372–375 | — | — | ⬜ | *not described yet* |
| 25 | [`liftGroupAlgebra`](25-liftGroupAlgebra.md) | def | 378–381 | — | — | ⬜ | *not described yet* |
| 26 | [`liftGroupAlgebra_add`](26-liftGroupAlgebra_add.md) | lemma | 384–385 | — | — | ⬜ | *not described yet* |
| 27 | [`coe_principalRep_asAlgebraHom_apply`](27-coe_principalRep_asAlgebraHom_apply.md) | lemma | 388–396 | — | — | ⬜ | *not described yet* |
| 28 | [`liftResidue_apply_mem_levelSpace`](28-liftResidue_apply_mem_levelSpace.md) | lemma | 399–410 | — | — | ⬜ | *not described yet* |
| 29 | [`liftGroupAlgebra_mem_universalLevelAlgebra`](29-liftGroupAlgebra_mem_universalLevelAlgebra.md) | lemma | 413–422 | — | — | ⬜ | *not described yet* |
| 30 | [`commute_heckeAlgebra_principalRep`](30-commute_heckeAlgebra_principalRep.md) | lemma | 425–446 | — | — | ⬜ | *not described yet* |
| 31 | [`heckeOnGood`](31-heckeOnGood.md) | def | 449–458 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `coe_heckeOnGood_apply`, `principalRep_mem_eigenPart`, `iSupIndep_eigenPart`, `finite_setOf_inf_eigenPart_ne_bot`](32-coe_heckeOnGood_apply-and-3-more.md) | theorems | 461–487 | — | — | ⬜ | *not described yet* |
| 33 | [`exists_mem_eigenPart_of_heckeSplit_eq_smul`](33-exists_mem_eigenPart_of_heckeSplit_eq_smul.md) | lemma | 490–505 | — | — | ⬜ | *not described yet* |
| 34 | [`iSup_eigenPart_eq_top`](34-iSup_eigenPart_eq_top.md) | lemma | 508–540 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/TraceFormula/LevelAlgebra.lean`](../../../../Lib/Adelic/TraceFormula/LevelAlgebra.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../../../UpperBound/Objects/Rows.lean/README.md)

**Used by files:** [`src/New/Determinant/Norms/AdjointThetaLift.lean`](../../../Determinant/Norms/AdjointThetaLift.lean/README.md)
<!-- /frag:index -->
