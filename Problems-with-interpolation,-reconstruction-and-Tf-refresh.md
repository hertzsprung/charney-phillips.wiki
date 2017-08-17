The way we've been approaching theta advection (in advective form) leads to a huge stencil and a lot of interpolation which acts to smear our the solution.  Let's consider an initial condition with a single horizontal face having Tf=1 and all other Tf=0.  The wind Uf=(1,0).  dx=dz=1.  We will take a single forward Euler timestep.  Here's the initial condition:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/4x4Mesh/initial.png]]

Let's do two experiments.  In the first experiment, we calculate `interp(grad(Tf))` and use it to calculate `Tf(n+1) = Tf(n) - dt * (Uf . interp(grad(Tf)))`.  The solution is unchanged because `grad(tf)` = (0,0) at the target face!

In the second experiment, we first refresh Tf: `Tf = |g.n| * Tf + (1-|g.n|) * interp(T)`.  T is `fvc::reconstruct()`ed using |g.n| weightings such that, on a uniform Cartesian mesh, T is the average of the Tf values immediately above and below.  After refreshing Tf, we perform the forward Euler advection step the same as the first experiment:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/4x4Mesh/withoutTfRefresh.png]]

`grad(Tf)` at the target face is (0,0) and so Tf=1 after a timestep: that is, nothing has been advected at the target face.  However, the `interp(grad(Tf))` generates non-zero Tf values for faces near the target face.  Refreshing Tf again spreads the solution out even further:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/4x4Mesh/withTfRefresh.png]]

The accompanying case is at [[https://github.com/hertzsprung/charney-phillips/tree/master/src/4x4mesh]].