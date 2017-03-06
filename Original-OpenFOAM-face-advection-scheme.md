I've extracted the advection of theta_f from `ExnerFoamCP` into its own solver, [`advectiveFoamF`](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/applications/solvers/advection/advectiveFoam/advectiveFoamF).
The advection of `T_f` uses `U_f & fvc::interpolate(fvc::grad(Tf))` which is the simplest scheme we could think of.  The solver also includes "zeroing" code that sets values on vertical walls to zero to mimic a Charney--Phillips staggering.  This "zeroing" code can be enabled or disabled.

I tried comparing `advectiveFoamF` with the flux-form solver, [`advectionFoam`](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/applications/solvers/advection/advectionFoam) with linear interpolation.  These are the results from the Schär horizontal advection test without any orography at t=10000s:

Lorenz: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/cellcentre-linear-horizontal-advection.png]]

Charney--Phillips: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/face-horizontal-advection.png]]

These large errors can be avoided if we take out the "zeroing" code which converts between `T_f`, `b_f` and `b`.  Now the results from `advectiveFoamF` are comparable to `advectionFoam`:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/face-horizontal-advection-without-bf-zeroing.png]]

So let's see what the errors are associated with "zeroing" `b_f` on the side walls.  I've removed the advection and just done a single "round-trip" of the zeroing code on the initial tracer:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/zeroing_error.png]]

In summary, the "zeroing" code contributes to theta_f errors far more greatly than the simple advection scheme does.
Given these results, I've [had some further ideas on how to improve advection](https://github.com/hertzsprung/charney-phillips/wiki/Advection-on-faces).