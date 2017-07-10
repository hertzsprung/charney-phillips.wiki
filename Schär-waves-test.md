Using `linearUpwind` for Lorenz model run and `exnerFoamCPinterpGrad` for Charney--Phillips, this is the result at t=3600s (a proper integration should run to t=18000s):

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesComparison.png]]

Perhaps not surprising that advection is more accurate for Lorenz.  Advection might also be responsible for the separation in the layer next to the ground.  I thought that this separation might be because we were enforcing a fixValue lower BC on thetaf.  So I tried the same test with calculated BCs:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesCPcalculatedBCs.png]]

There's still what looks like separation over the mountain but not in the lee, where errors are growing because of the reinforcing feedback with extrapolation onto the lower boundary.

## Using Schär waves to exist the computational mode

It looks as if the computational mode is (weakly) excited using u=0.5ms^-1 and coarser grid spacings of, e.g. dz=1km.   All results at t=7200s:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesUnperturbed30.png]]

This is less visible at dz=666m and dz=500m:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesUnperturbed45.png]]

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesUnperturbed60.png]]

### With a perturbation

Same test results but with an initial perturbation like this:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesPerturbedInitial.png]]

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesPerturbed30.png]]

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesPerturbed45.png]]

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesPerturbed60.png]]