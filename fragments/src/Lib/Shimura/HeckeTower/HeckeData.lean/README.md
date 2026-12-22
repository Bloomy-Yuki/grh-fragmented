<!-- frag:readme file src/Lib/Shimura/HeckeTower/HeckeData.lean -->
# `src/Lib/Shimura/HeckeTower/HeckeData.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1090 · **Fragments:** 52 · **Reviewed:** 0/52 · **Source:** [HeckeData.lean](../../../../../../src/Lib/Shimura/HeckeTower/HeckeData.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–69 | — | — | ⬜ | *not described yet* |
| 2 | [`spanOn`](02-spanOn.md) | def | 72–73 | — | — | ⬜ | *not described yet* |
| 3 | [`asAlgebraHom_eq_sum_support`](03-asAlgebraHom_eq_sum_support.md) | lemma | 76–80 | — | — | ⬜ | *not described yet* |
| 4 | [`cosetFn`](04-cosetFn.md) | def | 83–87 | — | — | ⬜ | *not described yet* |
| 5 | [`fixedToEigen`](05-fixedToEigen.md) | def | 90–103 | — | — | ⬜ | *not described yet* |
| 6 | [`Model.cosetSum`](06-Model.cosetSum.md) | def | 106–109 | — | — | ⬜ | *not described yet* |
| 7 | [`single_one_mem_levelSpace`](07-single_one_mem_levelSpace.md) | lemma | 112–118 | — | — | ⬜ | *not described yet* |
| 8 | [`spanOn.exists_mem_of_cosetFn_ne_zero`](08-spanOn.exists_mem_of_cosetFn_ne_zero.md) | lemma | 121–136 | — | — | ⬜ | *not described yet* |
| 9 | [`spanOn.mul`](09-spanOn.mul.md) | lemma | 139–153 | — | — | ⬜ | *not described yet* |
| 10 | [`New.GaloisRep.IsSplitPrimeToDisc`](10-New.GaloisRep.IsSplitPrimeToDisc.md) | def | 156–177 | — | — | ⬜ | *not described yet* |
| 11 | [`New.GaloisRep.IsSplitPrimeToDisc.isSplit_and_prime_q`](11-New.GaloisRep.IsSplitPrimeToDisc.isSplit_and_prime_q.md) | lemma | 180–210 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `New.GaloisRep.IsSplitPrimeToDisc.isSplit`, `New.GaloisRep.IsSplitPrimeToDisc.prime_q`, `New.GaloisRep.IsSplitPrimeToDisc.q_mem_asIdeal_iff`](12-New.GaloisRep.IsSplitPrimeToDisc.isSplit-and-2-more.md) | theorems | 213–233 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `New.HasQuadSubfield`, `SplitFinPlace`](13-New.HasQuadSubfield-and-1-more.md) | definitions | 236–245 | — | — | ⬜ | *not described yet* |
| 14 | [`nonempty_embedding_complex`](14-nonempty_embedding_complex.md) | lemma | 248–255 | — | — | ⬜ | *not described yet* |
| 15 | [`numberedRoots`](15-numberedRoots.md) | def | 258–263 | — | — | ⬜ | *not described yet* |
| 16 | [`roots_map_eq_map_numberedRoots`](16-roots_map_eq_map_numberedRoots.md) | lemma | 266–271 | — | — | ⬜ | *not described yet* |
| 17 | [`eigenReflection`](17-eigenReflection.md) | def | 274–283 | — | — | ⬜ | *not described yet* |
| 18 | [`markedReflection`](18-markedReflection.md) | abbrev | 286–291 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `markedReflection_eq_aeval`, `eigenReflection_eq_ite`](19-markedReflection_eq_aeval-and-1-more.md) | theorems | 294–305 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `MarkedTriple`, `instance {Z : Type} : MulAction (GL n E) (MarkedTriple K Z)`, `invAutInFrame`, `conjAtSplit`, `dualComponent`, `IsCuspidalType`, `uniformizerNorm`, `centralScalar`, `IsSafe`, `SafePlace`](20-MarkedTriple-and-9-more.md) | definitions | 308–390 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `IsSafe.isSplitPrimeToDisc_below`, `IsSafe.level_notMem_asIdeal`](21-IsSafe.isSplitPrimeToDisc_below-and-1-more.md) | theorems | 393–407 | — | — | ⬜ | *not described yet* |
| 22 | [`IsSafe.level_notMem_asIdeal_of_below_eq_star`](22-IsSafe.level_notMem_asIdeal_of_below_eq_star.md) | lemma | 410–418 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `invHeckeIsogeny`, `levelGU`, `heckeSum`](23-invHeckeIsogeny-and-2-more.md) | definitions | 421–448 | — | — | ⬜ | *not described yet* |
| 24 | [`heckeAlgebra`](24-heckeAlgebra.md) | def | 451–461 | — | — | ⬜ | *not described yet* |
| 25 | [Short theorems: `levelGU_le_GU`, `heckeAlgebra.val_mem_spanOn`, `heckeAlgebra.val_mem_fixedToEigen`](25-levelGU_le_GU-and-2-more.md) | theorems | 464–482 | — | — | ⬜ | *not described yet* |
| 26 | [Short definitions: `heckeCosetFn`, `countTerm`, `IsRegularHecke`](26-heckeCosetFn-and-2-more.md) | definitions | 485–510 | — | — | ⬜ | *not described yet* |
| 27 | [`IsLieRoot`](27-IsLieRoot.md) | def | 513–521 | — | — | ⬜ | *not described yet* |
| 28 | [`lieRoots`](28-lieRoots.md) | def | 524–533 | — | — | ⬜ | *not described yet* |
| 29 | [`localTerm`](29-localTerm.md) | def | 536–547 | — | — | ⬜ | *not described yet* |
| 30 | [`instance [h : HasPrimitiveRoot5040 E] : Nontrivial (Infinit…`](30-instance-h-HasPrimitiveRoot5040-E-Nontrivial-Infinit.md) | instance | 550–583 | — | — | ⬜ | *not described yet* |
| 31 | [`exists_isScalarFrame_of_gram_eq`](31-exists_isScalarFrame_of_gram_eq.md) | lemma | 586–613 | — | — | ⬜ | *not described yet* |
| 32 | [Short theorems: `mem_GU_of_gram_eq`, `isScalarFrame_of_gram_eq`, `mem_GUPlus_of_mem_levelGU`](32-mem_GU_of_gram_eq-and-2-more.md) | theorems | 616–637 | — | — | ⬜ | *not described yet* |
| 33 | [`IsFrameFor.isHermitian_map`](33-IsFrameFor.isHermitian_map.md) | lemma | 640–653 | — | — | ⬜ | *not described yet* |
| 34 | [`isSignedFrameFor_one`](34-isSignedFrameFor_one.md) | lemma | 656–664 | — | — | ⬜ | *not described yet* |
| 35 | [`IsFrameFor.exists_intCast_eq`](35-IsFrameFor.exists_intCast_eq.md) | lemma | 667–682 | — | — | ⬜ | *not described yet* |
| 36 | [`IsScalarFrame.eq_one_of_mem_levelGU`](36-IsScalarFrame.eq_one_of_mem_levelGU.md) | lemma | 685–701 | — | — | ⬜ | *not described yet* |
| 37 | [`levelGU.isScalarFrame_inv_one`](37-levelGU.isScalarFrame_inv_one.md) | lemma | 704–707 | — | — | ⬜ | *not described yet* |
| 38 | [`IsFrameFor.unique`](38-IsFrameFor.unique.md) | lemma | 710–757 | — | — | ⬜ | *not described yet* |
| 39 | [`IsSignedFrameFor.conjTranspose_mul_mul_eq_smul`](39-IsSignedFrameFor.conjTranspose_mul_mul_eq_smul.md) | lemma | 760–789 | — | — | ⬜ | *not described yet* |
| 40 | [`IsSignedFrameFor.similitude_and_root_norm`](40-IsSignedFrameFor.similitude_and_root_norm.md) | lemma | 792–832 | — | — | ⬜ | *not described yet* |
| 41 | [`exists_eq_trace_sub_one_mem_of_mem_congruenceGL`](41-exists_eq_trace_sub_one_mem_of_mem_congruenceGL.md) | lemma | 835–854 | — | — | ⬜ | *not described yet* |
| 42 | [`norm_trace_sub_one_le_of_mul_star_eq_one`](42-norm_trace_sub_one_le_of_mul_star_eq_one.md) | lemma | 857–868 | — | — | ⬜ | *not described yet* |
| 43 | [`abs_norm_le_pow_finrank_of_forall_norm_le`](43-abs_norm_le_pow_finrank_of_forall_norm_le.md) | lemma | 871–890 | — | — | ⬜ | *not described yet* |
| 44 | [`trace_eq_card_of_mem_congruenceGL`](44-trace_eq_card_of_mem_congruenceGL.md) | lemma | 893–914 | — | — | ⬜ | *not described yet* |
| 45 | [`eq_one_of_conjTranspose_mul_mul_eq_of_trace_eq`](45-eq_one_of_conjTranspose_mul_mul_eq_of_trace_eq.md) | lemma | 917–933 | — | — | ⬜ | *not described yet* |
| 46 | [`IsSignedFrameFor.eq_one_of_congr_large_norm`](46-IsSignedFrameFor.eq_one_of_congr_large_norm.md) | lemma | 936–960 | — | — | ⬜ | *not described yet* |
| 47 | [`IsNeat`](47-IsNeat.md) | def | 963–972 | — | — | ⬜ | *not described yet* |
| 48 | [`IsNeat.ne_zero`](48-IsNeat.ne_zero.md) | lemma | 975–977 | — | — | ⬜ | *not described yet* |
| 49 | [`IsNeat.eq_one_of_mem_levelGU`](49-IsNeat.eq_one_of_mem_levelGU.md) | lemma | 980–986 | — | — | ⬜ | *not described yet* |
| 50 | [`eventually_isNeat`](50-eventually_isNeat.md) | lemma | 989–1014 | — | — | ⬜ | *not described yet* |
| 51 | [`eq_one_of_reduceAt_eq_one`](51-eq_one_of_reduceAt_eq_one.md) | lemma | 1017–1066 | — | — | ⬜ | *not described yet* |
| 52 | [`classAut_eq_bot`](52-classAut_eq_bot.md) | lemma | 1069–1090 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/General/NumberTheory/ImaginaryQuadraticField.lean`](../../../General/NumberTheory/ImaginaryQuadraticField.lean/README.md) · [`src/Lib/Shimura/Uniformisation/AdelicFrames.lean`](../../Uniformisation/AdelicFrames.lean/README.md) · [`src/Lib/Weil/Unramified/HeckeGL.lean`](../../../Weil/Unramified/HeckeGL.lean/README.md)

**Used by files:** [`src/Lib/Adelic/TraceFormula/ChangingSigns.lean`](../../../Adelic/TraceFormula/ChangingSigns.lean/README.md) · [`src/Lib/Adelic/TraceFormula/LineStabiliser.lean`](../../../Adelic/TraceFormula/LineStabiliser.lean/README.md) · [`src/Lib/Adelic/TraceFormula/OffPlace.lean`](../../../Adelic/TraceFormula/OffPlace.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean`](../../../GaloisRep/BaseChange/CommutingHeckeFamilies.lean/README.md) · [`src/Lib/GaloisRep/Main/CuspidalTypes.lean`](../../../GaloisRep/Main/CuspidalTypes.lean/README.md) · [`src/Lib/Shimura/HeckeTower/Model.lean`](../Model.lean/README.md) · [`src/New/Spanning/Unfolding/BesselLevelStructure.lean`](../../../../New/Spanning/Unfolding/BesselLevelStructure.lean/README.md) · [`src/New/UpperBound/Objects/LiftChains.lean`](../../../../New/UpperBound/Objects/LiftChains.lean/README.md)
<!-- /frag:index -->
