<!-- frag:readme file src/New/UpperBound/Objects/Rows.lean -->
# `src/New/UpperBound/Objects/Rows.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 948 · **Fragments:** 43 · **Reviewed:** 0/43 · **Source:** [Rows.lean](../../../../../../src/New/UpperBound/Objects/Rows.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–41 | — | — | ⬜ | *not described yet* |
| 2 | [`New.Shape.besselIndexEquiv`](02-New.Shape.besselIndexEquiv.md) | def | 44–56 | — | — | ⬜ | *not described yet* |
| 3 | [`instance {u : Bool} : D.HasLogBound u D.ϱ (D.logX / 2 + (if…`](03-instance-u-Bool-D.HasLogBound-u-D.-D.logX-2-if.md) | instance | 59–74 | — | — | ⬜ | *not described yet* |
| 4 | [`normQ_mem_and_notMem_of_mem_Q`](04-normQ_mem_and_notMem_of_mem_Q.md) | lemma | 77–92 | — | — | ⬜ | *not described yet* |
| 5 | [`levelPlaces`](05-levelPlaces.md) | def | 95–111 | — | — | ⬜ | *not described yet* |
| 6 | [`twistModulus`](06-twistModulus.md) | abbrev | 114–117 | — | — | ⬜ | *not described yet* |
| 7 | [`nonempty_modulus_places`](07-nonempty_modulus_places.md) | lemma | 120–131 | — | — | ⬜ | *not described yet* |
| 8 | [`chosenIdele`](08-chosenIdele.md) | def | 134–143 | — | — | ⬜ | *not described yet* |
| 9 | [Short theorems: `valued_chosenIdele`, `chosenIdele_apply_of_not_isChosen`](09-valued_chosenIdele-and-1-more.md) | theorems | 146–155 | — | — | ⬜ | *not described yet* |
| 10 | [Short definitions: `ideleA`, `piNIdele`](10-ideleA-and-1-more.md) | definitions | 158–165 | — | — | ⬜ | *not described yet* |
| 11 | [`isSplitSquarefree_piNIdele`](11-isSplitSquarefree_piNIdele.md) | lemma | 168–179 | — | — | ⬜ | *not described yet* |
| 12 | [Short definitions: `latticeScale`, `indexEquivY`](12-latticeScale-and-1-more.md) | definitions | 182–195 | — | — | ⬜ | *not described yet* |
| 13 | [`exists_space_isStd_of_le_and_gram_eq_of_lt`](13-exists_space_isStd_of_le_and_gram_eq_of_lt.md) | lemma | 198–260 | — | — | ⬜ | *not described yet* |
| 14 | [`spaceY`](14-spaceY.md) | def | 263–267 | — | — | ⬜ | *not described yet* |
| 15 | [Short theorems: `isStd_spaceY_of_le`, `spaceY_gram_eq`](15-isStd_spaceY_of_le-and-1-more.md) | theorems | 270–280 | — | — | ⬜ | *not described yet* |
| 16 | [`exists_spaceY_xFin_eq`](16-exists_spaceY_xFin_eq.md) | lemma | 283–292 | — | — | ⬜ | *not described yet* |
| 17 | [Short definitions: `isStd_spaceY_last`, `spaceW`, `principalForms`, `principalRep`, `goodForms`, `targetForms`, `targetDim`](17-isStd_spaceY_last-and-6-more.md) | definitions | 295–332 | — | — | ⬜ | *not described yet* |
| 18 | [`descentPair`](18-descentPair.md) | def | 335–361 | — | — | ⬜ | *not described yet* |
| 19 | [`inclY`](19-inclY.md) | abbrev | 364–384 | — | — | ⬜ | *not described yet* |
| 20 | [`liftTamePart_eq_of_mem_Q`](20-liftTamePart_eq_of_mem_Q.md) | lemma | 387–391 | — | — | ⬜ | *not described yet* |
| 21 | [`levelY`](21-levelY.md) | abbrev | 394–396 | — | — | ⬜ | *not described yet* |
| 22 | [`levelY_le_chosenLevel`](22-levelY_le_chosenLevel.md) | lemma | 399–402 | — | — | ⬜ | *not described yet* |
| 23 | [Short definitions: `LevelReductionsY`, `pointDatumY`, `thetaKernelY`, `chainTamePart`](23-LevelReductionsY-and-3-more.md) | definitions | 405–433 | — | — | ⬜ | *not described yet* |
| 24 | [`thetaKernelY_omega_pointDatumY_eq_smul`](24-thetaKernelY_omega_pointDatumY_eq_smul.md) | lemma | 436–498 | — | — | ⬜ | *not described yet* |
| 25 | [Short definitions: `instance : (D.spaceW D.m).IsStd`, `hasGap_signsY_paramW`](25-instance-D.spaceW-D.m-.IsStd-and-1-more.md) | definitions | 501–523 | — | — | ⬜ | *not described yet* |
| 26 | [`hasGap_paramW`](26-hasGap_paramW.md) | instance | 526–537 | — | — | ⬜ | *not described yet* |
| 27 | [`isCuspKernel_typeKernel_paramW`](27-isCuspKernel_typeKernel_paramW.md) | theorem | 540–551 | — | — | ⬜ | *not described yet* |
| 28 | [`instance {V : Space D.E D.RowIndex s} : Module.Finite ℂ (D.…`](28-instance-V-Space-D.E-D.RowIndex-s-Module.Finite-C-D.md) | instance | 554–560 | — | — | ⬜ | *not described yet* |
| 29 | [`card_Y_le`](29-card_Y_le.md) | lemma | 563–584 | — | — | ⬜ | *not described yet* |
| 30 | [`isHCParam_paramY`](30-isHCParam_paramY.md) | lemma | 587–628 | — | — | ⬜ | *not described yet* |
| 31 | [`card_rowIndex_sum_fin`](31-card_rowIndex_sum_fin.md) | lemma | 631–632 | — | — | ⬜ | *not described yet* |
| 32 | [`card_filter_basisNumber`](32-card_filter_basisNumber.md) | lemma | 635–644 | — | — | ⬜ | *not described yet* |
| 33 | [`paramW_lt_iff`](33-paramW_lt_iff.md) | lemma | 647–651 | — | — | ⬜ | *not described yet* |
| 34 | [`negCount_signsW`](34-negCount_signsW.md) | lemma | 654–663 | — | — | ⬜ | *not described yet* |
| 35 | [`sum_Ioo_posRank_columnCount_descentPair`](35-sum_Ioo_posRank_columnCount_descentPair.md) | lemma | 666–686 | — | — | ⬜ | *not described yet* |
| 36 | [`hcParameter_descentPair`](36-hcParameter_descentPair.md) | lemma | 689–752 | — | — | ⬜ | *not described yet* |
| 37 | [`descentCentres`](37-descentCentres.md) | def | 755–759 | — | — | ⬜ | *not described yet* |
| 38 | [Short theorems: `descentCentres_centre`, `sign_descentCentres`](38-descentCentres_centre-and-1-more.md) | theorems | 762–773 | — | — | ⬜ | *not described yet* |
| 39 | [`isParam_paramW`](39-isParam_paramW.md) | lemma | 776–804 | — | — | ⬜ | *not described yet* |
| 40 | [`hcParameter_descentPair_sub`](40-hcParameter_descentPair_sub.md) | lemma | 807–821 | — | — | ⬜ | *not described yet* |
| 41 | [`isParam_paramV`](41-isParam_paramV.md) | lemma | 824–873 | — | — | ⬜ | *not described yet* |
| 42 | [`paramsCorrespond_descentPair`](42-paramsCorrespond_descentPair.md) | lemma | 876–905 | — | — | ⬜ | *not described yet* |
| 43 | [`fitsParams_descentPair`](43-fitsParams_descentPair.md) | lemma | 908–948 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/Weil/Seesaw.lean`](../../../../Lib/Weil/Seesaw.lean/README.md) · [`src/New/UpperBound/Objects/AuxiliaryPair.lean`](../AuxiliaryPair.lean/README.md) · [`src/New/UpperBound/Objects/Columns.lean`](../Columns.lean/README.md) · [`src/New/UpperBound/Objects/Parameters.lean`](../Parameters.lean/README.md)

**Used by files:** [`src/New/Congruences/GaloisRepresentations/SelmerHypotheses.lean`](../../../Congruences/GaloisRepresentations/SelmerHypotheses.lean/README.md) · [`src/New/OneLift/ComparisonOperator/ExchangeData.lean`](../../../OneLift/ComparisonOperator/ExchangeData.lean/README.md) · [`src/New/Spanning/Bessel/FillingData.lean`](../../../Spanning/Bessel/FillingData.lean/README.md) · [`src/New/Spanning/Multiplicities/HeckeEigensystems.lean`](../../../Spanning/Multiplicities/HeckeEigensystems.lean/README.md) · [`src/New/Spanning/Unfolding/PoincareSeries.lean`](../../../Spanning/Unfolding/PoincareSeries.lean/README.md) · [`src/New/UpperBound/Divisibility/ColengthAtLevel.lean`](../../Divisibility/ColengthAtLevel.lean/README.md) · [`src/New/UpperBound/Objects/CharactersAtLevel.lean`](../CharactersAtLevel.lean/README.md) · [`src/New/UpperBound/Objects/RowChain.lean`](../RowChain.lean/README.md) · [`src/New/UpperBound/Seesaw/EdgePairEvaluation.lean`](../../Seesaw/EdgePairEvaluation.lean/README.md)
<!-- /frag:index -->
