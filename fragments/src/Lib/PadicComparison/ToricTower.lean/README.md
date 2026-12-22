<!-- frag:readme file src/Lib/PadicComparison/ToricTower.lean -->
# `src/Lib/PadicComparison/ToricTower.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 890 · **Fragments:** 31 · **Reviewed:** 0/31 · **Source:** [ToricTower.lean](../../../../../src/Lib/PadicComparison/ToricTower.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–75 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `TimesBNat`, `TimesBNat.fst`, `TimesBNat.incl`, `TimesBNat.natWithShift`, `TimesBNat.shiftEnd`, `IsLine`](02-TimesBNat-and-5-more.md) | definitions | 78–115 | — | — | ⬜ | *not described yet* |
| 3 | [`TimesBNat.isLine_fst`](03-TimesBNat.isLine_fst.md) | lemma | 118–136 | — | — | ⬜ | *not described yet* |
| 4 | [`wangRetraction`](04-wangRetraction.md) | def | 139–143 | — | — | ⬜ | *not described yet* |
| 5 | [`TimesBNat.shiftEnd_naturality`](05-TimesBNat.shiftEnd_naturality.md) | lemma | 146–160 | — | — | ⬜ | *not described yet* |
| 6 | [`TimesBNat.shortExact_induced`](06-TimesBNat.shortExact_induced.md) | lemma | 163–208 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `TimesBNat.wangSub`, `TimesBNat.wangPow`](07-TimesBNat.wangSub-and-1-more.md) | definitions | 211–226 | — | — | ⬜ | *not described yet* |
| 8 | [`TimesBNat.wangSub_comp_wangPow`](08-TimesBNat.wangSub_comp_wangPow.md) | lemma | 229–231 | — | — | ⬜ | *not described yet* |
| 9 | [`TimesBNat.wangComplex`](09-TimesBNat.wangComplex.md) | abbrev | 234–237 | — | — | ⬜ | *not described yet* |
| 10 | [`TimesBNat.shortExact_wangComplex`](10-TimesBNat.shortExact_wangComplex.md) | lemma | 240–244 | — | — | ⬜ | *not described yet* |
| 11 | [`KoszulExact`](11-KoszulExact.md) | abbrev | 247–249 | — | — | ⬜ | *not described yet* |
| 12 | [`IsLine.of_acyclic`](12-IsLine.of_acyclic.md) | lemma | 252–337 | — | — | ⬜ | *not described yet* |
| 13 | [Short definitions: `epsPowNNRat`, `underlyingSet`](13-epsPowNNRat-and-1-more.md) | definitions | 340–366 | — | — | ⬜ | *not described yet* |
| 14 | [`compatibleRoots`](14-compatibleRoots.md) | def | 369–384 | — | — | ⬜ | *not described yet* |
| 15 | [`compatibleRoots.atOne`](15-compatibleRoots.atOne.md) | def | 387–396 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `compatibleRootsAt`, `CompatibleRootsAreLines`, `periodicSeq`](16-compatibleRootsAt-and-2-more.md) | definitions | 399–448 | — | — | ⬜ | *not described yet* |
| 17 | [`periodicSeq.shift`](17-periodicSeq.shift.md) | def | 451–459 | — | — | ⬜ | *not described yet* |
| 18 | [`instance {n : ℕ} : NeZero n !`](18-instance-n-N-NeZero-n.md) | instance | 462–467 | — | — | ⬜ | *not described yet* |
| 19 | [`periodicSeq.mem_of_periodic`](19-periodicSeq.mem_of_periodic.md) | lemma | 470–475 | — | — | ⬜ | *not described yet* |
| 20 | [`periodicSeq.koszulExact_shift`](20-periodicSeq.koszulExact_shift.md) | lemma | 478–523 | — | — | ⬜ | *not described yet* |
| 21 | [`periodicSeq.exists_eq_eval`](21-periodicSeq.exists_eq_eval.md) | lemma | 526–544 | — | — | ⬜ | *not described yet* |
| 22 | [`periodicSeq.existsUnique_hom`](22-periodicSeq.existsUnique_hom.md) | lemma | 547–611 | — | — | ⬜ | *not described yet* |
| 23 | [`periodicSeq.perfectRing`](23-periodicSeq.perfectRing.md) | lemma | 614–623 | — | — | ⬜ | *not described yet* |
| 24 | [`injective_of_isCell`](24-injective_of_isCell.md) | lemma | 626–637 | — | — | ⬜ | *not described yet* |
| 25 | [`PadicTest.baseOfHom`](25-PadicTest.baseOfHom.md) | def | 640–644 | — | — | ⬜ | *not described yet* |
| 26 | [`PadicTest.tiltMap_baseOfHom_apply`](26-PadicTest.tiltMap_baseOfHom_apply.md) | lemma | 647–651 | — | — | ⬜ | *not described yet* |
| 27 | [`PadicTest.baseOfHom_eq_of_forall_algebraMap`](27-PadicTest.baseOfHom_eq_of_forall_algebraMap.md) | lemma | 654–662 | — | — | ⬜ | *not described yet* |
| 28 | [`PadicTest.untilt_map_eq_mul_of_forall`](28-PadicTest.untilt_map_eq_mul_of_forall.md) | lemma | 665–685 | — | — | ⬜ | *not described yet* |
| 29 | [`PadicTest.existsUnique_baseOfHom_eq_and_untilt_eq`](29-PadicTest.existsUnique_baseOfHom_eq_and_untilt_eq.md) | lemma | 688–749 | — | — | ⬜ | *not described yet* |
| 30 | [`PadicTest.exists_rootSystem_periodicSeq`](30-PadicTest.exists_rootSystem_periodicSeq.md) | lemma | 752–788 | — | — | ⬜ | *not described yet* |
| 31 | [`PadicTest.isLine_compatibleRoots`](31-PadicTest.isLine_compatibleRoots.md) | lemma | 791–890 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicComparison/Descent/AlmostDescent.lean`](../Descent/AlmostDescent.lean/README.md)

**Used by files:** [`src/Lib/PadicComparison/Crystalline/DividedPowerEnvelope.lean`](../Crystalline/DividedPowerEnvelope.lean/README.md)
<!-- /frag:index -->
