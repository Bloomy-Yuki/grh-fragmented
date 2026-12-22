<!-- frag:readme file src/Lib/General/Groups/ProfiniteCharacters.lean -->
# `src/Lib/General/Groups/ProfiniteCharacters.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 458 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [ProfiniteCharacters.lean](../../../../../../src/Lib/General/Groups/ProfiniteCharacters.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–52 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `Continuous.of_isOpen_ker`, `isAddTorsion`, `addOrderOf_mk_inv`, `mk_surjective`, `mk_eq_zero_iff`](02-Continuous.of_isOpen_ker-and-4-more.md) | theorems | 55–82 | — | — | ⬜ | *not described yet* |
| 3 | [`expUnit`](03-expUnit.md) | def | 85–91 | — | — | ⬜ | *not described yet* |
| 4 | [`coe_expUnit_ofAdd_mk`](04-coe_expUnit_ofAdd_mk.md) | lemma | 94–100 | — | — | ⬜ | *not described yet* |
| 5 | [`expUnit_eq_one_iff`](05-expUnit_eq_one_iff.md) | lemma | 103–110 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `exists_extend`, `eq_zero_of_forall_hom_eq_zero`](06-exists_extend-and-1-more.md) | theorems | 113–126 | — | — | ⬜ | *not described yet* |
| 7 | [`ofZMod`](07-ofZMod.md) | def | 129–134 | — | — | ⬜ | *not described yet* |
| 8 | [`ofZMod_apply`](08-ofZMod_apply.md) | lemma | 137–143 | — | — | ⬜ | *not described yet* |
| 9 | [`ofZMod_injective`](09-ofZMod_injective.md) | lemma | 146–152 | — | — | ⬜ | *not described yet* |
| 10 | [`exists_ofZMod`](10-exists_ofZMod.md) | lemma | 155–159 | — | — | ⬜ | *not described yet* |
| 11 | [`bijective_ofZMod_comp`](11-bijective_ofZMod_comp.md) | lemma | 162–176 | — | — | ⬜ | *not described yet* |
| 12 | [`card_hom_QZ`](12-card_hom_QZ.md) | lemma | 179–203 | — | — | ⬜ | *not described yet* |
| 13 | [`instance : Finite (A →+ QZ)`](13-instance-Finite-A-QZ.md) | instance | 206–210 | — | — | ⬜ | *not described yet* |
| 14 | [`ofZModCocycle`](14-ofZModCocycle.md) | abbrev | 213–230 | — | — | ⬜ | *not described yet* |
| 15 | [`continuous_val`](15-continuous_val.md) | lemma | 233–235 | — | — | ⬜ | *not described yet* |
| 16 | [`instance (χ : QZChar G) : Fact (toHom χ).ker.IsOpen`](16-instance-QZChar-G-Fact-toHom-.ker.IsOpen.md) | instance | 238–239 | — | — | ⬜ | *not described yet* |
| 17 | [Short theorems: `abelianLift_mk`, `continuous_abelianLift`, `isOpen_ker`](17-abelianLift_mk-and-2-more.md) | theorems | 242–254 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_apply_ne_zero_of_notMem_ker`](18-exists_apply_ne_zero_of_notMem_ker.md) | lemma | 257–285 | — | — | ⬜ | *not described yet* |
| 19 | [`isOfFinAddOrder_of_compactSpace`](19-isOfFinAddOrder_of_compactSpace.md) | lemma | 288–300 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_eval_eq_on_finset`](20-exists_eval_eq_on_finset.md) | lemma | 303–330 | — | — | ⬜ | *not described yet* |
| 21 | [`exists_eval_eq`](21-exists_eval_eq.md) | lemma | 333–340 | — | — | ⬜ | *not described yet* |
| 22 | [`instance : NonarchimedeanGroup G`](22-instance-NonarchimedeanGroup-G.md) | instance | 343–350 | — | — | ⬜ | *not described yet* |
| 23 | [`mem_of_forall_abelianLift`](23-mem_of_forall_abelianLift.md) | lemma | 353–378 | — | — | ⬜ | *not described yet* |
| 24 | [`abelianization_ext`](24-abelianization_ext.md) | lemma | 381–390 | — | — | ⬜ | *not described yet* |
| 25 | [`exists_hom_abelianLift_eq`](25-exists_hom_abelianLift_eq.md) | lemma | 393–408 | — | — | ⬜ | *not described yet* |
| 26 | [`continuous_iff_forall_isOpen_ker_comp`](26-continuous_iff_forall_isOpen_ker_comp.md) | lemma | 411–430 | — | — | ⬜ | *not described yet* |
| 27 | [`New.exists_monoidHom_extend`](27-New.exists_monoidHom_extend.md) | lemma | 433–458 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/GaloisCohomology/ContinuousCocycles.lean`](../../../ClassField/GaloisCohomology/ContinuousCocycles.lean/README.md) · [`src/Lib/General/Topology.lean`](../../Topology.lean/README.md)

**Used by files:** [`src/Lib/ClassField/GaloisCohomology/ShapiroCorestriction.lean`](../../../ClassField/GaloisCohomology/ShapiroCorestriction.lean/README.md) · [`src/Lib/ClassField/Places/Ideles.lean`](../../../ClassField/Places/Ideles.lean/README.md) · [`src/Lib/ClassField/Places/LocalFields.lean`](../../../ClassField/Places/LocalFields.lean/README.md)
<!-- /frag:index -->
