## Arakawa & Konor 1996 heating

I've modified `ExnerFoamCP` to use the `fcfBilinearFit` scheme for theta_f advection and the `linearCP` scheme for reconstructing theta.  The first issue was that boundary values needed copying from theta_f to theta.  [This is now done](https://github.com/AtmosFOAM/AtmosFOAM/commit/26e9ea9b503c3602224b3a5cda455e8837194f59).

The next issue was that `linearCP` is doing something badly wrong on next to the upper boundary and something mildly wrong on the right-hand boundary:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/initialThetaReconstructionFaultyUpperBoundary.png]]

* The mild error was fixed by [setting the correct origin in the least squares reconstruction](https://github.com/AtmosFOAM/AtmosFOAM/commit/bcfa61660f6c404f8ffbdf093438fba2ce6f3c58)
* I think that the severe error might be due to strange stencils that have fewer or more than two points.  Rectangular cells should always have stencils with two points: top face and bottom face.

For example:

    stencil size 3 coeffs 4(0.333333333333 0.333333333333 0.333333333333 0) faceI 4(123 1267 92 121)

    stencil size 1 coeffs 4(0 0 2.36685830329e-06 0) faceI 4(1220 1331 1201 1219)

There are 8 stencils with size 1, 37 stencils with size 3.  The size-3 stencils are at side boundaries and the size-1 stencils are near the upper boundary.  This explains the theta values that are close to zero at the upper boundary.  I've checked that `gravity.unitFaceNormal()` is calculated correctly on boundary faces.  I'd screwed up accessing boundary values, [fixed now using `fieldAccess`](https://github.com/AtmosFOAM/AtmosFOAM/commit/490d70eddff12f2509e39b30131fd0932497a164).

Now that this is fixed, the results are much the same as they were with the old theta advection scheme.  D'oh!  Here's results at t=2000s, 3600s and 4400s, Charney--Phillips on the left, Lorenz on the right:

* [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/lorenzVersusCPheating2000s.png]]
* [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/lorenzVersusCPheating3600s.png]]
* [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/lorenzVersusCPheating4400s.png]]

So either the new advection scheme is *still* not accurate enough, or the problem is not related to theta advection.  My hunch is the latter.  I could try running some other tests: e.g. rising bubble or Schär gravity waves.

## Bryan and Fritsch 2002 rising bubble

Hilary already has the [Bryan and Fritsch 2002 rising bubble](https://doi.org/10.1175/1520-0493(2002)130<2917:ABSFMN>2.0.CO;2) test [set up in AtmosFOAM](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/run/warmBubble).
This is the rising bubble after t=1000s, Charney--Phillips on the left, Lorenz (with `linearUpwind` advection of momentum and theta) on the right:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/risingBubble.png]]

Not bad! :grinning: :tada: :+1: Some ringing around the trailing edges in Charney--Phillips.  Maybe this is due to the centred differencing?  To see how well centred differencing performed in the Lorenz model I've used `linear` divScheme for theta (momentum is still `linearUpwind`):

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/risingBubbleLorenzLinearAdvection.png]]

Comparing [old and new](https://github.com/AtmosFOAM/AtmosFOAM/commit/d7dc6a9ac567c79df8d0fd84c22eeb36df20f73b) versions of ExnerFoamCP we find that the old version worked just fine, perhaps even better, than the "improved" version:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/risingBubbleCPoriginalAdvection.png]]

### Rising "line"

Hilary suggested I change the initial theta profile to be just a single row instead of a circular bubble.  We hoped this might excite the Lorenz computational mode.  It didn't:

* Lorenz (linearUpwind) [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/risingLineLorenz.png]]
* Charney--Phillips (original advection) [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/risingLineCP.png]]
* Lorenz (linear) [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/risingLineLorenzLinear.png]]

Charney--Phillips with "improved" advection looks very similar.