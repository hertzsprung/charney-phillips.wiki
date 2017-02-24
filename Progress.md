# Generalised Charney--Phillips formulation
The idea of the generalised formulation is to store zero values at faces that oriented vertically.  In order to do this, we dot the unit vector of gravity with the unit normal of each face, then multiply by the value of theta to obtain a prognostic variable, `b_f`:

    b_f = theta_f * ghat . n

We can reconstruct theta at cell centres like this:

    theta = reconstruct(b_f * |S_f|) . ghat

And recover theta_f like this:

    theta_f = |b_f| + (1-|ghat|) * interpolate(theta)

We intend to advect `theta_f` by some means.  We cannot advect `b_f` directly because a value of `b_f` depends on the angle of the face.

# Arakawa & Konor 1996 single-layer heating

We have implemented the generalised Charney--Phillips formulation in an OpenFOAM model of the Euler equations.  We wanted to compare results on a uniform 2D mesh, so we chose to reproduce the Arakawa and Konor 1996 radiative heating test on an x--z plane.  We tested using ExnerFoamH (the Lorenz variant of the model from Weller and Shahrokhi 2014), and ExnerFoamCP (the Charney--Phillips variant that is being developed).  The mesh has 16x40 cells.  I tried applying uniform heating across the entire layer 37 (near the ground), and also in a central block of cells only.  The test integrates successfully over two days using ExnerFoamH.  A grid-scale error is apparent when the heating is applied to the central block of cells:

This error might well be the Lorenz computational mode.  I tried the same test using ExnerFoamCP but the test crashes before two days.  Positive theta errors in the stratosphere are apparent after just a few timesteps:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/lorenz-heating-theta-diff.png]]

<blockquote class="twitter-tweet" data-lang="en"><p lang="en" dir="ltr">Comparing Charney–Phillips (left) and Lorenz (right) with 1-layer heating.  C–P avoids Lorenz mode but has severe errors aloft… more to fix! <a href="https://t.co/X5BQcIcUSB">pic.twitter.com/X5BQcIcUSB</a></p>&mdash; James Shaw (@hertzsprrrung) <a href="https://twitter.com/hertzsprrrung/status/824289208441458688">January 25, 2017</a></blockquote>
<script async src="//platform.twitter.com/widgets.js" charset="utf-8"></script>

Grid-scale errors are visible in the theta_f field by t=3200s:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/cp-heating-theta-diff-3200s.png]]

We wondered whether this problem was due to inaccurate advection of theta_f.  So we thought we should investigate the advection scheme that was being used inside the Euler solver, ExnerFoamCP.

# Advection of theta_f
I've extracted the advection of theta_f into its own solver, [`advectiveFoamF`](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/applications/solvers/advection/advectiveFoam/advectiveFoamF).
The advection of `T_f` uses `U_f & fvc::interpolate(fvc::grad(Tf))` which is the simplest scheme we could think of.

I tried comparing `advectiveFoamF` with the flux-form solver, [`advectionFoam`](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/applications/solvers/advection/advectionFoam) with linear interpolation.  These are the results from the Schär horizontal advection test without any orography at t=10000s:

Lorenz: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/cellcentre-linear-horizontal-advection.png]]

Charney--Phillips: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/face-horizontal-advection.png]]

These large errors can be avoided if we take out the "zeroing" code which converts between `T_f`, `b_f` and `b`.  Now the results from `advectiveFoamF` are comparable to `advectionFoam`:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/face-horizontal-advection-without-bf-zeroing.png]]

So let's see what the errors are associated with "zeroing" `b_f` on the side walls.  I've removed the advection and just done a single "round-trip" of the zeroing code on the initial tracer:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/zeroing_error.png]]

Given these results, I've [had some further ideas on how to improve advection](https://github.com/hertzsprung/charney-phillips/wiki/Improving-advection-on-faces).

# Durran & Blossey 2012 theta advection

[Durran & Blossey 2012](https://doi.org/10.1175/MWR-D-11-00088.1) describe a compressible Boussinesq model that has a Charney--Phillips staggering and a simplistic centred differencing of theta.  Equation 41 describes theta advection:

    db/dt + <<u>^z delta_x b>^x + <<w>^z delta_z b>^z = 0

where `<a>^x` denotes a two-point average of `a` in the `x` direction, and `delta_x` is a two-point derivative in the `x` direction.  It can easily be shown that, for a constant wind, this reduces to centred differencing.

I've [implemented this advection scheme in python](https://github.com/hertzsprung/charney-phillips/tree/master/src/durran-blossey) and performed the same horizontal advection test.  I'm using the same three-stage Runge-Kutta time-stepping as OpenFOAM.

Here's the errors at t=5000s and 10000s:
[[https://rawgit.com/hertzsprung/charney-phillips/master/src/interim-results/durran-blossey-b_error.svg]]

# Next steps

So far, I've discovered that the "zeroing" code contributes to theta_f errors far more greatly than the simple advection scheme does.  A few questions spring to mind:

1. do we need to zero values on side faces at all?  If so, why?  Just to be consistent with traditional Charney--Phillips?
2. how do I analyse the DoF in ExnerFoamH/CP?  Why would I expect ExnerFoamH with its Lorenz staggering to have too many DoF?
3. If I stored potential temperature on all faces, would I expect this to be problematic?  YES: because there are twice as many DoF which we would expect to support computational modes.