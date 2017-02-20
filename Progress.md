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

# Improving advection on faces

I was thinking of using the cubicFit code to approximate gradients at faces rather than using it to approximate (interpolation) values.  However, cubicFit uses cell-centre data (`T`) and we are using face data (`T_f`) for Charney--Phillips!  So we need a different stencil?  How about this upwind-biased stencil which has twelve points:

[[https://cdn.rawgit.com/hertzsprung/charney-phillips/8b2c9c32/src/upwindBiasedFaceStencil.svg]]

You find the opposing faces of `f` and then find the faces that share vertices with the original face, `f`, or the opposing faces.  I'm not sure what polynomial I'd want to fit to this stencil.  It looks like we have 5 locations in each direction so we could fit a quartic?  But a tensor product of a quartic would have 16 terms and our stencil above only has 12 points, so something would have to be dropped.  Could a stability analysis help us again?

Before I embark upon coding all of this, can I think of simpler ways of calculating gradients using existing OpenFOAM machinery?

Once I have a scheme that gives reasonable results for the horizontal advection test then I should also try vertical advection and solid body rotation on a plane.

I might find that I don't have time to explore the generalised C--P Euler model because we will need a reasonable theta_f advection scheme first.  Hilary says this is fine.  But if this is the case, **I need to review existing literature to discover what schemes have already been tried**.

# Durran & Blossey 2012 theta advection

[Durran & Blossey 2012](https://doi.org/10.1175/MWR-D-11-00088.1) describe a compressible Boussinesq model that has a Charney--Phillips staggering and a simplistic centred differencing of theta.  Equation 41 describes theta advection:

    db/dt + <<u>^z delta_x b>^x + <<w>^z delta_z b>^z = 0

where `<a>^x` denotes a two-point average of `a` in the `x` direction, and `delta_x` is a two-point derivative in the `x` direction.  It can easily be shown that, for a constant wind, this reduces to centred differencing.

I've [implemented this advection scheme in python](https://github.com/hertzsprung/charney-phillips/tree/master/src/durran-blossey) and performed the same horizontal advection test.

Here's the tracer at t=0s, 5000s and 1000s.  Notice that it's correctly positioned but highly diffused:
[[https://rawgit.com/hertzsprung/charney-phillips/master/src/interim-results/durran-blossey-b.svg]]

Here's the errors at t=5000s and 10000s, note that the color scale is saturated:
[[https://rawgit.com/hertzsprung/charney-phillips/master/src/interim-results/durran-blossey-b_error.svg]]

Not sure if there are any bugs in my python implementation because these errors seem far too big.

# Next steps

1. Remove the special `theta_f` -> `b_f` code from advectiveFoamF and just advect `theta_f` directly.  I think the `U_f & fvc::interpolate(fvc::grad(Tf))` formulation should be the generalisation of centred differencing.
2. Replace the Durran and Blossey python implementation with simple centred differencing in an attempt to debug it.

Should I then expect that Durran and Blossey and OpenFOAM codes are equivalent?