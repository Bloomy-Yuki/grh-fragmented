<!-- frag:readme file src/New/Reduction/IntegralTargetForms.lean -->
# `src/New/Reduction/IntegralTargetForms.lean`

<!-- frag:description -->
Makes the space of target forms a twisted lattice (`New.Data.targetLattice`). The target has no evident integral structure of its own, so a target form $y$ is called integral at $\iota\mid l$ if its lifts are:

$$\Theta_\vartheta\,y\ \text{is integral at}\ \iota\ \text{for all}\ m\text{-fold twists}\ \vartheta\ \text{of level prime to}\ l .$$
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 129 · **Fragments:** 5 · **Reviewed:** 0/5 · **Source:** [IntegralTargetForms.lean](../../../../../src/New/Reduction/IntegralTargetForms.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–33 | 8/10 | low | ⬜ | Header: the target forms are made into a twisted lattice through the chains of m theta lifts. |
| 2 | [Short theorems: `levelOf_lastResidueLevel_le_chosenLevel`, `classAut_lastResidueLevel_eq_bot`](02-levelOf_lastResidueLevel_le_chosenLevel-and-1-more.md) | theorems | 36–57 | 8/10 | medium | ⬜ | The level of the lifted forms lies in the chosen principal level, so its stabilisers in the rational group are trivial. |
| 3 | [`targetLattice`](03-targetLattice.md) | def | 60–88 | 7/10 | medium | ⬜ | Definition of the twisted lattice of target forms: maps are the chains of lifts Θ_ϑ, integrality is that of lifted form… |
| 4 | [Short theorems: `mem_integralVectors_targetLattice`, `normSqAt_targetLattice`, `volume_targetLattice`](04-mem_integralVectors_targetLattice-and-2-more.md) | theorems | 91–117 | 8/10 | medium | ⬜ | Integral vectors, conjugate norms and volumes of the target lattice are given by the lifts Θ_ϑ. |
| 5 | [`injective_lift_targetLattice`](05-injective_lift_targetLattice.md) | lemma | 120–129 | 9/10 | medium | ⬜ | For every m-fold twist, the chain of lifts is injective on the target forms. |

**Uses files:** [`src/New/Determinant/Chain/NormOfChain.lean`](../../Determinant/Chain/NormOfChain.lean/README.md) · [`src/New/Reduction/Lattices/TwistedLattice.lean`](../Lattices/TwistedLattice.lean/README.md)

**Used by files:** [`src/New/Determinant/Twist/LongForms.lean`](../../Determinant/Twist/LongForms.lean/README.md) · [`src/New/Reduction/ShortAndEnough.lean`](../ShortAndEnough.lean/README.md)
<!-- /frag:index -->
