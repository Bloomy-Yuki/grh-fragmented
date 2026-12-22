<!-- frag:readme file src/New/Congruences/Selmer/StickelbergerSystems.lean -->
# `src/New/Congruences/Selmer/StickelbergerSystems.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 352 · **Fragments:** 18 · **Reviewed:** 0/18 · **Source:** [StickelbergerSystems.lean](../../../../../../src/New/Congruences/Selmer/StickelbergerSystems.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–51 | — | — | ⬜ | *not described yet* |
| 2 | [Short theorems: `IsFromU1.mono`, `IsFromU1.map`, `IsFromU1.one`](02-IsFromU1.mono-and-2-more.md) | theorems | 54–77 | — | — | ⬜ | *not described yet* |
| 3 | [`IsFromU1.mul`](03-IsFromU1.mul.md) | lemma | 80–91 | — | — | ⬜ | *not described yet* |
| 4 | [`IsAuxiliary.mono`](04-IsAuxiliary.mono.md) | lemma | 94–102 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `U1ClassGroup`, `divStarClass`](05-U1ClassGroup-and-1-more.md) | definitions | 105–121 | — | — | ⬜ | *not described yet* |
| 6 | [`divStarClass_surjective`](06-divStarClass_surjective.md) | lemma | 124–140 | — | — | ⬜ | *not described yet* |
| 7 | [`galoisLift`](07-galoisLift.md) | def | 143–148 | — | — | ⬜ | *not described yet* |
| 8 | [`_root_.New.IsFromU1.apply_galoisLift`](08-_root_.New.IsFromU1.apply_galoisLift.md) | lemma | 151–180 | — | — | ⬜ | *not described yet* |
| 9 | [`groupRingEval`](09-groupRingEval.md) | def | 183–189 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `map_groupRingEval`, `groupRingEval_sum_single`](10-map_groupRingEval-and-1-more.md) | theorems | 192–207 | — | — | ⬜ | *not described yet* |
| 11 | [`eulerFactor`](11-eulerFactor.md) | def | 210–217 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `eulerFactor_nil`, `eulerFactor_cons`, `eulerFactor_zpow_units`](12-eulerFactor_nil-and-2-more.md) | theorems | 220–233 | — | — | ⬜ | *not described yet* |
| 13 | [`StickelbergerSystem`](13-StickelbergerSystem.md) | structure | 236–268 | — | — | ⬜ | *not described yet* |
| 14 | [`β`](14-fragment.md) | def | 271–281 | — | — | ⬜ | *not described yet* |
| 15 | [`norm_twistChar`](15-norm_twistChar.md) | lemma | 284–287 | — | — | ⬜ | *not described yet* |
| 16 | [`norm_groupRingEval_one_element_le_one`](16-norm_groupRingEval_one_element_le_one.md) | lemma | 290–299 | — | — | ⬜ | *not described yet* |
| 17 | [`β_ne_top`](17-_ne_top.md) | lemma | 302–310 | — | — | ⬜ | *not described yet* |
| 18 | [`groupRingEval_element_union`](18-groupRingEval_element_union.md) | lemma | 313–352 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/Main/AttachedRepresentations.lean`](../../../../Lib/GaloisRep/Main/AttachedRepresentations.lean/README.md) · [`src/Lib/General/NumberTheory/GaussValuation.lean`](../../../../Lib/General/NumberTheory/GaussValuation.lean/README.md) · [`src/New/Congruences/Selmer/AuxiliaryPrimes.lean`](../AuxiliaryPrimes.lean/README.md)

**Used by files:** [`src/New/Congruences/Selmer/LValueSystems.lean`](../LValueSystems.lean/README.md) · [`src/New/Congruences/Selmer/StickelbergerLine.lean`](../StickelbergerLine.lean/README.md)
<!-- /frag:index -->
