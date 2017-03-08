I've modified `ExnerFoamCP` to use the `fcfBilinearFit` scheme for theta_f advection and the `linearCP` scheme for reconstructing theta.  The first issue was that boundary values needed copying from theta_f to theta.  [This is now done](https://github.com/AtmosFOAM/AtmosFOAM/commit/26e9ea9b503c3602224b3a5cda455e8837194f59).

The next issue was that `linearCP` is doing something badly wrong on next to the upper boundary and something mildly wrong on the right-hand boundary:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/initialThetaReconstructionFaultyUpperBoundary.png]]

The mild error was fixed by [setting the correct origin in the least squares reconstruction](https://github.com/AtmosFOAM/AtmosFOAM/commit/bcfa61660f6c404f8ffbdf093438fba2ce6f3c58).