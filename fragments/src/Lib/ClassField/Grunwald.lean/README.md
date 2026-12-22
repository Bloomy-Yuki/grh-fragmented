<!-- frag:readme file src/Lib/ClassField/Grunwald.lean -->
# `src/Lib/ClassField/Grunwald.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 980 · **Fragments:** 28 · **Reviewed:** 0/28 · **Source:** [Grunwald.lean](../../../../../src/Lib/ClassField/Grunwald.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–82 | — | — | ⬜ | *not described yet* |
| 2 | [`exists_mem_ker_cyclotomicCharMod_smul_ne_of_forall_pow_ne`](02-exists_mem_ker_cyclotomicCharMod_smul_ne_of_forall_pow_ne.md) | lemma | 85–110 | — | — | ⬜ | *not described yet* |
| 3 | [`exists_nsmul_eq_zero_abelianLift_artinMap_eq_of_apply_principalIdele_eq_one`](03-exists_nsmul_eq_zero_abelianLift_artinMap_eq_of_apply_princi.md) | lemma | 113–164 | — | — | ⬜ | *not described yet* |
| 4 | [`locIdele_mem_idelesUnitOff_of_mem_or_v_eq_one`](04-locIdele_mem_idelesUnitOff_of_mem_or_v_eq_one.md) | lemma | 167–175 | — | — | ⬜ | *not described yet* |
| 5 | [`grunwald`](05-grunwald.md) | lemma | 178–276 | — | — | ⬜ | *not described yet* |
| 6 | [Short definitions: `QZChar.symmetrise`, `QZChar.ideleChar`](06-QZChar.symmetrise-and-1-more.md) | definitions | 279–290 | — | — | ⬜ | *not described yet* |
| 7 | [`QZChar.symmetrise_val_apply`](07-QZChar.symmetrise_val_apply.md) | lemma | 293–295 | — | — | ⬜ | *not described yet* |
| 8 | [`QZChar.abelianLift_symmetrise`](08-QZChar.abelianLift_symmetrise.md) | lemma | 298–308 | — | — | ⬜ | *not described yet* |
| 9 | [`QZChar.stepField`](09-QZChar.stepField.md) | abbrev | 311–332 | — | — | ⬜ | *not described yet* |
| 10 | [`instance : IsCMField (stepField χ)`](10-instance-IsCMField-stepField.md) | instance | 335–369 | — | — | ⬜ | *not described yet* |
| 11 | [`instance [CMType E] (χ : QZChar Gal(Ω/E)) : CMTypeOver E (s…`](11-instance-CMType-E-QZChar-Gal-E-CMTypeOver-E-s.md) | instance | 372–386 | — | — | ⬜ | *not described yet* |
| 12 | [`instance [h : HasPrimitiveRoot5040 E] : HasPrimitiveRoot504…`](12-instance-h-HasPrimitiveRoot5040-E-HasPrimitiveRoot504.md) | instance | 389–395 | — | — | ⬜ | *not described yet* |
| 13 | [`QZChar.not_dvd_differentIdeal_stepField`](13-QZChar.not_dvd_differentIdeal_stepField.md) | lemma | 398–412 | — | — | ⬜ | *not described yet* |
| 14 | [`range_intTrace_stepField_eq_top`](14-range_intTrace_stepField_eq_top.md) | lemma | 415–455 | — | — | ⬜ | *not described yet* |
| 15 | [`isStep_stepField`](15-isStep_stepField.md) | lemma | 458–520 | — | — | ⬜ | *not described yet* |
| 16 | [`New.Φ_algebraMap_eq_Φ_comap`](16-New.-_algebraMap_eq_-_comap.md) | lemma | 523–545 | — | — | ⬜ | *not described yet* |
| 17 | [`New.prod_Φ_eq_Φ_norm`](17-New.prod_-_eq_-_norm.md) | lemma | 548–571 | — | — | ⬜ | *not described yet* |
| 18 | [`New.nonempty_splittingChar_of_cmTypeOver`](18-New.nonempty_splittingChar_of_cmTypeOver.md) | lemma | 574–610 | — | — | ⬜ | *not described yet* |
| 19 | [`New.multiplicity_star_differentIdeal`](19-New.multiplicity_star_differentIdeal.md) | lemma | 613–641 | — | — | ⬜ | *not described yet* |
| 20 | [`New.multiplicity_differentIdeal_eq_ramificationIdx'_mul_of_not_dvd`](20-New.multiplicity_differentIdeal_eq_ramificationIdx-_mul_of_n.md) | lemma | 644–661 | — | — | ⬜ | *not described yet* |
| 21 | [`New.WeilData.log_valuation_j_of_star_eq`](21-New.WeilData.log_valuation_j_of_star_eq.md) | lemma | 664–685 | — | — | ⬜ | *not described yet* |
| 22 | [`New.nonempty_weilData_of_not_dvd_differentIdeal`](22-New.nonempty_weilData_of_not_dvd_differentIdeal.md) | lemma | 688–768 | — | — | ⬜ | *not described yet* |
| 23 | [`New.GaloisRep.IsStepOfLocalChar`](23-New.GaloisRep.IsStepOfLocalChar.md) | structure | 771–803 | — | — | ⬜ | *not described yet* |
| 24 | [`New.GaloisRep.apply_eq_one_of_natCast_mem_asIdeal`](24-New.GaloisRep.apply_eq_one_of_natCast_mem_asIdeal.md) | lemma | 806–817 | — | — | ⬜ | *not described yet* |
| 25 | [`New.GaloisRep.IsGrunwaldChar`](25-New.GaloisRep.IsGrunwaldChar.md) | structure | 820–838 | — | — | ⬜ | *not described yet* |
| 26 | [`New.GaloisRep.exists_isGrunwaldChar`](26-New.GaloisRep.exists_isGrunwaldChar.md) | lemma | 841–891 | — | — | ⬜ | *not described yet* |
| 27 | [`New.GaloisRep.exists_isStepOfLocalChar`](27-New.GaloisRep.exists_isStepOfLocalChar.md) | lemma | 894–968 | — | — | ⬜ | *not described yet* |
| 28 | [`New.GaloisRep.exists_step_of_local_char`](28-New.GaloisRep.exists_step_of_local_char.md) | lemma | 971–980 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/CMSplittingCharacters.lean`](../Global/CMSplittingCharacters.lean/README.md) · [`src/Lib/ClassField/Global/Chebotarev.lean`](../Global/Chebotarev.lean/README.md) · [`src/Lib/ClassField/Global/ExistenceTheorem.lean`](../Global/ExistenceTheorem.lean/README.md) · [`src/Lib/GaloisRep/BaseChange/CommutingHeckeFamilies.lean`](../../GaloisRep/BaseChange/CommutingHeckeFamilies.lean/README.md) · [`src/Lib/General/NumberTheory/CMFields.lean`](../../General/NumberTheory/CMFields.lean/README.md) · [`src/Lib/General/NumberTheory/FrobeniusOrbits.lean`](../../General/NumberTheory/FrobeniusOrbits.lean/README.md)

**Used by files:** [`src/Lib/GaloisRep/Main/QuadraticStep.lean`](../../GaloisRep/Main/QuadraticStep.lean/README.md)
<!-- /frag:index -->
