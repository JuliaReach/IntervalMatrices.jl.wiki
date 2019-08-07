Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements

This release drops compatibility with Julia v0.6. It is compatible with Julia v1.0.

#### Features

* rename `norm` to `opnorm` and add 1-norm ([#17](https://github.com/JuliaReach/IntervalMatrices.jl/pull/17))
* function to split an interval matrices into a scalar matrix and a symmetric interval matrix ([#25](https://github.com/JuliaReach/IntervalMatrices.jl/pull/25))
* membership test of a scalar matrix on an interval interval matrix ([#31](https://github.com/JuliaReach/IntervalMatrices.jl/pull/31))
 
#### Bug fixes

* fix infinity matrix norm ([#17](https://github.com/JuliaReach/IntervalMatrices.jl/pull/17))

#### Enhancements

* parameterized matrix type in `IntervalMatrix` ([#16](https://github.com/JuliaReach/IntervalMatrices.jl/pull/16))