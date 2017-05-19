Using `linearUpwind` for Lorenz model run and `exnerFoamCPinterpGrad` for Charney--Phillips, this is the result at t=3600s (a proper integration should run to t=18000s):

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesComparison.png]]

Perhaps not surprising that advection is more accurate for Lorenz.  Advection might also be responsible for the separation in the layer next to the ground.  I thought that this separation might be because we were enforcing a fixValue lower BC on thetaf.  So I tried the same test with calculated BCs:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/schaerWavesCPcalculatedBCs.png]]

There's still what looks like separation over the mountain but not in the lee, where errors are growing because of the reinforcing feedback with extrapolation onto the lower boundary.