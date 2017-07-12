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

## Advection-only tests

Perhaps the errors seen in the animation above are due to advection errors?  Certainly we've seen bad results from advection-only experiments using the theta advection scheme from exnerFoamCPinterpGrad.  I've included the necessary schemes to plug into advectiveFoamF.  There is a domain decomposition that causes the tracer to virtually disappear when it is transported from the left-hand block to the right-hand block.  So I'm running in serial until that gets fixed.

T_diff errors on orthogonal mesh

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/cp-advection-interpGrad-orthogonal.png]]

Non-orthogonal mesh results are similar

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/cp-advection-interpGrad-nonorthogonal.png]]

This makes me question whether advection is really the cause of the problem seen in the dynamics test on edge graded meshes.

Trying the same test with `div(phi,T) Gauss linear` with advectionFoam (Lorenz staggering):

Orthogonal mesh

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/lorenz-advection-linear-orthogonal.png]]

Non-orthogonal mesh

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/lorenz-advection-linear-nonorthogonal.png]]

Errors are much smaller with advectionFoam compared to advectiveFoamF.

### Energy time series

Charney--Phillips with edge grading

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/CPedgeGradingEnergy.png]]

Lorenz with edge grading

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/LorenzEdgeGradingEnergy.png]]

Charney--Phillips orthogonal

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/CPorthogonalEnergy.png]]

Lorenz orthogonal

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/LorenzOrthogonalEnergy.png]]

## sum(T_diff) time series

Charney--Phillips

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/T_diff_globalSum-cp.png]]

Lorenz

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/T_diff_globalSum-lorenz.png]]

This suggests to me that we do indeed require conservative advection for Charney--Phillips.  In this advection test the advective form interpGrad scheme is warming up over time.

# Advection results were wrong!

This was because of a bug in the cell-to-face interpolation: `mag(Tf*g.unitFaceNormal())` (incorrect) is not the same as `Tf*mag(g.unitFaceNormal())` (correct) when `Tf` is negative.  The new results are with interpGrad and fvcReconstructCP.

On an orthogonal mesh with or without cell-to-face interpolation, conservation is perfect:

No cell-to-face interpolation: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfSimpleGradingInterpGradNoReconstruct.png]]

With fvcReconstructCP: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfSimpleGradingInterpGradFvcReconstructCP.png]]

On a non-orthogonal mesh with edgeGrading, conservation is not perfect but still very good without any cell-to-face interpolation:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfEdgeGradingInterpGradNoReconstruct.png]]

Conservation is worse again with fvcReconstructCP but, perhaps strangely, we lose mass instead of gaining mass as occurs in the exnerFoamCPinterpGrad test:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfEdgeGradingInterpGradFvcReconstructCP.png]]

Non-conservation is twice as bad when I halve the timestep from dt=25s to dt=12.5s.

## `linearCP` versus `fvcReconstructCP`

Results with `linearCP` are identical to those with `fvcReconstructCP`, at least for meshes without off-vertical faces.  I won't pursue linearCP any further for now.

## `fcfBilinearFit`

fcfBilinearFit ignores values on vertical faces, hence it isn't affected by the cell-to-face reconstruction step.  Although fcfBilinearFit might be more accurate than interpGrad (looks like it in the eyeball norm) it is perhaps not as good at conservation.

Orthogonal mesh: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfSimpleGradingFcfBilinearFitFvcReconstructCP.png]]

edgeGrading mesh: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfEdgeGradingFcfBilinearFitFvcReconstructCP.png]]