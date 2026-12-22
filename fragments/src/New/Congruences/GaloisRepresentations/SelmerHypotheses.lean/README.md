<!-- frag:readme file src/New/Congruences/GaloisRepresentations/SelmerHypotheses.lean -->
# `src/New/Congruences/GaloisRepresentations/SelmerHypotheses.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 799 · **Fragments:** 40 · **Reviewed:** 0/40 · **Source:** [SelmerHypotheses.lean](../../../../../../src/New/Congruences/GaloisRepresentations/SelmerHypotheses.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [`instance : CMFieldWithRoot5040 D.E`](02-instance-CMFieldWithRoot5040-D.E.md) | instance | 62–65 | — | — | ⬜ | *not described yet* |
| 3 | [`_root_.New.Data.algebraMap_mem_cycloField`](03-_root_.New.Data.algebraMap_mem_cycloField.md) | lemma | 68–70 | — | — | ⬜ | *not described yet* |
| 4 | [Short definitions: `AbsGal`, `placesAboveM`, `badPlaces`](04-AbsGal-and-2-more.md) | definitions | 73–88 | — | — | ⬜ | *not described yet* |
| 5 | [`placesDividing_union_subset_badPlaces`](05-placesDividing_union_subset_badPlaces.md) | lemma | 91–101 | — | — | ⬜ | *not described yet* |
| 6 | [Short theorems: `_root_.New.Data.IsChosen.mem_placesAboveM`, `star_mem_placesAboveM`](06-_root_.New.Data.IsChosen.mem_placesAboveM-and-1-more.md) | theorems | 104–115 | — | — | ⬜ | *not described yet* |
| 7 | [`norm_natCast_le_norm_sub_of_pow_eq_one`](07-norm_natCast_le_norm_sub_of_pow_eq_one.md) | lemma | 118–126 | — | — | ⬜ | *not described yet* |
| 8 | [Short theorems: `continuous_cyclotomicInv`, `cyclotomicInv_frob`](08-continuous_cyclotomicInv-and-1-more.md) | theorems | 129–141 | — | — | ⬜ | *not described yet* |
| 9 | [`_root_.New.Data.TameChar.invAvatar`](09-_root_.New.Data.TameChar.invAvatar.md) | def | 144–152 | — | — | ⬜ | *not described yet* |
| 10 | [`avatar_conjGal_mul_frob`](10-avatar_conjGal_mul_frob.md) | lemma | 155–194 | — | — | ⬜ | *not described yet* |
| 11 | [`avatar_conjGal_mul_avatar`](11-avatar_conjGal_mul_avatar.md) | lemma | 197–218 | — | — | ⬜ | *not described yet* |
| 12 | [`isLabelledAt_avatar`](12-isLabelledAt_avatar.md) | lemma | 221–253 | — | — | ⬜ | *not described yet* |
| 13 | [Short theorems: `New.Data.TameChar.tamePart_eq_one_of_isChosen`, `New.Data.isChosen_levelPlaces_chosenPlace`](13-New.Data.TameChar.tamePart_eq_one_of_isChosen-and-1-more.md) | theorems | 256–278 | — | — | ⬜ | *not described yet* |
| 14 | [`New.Selmer.isChosen_chosenPlace`](14-New.Selmer.isChosen_chosenPlace.md) | lemma | 281–290 | — | — | ⬜ | *not described yet* |
| 15 | [`IsConjSelfDual`](15-IsConjSelfDual.md) | structure | 293–326 | — | — | ⬜ | *not described yet* |
| 16 | [`twistError`](16-twistError.md) | def | 329–335 | — | — | ⬜ | *not described yet* |
| 17 | [`selmerCocycles`](17-selmerCocycles.md) | def | 338–345 | — | — | ⬜ | *not described yet* |
| 18 | [`IsTwistedLattice`](18-IsTwistedLattice.md) | structure | 348–367 | — | — | ⬜ | *not described yet* |
| 19 | [`IsTwistedLattice.cyclotomicChar_eq_one`](19-IsTwistedLattice.cyclotomicChar_eq_one.md) | lemma | 370–376 | — | — | ⬜ | *not described yet* |
| 20 | [Short definitions: `HasTwistedLattice`, `crystallineSelmerLength`](20-HasTwistedLattice-and-1-more.md) | definitions | 379–395 | — | — | ⬜ | *not described yet* |
| 21 | [`HasDivisibleSelmerLengthLe`](21-HasDivisibleSelmerLengthLe.md) | def | 398–408 | — | — | ⬜ | *not described yet* |
| 22 | [`length_selmerCocycles_le_crystallineSelmerLength`](22-length_selmerCocycles_le_crystallineSelmerLength.md) | lemma | 411–432 | — | — | ⬜ | *not described yet* |
| 23 | [`HasDivisibleSelmerLengthLe.hasTwistedLattice`](23-HasDivisibleSelmerLengthLe.hasTwistedLattice.md) | lemma | 435–441 | — | — | ⬜ | *not described yet* |
| 24 | [`HasDivisibleSelmerLengthLe.mono`](24-HasDivisibleSelmerLengthLe.mono.md) | lemma | 444–451 | — | — | ⬜ | *not described yet* |
| 25 | [`IsConjSelfDualOfLevel`](25-IsConjSelfDualOfLevel.md) | structure | 454–465 | — | — | ⬜ | *not described yet* |
| 26 | [`IsMainSummandLike`](26-IsMainSummandLike.md) | structure | 468–500 | — | — | ⬜ | *not described yet* |
| 27 | [`IsMainSummandLike.eventually_span_eq_top_and_exists_eq_smul_one`](27-IsMainSummandLike.eventually_span_eq_top_and_exists_eq_smul_.md) | theorem | 503–515 | — | — | ⬜ | *not described yet* |
| 28 | [`IsMainSummandLike.eventually_eq_bot_or_eq_top`](28-IsMainSummandLike.eventually_eq_bot_or_eq_top.md) | theorem | 518–526 | — | — | ⬜ | *not described yet* |
| 29 | [`IsMainSummandLike.eventually_lattice_unique`](29-IsMainSummandLike.eventually_lattice_unique.md) | theorem | 529–552 | — | — | ⬜ | *not described yet* |
| 30 | [`normalizingAvatar`](30-normalizingAvatar.md) | abbrev | 555–578 | — | — | ⬜ | *not described yet* |
| 31 | [`normalizingAvatar_eq_of_isFrob_inv`](31-normalizingAvatar_eq_of_isFrob_inv.md) | lemma | 581–604 | — | — | ⬜ | *not described yet* |
| 32 | [Short definitions: `normalisedRep`, `scaledTypePoly`](32-normalisedRep-and-1-more.md) | definitions | 607–622 | — | — | ⬜ | *not described yet* |
| 33 | [`IsLiftSetting`](33-IsLiftSetting.md) | structure | 625–651 | — | — | ⬜ | *not described yet* |
| 34 | [Short definitions: `typeProjection`, `HasLiftTrace`](34-typeProjection-and-1-more.md) | definitions | 654–665 | — | — | ⬜ | *not described yet* |
| 35 | [`IsMainSummand`](35-IsMainSummand.md) | def | 668–680 | — | — | ⬜ | *not described yet* |
| 36 | [`IsRepOfType`](36-IsRepOfType.md) | structure | 683–693 | — | — | ⬜ | *not described yet* |
| 37 | [Short theorems: `IsLiftSetting.card_le`, `IsLiftSetting.isChosen_chosenPlace`, `IsLiftSetting.isSymmetric_typeProjection`](37-IsLiftSetting.card_le-and-2-more.md) | theorems | 696–746 | — | — | ⬜ | *not described yet* |
| 38 | [`IsLiftSetting.typeProjection_eq_self_of_mem_range`](38-IsLiftSetting.typeProjection_eq_self_of_mem_range.md) | lemma | 749–755 | — | — | ⬜ | *not described yet* |
| 39 | [`IsLiftSetting.range_typeProjection_mem_invtSubmodule`](39-IsLiftSetting.range_typeProjection_mem_invtSubmodule.md) | lemma | 758–782 | — | — | ⬜ | *not described yet* |
| 40 | [`frequently_isSplit_notMem_places`](40-frequently_isSplit_notMem_places.md) | lemma | 785–799 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/GaloisRep/LocalGlobal/LabelCompatibility.lean`](../../../../Lib/GaloisRep/LocalGlobal/LabelCompatibility.lean/README.md) · [`src/Lib/GaloisRep/Main/DivisibleSelmerModules.lean`](../../../../Lib/GaloisRep/Main/DivisibleSelmerModules.lean/README.md) · [`src/New/Congruences/LocalLoss/Basic.lean`](../../LocalLoss/Basic.lean/README.md) · [`src/New/OneLift/TestedForms.lean`](../../../OneLift/TestedForms.lean/README.md) · [`src/New/UpperBound/Objects/Rows.lean`](../../../UpperBound/Objects/Rows.lean/README.md)

**Used by files:** [`src/New/Congruences/FirstOrder/HeckeStrings.lean`](../../FirstOrder/HeckeStrings.lean/README.md) · [`src/New/Congruences/GaloisRepresentations/AttachedRepresentations.lean`](../AttachedRepresentations.lean/README.md) · [`src/New/Congruences/LocalLoss/LocalLattices.lean`](../../LocalLoss/LocalLattices.lean/README.md) · [`src/New/Congruences/Selmer/ClassSums.lean`](../../Selmer/ClassSums.lean/README.md) · [`src/New/OneLift/HeckeValues/TwistedValueHeights.lean`](../../../OneLift/HeckeValues/TwistedValueHeights.lean/README.md)
<!-- /frag:index -->
