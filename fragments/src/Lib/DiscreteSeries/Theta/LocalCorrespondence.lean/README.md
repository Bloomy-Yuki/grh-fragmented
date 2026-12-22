<!-- frag:readme file src/Lib/DiscreteSeries/Theta/LocalCorrespondence.lean -->
# `src/Lib/DiscreteSeries/Theta/LocalCorrespondence.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 850 · **Fragments:** 26 · **Reviewed:** 0/26 · **Source:** [LocalCorrespondence.lean](../../../../../../src/Lib/DiscreteSeries/Theta/LocalCorrespondence.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–86 | — | — | ⬜ | *not described yet* |
| 2 | [`derivation_apply_prod`](02-derivation_apply_prod.md) | theorem | 89–105 | — | — | ⬜ | *not described yet* |
| 3 | [`derivation_prod_det`](03-derivation_prod_det.md) | theorem | 108–129 | — | — | ⬜ | *not described yet* |
| 4 | [`IsLayering`](04-IsLayering.md) | structure | 132–152 | — | — | ⬜ | *not described yet* |
| 5 | [`IsLayering.polarisation_prod_det`](05-IsLayering.polarisation_prod_det.md) | theorem | 155–187 | — | — | ⬜ | *not described yet* |
| 6 | [`IsLayering.isKHighest_and_isTermwiseHarmonic`](06-IsLayering.isKHighest_and_isTermwiseHarmonic.md) | theorem | 190–236 | — | — | ⬜ | *not described yet* |
| 7 | [`IsLayering.isJointHighest_prod_det`](07-IsLayering.isJointHighest_prod_det.md) | theorem | 239–263 | — | — | ⬜ | *not described yet* |
| 8 | [`IsLayering.isJointHighest_of_eq_prod_det`](08-IsLayering.isJointHighest_of_eq_prod_det.md) | theorem | 266–275 | — | — | ⬜ | *not described yet* |
| 9 | [`IsMatch.exists_isMatchedPair_of_relWeight_ne_zero`](09-IsMatch.exists_isMatchedPair_of_relWeight_ne_zero.md) | theorem | 278–301 | — | — | ⬜ | *not described yet* |
| 10 | [`IsMatch.exists_isMatchedPair_of_outer`](10-IsMatch.exists_isMatchedPair_of_outer.md) | theorem | 304–328 | — | — | ⬜ | *not described yet* |
| 11 | [Short definitions: `Layer`, `layerRow`, `layerCol`](11-Layer-and-2-more.md) | definitions | 331–347 | — | — | ⬜ | *not described yet* |
| 12 | [Short theorems: `varEquiv_layerRow_layerCol`, `sign_layerCol_eq`](12-varEquiv_layerRow_layerCol-and-1-more.md) | theorems | 350–363 | — | — | ⬜ | *not described yet* |
| 13 | [`IsMatch.isLayering`](13-IsMatch.isLayering.md) | theorem | 366–437 | — | — | ⬜ | *not described yet* |
| 14 | [`IsMatch.exists_isJointHarmonic`](14-IsMatch.exists_isJointHarmonic.md) | theorem | 440–473 | — | — | ⬜ | *not described yet* |
| 15 | [`New.Fischer.fockLaplacian_eq_zero_of_pderiv_eq_zero`](15-New.Fischer.fockLaplacian_eq_zero_of_pderiv_eq_zero.md) | theorem | 476–510 | — | — | ⬜ | *not described yet* |
| 16 | [`New.IsMatch.centredParam_lt_or_lt`](16-New.IsMatch.centredParam_lt_or_lt.md) | theorem | 513–528 | — | — | ⬜ | *not described yet* |
| 17 | [`New.Fischer.perpInDegree_ne_bot`](17-New.Fischer.perpInDegree_ne_bot.md) | theorem | 531–540 | — | — | ⬜ | *not described yet* |
| 18 | [`New.IsMatch.pderiv_eq_zero_of_lt_centredParam`](18-New.IsMatch.pderiv_eq_zero_of_lt_centredParam.md) | theorem | 543–555 | — | — | ⬜ | *not described yet* |
| 19 | [`New.IsJointHarmonic.howe_argument`](19-New.IsJointHarmonic.howe_argument.md) | theorem | 558–630 | — | — | ⬜ | *not described yet* |
| 20 | [`swap`](20-swap.md) | theorem | 633–669 | — | — | ⬜ | *not described yet* |
| 21 | [`map_integratedRep_dsKernel`](21-map_integratedRep_dsKernel.md) | theorem | 672–684 | — | — | ⬜ | *not described yet* |
| 22 | [`isDerivedAction_integratedRep`](22-isDerivedAction_integratedRep.md) | theorem | 687–696 | — | — | ⬜ | *not described yet* |
| 23 | [`re_inner_integratedRep_pos`](23-re_inner_integratedRep_pos.md) | theorem | 699–708 | — | — | ⬜ | *not described yet* |
| 24 | [`integratedRep_integratedRep_eq_self`](24-integratedRep_integratedRep_eq_self.md) | theorem | 711–746 | — | — | ⬜ | *not described yet* |
| 25 | [`integratedRep_oscRows_eq_zero`](25-integratedRep_oscRows_eq_zero.md) | theorem | 749–765 | — | — | ⬜ | *not described yet* |
| 26 | [`exists_bump_integratedRep_eq`](26-exists_bump_integratedRep_eq.md) | theorem | 768–850 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/DiscreteSeries/Rigidity/KernelFixes.lean`](../../Rigidity/KernelFixes.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/CasimirComparison.lean`](../CasimirComparison.lean/README.md) · [`src/Lib/DiscreteSeries/Theta/FockJointHarmonics.lean`](../FockJointHarmonics.lean/README.md) · [`src/Lib/Weil/Fock/OscillatorPair.lean`](../../../Weil/Fock/OscillatorPair.lean/README.md)

**Used by files:** [`src/Lib/Weil/Lift.lean`](../../../Weil/Lift.lean/README.md)
<!-- /frag:index -->
