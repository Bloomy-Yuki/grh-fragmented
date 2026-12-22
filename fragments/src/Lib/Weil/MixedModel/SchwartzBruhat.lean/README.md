<!-- frag:readme file src/Lib/Weil/MixedModel/SchwartzBruhat.lean -->
# `src/Lib/Weil/MixedModel/SchwartzBruhat.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 668 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [SchwartzBruhat.lean](../../../../../../src/Lib/Weil/MixedModel/SchwartzBruhat.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–47 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `integralBox`, `boxIndicator`](02-integralBox-and-1-more.md) | definitions | 50–60 | — | — | ⬜ | *not described yet* |
| 3 | [`IsSchwartzBruhat`](03-IsSchwartzBruhat.md) | class | 63–74 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `detOn`, `cosetIndicator`](04-detOn-and-1-more.md) | definitions | 77–86 | — | — | ⬜ | *not described yet* |
| 5 | [Short theorems: `boxIndicator_apply`, `mem_integralBox`, `isOpen_integralBox`](05-boxIndicator_apply-and-2-more.md) | theorems | 89–104 | — | — | ⬜ | *not described yet* |
| 6 | [`detOn_apply`](06-detOn_apply.md) | lemma | 107–118 | — | — | ⬜ | *not described yet* |
| 7 | [`detOn_eq_prod`](07-detOn_eq_prod.md) | lemma | 121–136 | — | — | ⬜ | *not described yet* |
| 8 | [`schrodingerAct`](08-schrodingerAct.md) | def | 139–153 | — | — | ⬜ | *not described yet* |
| 9 | [`schrodingerAct_apply`](09-schrodingerAct_apply.md) | lemma | 156–161 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `schrodingerCombination`, `localInner`](10-schrodingerCombination-and-1-more.md) | definitions | 164–173 | — | — | ⬜ | *not described yet* |
| 11 | [Short theorems: `integralBox_compl_inter`, `isLocallyConstant_selfDualAddChar`](11-integralBox_compl_inter-and-1-more.md) | theorems | 176–189 | — | — | ⬜ | *not described yet* |
| 12 | [`isSchwartzBruhat_boxIndicator`](12-isSchwartzBruhat_boxIndicator.md) | instance | 192–200 | — | — | ⬜ | *not described yet* |
| 13 | [`comp`](13-comp.md) | lemma | 203–230 | — | — | ⬜ | *not described yet* |
| 14 | [Short definitions: `comp_add`, `comp_mulVec`](14-comp_add-and-1-more.md) | definitions | 233–242 | — | — | ⬜ | *not described yet* |
| 15 | [`eq_sum_cosetIndicator`](15-eq_sum_cosetIndicator.md) | lemma | 245–284 | — | — | ⬜ | *not described yet* |
| 16 | [`integrableOn_mul`](16-integrableOn_mul.md) | lemma | 287–307 | — | — | ⬜ | *not described yet* |
| 17 | [`mem_of_cosets`](17-mem_of_cosets.md) | lemma | 310–368 | — | — | ⬜ | *not described yet* |
| 18 | [`instance (t : (𝔸f E)ˣ) (z : n → 𝔸f E) : IsSchwartzBruhat S…`](18-instance-t-Af-E-x-z-n-Af-E-IsSchwartzBruhat-S.md) | instance | 371–376 | — | — | ⬜ | *not described yet* |
| 19 | [Short theorems: `idem_mul_star`, `idem_conjClosure_eq_add_star`](19-idem_mul_star-and-1-more.md) | theorems | 379–389 | — | — | ⬜ | *not described yet* |
| 20 | [`schrodingerAct_schrodingerAct`](20-schrodingerAct_schrodingerAct.md) | lemma | 392–429 | — | — | ⬜ | *not described yet* |
| 21 | [`semichar_smul_schrodingerAct`](21-semichar_smul_schrodingerAct.md) | lemma | 432–463 | — | — | ⬜ | *not described yet* |
| 22 | [`schrodingerAct_boxIndicator`](22-schrodingerAct_boxIndicator.md) | lemma | 466–500 | — | — | ⬜ | *not described yet* |
| 23 | [`schrodingerAct_idem`](23-schrodingerAct_idem.md) | lemma | 503–522 | — | — | ⬜ | *not described yet* |
| 24 | [`schrodingerAct_star_idem_smul`](24-schrodingerAct_star_idem_smul.md) | lemma | 525–548 | — | — | ⬜ | *not described yet* |
| 25 | [`instance (y : n → 𝔸f E) : IsSchwartzBruhat S (schrodingerAc…`](25-instance-y-n-Af-E-IsSchwartzBruhat-S-schrodingerAc.md) | instance | 551–568 | — | — | ⬜ | *not described yet* |
| 26 | [`_root_.New.Space.mem_range_schrodingerCombination`](26-_root_.New.Space.mem_range_schrodingerCombination.md) | lemma | 571–668 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Construction/FiniteMultiplier.lean`](../../Construction/FiniteMultiplier.lean/README.md)

**Used by files:** [`src/Lib/Weil/Construction/VacuumProjections.lean`](../../Construction/VacuumProjections.lean/README.md)
<!-- /frag:index -->
