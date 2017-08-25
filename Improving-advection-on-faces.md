Using weighted least-squares gradient approximations appears to be standard practice for FVM, e.g. [Jayantha and Turner 2010](https://doi.org/10.1080/104077901753243179).  It seems logical to use the weighted least-squares approach for solving transport in advective form.  Also see https://en.wikipedia.org/wiki/Numerical_differentiation.

#  Idea #1

I was thinking of using the cubicFit code to approximate gradients at faces rather than using it to approximate (interpolation) values.  However, cubicFit uses cell-centre data (`T`) and we are using face data (`T_f`) for Charney--Phillips!  So we need a different stencil?  How about this upwind-biased stencil which has twelve points:

[[https://cdn.rawgit.com/hertzsprung/charney-phillips/8b2c9c32/src/upwindBiasedFaceStencil.svg]]

You find the opposing faces of `f` and then find the faces that share vertices with the original face, `f`, or the opposing faces.  I'm not sure what polynomial I'd want to fit to this stencil.  It looks like we have 5 locations in each direction so we could fit a quartic?  But a tensor product of a quartic would have 16 terms and our stencil above only has 12 points, so something would have to be dropped.  Could a stability analysis help us again?

# Idea #2: fcfBilinearFit

We found that [[the reconstruction and interpolation of `b_f` was highly inaccurate|Original OpenFOAM face advection scheme]].  So let's not do that, let's change the gradient reconstruction to include values on horizontal faces and ignore values on vertical faces.  Let's also not bother doing any advection on vertical faces.  A simple stencil might look like this:

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/centredStencil.svg]]

For a target face `f` that is oriented horizontally, find faces that share a vertex with `f`.  Also find faces that border cells that `f` connects.  I've drawn vertical face values with grey crosses because they contain no useful information.  This should let us fit `phi = a_1 + a_2 x + a_3 y`.  I've set the origin of the stencil to be the centroid of `f`, but I haven't rotated the coordinate system.

I've tested this in Python on a structured mesh.  I only store values on horizontal faces.  The results are comparable to [[Durran and Blossey|Durran & Blossey 2012 theta advection]]:

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/interim-results/bilinear-leastsquares-b_error.svg]]

I've calculated errors just by `sum(abs(b_error))` which doesn't account for face dimensions.  The errors are:

    Durran and Blossey              6.321
    5-point stencil no cross term   6.893
    4-point stencil no cross term   6.841
    5-point stencil with cross term 6.893
    4-point stencil with cross term 6.841

Removing the centre point from the gradient calculation appears to reduce errors slightly in this horizontal advection test.  The cross term `a_4 x y` appears to make no difference on a structured mesh.

For a Charney--Phillips-like staggering on arbitrary meshes, I will try setting the [multiplier](arxiv.org/pdf/1702.00233.pdf#page=7) `m` for each stencil point based on the face orientation.  Unlike cubicFit, we will use a real number, not an integer, such that

    m = | ghat . Sf | / |Sf|

where `ghat` is the unit vector of gravity.

## Implementation

AtmosFOAM's [`extendedCentredFaceToFaceStencil`](https://github.com/AtmosFOAM/AtmosFOAM/blob/master/src/finiteVolume/fvMesh/extendedStencil/faceToFace/extendedCentredFaceToFaceStencil.H) is a good starting point.  It says that it "gets access to faces on owner and neighbour cells".  Its stencil looks like this:

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/fcfBilinearSmallStencil.svg]]

So this is a suitable first step towards our desired stencil, which includes these points and also includes faces that share vertices with the target face.

We can't use a `gradScheme` because it only operates on vol fields.  I see nothing in OpenFOAM that supports the calculation of gradients on surfaces using surfaceFields.  **But**   I have implemented a [`sGradScheme`](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/src/finiteVolume/finiteVolume/sGradSchemes/sGradScheme) interface that calculates gradients on surfaces and written a corresponding [`fcfBilinearFit`](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/src/finiteVolume/finiteVolume/sGradSchemes/fcfBilinearFit) implementation.  `fcfBilinearFit` does a least squares fit of `phi = a_1 + a_2 x + a_3 y` onto the `extendedCentredFaceToFaceStencil`.  `extendedCentredFaceToFaceStencil` also supports gradient calculations via its `weightedSum()` method.

The result of horizontal advection using this first cut of `fcfBilinearFit` looks like this:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearFitWithoutVertexFaces.png]]

The errors are a bit bigger than those from Durran and Blossey or the Python least squares fit.  This is likely because both Durran and Blossey and Python have larger stencils in the `x` direction.  Adding the faces connected to vertices helps a bit:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearFitWithVertexFaces.png]]

