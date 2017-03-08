I've modified `ExnerFoamCP` to use the `fcfBilinearFit` scheme for theta_f advection and the `linearCP` scheme for reconstructing theta.  The first issue was that boundary values needed copying from theta_f to theta.  [This is now done](https://github.com/AtmosFOAM/AtmosFOAM/commit/26e9ea9b503c3602224b3a5cda455e8837194f59).

The next issue was that `linearCP` is doing something badly wrong on next to the upper boundary and something mildly wrong on the right-hand boundary:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/initialThetaReconstructionFaultyUpperBoundary.png]]

* The mild error was fixed by [setting the correct origin in the least squares reconstruction](https://github.com/AtmosFOAM/AtmosFOAM/commit/bcfa61660f6c404f8ffbdf093438fba2ce6f3c58)
* I think that the severe error might be due to strange stencils that have fewer or more than two points.  Rectangular cells should always have stencils with two points: top face and bottom face.

For example:

    stencil size 3 coeffs 4(0.333333333333 0.333333333333 0.333333333333 0) faceI 4(123 1267 92 121)

    stencil size 1 coeffs 4(0 0 2.36685830329e-06 0) faceI 4(1220 1331 1201 1219)

There are 8 stencils with size 1, 37 stencils with size 3.  The size-3 stencils are at side boundaries and the size-1 stencils are near the upper boundary.  This explains the theta values that are close to zero at the upper boundary.  I've checked that `gravity.unitFaceNormal()` is calculated correctly on boundary faces.  Is 1e-12 too tight a tolerance?  Unlikely.  Or have I screwed up cell or face indexing somewhere?  More likely.