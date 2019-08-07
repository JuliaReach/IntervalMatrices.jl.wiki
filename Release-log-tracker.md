Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This release drops compatibility with Julia v0.6. It is compatible with Julia v1.0.

#### Features

* rename `norm` to `opnorm` and add 1-norm ([#17](https://github.com/JuliaReach/IntervalMatrices.jl/pull/17))
* function to split an interval matrix into two scalar matrices ([#25](https://github.com/JuliaReach/IntervalMatrices.jl/pull/25))
* membership test of a scalar matrix in an interval interval matrix ([#31](https://github.com/JuliaReach/IntervalMatrices.jl/pull/31))
* function to sample a concrete matrix from an interval matrix ([#29](https://github.com/JuliaReach/IntervalMatrices.jl/pull/29))
* interval multiplication with interval matrix ([#35](https://github.com/JuliaReach/IntervalMatrices.jl/pull/35))
* `correction_hull` function (not exported) ([#32](https://github.com/JuliaReach/IntervalMatrices.jl/pull/32))
 
#### Bug fixes

* fix infinity matrix norm ([#17](https://github.com/JuliaReach/IntervalMatrices.jl/pull/17))

#### Enhancements

* parameterized matrix type in `IntervalMatrix` ([#16](https://github.com/JuliaReach/IntervalMatrices.jl/pull/16))
* faster `expm_overapproximation` ([#19](https://github.com/JuliaReach/IntervalMatrices.jl/pull/19))
* faster `quadratic_expansion` ([#18](https://github.com/JuliaReach/IntervalMatrices.jl/pull/18))