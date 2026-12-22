<!-- frag:readme file src/Lib/GaloisRep/Main/AllRanks.lean -->
# `src/Lib/GaloisRep/Main/AllRanks.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 847 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [AllRanks.lean](../../../../../../src/Lib/GaloisRep/Main/AllRanks.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–102 | — | — | ⬜ | *not described yet* |
| 2 | [`New.AlgHeckeChar.heckeChar`](02-New.AlgHeckeChar.heckeChar.md) | abbrev | 105–109 | — | — | ⬜ | *not described yet* |
| 3 | [`New.AutChar.exists_pair_heckeCoeff_ne`](03-New.AutChar.exists_pair_heckeCoeff_ne.md) | lemma | 112–168 | — | — | ⬜ | *not described yet* |
| 4 | [`New.GaloisRep.isGoodAt_hasJumpsAt_of_trace_eq_sub`](04-New.GaloisRep.isGoodAt_hasJumpsAt_of_trace_eq_sub.md) | lemma | 171–211 | — | — | ⬜ | *not described yet* |
| 5 | [`New.GaloisRep.PolyKillsAt.add`](05-New.GaloisRep.PolyKillsAt.add.md) | lemma | 214–219 | — | — | ⬜ | *not described yet* |
| 6 | [`New.GaloisRep.PolyKillsAt.of_mul_of_isCoprime`](06-New.GaloisRep.PolyKillsAt.of_mul_of_isCoprime.md) | lemma | 222–233 | — | — | ⬜ | *not described yet* |
| 7 | [`New.GaloisRep.Attached.tendsto_trace_sub`](07-New.GaloisRep.Attached.tendsto_trace_sub.md) | lemma | 236–277 | — | — | ⬜ | *not described yet* |
| 8 | [`New.GaloisRep.Attached.of_trace_sub`](08-New.GaloisRep.Attached.of_trace_sub.md) | lemma | 280–310 | — | — | ⬜ | *not described yet* |
| 9 | [`New.GaloisRep.Attached.exists_attached_of_mul_prod`](09-New.GaloisRep.Attached.exists_attached_of_mul_prod.md) | lemma | 313–349 | — | — | ⬜ | *not described yet* |
| 10 | [`New.GaloisRep.Attached.twistByChar_of_scaleRoots_eq`](10-New.GaloisRep.Attached.twistByChar_of_scaleRoots_eq.md) | lemma | 352–374 | — | — | ⬜ | *not described yet* |
| 11 | [`New.GaloisRep.exists_attached_mul_prod_X_sub_C`](11-New.GaloisRep.exists_attached_mul_prod_X_sub_C.md) | lemma | 377–472 | — | — | ⬜ | *not described yet* |
| 12 | [`New.GaloisRep.sphericalCompat_std`](12-New.GaloisRep.sphericalCompat_std.md) | lemma | 475–553 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `EllAdicIntegers`, `instance : Algebra EllAdicIntegers ℂ`](13-EllAdicIntegers-and-1-more.md) | definitions | 556–580 | — | — | ⬜ | *not described yet* |
| 14 | [`iota_ell_algebraMap`](14-iota_ell_algebraMap.md) | lemma | 583–587 | — | — | ⬜ | *not described yet* |
| 15 | [`endPreserving`](15-endPreserving.md) | def | 590–598 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `localGroupAlgebra`, `eigenformsAt`, `Isotypic`](16-localGroupAlgebra-and-2-more.md) | definitions | 601–629 | — | — | ⬜ | *not described yet* |
| 17 | [`Isotypic.exists_heckeEigenvalues`](17-Isotypic.exists_heckeEigenvalues.md) | lemma | 632–640 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `Isotypic.heckeEigenvalues`, `Isotypic.heckePolyAt`, `Isotypic.galRep`](18-Isotypic.heckeEigenvalues-and-2-more.md) | definitions | 643–659 | — | — | ⬜ | *not described yet* |
| 19 | [`commute_of_mem_localGroupAlgebra`](19-commute_of_mem_localGroupAlgebra.md) | lemma | 662–675 | — | — | ⬜ | *not described yet* |
| 20 | [`heckeFun_mem_localGroupAlgebra`](20-heckeFun_mem_localGroupAlgebra.md) | lemma | 678–694 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `mem_eigenformsAt_iff`, `hasHeckePolyAt_of_mem_eigenformsAt`, `Isotypic.mem_iff_eventually`](21-mem_eigenformsAt_iff-and-2-more.md) | theorems | 697–717 | — | — | ⬜ | *not described yet* |
| 22 | [`Isotypic.map_mem`](22-Isotypic.map_mem.md) | lemma | 720–737 | — | — | ⬜ | *not described yet* |
| 23 | [`Isotypic.isEigenform`](23-Isotypic.isEigenform.md) | lemma | 740–746 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_isotypic_of_isSphericalOff`](24-exists_isotypic_of_isSphericalOff.md) | lemma | 749–771 | — | — | ⬜ | *not described yet* |
| 25 | [`Isotypic.iSupIndep_val`](25-Isotypic.iSupIndep_val.md) | lemma | 774–816 | — | — | ⬜ | *not described yet* |
| 26 | [`Isotypic.attached_galRep_of_exists`](26-Isotypic.attached_galRep_of_exists.md) | lemma | 819–824 | — | — | ⬜ | *not described yet* |
| 27 | [`Isotypic.exists_attached`](27-Isotypic.exists_attached.md) | lemma | 827–836 | — | — | ⬜ | *not described yet* |
| 28 | [`Isotypic.attached_galRep`](28-Isotypic.attached_galRep.md) | lemma | 839–847 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Avatar/LocalGlobalCompatibility.lean`](../../../ClassField/Avatar/LocalGlobalCompatibility.lean/README.md) · [`src/Lib/GaloisRep/Main/ThetaLift.lean`](../ThetaLift.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/LocalGlobal/IwahoriCompatibility.lean`](../../LocalGlobal/IwahoriCompatibility.lean/README.md) · [`src/Lib/GaloisRep/TaylorWiles.lean`](../../TaylorWiles.lean/README.md)
<!-- /frag:index -->
