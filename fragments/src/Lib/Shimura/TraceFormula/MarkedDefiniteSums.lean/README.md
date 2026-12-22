<!-- frag:readme file src/Lib/Shimura/TraceFormula/MarkedDefiniteSums.lean -->
# `src/Lib/Shimura/TraceFormula/MarkedDefiniteSums.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 934 · **Fragments:** 51 · **Reviewed:** 0/51 · **Source:** [MarkedDefiniteSums.lean](../../../../../../src/Lib/Shimura/TraceFormula/MarkedDefiniteSums.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–57 | — | — | ⬜ | *not described yet* |
| 2 | [`orbit_mk_smul`](02-orbit_mk_smul.md) | lemma | 60–61 | — | — | ⬜ | *not described yet* |
| 3 | [`card_block_inter_orbit`](03-card_block_inter_orbit.md) | lemma | 64–81 | — | — | ⬜ | *not described yet* |
| 4 | [`mem_image_block_iff`](04-mem_image_block_iff.md) | lemma | 84–97 | — | — | ⬜ | *not described yet* |
| 5 | [`finsum_orbits_eq_zero_of_free_of_blocks`](05-finsum_orbits_eq_zero_of_free_of_blocks.md) | lemma | 100–145 | — | — | ⬜ | *not described yet* |
| 6 | [`finsum_orbits_eq_zero_of_blocks`](06-finsum_orbits_eq_zero_of_blocks.md) | lemma | 148–159 | — | — | ⬜ | *not described yet* |
| 7 | [`finsum_mem_range_eq_zero_of_translate`](07-finsum_mem_range_eq_zero_of_translate.md) | lemma | 162–182 | — | — | ⬜ | *not described yet* |
| 8 | [`finite_range_inter_support`](08-finite_range_inter_support.md) | lemma | 185–198 | — | — | ⬜ | *not described yet* |
| 9 | [`exists_idempotent_mod`](09-exists_idempotent_mod.md) | lemma | 201–226 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `splittingPoly`, `splittingIdempotent`](10-splittingPoly-and-1-more.md) | definitions | 229–235 | — | — | ⬜ | *not described yet* |
| 11 | [`isIdempotentElem_splittingIdempotent`](11-isIdempotentElem_splittingIdempotent.md) | lemma | 238–242 | — | — | ⬜ | *not described yet* |
| 12 | [`splittingIdempotent_ne_zero_and_ne_one`](12-splittingIdempotent_ne_zero_and_ne_one.md) | lemma | 245–257 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `aeval_units_conj`, `splittingIdempotent_conj`](13-aeval_units_conj-and-1-more.md) | theorems | 260–270 | — | — | ⬜ | *not described yet* |
| 14 | [`splittingRadical`](14-splittingRadical.md) | def | 273–276 | — | — | ⬜ | *not described yet* |
| 15 | [`mem_range_splittingRadical_conj`](15-mem_range_splittingRadical_conj.md) | lemma | 279–286 | — | — | ⬜ | *not described yet* |
| 16 | [`splittingRadical_aeval_conj`](16-splittingRadical_aeval_conj.md) | lemma | 289–305 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_splittingRadical_conj`](17-exists_splittingRadical_conj.md) | lemma | 308–324 | — | — | ⬜ | *not described yet* |
| 18 | [`range_splittingRadical_conj_self`](18-range_splittingRadical_conj_self.md) | lemma | 327–345 | — | — | ⬜ | *not described yet* |
| 19 | [`IsCuspidalType.exists_mem_range_splittingRadical`](19-IsCuspidalType.exists_mem_range_splittingRadical.md) | lemma | 348–359 | — | — | ⬜ | *not described yet* |
| 20 | [`markedTriple`](20-markedTriple.md) | def | 362–371 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `markedTriple_out`, `markedTriple_eq_iff`, `smul_markedTriple`, `invAutInFrame_mul`, `invAutInFrame_conj`](21-markedTriple_out-and-4-more.md) | theorems | 374–399 | — | — | ⬜ | *not described yet* |
| 22 | [`localAut`](22-localAut.md) | def | 402–405 | — | — | ⬜ | *not described yet* |
| 23 | [Short theorems: `localAut_mul`, `localAut_mul_conjAtSplit`, `coe_dualComponent`](23-localAut_mul-and-2-more.md) | theorems | 408–423 | — | — | ⬜ | *not described yet* |
| 24 | [`charpoly_localAut`](24-charpoly_localAut.md) | lemma | 426–438 | — | — | ⬜ | *not described yet* |
| 25 | [`tripleBlock`](25-tripleBlock.md) | def | 441–446 | — | — | ⬜ | *not described yet* |
| 26 | [`mem_tripleBlock`](26-mem_tripleBlock.md) | lemma | 449–454 | — | — | ⬜ | *not described yet* |
| 27 | [`tripleBlock_mul_of_mem`](27-tripleBlock_mul_of_mem.md) | lemma | 457–477 | — | — | ⬜ | *not described yet* |
| 28 | [`tripleBlock_mul_conjAtSplit`](28-tripleBlock_mul_conjAtSplit.md) | lemma | 480–494 | — | — | ⬜ | *not described yet* |
| 29 | [`smul_tripleBlock`](29-smul_tripleBlock.md) | lemma | 497–502 | — | — | ⬜ | *not described yet* |
| 30 | [`blockOf`](30-blockOf.md) | def | 505–507 | — | — | ⬜ | *not described yet* |
| 31 | [Short theorems: `blockOf_markedTriple`, `mem_blockOf_self`](31-blockOf_markedTriple-and-1-more.md) | theorems | 510–519 | — | — | ⬜ | *not described yet* |
| 32 | [`blockOf_smul`](32-blockOf_smul.md) | lemma | 522–530 | — | — | ⬜ | *not described yet* |
| 33 | [`stabilizer_markedTriple`](33-stabilizer_markedTriple.md) | lemma | 533–554 | — | — | ⬜ | *not described yet* |
| 34 | [`heckeCosetFn_conjAtSplit_mul`](34-heckeCosetFn_conjAtSplit_mul.md) | lemma | 557–575 | — | — | ⬜ | *not described yet* |
| 35 | [`dualComponent_mem_matrix`](35-dualComponent_mem_matrix.md) | lemma | 578–582 | — | — | ⬜ | *not described yet* |
| 36 | [`countTerm_mul_conjAtSplit`](36-countTerm_mul_conjAtSplit.md) | lemma | 585–593 | — | — | ⬜ | *not described yet* |
| 37 | [`invAutInFrame_mul_conjAtSplit`](37-invAutInFrame_mul_conjAtSplit.md) | lemma | 596–606 | — | — | ⬜ | *not described yet* |
| 38 | [`blockPoint`](38-blockPoint.md) | abbrev | 609–614 | — | — | ⬜ | *not described yet* |
| 39 | [Short theorems: `tripleBlock_eq_range_blockPoint`, `blockPoint_eq_iff`](39-tripleBlock_eq_range_blockPoint-and-1-more.md) | theorems | 617–627 | — | — | ⬜ | *not described yet* |
| 40 | [`finite_tripleBlock_inter_support`](40-finite_tripleBlock_inter_support.md) | lemma | 630–659 | — | — | ⬜ | *not described yet* |
| 41 | [`finsum_tripleBlock_eq_zero`](41-finsum_tripleBlock_eq_zero.md) | lemma | 662–693 | — | — | ⬜ | *not described yet* |
| 42 | [`finsum_countTerm_eq_zero_of_reducible`](42-finsum_countTerm_eq_zero_of_reducible.md) | lemma | 696–733 | — | — | ⬜ | *not described yet* |
| 43 | [`reflectionSigns`](43-reflectionSigns.md) | def | 736–746 | — | — | ⬜ | *not described yet* |
| 44 | [`reflectionSigns_false`](44-reflectionSigns_false.md) | lemma | 749–752 | — | — | ⬜ | *not described yet* |
| 45 | [`prod_reflectionSigns`](45-prod_reflectionSigns.md) | lemma | 755–762 | — | — | ⬜ | *not described yet* |
| 46 | [`ite_eigenReflection_eq`](46-ite_eigenReflection_eq.md) | lemma | 765–786 | — | — | ⬜ | *not described yet* |
| 47 | [`isSignedFrame_iff_hasSignType`](47-isSignedFrame_iff_hasSignType.md) | lemma | 789–812 | — | — | ⬜ | *not described yet* |
| 48 | [Short definitions: `markedTerm`, `definiteTerm`](48-markedTerm-and-1-more.md) | definitions | 815–826 | — | — | ⬜ | *not described yet* |
| 49 | [`finsum_markedTerm_eq_of_irreducible`](49-finsum_markedTerm_eq_of_irreducible.md) | lemma | 829–873 | — | — | ⬜ | *not described yet* |
| 50 | [`finsum_markedTerm_eq_finsum_definiteTerm`](50-finsum_markedTerm_eq_finsum_definiteTerm.md) | lemma | 876–912 | — | — | ⬜ | *not described yet* |
| 51 | [`finsum_countTerm_marked_eq_definite`](51-finsum_countTerm_marked_eq_definite.md) | lemma | 915–934 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/Combinatorics.lean`](../../../General/Combinatorics.lean/README.md) · [`src/Lib/General/LinearAlgebra/IdempotentRadical.lean`](../../../General/LinearAlgebra/IdempotentRadical.lean/README.md) · [`src/Lib/Shimura/HeckeTower/Model.lean`](../../HeckeTower/Model.lean/README.md) · [`src/Lib/Shimura/Transfer/MarkedPairs.lean`](../../Transfer/MarkedPairs.lean/README.md)

**Used by files:** [`src/Lib/Shimura/Transfer/WeightOccurs.lean`](../../Transfer/WeightOccurs.lean/README.md)
<!-- /frag:index -->
