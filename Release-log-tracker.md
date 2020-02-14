Here we collect the new features, bug fixes, etc. for the next release.

#### Announcements


#### Breaking changes

* 

#### Features

* Add inclusion between interval matrices ([#113](https://github.com/JuliaReach/IntervalMatrices.jl/pull/113))
* Implement scaling-and-squaring method ([#118](https://github.com/JuliaReach/IntervalMatrices.jl/pull/118), [#122](https://github.com/JuliaReach/IntervalMatrices.jl/pull/122))
* Add `IntervalMatrixPower` wrapper ([#121](https://github.com/JuliaReach/IntervalMatrices.jl/pull/121), [#132](https://github.com/JuliaReach/IntervalMatrices.jl/pull/132), [#130](https://github.com/JuliaReach/IntervalMatrices.jl/pull/130), [#134](https://github.com/JuliaReach/IntervalMatrices.jl/pull/134), [#140](https://github.com/JuliaReach/IntervalMatrices.jl/pull/140), [#141](https://github.com/JuliaReach/IntervalMatrices.jl/pull/141))
* Use `IntervalMatrixPower` wrapper in matrix exponential ([#123](https://github.com/JuliaReach/IntervalMatrices.jl/pull/123))
* Add `similar` constructor ([#128](https://github.com/JuliaReach/IntervalMatrices.jl/pull/128))
* Add `intersect` ([#129](https://github.com/JuliaReach/IntervalMatrices.jl/pull/129))
* Add interval matrix constructor from scalar matrix ([#142](https://github.com/JuliaReach/IntervalMatrices.jl/pull/142))
* Implement Horner scheme ([#144](https://github.com/JuliaReach/IntervalMatrices.jl/pull/144))
* Add function `diam_norm` to measure the diameter norm, or width, of an interval matrix ([#146](https://github.com/JuliaReach/IntervalMatrices.jl/pull/146))

#### Bug fixes

*

#### Enhancements

* Use `square` in `exp_overapproximation` ([#115](https://github.com/JuliaReach/IntervalMatrices.jl/pull/115))
* Faster `opnorm` ([#125](https://github.com/JuliaReach/IntervalMatrices.jl/pull/125)), ([#136](https://github.com/JuliaReach/IntervalMatrices.jl/pull/136))

#### Internal changes

* Simplify constructor usages ([#124](https://github.com/JuliaReach/IntervalMatrices.jl/pull/124))
* Outsource truncated exponential series ([#123](https://github.com/JuliaReach/IntervalMatrices.jl/pull/123))