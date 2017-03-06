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

We wondered whether this problem was due to inaccurate advection of theta_f.  So we thought we should investigate [[the advection scheme|Original OpenFOAM face advection scheme]] that was being used inside the Euler solver, ExnerFoamCP.
