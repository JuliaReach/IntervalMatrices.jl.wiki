Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements


#### Breaking changes

* Rename `expm_..` functions to `exp_..` functions, following the convention in Base ([#104](https://github.com/JuliaReach/IntervalMatrices.jl/pull/104))
* `rand` with one argument, as in `rand(IntervalMatrix, n)`, now returns a square `n x n` interval matrix ([#106](https://github.com/JuliaReach/IntervalMatrices.jl/pull/106))

#### Features

* Function `square` to take the exact matrix square ([#80](https://github.com/JuliaReach/IntervalMatrices.jl/pull/80))
* Overload sum and product between interval matrices and `AbstractMatrix` ([#97](https://github.com/JuliaReach/IntervalMatrices.jl/pull/97))
* Add generic quadratic expansion, `αA + βA^2`, where `A` is an interval matrix and `α` and `β` are scalars ([#91](https://github.com/JuliaReach/IntervalMatrices.jl/pull/91))
* Add `scale` and in-place `scale!` functions for interval matrices ([#105](https://github.com/JuliaReach/IntervalMatrices.jl/pull/105))
* New interval matrix constructor from center and radii matrices ([#107](https://github.com/JuliaReach/IntervalMatrices.jl/pull/107))
* New constructor for identity interval matrices, `IntervalMatrix(Interval(1)*I, n)` ([#102](https://github.com/JuliaReach/IntervalMatrices.jl/pull/102))

#### Bug fixes

*

#### Enhancements

* Faster `square` function, using `IntervalArithmetic.pow` for faster evaluation of the power of an interval ([#92](https://github.com/JuliaReach/IntervalMatrices.jl/pull/92))
* Added `undef` initializer ([#103](https://github.com/JuliaReach/IntervalMatrices.jl/pull/103))
* Fix docs building with Travis CI ('#111](https://github.com/JuliaReach/IntervalMatrices.jl/pull/111))
