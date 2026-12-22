<!-- frag:readme file src/New/UpperBound/Objects/LabelsAndIndexTypes.lean -->
# `src/New/UpperBound/Objects/LabelsAndIndexTypes.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 473 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [LabelsAndIndexTypes.lean](../../../../../../src/New/UpperBound/Objects/LabelsAndIndexTypes.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–49 | — | — | ⬜ | *not described yet* |
| 2 | [`IsPrimitivePolynomial`](02-IsPrimitivePolynomial.md) | def | 52–59 | — | — | ⬜ | *not described yet* |
| 3 | [`IsPrimitivePolynomial.two_le_card_pow`](03-IsPrimitivePolynomial.two_le_card_pow.md) | lemma | 62–67 | — | — | ⬜ | *not described yet* |
| 4 | [`IsPrimitivePolynomial.scaleRoots`](04-IsPrimitivePolynomial.scaleRoots.md) | lemma | 70–93 | — | — | ⬜ | *not described yet* |
| 5 | [`IsPrimitivePolynomial.pow_geom_sum_eq_prod_aroots`](05-IsPrimitivePolynomial.pow_geom_sum_eq_prod_aroots.md) | lemma | 96–104 | — | — | ⬜ | *not described yet* |
| 6 | [`IsPrimitivePolynomial.isPrimitiveRoot_prod_aroots`](06-IsPrimitivePolynomial.isPrimitiveRoot_prod_aroots.md) | lemma | 107–116 | — | — | ⬜ | *not described yet* |
| 7 | [`IsPrimitivePolynomial.isPrimitiveRoot_prod_aroots_and_exists_pow_eq`](07-IsPrimitivePolynomial.isPrimitiveRoot_prod_aroots_and_exists.md) | lemma | 119–127 | — | — | ⬜ | *not described yet* |
| 8 | [`IsAllowedPolynomial`](08-IsAllowedPolynomial.md) | def | 130–133 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `IsAllowedPolynomial.isLabel`, `IsAllowedPolynomial.not_isRoot`](09-IsAllowedPolynomial.isLabel-and-1-more.md) | theorems | 136–144 | — | — | ⬜ | *not described yet* |
| 10 | [`goodTuples`](10-goodTuples.md) | def | 147–158 | — | — | ⬜ | *not described yet* |
| 11 | [`mem_goodTuples`](11-mem_goodTuples.md) | lemma | 161–174 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `BlockIndex`, `BlockIndex.firstBlock`](12-BlockIndex-and-1-more.md) | definitions | 177–203 | — | — | ⬜ | *not described yet* |
| 13 | [`BlockIndex.nonempty_equiv_sum`](13-BlockIndex.nonempty_equiv_sum.md) | lemma | 206–223 | — | — | ⬜ | *not described yet* |
| 14 | [`BlockIndex.equivSum`](14-BlockIndex.equivSum.md) | def | 226–232 | — | — | ⬜ | *not described yet* |
| 15 | [`BlockIndex.equivSum_zero_apply`](15-BlockIndex.equivSum_zero_apply.md) | lemma | 235–239 | — | — | ⬜ | *not described yet* |
| 16 | [Short definitions: `instFintypeBlockIndex`, `decEqBlockIndex`](16-instFintypeBlockIndex-and-1-more.md) | definitions | 242–254 | — | — | ⬜ | *not described yet* |
| 17 | [`BlockIndex.card`](17-BlockIndex.card.md) | lemma | 257–261 | — | — | ⬜ | *not described yet* |
| 18 | [Short definitions: `ϱ`, `InitIndex`, `X`, `shape`, `RowIndex`, `Y`](18-fragment-and-5-more.md) | definitions | 264–299 | — | — | ⬜ | *not described yet* |
| 19 | [`card_rowIndex`](19-card_rowIndex.md) | lemma | 302–309 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `instance {u : Bool} {l : ℝ} [D.HasLogBound u D.r l] : D.Has…`, `basisNumber`, `paramW`, `entrySign`](20-instance-u-Bool-l-R-D.HasLogBound-u-D.r-l-D.Has-and-3-more.md) | definitions | 312–341 | — | — | ⬜ | *not described yet* |
| 21 | [`entrySign_eq_neg_one_pow`](21-entrySign_eq_neg_one_pow.md) | lemma | 344–360 | — | — | ⬜ | *not described yet* |
| 22 | [Short definitions: `signsW`, `chosenPlace`, `chosenGL`, `instance : Fintype (D.ChosenPlace i)`](22-signsW-and-3-more.md) | definitions | 363–385 | — | — | ⬜ | *not described yet* |
| 23 | [`goodTupleFamilies`](23-goodTupleFamilies.md) | def | 388–397 | — | — | ⬜ | *not described yet* |
| 24 | [`mem_goodTupleFamilies`](24-mem_goodTupleFamilies.md) | lemma | 400–413 | — | — | ⬜ | *not described yet* |
| 25 | [`e₀`](25-e0.md) | def | 416–428 | — | — | ⬜ | *not described yet* |
| 26 | [`isCentralProj_e₀`](26-isCentralProj_e0.md) | lemma | 431–443 | — | — | ⬜ | *not described yet* |
| 27 | [`hyperplaneSum_mul_e₀`](27-hyperplaneSum_mul_e0.md) | lemma | 446–473 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/LocalGL/Green/LabelCharacters.lean`](../../../../Lib/LocalGL/Green/LabelCharacters.lean/README.md) · [`src/New/Reduction/Data/LevelAndTwists.lean`](../../../Reduction/Data/LevelAndTwists.lean/README.md)

**Used by files:** [`src/New/Spanning/MainTerm/BadTypes.lean`](../../../Spanning/MainTerm/BadTypes.lean/README.md) · [`src/New/Spanning/MainTerm/EnergyEstimate.lean`](../../../Spanning/MainTerm/EnergyEstimate.lean/README.md) · [`src/New/UpperBound/Objects/LiftChains.lean`](../LiftChains.lean/README.md) · [`src/New/UpperBound/Objects/Parameters.lean`](../Parameters.lean/README.md)
<!-- /frag:index -->
