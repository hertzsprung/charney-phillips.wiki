## A mountain and a basic terrain-following mesh

I've put a small mountain at the bottom of the domain (schaerCos, peakHeight=250m, halfWidth=125km, wavelength=40km).  I've also fixed the fvSchemes to use midPoint interpolation and gradients and, importantly, uncorrected snGrad schemes.  Results after two days, Lorenz (left), Charney--Phillips (right):

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/stripesMountainComparison.png]]

Again the computational mode is present only with Lorenz.  But there are some noticeable numerical errors near the ground with Charney--Phillips that will need investigating.  Also, a general cold bias is present in the Charney--Phillips model only.

And the same results but high-resolution (hence no dz-scale perturbation)

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/stripesMountainComparisonHiRes.png]]

I suspect that the warming at the bottom is another reinforcing feedback when grad(theta) is extrapolated to the lower boundary.  Here's a zoomed in version showing theta and thetaf:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/stripesMountainCPzoom.png]]

Yup! Changing top/bottom BCs to be fixedValue rather than calculated gives a better result (although maybe this is a cheat?)

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/stripesMountainCPnoBoundaryExtrapolation.png]]


## Rectangular domain with mesh distortions

We wonder whether this error is caused by lower boundary condition problems or by the non-orthogonal treatment of theta, or both.  To try to hone in on the problem, we'll do the same test with no mountain but use edgeGrading to distort the mesh.  In this test, the theta perturbation is not placed on model layers but in Cartesian coordinates, so the perturbation may span more than two model layers.

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/standingWaves-distortedMeshes.gif]]

With Charney--Phillips, a hot blob develops in the middle of the atmosphere.  The same blob is present though weaker in amplitude with a less distorted mesh.