<!-- frag:readme file src/Lib/Shimura/Uniformisation/BallModel.lean -->
# `src/Lib/Shimura/Uniformisation/BallModel.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 1042 · **Fragments:** 27 · **Reviewed:** 0/27 · **Source:** [BallModel.lean](../../../../../../src/Lib/Shimura/Uniformisation/BallModel.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–65 | — | — | ⬜ | *not described yet* |
| 2 | [`New.ThetaTori.PeriodMap.isSignedFrameFor`](02-New.ThetaTori.PeriodMap.isSignedFrameFor.md) | lemma | 68–126 | — | — | ⬜ | *not described yet* |
| 3 | [`AnalyticFamily`](03-AnalyticFamily.md) | structure | 129–176 | — | — | ⬜ | *not described yet* |
| 4 | [`eventually_isUnit_of_analyticAt_of_apply_ne_zero`](04-eventually_isUnit_of_analyticAt_of_apply_ne_zero.md) | lemma | 179–194 | — | — | ⬜ | *not described yet* |
| 5 | [`AnalyticFamily.exists_analytic_thetaCoord`](05-AnalyticFamily.exists_analytic_thetaCoord.md) | lemma | 197–295 | — | — | ⬜ | *not described yet* |
| 6 | [`ballPeriod`](06-ballPeriod.md) | def | 298–330 | — | — | ⬜ | *not described yet* |
| 7 | [Short definitions: `positiveBall`, `formReflection`](07-positiveBall-and-1-more.md) | definitions | 333–344 | — | — | ⬜ | *not described yet* |
| 8 | [`exists_eq_formReflection`](08-exists_eq_formReflection.md) | lemma | 347–371 | — | — | ⬜ | *not described yet* |
| 9 | [`re_form_lt_of_mem_positiveBall`](09-re_form_lt_of_mem_positiveBall.md) | lemma | 374–398 | — | — | ⬜ | *not described yet* |
| 10 | [`ballFormAt`](10-ballFormAt.md) | def | 401–418 | — | — | ⬜ | *not described yet* |
| 11 | [`ballFormAt_ballPeriod`](11-ballFormAt_ballPeriod.md) | lemma | 421–436 | — | — | ⬜ | *not described yet* |
| 12 | [`exists_form_along_ballPeriod`](12-exists_form_along_ballPeriod.md) | lemma | 439–525 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `_root_.Set.Nonempty.exists_retraction`, `injective_of_re_pos`](13-_root_.Set.Nonempty.exists_retraction-and-1-more.md) | theorems | 528–542 | — | — | ⬜ | *not described yet* |
| 14 | [`re_comp_symm_apply_self_pos`](14-re_comp_symm_apply_self_pos.md) | lemma | 545–554 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `hasFDerivAt_ballPeriod`, `finrank_realVectors_eq_finrank_ballFibre`](15-hasFDerivAt_ballPeriod-and-1-more.md) | theorems | 557–573 | — | — | ⬜ | *not described yet* |
| 16 | [`isPeriodMap_formReflection_of_apply_eq_ballPeriod`](16-isPeriodMap_formReflection_of_apply_eq_ballPeriod.md) | lemma | 576–588 | — | — | ⬜ | *not described yet* |
| 17 | [`exists_analyticFamily_positiveBall`](17-exists_analyticFamily_positiveBall.md) | lemma | 591–687 | — | — | ⬜ | *not described yet* |
| 18 | [`exists_ball_chart`](18-exists_ball_chart.md) | lemma | 690–729 | — | — | ⬜ | *not described yet* |
| 19 | [`exists_charpoly_roots_eq_erase`](19-exists_charpoly_roots_eq_erase.md) | lemma | 732–751 | — | — | ⬜ | *not described yet* |
| 20 | [`AnalyticFamily.ballPoint`](20-AnalyticFamily.ballPoint.md) | def | 754–761 | — | — | ⬜ | *not described yet* |
| 21 | [`AnalyticFamily.heckeTranslate`](21-AnalyticFamily.heckeTranslate.md) | def | 764–802 | — | — | ⬜ | *not described yet* |
| 22 | [`AnalyticFamily.exists_ballPoint_eq`](22-AnalyticFamily.exists_ballPoint_eq.md) | lemma | 805–841 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `fibreEnd`, `ballEnd`](23-fibreEnd-and-1-more.md) | definitions | 844–861 | — | — | ⬜ | *not described yet* |
| 24 | [`det_one_sub_smul_ballEnd`](24-det_one_sub_smul_ballEnd.md) | lemma | 864–886 | — | — | ⬜ | *not described yet* |
| 25 | [`eval_localTerm_eq_mul_det`](25-eval_localTerm_eq_mul_det.md) | lemma | 889–917 | — | — | ⬜ | *not described yet* |
| 26 | [`IsBallFamily`](26-IsBallFamily.md) | structure | 920–945 | — | — | ⬜ | *not described yet* |
| 27 | [`exists_isBallFamily`](27-exists_isBallFamily.md) | theorem | 948–1042 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Shimura/ThetaModuli/PELThetaTori.lean`](../../ThetaModuli/PELThetaTori.lean/README.md) · [`src/Lib/Shimura/Transfer/MarkedPairs.lean`](../../Transfer/MarkedPairs.lean/README.md)

**Used by files:** [`src/Lib/Shimura/Uniformisation/TorusModel.lean`](../TorusModel.lean/README.md)
<!-- /frag:index -->