## BTF with a 3000m mountain

Things get worse on a BTF mesh.  Here's the same test over a 3000m-high mountain using a BTF mesh using the first cut of `fcfBilinearFit`:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearFitBTF3000m.png]]

I'll compare this to the simplistic [`interpGrad`](https://github.com/AtmosFOAM/AtmosFOAM/tree/master/src/finiteVolume/finiteVolume/sGradSchemes/interpGrad) sGradScheme.  `interpGrad` looks to be equally bad if not slightly worse:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/interpGradBTF3000m.png]]

But, now that I've added vertex faces to the `fcfBilinearFit` stencil, results are greatly improved:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearFitWithVertexFacesBTF3000m.png]]

## Problems with adding cross term

I tried adding the cross term `a_4 x y` to `fcfBilinearFit` but this caused problems.  First, trying to fit the cross term for 4-point stencils near boundaries [caused instabilities](https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearWithCrossTermsBoundaryInstability.png).  Second, even if I avoided fitting a cross-term near boundaries, the accuracy was still very bad.  So I'll omit the cross term for now.

## Ignoring values on vertical faces

Still only considering orthogonal quad meshes, I've removed any vertical faces from least squares fits.  The results look very similar to [[Durran and Blossey|Durran & Blossey 2012 theta advection]] Python code:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearFitCharneyPhillips.png]]

## Using multipliers to permit diagonal faces

I've added multipliers `m` to the SVD calculation.  This works except for purely vertical faces which have `m = 0` and cause the matrix to become singular.  I think this is [a bug in the OpenFOAM SVD implementation](https://bugs.openfoam.org/view.php?id=2486) because `python3-numpy` copes with the same matrix without issue.  Here's an error field for advection over the 3000m mountain with a BTF mesh:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearFitCharneyPhillipsBTF3000m.png]]

Thinking more, I wondered whether multipliers really did any good.  To test this, I tried setting all multipliers to 1 (with vertical faces still excluded from any calculations).  I measured min/max values for all faces, and for non-vertical faces only:

### ignoring vertical faces

* with multipliers: min(Tf_diff) -0.58208816682586295155 to max(Tf_diff) 0.34802448445942602007
* without multipliers: min(Tf_diff) -0.21452555655219057718 to max(Tf_diff) 0.17343518409403707592

### including vertical faces

* with multipliers: min(Tf_diff) -11.543080250978849932 to max(Tf_diff) 10.31132228648722382
* without multipliers: min(Tf_diff) -6.920024126411398413 to max(Tf_diff) 6.5736561424070947268

So it seems that the multipliers are hurting not helping.  So I am going to remove them for now.  But is there any issue with degrees-of-freedom when used in ExnerFoamCP?

## Treatment of side walls

Values of `theta_f` are still required by ExnerFoamCP on side walls.  So I will need to store reasonably accurate values on side walls.  Right now advection occurs on side walls the same way as any other wall: that is, only information on non-vertical walls is used in the stencil.  We can see a strong computational mode using this approach:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/fcfBilinearFitCharneyPhillipsBTF3000mNoZeroing.png]]

A few other options:

* skip advection on vertical walls and, instead, reconstruct their values from surrounding non-vertical faces.  This strikes me as more "consistent" because it avoids two sets of advection that are partially decoupled.
* do advection on vertical walls differently to non-vertical faces.  TODO: like what?

# Idea 3: 3x3 stencil

Another idea for advective form theta advection.  I haven't thought about arbitrary meshes yet.  Advection only happens on horizontal faces.  Nothing is advected on vertical faces.

For a target face, find the cells connected to the face vertices, then find all faces of these cells.  On a 2D Cartesian mesh this gives 3x3 horizontal faces, including the target face at the centre of the stencil.  We can do a least squares fit of `T = a_1 + a_2 x + a_3 z + a_4 xz + a_5 x^2 + a_6 z^2 + a_7 xz^2 + a_8 x^2z + a_9x^2 z^2`, or we can drop terms beyond `a_5` or `a_4`.

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/bigCentredStencil.svg]]

Although Tf is not used on vertical faces, where it is needed in the dynamics solver, it can be approximated using the values at faces connected with the vertices of the target vertical face.
[[https://rawgit.com/hertzsprung/charney-phillips/master/src/verticalApprox.svg]]

This was stable but inaccurate when I tried it in Python.

# Idea 4: 2x3 upwinded

Find upwind vertex connected to target face, find adjacent cells, then find faces bordering those cells.

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/upwind2x3Stencil.svg]]

This was unstable when I tried it in Python.