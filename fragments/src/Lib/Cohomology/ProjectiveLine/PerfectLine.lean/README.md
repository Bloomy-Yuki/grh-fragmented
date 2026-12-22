<!-- frag:readme file src/Lib/Cohomology/ProjectiveLine/PerfectLine.lean -->
# `src/Lib/Cohomology/ProjectiveLine/PerfectLine.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 567 · **Fragments:** 25 · **Reviewed:** 0/25 · **Source:** [PerfectLine.lean](../../../../../../src/Lib/Cohomology/ProjectiveLine/PerfectLine.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–45 | — | — | ⬜ | *not described yet* |
| 2 | [`instance {C : Type 1} [Category C] {F A : AbFunctor C} [Has…`](02-instance-C-Type-1-Category-C-F-A-AbFunctor-C-Has.md) | instance | 48–55 | — | — | ⬜ | *not described yet* |
| 3 | [Short definitions: `monoidAlg`, `charTwist`, `discToTorus`, `evalZero`, `pointOrTorus`](03-monoidAlg-and-4-more.md) | definitions | 58–97 | — | — | ⬜ | *not described yet* |
| 4 | [Short theorems: `pointOrTorus_true`, `pointOrTorus_false`](04-pointOrTorus_true-and-1-more.md) | theorems | 100–103 | — | — | ⬜ | *not described yet* |
| 5 | [Short definitions: `tiltPointsSum`, `twoDiscs`](05-tiltPointsSum-and-1-more.md) | definitions | 106–114 | — | — | ⬜ | *not described yet* |
| 6 | [`gluing`](06-gluing.md) | abbrev | 117–127 | — | — | ⬜ | *not described yet* |
| 7 | [`evalZero_comp`](07-evalZero_comp.md) | lemma | 130–131 | — | — | ⬜ | *not described yet* |
| 8 | [Short definitions: `origin`, `projFirst`, `oneSub`](08-origin-and-2-more.md) | definitions | 134–156 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `charTwist_comp_evalZero`, `charTwist_comp_discToTorus`](09-charTwist_comp_evalZero-and-1-more.md) | theorems | 159–171 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `pointOrTorusTwist`, `discTwist`](10-pointOrTorusTwist-and-1-more.md) | definitions | 174–185 | — | — | ⬜ | *not described yet* |
| 11 | [`discTwist_comp_evalZero`](11-discTwist_comp_evalZero.md) | lemma | 188–190 | — | — | ⬜ | *not described yet* |
| 12 | [`oneSub_comp_gluing`](12-oneSub_comp_gluing.md) | lemma | 193–204 | — | — | ⬜ | *not described yet* |
| 13 | [`of_mabs_eq_single_nnabs`](13-of_mabs_eq_single_nnabs.md) | lemma | 207–211 | — | — | ⬜ | *not described yet* |
| 14 | [`instance : Mono gluing`](14-instance-Mono-gluing.md) | instance | 214–236 | — | — | ⬜ | *not described yet* |
| 15 | [`perfectRing_tensorLeft_tilt`](15-perfectRing_tensorLeft_tilt.md) | lemma | 239–245 | — | — | ⬜ | *not described yet* |
| 16 | [`subsingleton_H_freeAb_tiltPointsSum`](16-subsingleton_H_freeAb_tiltPointsSum.md) | lemma | 248–264 | — | — | ⬜ | *not described yet* |
| 17 | [`hasFlatBaseChange_freeAb_tiltPointsSum`](17-hasFlatBaseChange_freeAb_tiltPointsSum.md) | lemma | 267–283 | — | — | ⬜ | *not described yet* |
| 18 | [`pairProj`](18-pairProj.md) | def | 286–290 | — | — | ⬜ | *not described yet* |
| 19 | [`glueLinear`](19-glueLinear.md) | def | 293–302 | — | — | ⬜ | *not described yet* |
| 20 | [`bijective_glueLinear`](20-bijective_glueLinear.md) | lemma | 305–341 | — | — | ⬜ | *not described yet* |
| 21 | [Short theorems: `perfectRing_monoidAlg_nnrat`, `perfectRing_pointOrTorus`, `hasFlatBaseChange_freeAb_twoDiscs`, `hasFlatBaseChange_freeAb_tiltPointsSum_pointOrTorus`](21-perfectRing_monoidAlg_nnrat-and-3-more.md) | theorems | 344–367 | — | — | ⬜ | *not described yet* |
| 22 | [`isCohomEquiv_tensorCoeff_gluing`](22-isCohomEquiv_tensorCoeff_gluing.md) | lemma | 370–444 | — | — | ⬜ | *not described yet* |
| 23 | [`isCohomEquiv_gluing_tilt`](23-isCohomEquiv_gluing_tilt.md) | lemma | 447–456 | — | — | ⬜ | *not described yet* |
| 24 | [`isCohomEquiv_gluing_generic`](24-isCohomEquiv_gluing_generic.md) | lemma | 459–481 | — | — | ⬜ | *not described yet* |
| 25 | [`subsingleton_H_cokernel_gluing`](25-subsingleton_H_cokernel_gluing.md) | lemma | 484–567 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/PadicComparison/Primitive/PeriodCoefficients.lean`](../../../PadicComparison/Primitive/PeriodCoefficients.lean/README.md)

**Used by files:** [`src/Lib/Cohomology/ProjectiveLine/TiltedLineFormula.lean`](../TiltedLineFormula.lean/README.md)
<!-- /frag:index -->
