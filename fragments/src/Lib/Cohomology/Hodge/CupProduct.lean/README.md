<!-- frag:readme file src/Lib/Cohomology/Hodge/CupProduct.lean -->
# `src/Lib/Cohomology/Hodge/CupProduct.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 641 · **Fragments:** 34 · **Reviewed:** 0/34 · **Source:** [CupProduct.lean](../../../../../../src/Lib/Cohomology/Hodge/CupProduct.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–46 | — | — | ⬜ | *not described yet* |
| 2 | [`addCommGrp_tensor_hom_ext`](02-addCommGrp_tensor_hom_ext.md) | lemma | 49–55 | — | — | ⬜ | *not described yet* |
| 3 | [`abTensorMap`](03-abTensorMap.md) | abbrev | 58–62 | — | — | ⬜ | *not described yet* |
| 4 | [`abTensor`](04-abTensor.md) | def | 65–78 | — | — | ⬜ | *not described yet* |
| 5 | [`abTensor_hom_ext`](05-abTensor_hom_ext.md) | lemma | 81–85 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `HasFlatValues`, `instance (φ : C' ⥤ C) [HasFlatValues F] : HasFlatValues (C`, `instance : (abTensor F).Additive`, `instance : (abTensor.flip F).Additive`](06-HasFlatValues-and-3-more.md) | definitions | 88–101 | — | — | ⬜ | *not described yet* |
| 7 | [`instance [HasFlatValues F] : IsExactFunctor (abTensor F)`](07-instance-HasFlatValues-F-IsExactFunctor-abTensor-F.md) | instance | 104–110 | — | — | ⬜ | *not described yet* |
| 8 | [`instance [HasFlatValues F] : IsExactFunctor (abTensor.flip…`](08-instance-HasFlatValues-F-IsExactFunctor-abTensor.flip.md) | instance | 113–119 | — | — | ⬜ | *not described yet* |
| 9 | [Short definitions: `H.add`, `addCommGroupH`, `TotalH`](09-H.add-and-2-more.md) | definitions | 122–137 | — | — | ⬜ | *not described yet* |
| 10 | [`TotalH.comp`](10-TotalH.comp.md) | def | 140–149 | — | — | ⬜ | *not described yet* |
| 11 | [`TotalH.comp_def`](11-TotalH.comp_def.md) | lemma | 152–160 | — | — | ⬜ | *not described yet* |
| 12 | [`TotalH.comp_of`](12-TotalH.comp_of.md) | lemma | 163–169 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `_root_.CategoryTheory.Abelian.Ext.toTotalH`, `map`](13-_root_.CategoryTheory.Abelian.Ext.toTotalH-and-1-more.md) | definitions | 172–184 | — | — | ⬜ | *not described yet* |
| 14 | [Short theorems: `map_def`, `map_map`](14-map_def-and-1-more.md) | theorems | 187–197 | — | — | ⬜ | *not described yet* |
| 15 | [`mapThenComp`](15-mapThenComp.md) | def | 200–203 | — | — | ⬜ | *not described yet* |
| 16 | [`comp_assoc`](16-comp_assoc.md) | lemma | 206–222 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `homClass`, `pullbackAlong`](17-homClass-and-1-more.md) | definitions | 225–231 | — | — | ⬜ | *not described yet* |
| 18 | [Short theorems: `map_of`, `map_homClass`](18-map_of-and-1-more.md) | theorems | 234–242 | — | — | ⬜ | *not described yet* |
| 19 | [`map_comp`](19-map_comp.md) | lemma | 245–255 | — | — | ⬜ | *not described yet* |
| 20 | [Short theorems: `map_pullbackAlong`, `homClass_comp`, `map_extClass`, `pullbackAlong_of`, `of_comp_homClass`, `comp_id`, `pullbackAlong_eq_map`, `pullbackAlong_id`, `map_id`, `naturality`](20-map_pullbackAlong-and-9-more.md) | theorems | 258–323 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `smul_eq_comp`, `comp_smul`, `comp_assoc_of_eq`, `pullbackAlong_pullbackAlong`, `map_comp_assoc`, `mapThenComp_comp`, `comp_assoc_of_sq`](21-smul_eq_comp-and-6-more.md) | theorems | 326–376 | — | — | ⬜ | *not described yet* |
| 22 | [`exact_precomp`](22-exact_precomp.md) | lemma | 379–412 | — | — | ⬜ | *not described yet* |
| 23 | [`exact_triangle`](23-exact_triangle.md) | lemma | 415–439 | — | — | ⬜ | *not described yet* |
| 24 | [`bijective_directSum_of_zero_reprBy`](24-bijective_directSum_of_zero_reprBy.md) | lemma | 442–448 | — | — | ⬜ | *not described yet* |
| 25 | [`sectionEquiv`](25-sectionEquiv.md) | def | 451–459 | — | — | ⬜ | *not described yet* |
| 26 | [`IsCohomEquiv.bijective_pullbackAlong`](26-IsCohomEquiv.bijective_pullbackAlong.md) | lemma | 462–467 | — | — | ⬜ | *not described yet* |
| 27 | [`TotalH.cup`](27-TotalH.cup.md) | def | 470–477 | — | — | ⬜ | *not described yet* |
| 28 | [Short theorems: `TotalH.cup_comp_homClass_left`, `TotalH.cup_comp_homClass_right`](28-TotalH.cup_comp_homClass_left-and-1-more.md) | theorems | 480–492 | — | — | ⬜ | *not described yet* |
| 29 | [`cup`](29-cup.md) | def | 495–501 | — | — | ⬜ | *not described yet* |
| 30 | [`TotalH.cup_of`](30-TotalH.cup_of.md) | lemma | 504–509 | — | — | ⬜ | *not described yet* |
| 31 | [`cup_map`](31-cup_map.md) | lemma | 512–547 | — | — | ⬜ | *not described yet* |
| 32 | [`TotalH.pull_twist`](32-TotalH.pull_twist.md) | lemma | 550–569 | — | — | ⬜ | *not described yet* |
| 33 | [`Comparison.pull_comp_restrictAlong`](33-Comparison.pull_comp_restrictAlong.md) | lemma | 572–592 | — | — | ⬜ | *not described yet* |
| 34 | [`Comparison.pull_cup`](34-Comparison.pull_cup.md) | lemma | 595–641 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Cohomology/Etale/BijectiveComparisons.lean`](../../Etale/BijectiveComparisons.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/Etale/RelativeChains.lean`](../../Etale/RelativeChains.lean/README.md) · [`src/Lib/Cohomology/Hodge/Site.lean`](../Site.lean/README.md) · [`src/Lib/Cohomology/LerayHirsch.lean`](../../LerayHirsch.lean/README.md)
<!-- /frag:index -->
