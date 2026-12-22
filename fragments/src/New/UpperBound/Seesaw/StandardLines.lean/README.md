<!-- frag:readme file src/New/UpperBound/Seesaw/StandardLines.lean -->
# `src/New/UpperBound/Seesaw/StandardLines.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 609 · **Fragments:** 23 · **Reviewed:** 0/23 · **Source:** [StandardLines.lean](../../../../../../src/New/UpperBound/Seesaw/StandardLines.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–62 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `lineIdele`, `powerIdele`](02-lineIdele-and-1-more.md) | definitions | 65–74 | — | — | ⬜ | *not described yet* |
| 3 | [Short theorems: `powerIdele_eq_mul`, `powerIdele_mul_zpow`, `toUnits_divStar_pow`](03-powerIdele_eq_mul-and-2-more.md) | theorems | 77–92 | — | — | ⬜ | *not described yet* |
| 4 | [`lineIdele_divStar_pow`](04-lineIdele_divStar_pow.md) | lemma | 95–116 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `eq_rev_iff`, `odd_of_eq_rev`, `eq_of_eq_rev`](05-eq_rev_iff-and-2-more.md) | theorems | 119–130 | — | — | ⬜ | *not described yet* |
| 6 | [`Seesaw.IsSplitSquarefree.v_algebraMap`](06-Seesaw.IsSplitSquarefree.v_algebraMap.md) | lemma | 133–141 | — | — | ⬜ | *not described yet* |
| 7 | [`Seesaw.IsSplitSquarefree.algebraMap_mem_Ô`](07-Seesaw.IsSplitSquarefree.algebraMap_mem_O.md) | lemma | 144–150 | — | — | ⬜ | *not described yet* |
| 8 | [`Grading.lineIdele_inv_mul_stringSum_mem_iff`](08-Grading.lineIdele_inv_mul_stringSum_mem_iff.md) | lemma | 153–189 | — | — | ⬜ | *not described yet* |
| 9 | [`gradedLatticeBasis_mulVec_apply_inl`](09-gradedLatticeBasis_mulVec_apply_inl.md) | lemma | 192–201 | — | — | ⬜ | *not described yet* |
| 10 | [`gradedLatticeBasis_mulVec_apply_inr`](10-gradedLatticeBasis_mulVec_apply_inr.md) | lemma | 204–214 | — | — | ⬜ | *not described yet* |
| 11 | [`exists_gradedLatticeBasis_mulVec_eq`](11-exists_gradedLatticeBasis_mulVec_eq.md) | lemma | 217–235 | — | — | ⬜ | *not described yet* |
| 12 | [`mem_lattice_iff`](12-mem_lattice_iff.md) | lemma | 238–279 | — | — | ⬜ | *not described yet* |
| 13 | [`isGraded`](13-isGraded.md) | lemma | 282–306 | — | — | ⬜ | *not described yet* |
| 14 | [`mem_latticeMinus_iff`](14-mem_latticeMinus_iff.md) | lemma | 309–318 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_latticePlus_iff`](15-mem_latticePlus_iff.md) | lemma | 321–374 | — | — | ⬜ | *not described yet* |
| 16 | [`mem_lattice_and_stringProj_eq_zero_iff`](16-mem_lattice_and_stringProj_eq_zero_iff.md) | lemma | 377–405 | — | — | ⬜ | *not described yet* |
| 17 | [`stringSum_mem_latticeMinus_iff`](17-stringSum_mem_latticeMinus_iff.md) | lemma | 408–425 | — | — | ⬜ | *not described yet* |
| 18 | [`stringSum_mem_latticePlus_iff`](18-stringSum_mem_latticePlus_iff.md) | lemma | 428–452 | — | — | ⬜ | *not described yet* |
| 19 | [`map_stringMapFin_latticePlus`](19-map_stringMapFin_latticePlus.md) | lemma | 455–503 | — | — | ⬜ | *not described yet* |
| 20 | [`exists_pole_of_notMem_latticeMinus`](20-exists_pole_of_notMem_latticeMinus.md) | lemma | 506–532 | — | — | ⬜ | *not described yet* |
| 21 | [`odd_of_notMem_latticeMinus`](21-odd_of_notMem_latticeMinus.md) | lemma | 535–543 | — | — | ⬜ | *not described yet* |
| 22 | [`exists_place_generates_of_notMem_latticeMinus`](22-exists_place_generates_of_notMem_latticeMinus.md) | lemma | 546–590 | — | — | ⬜ | *not described yet* |
| 23 | [`odd_and_exists_place_of_notMem_latticeMinus`](23-odd_and_exists_place_of_notMem_latticeMinus.md) | lemma | 593–609 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Periods/StringPowers.lean`](../../../../Lib/Weil/Periods/StringPowers.lean/README.md) · [`src/New/UpperBound/Seesaw/AdmissibleCombinations.lean`](../AdmissibleCombinations.lean/README.md)

**Used by files:** [`src/New/UpperBound/Seesaw/Sandwich.lean`](../Sandwich.lean/README.md)
<!-- /frag:index -->
