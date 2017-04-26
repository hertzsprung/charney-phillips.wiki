This is the other test from the [Arakawa & Konor 1996](https://doi.org/10.1175/1520-0493(1996)124%3C0511:VDOTPE%3E2.0.CO;2) paper in which two standing waves are imposed on the theta profile at adjacent model layers.  I am trying to recreate this test in OpenFOAM.  So far, both `ExnerFoamH` and `ExnerFoamCP` crash after around 350s.  `ExnerFoamH` develops problems in the two cells next to the boundaries:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/stripesLorenz.png]]

`ExnerFoamCP` doesn't have this problem but does have issues next to the upper and lower boundaries:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/stripesCharneyPhillips.png]]

Looking into the Charney--Phillips variant closer it looks like the 0/theta profile is getting mangled by ExnerFoamCP before integration even starts.  This is the 0/theta just before running `ExnerFoamCP`:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/initialThetaBeforeExnerFoamCP.png]]

But after `ExnerFoamCP` runs, 0/theta looks like this:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/initialThetaAfterExnerFoamCP.png]]

This makes me wonder if the interpolation from thetaf to theta is doing something wrong at the boundaries?  It could certainly explain the theta_diff field that is seen before the model crashes.

## Fixing `sumFields`

The `sumFields` app is used to add the theta anomalies to the background theta profile, but [it wasn't summing boundary values correctly](https://github.com/AtmosFOAM/AtmosFOAM-tools/commit/216f5f7c327f919f15990d893e3b70bf87ff5a0c).