<!-- frag:readme file src/Lib/Shimura/AbelianScheme/Basic.lean -->
# `src/Lib/Shimura/AbelianScheme/Basic.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 562 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [Basic.lean](../../../../../../src/Lib/Shimura/AbelianScheme/Basic.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [`abbrev`](02-abbrev.md) | class | 50–55 | — | — | ⬜ | *not described yet* |
| 3 | [`ModuleObj`](03-ModuleObj.md) | class | 58–69 | — | — | ⬜ | *not described yet* |
| 4 | [`IsAbelianScheme`](04-IsAbelianScheme.md) | class | 72–79 | — | — | ⬜ | *not described yet* |
| 5 | [`IsGroupBaseChange`](05-IsGroupBaseChange.md) | structure | 82–93 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `IsAdditive`, `abbrev`, `IsLinear`](06-IsAdditive-and-2-more.md) | definitions | 96–113 | — | — | ⬜ | *not described yet* |
| 7 | [`IsLinear.smul_comp`](07-IsLinear.smul_comp.md) | lemma | 116–122 | — | — | ⬜ | *not described yet* |
| 8 | [`isAdditive_of_universal`](08-isAdditive_of_universal.md) | lemma | 125–141 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `instance (priority`, `instance [IsAdditive f] : IsAdditive (c • f)`, `pullbackAddObj`](09-instance-priority-and-2-more.md) | definitions | 144–162 | — | — | ⬜ | *not described yet* |
| 10 | [`instance : ModuleObj R ((pullback b).obj A)`](10-instance-ModuleObj-R-pullback-b-.obj-A.md) | instance | 165–173 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `instance [IsIso f] : IsIso f.left`, `instance [IsProper X.hom] [IsSeparated Y.hom] : IsProper f.1`, `instance {X Y S : Scheme} {d : ℕ} (f : X ⟶ S) (g : Y ⟶ S) […`, `specOver`, `translation`, `instance : IsIso (translation z)`, `atPoint`, `pairing`](11-instance-IsIso-f-IsIso-f.left-and-7-more.md) | definitions | 176–226 | — | — | ⬜ | *not described yet* |
| 12 | [`ParallelogramLaw`](12-ParallelogramLaw.md) | def | 229–239 | — | — | ⬜ | *not described yet* |
| 13 | [`CategoryTheory.Over.left_comp_left_eq_of_map_comp_eq`](13-CategoryTheory.Over.left_comp_left_eq_of_map_comp_eq.md) | lemma | 242–248 | — | — | ⬜ | *not described yet* |
| 14 | [`pointEquiv`](14-pointEquiv.md) | def | 251–279 | — | — | ⬜ | *not described yet* |
| 15 | [`pullSection`](15-pullSection.md) | def | 282–288 | — | — | ⬜ | *not described yet* |
| 16 | [Short theorems: `pullSection_comp`, `atPoint_picClass_pull`, `smul_id_comp`, `nsmul_id_comp`](16-pullSection_comp-and-3-more.md) | theorems | 291–317 | — | — | ⬜ | *not described yet* |
| 17 | [`translation_comp`](17-translation_comp.md) | lemma | 320–331 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_hom_baseChange`](18-exists_hom_baseChange.md) | lemma | 334–372 | — | — | ⬜ | *not described yet* |
| 19 | [`locallyOfFinitePresentation_left`](19-locallyOfFinitePresentation_left.md) | lemma | 375–407 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_isPullback_SpecMap`](20-exists_isPullback_SpecMap.md) | lemma | 410–420 | — | — | ⬜ | *not described yet* |
| 21 | [`eq_zero_iff_factors_zero_section`](21-eq_zero_iff_factors_zero_section.md) | lemma | 423–437 | — | — | ⬜ | *not described yet* |
| 22 | [`IsFiniteKernelRing`](22-IsFiniteKernelRing.md) | structure | 440–454 | — | — | ⬜ | *not described yet* |
| 23 | [`instance : IsClosedImmersion ζ[B].left`](23-instance-IsClosedImmersion-B-.left.md) | instance | 457–465 | — | — | ⬜ | *not described yet* |
| 24 | [`exists_finite_kernel_ring`](24-exists_finite_kernel_ring.md) | lemma | 468–499 | — | — | ⬜ | *not described yet* |
| 25 | [`New.HasConstFunctions`](25-New.HasConstFunctions.md) | def | 502–517 | — | — | ⬜ | *not described yet* |
| 26 | [`New.Variety.hasConstFunctions_of_isPullback`](26-New.Variety.hasConstFunctions_of_isPullback.md) | lemma | 520–562 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Geometry/LineBundles.lean`](../../../General/Geometry/LineBundles.lean/README.md) · [`src/Lib/General/Groups/CongruenceSubgroups.lean`](../../../General/Groups/CongruenceSubgroups.lean/README.md)

**Used by files:** [`src/Lib/General/Geometry/GeometricPoints.lean`](../../../General/Geometry/GeometricPoints.lean/README.md) · [`src/Lib/General/Geometry/PointsOfProperSchemes.lean`](../../../General/Geometry/PointsOfProperSchemes.lean/README.md) · [`src/Lib/Shimura/AbelianScheme/Pairings.lean`](../Pairings.lean/README.md) · [`src/Lib/Shimura/TraceFormula/DefiniteTrace.lean`](../../TraceFormula/DefiniteTrace.lean/README.md)
<!-- /frag:index -->
