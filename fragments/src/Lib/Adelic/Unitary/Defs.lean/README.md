<!-- frag:readme file src/Lib/Adelic/Unitary/Defs.lean -->
# `src/Lib/Adelic/Unitary/Defs.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 674 · **Fragments:** 37 · **Reviewed:** 0/37 · **Source:** [Defs.lean](../../../../../../src/Lib/Adelic/Unitary/Defs.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–53 | — | — | ⬜ | *not described yet* |
| 2 | [`matrix_ext_evalAt`](02-matrix_ext_evalAt.md) | lemma | 56–63 | — | — | ⬜ | *not described yet* |
| 3 | [`evalInf`](03-evalInf.md) | def | 66–69 | — | — | ⬜ | *not described yet* |
| 4 | [`matrix_ext_𝔸`](04-matrix_ext_A.md) | lemma | 72–79 | — | — | ⬜ | *not described yet* |
| 5 | [`singleGL`](05-singleGL.md) | def | 82–88 | — | — | ⬜ | *not described yet* |
| 6 | [`evalAt_singleGL`](06-evalAt_singleGL.md) | lemma | 91–98 | — | — | ⬜ | *not described yet* |
| 7 | [`evalAt_singleGL_of_ne`](07-evalAt_singleGL_of_ne.md) | lemma | 101–109 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `GL_ext_evalAt`, `units_matrix_eq_intGL`, `isOpen_intGL`, `isCompact_intGL`, `isOpen_congruenceGL`](08-GL_ext_evalAt-and-4-more.md) | theorems | 112–151 | — | — | ⬜ | *not described yet* |
| 9 | [`eventually_congruenceGL_subset`](09-eventually_congruenceGL_subset.md) | lemma | 154–176 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `localIntGL`, `basicDoubleCoset`, `Gf`, `instance : ContinuousSMul (Gf E n) (n → 𝔸f E)`](10-localIntGL-and-3-more.md) | definitions | 179–208 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `Gf.coe_mul`, `Gf.coe_mul_U`, `Gf.coe_inv`, `Gf.coe_one`, `Gf.subtype_eq_val`, `Gf.codRestrict_eq_mk`, `Gf.val_ext`](11-Gf.coe_mul-and-6-more.md) | theorems | 211–251 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `stdLevel`, `GInf`, `G`, `instance : Coe (Gf E n) (G E s)`, `stdForm`, `HasLevel`, `heckeGL`](12-stdLevel-and-6-more.md) | definitions | 254–298 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `evalAt_star_eq_conjLoc`, `evalAt_star_GL`](13-evalAt_star_eq_conjLoc-and-1-more.md) | theorems | 301–318 | — | — | ⬜ | *not described yet* |
| 14 | [`evalAt_star_singleGL`](14-evalAt_star_singleGL.md) | lemma | 321–330 | — | — | ⬜ | *not described yet* |
| 15 | [`Gf.atPlace`](15-Gf.atPlace.md) | def | 333–335 | — | — | ⬜ | *not described yet* |
| 16 | [`singleGL_mul_star_singleGL_inv_mem_U`](16-singleGL_mul_star_singleGL_inv_mem_U.md) | lemma | 338–353 | — | — | ⬜ | *not described yet* |
| 17 | [`ofSplitPlace`](17-ofSplitPlace.md) | def | 356–362 | — | — | ⬜ | *not described yet* |
| 18 | [`atPlace_ofSplitPlace`](18-atPlace_ofSplitPlace.md) | lemma | 365–371 | — | — | ⬜ | *not described yet* |
| 19 | [Short definitions: `stdLevel.map`, `Gf.supportedOn`, `localLevel`, `Gf.trivialOn`, `stdLevel.reduceAt`](19-stdLevel.map-and-4-more.md) | definitions | 374–417 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `mem_localLevel`, `mem_stdLevel`, `isOpen_stdLevel`, `isCompact_stdLevel`](20-mem_localLevel-and-3-more.md) | theorems | 420–440 | — | — | ⬜ | *not described yet* |
| 21 | [Short definitions: `IsLevel`, `instance : IsLevel (stdLevel E n)`, `stdLevelIndex`](21-IsLevel-and-2-more.md) | definitions | 443–457 | — | — | ⬜ | *not described yet* |
| 22 | [`mkAdelicGL`](22-mkAdelicGL.md) | def | 460–470 | — | — | ⬜ | *not described yet* |
| 23 | [`G.toUnitary`](23-G.toUnitary.md) | def | 473–489 | — | — | ⬜ | *not described yet* |
| 24 | [`G.adeleMatrix`](24-G.adeleMatrix.md) | def | 492–494 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `G.adeleMatrix_fst`, `G.adeleMatrix_snd`, `G.adeleMatrix_one`, `G.adeleMatrix_mul`](25-G.adeleMatrix_fst-and-3-more.md) | theorems | 497–517 | — | — | ⬜ | *not described yet* |
| 26 | [`G.continuous_adeleMatrix`](26-G.continuous_adeleMatrix.md) | lemma | 520–526 | — | — | ⬜ | *not described yet* |
| 27 | [`instance : PolishSpace (GL n (𝔸f E))`](27-instance-PolishSpace-GL-n-Af-E.md) | instance | 529–529 | — | — | ⬜ | *not described yet* |
| 28 | [`IsLevel.isCompact`](28-IsLevel.isCompact.md) | lemma | 532–537 | — | — | ⬜ | *not described yet* |
| 29 | [Short definitions: `instance [h : IsLevel K] : CompactSpace K`, `instance : MeasureSpace (Gf E n)`, `instance : (volume (α`](29-instance-h-IsLevel-K-CompactSpace-K-and-2-more.md) | definitions | 540–548 | — | — | ⬜ | *not described yet* |
| 30 | [`volume_stdLevel`](30-volume_stdLevel.md) | lemma | 551–557 | — | — | ⬜ | *not described yet* |
| 31 | [`Space`](31-Space.md) | structure | 560–575 | — | — | ⬜ | *not described yet* |
| 32 | [Short definitions: `toRatCoords`, `ratEmbed`, `embFin`, `Γ`, `Γf`, `vecAtPoint`](32-toRatCoords-and-5-more.md) | definitions | 578–608 | — | — | ⬜ | *not described yet* |
| 33 | [`vecAtPoint_apply`](33-vecAtPoint_apply.md) | lemma | 611–611 | — | — | ⬜ | *not described yet* |
| 34 | [`baseLattice`](34-baseLattice.md) | def | 614–622 | — | — | ⬜ | *not described yet* |
| 35 | [Short definitions: `stdSpace`, `mass`, `stdEmbFin`](35-stdSpace-and-2-more.md) | definitions | 625–645 | — | — | ⬜ | *not described yet* |
| 36 | [`stdRatPoints`](36-stdRatPoints.md) | abbrev | 648–656 | — | — | ⬜ | *not described yet* |
| 37 | [`exists_isUnit_sub_star`](37-exists_isUnit_sub_star.md) | lemma | 659–674 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Adelic/Adeles/AdditiveCharacter.lean`](../../Adeles/AdditiveCharacter.lean/README.md) · [`src/Lib/Adelic/Hecke/Basic.lean`](../../Hecke/Basic.lean/README.md) · [`src/Lib/General/Topology.lean`](../../../General/Topology.lean/README.md)

**Used by files:** [`src/Lib/Adelic/Adeles/StrongApproximation.lean`](../../Adeles/StrongApproximation.lean/README.md) · [`src/Lib/Cohomology/Hodge/FixedPointFormula.lean`](../../../Cohomology/Hodge/FixedPointFormula.lean/README.md) · [`src/Lib/Cohomology/TorsionTheories.lean`](../../../Cohomology/TorsionTheories.lean/README.md) · [`src/Lib/GLn/SchurModule/WeylKernel.lean`](../../../GLn/SchurModule/WeylKernel.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/Defs.lean`](../../../GaloisRep/BaseChange/Defs.lean/README.md) · [`src/Lib/General/Groups/CharacterTheory.lean`](../../../General/Groups/CharacterTheory.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Pairings.lean`](../../../Shimura/AbelianScheme/Pairings.lean/README.md) · [`src/New/Spanning/SecondMoment/PositiveType.lean`](../../../../New/Spanning/SecondMoment/PositiveType.lean/README.md)
<!-- /frag:index -->
