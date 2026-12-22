<!-- frag:readme file src/Lib/GaloisRep/Main/Defs.lean -->
# `src/Lib/GaloisRep/Main/Defs.lean`

<!-- frag:description -->
> TODO(agent): what this file is responsible for, its main entry points, and how data flows through it.
<!-- /frag:description -->

<!-- frag:index -->
**Language:** lean · **Lines:** 348 · **Fragments:** 13 · **Reviewed:** 0/13 · **Source:** [Defs.lean](../../../../../../src/Lib/GaloisRep/Main/Defs.lean)

| # | Fragment | Kind | Lines | Health | Risk | Reviewed | Summary |
|---|---|---|---|---|---|---|---|
| 1 | [Imports and module setup](01-imports.md) | imports | 2–59 | — | — | ⬜ | *not described yet* |
| 2 | [Short definitions: `Weight`, `heckePoly`, `HasHeckePolyAt`, `IsEigenform`, `IsSphericalOff`, `HasLabel`](02-Weight-and-5-more.md) | definitions | 62–112 | — | — | ⬜ | *not described yet* |
| 3 | [`jumps`](03-jumps.md) | def | 115–128 | — | — | ⬜ | *not described yet* |
| 4 | [`New.coeff_heckePoly`](04-New.coeff_heckePoly.md) | lemma | 131–154 | — | — | ⬜ | *not described yet* |
| 5 | [`New.HasHeckePolyAt.isMonicOfDegree`](05-New.HasHeckePolyAt.isMonicOfDegree.md) | lemma | 157–168 | — | — | ⬜ | *not described yet* |
| 6 | [`New.Weight.nodup_jumps`](06-New.Weight.nodup_jumps.md) | lemma | 171–186 | — | — | ⬜ | *not described yet* |
| 7 | [`FrobeniusDatum`](07-FrobeniusDatum.md) | structure | 189–218 | — | — | ⬜ | *not described yet* |
| 8 | [`mostFrobenii`](08-mostFrobenii.md) | def | 221–244 | — | — | ⬜ | *not described yet* |
| 9 | [`mostFrobeniiAt`](09-mostFrobeniiAt.md) | abbrev | 247–250 | — | — | ⬜ | *not described yet* |
| 10 | [Short theorems: `tendsto_mostFrobeniiAt`, `tendsto_place_mostFrobenii`, `eventually_mostFrobenii`](10-tendsto_mostFrobeniiAt-and-2-more.md) | theorems | 253–279 | — | — | ⬜ | *not described yet* |
| 11 | [`eventually_mostFrobenii_of_isOpenEmbedding`](11-eventually_mostFrobenii_of_isOpenEmbedding.md) | lemma | 282–312 | — | — | ⬜ | *not described yet* |
| 12 | [`dense_of_mostFrobenii`](12-dense_of_mostFrobenii.md) | lemma | 315–336 | — | — | ⬜ | *not described yet* |
| 13 | [`instance {g : Gal(Ω/E)} : NeBot (mostFrobeniiAt E g)`](13-instance-g-Gal-E-NeBot-mostFrobeniiAt-E-g.md) | instance | 339–348 | — | — | ⬜ | *not described yet* |

**Uses files:** [`src/Lib/ClassField/Global/Chebotarev.lean`](../../../ClassField/Global/Chebotarev.lean/README.md) · [`src/Lib/Weil/Unramified/SplitHecke.lean`](../../../Weil/Unramified/SplitHecke.lean/README.md)

**Used by files:** [`src/Lib/Adelic/AutomorphicForms/SmoothAlgebraicForms.lean`](../../../Adelic/AutomorphicForms/SmoothAlgebraicForms.lean/README.md) · [`src/Lib/ClassField/LocalDuality/CrystallineDuality.lean`](../../../ClassField/LocalDuality/CrystallineDuality.lean/README.md) · [`src/Lib/GaloisRep/KillingPolynomials.lean`](../../KillingPolynomials.lean/README.md) · [`src/Lib/GaloisRep/Main/LocalConditions.lean`](../LocalConditions.lean/README.md) · [`src/Lib/LocalGL/SphericalChainLemma.lean`](../../../LocalGL/SphericalChainLemma.lean/README.md) · [`src/New/Congruences/FirstOrder/KummerMaps.lean`](../../../../New/Congruences/FirstOrder/KummerMaps.lean/README.md)
<!-- /frag:index -->
