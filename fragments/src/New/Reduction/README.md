<!-- frag:readme dir src/New/Reduction -->
# `src/New/Reduction/`

<!-- frag:description -->
The spine of the proof: it reduces the theorem to a comparison of two bounds for one determinant, and takes the hard inputs from the other folders of `New`.

1. `Data` fixes the parameters, the scales $x\ll x_1\ll b$ and all sizes.
2. `Lattices` contains heights, colength and the abstract lower bound for a covolume.
3. `PrimeSums` defines the total remainder $\mathrm{rem}$, the quantity to be bounded.
4. `IntegralTargetForms` and `ShortAndEnough` give the upper bound (Theorems A and B). Theorem C, the lower bound, is in `New/Determinant`.
5. `MainInequality` compares them: $m\cdot\mathrm{rem}\leq f a(\log b)^5$.
6. `OneSidedBound`, with the criterion in `Zeros`, turns this into the non-vanishing of $L(s,\chi)$ for $\operatorname{Re}s\gt\tfrac12$.

Every page in this folder is explained. The inputs from the other folders of `New` and from `Lib` are not explained yet.
<!-- /frag:description -->

<!-- frag:index -->
| Entry | Type | Fragments | Reviewed | Avg health | Needs attention |
|---|---|---|---|---|---|
| [Data/](Data/README.md) | folder | 151 | 0/151 | 8.8/10 |  |
| [Lattices/](Lattices/README.md) | folder | 56 | 0/56 | 8.9/10 | 4 high risk |
| [Zeros/](Zeros/README.md) | folder | 35 | 0/35 | 8.9/10 | 1 high risk |
| [IntegralTargetForms.lean](IntegralTargetForms.lean/README.md) | file | 5 | 0/5 | 8.0/10 |  |
| [MainInequality.lean](MainInequality.lean/README.md) | file | 2 | 0/2 | 8.5/10 | 1 high risk |
| [OneSidedBound.lean](OneSidedBound.lean/README.md) | file | 10 | 0/10 | 9.2/10 | 2 high risk |
| [PrimeSums.lean](PrimeSums.lean/README.md) | file | 20 | 0/20 | 9.1/10 |  |
| [ShortAndEnough.lean](ShortAndEnough.lean/README.md) | file | 25 | 0/25 | 8.7/10 | 5 high risk |
<!-- /frag:index -->
