#  Idea #1

I was thinking of using the cubicFit code to approximate gradients at faces rather than using it to approximate (interpolation) values.  However, cubicFit uses cell-centre data (`T`) and we are using face data (`T_f`) for Charney--Phillips!  So we need a different stencil?  How about this upwind-biased stencil which has twelve points:

[[https://cdn.rawgit.com/hertzsprung/charney-phillips/8b2c9c32/src/upwindBiasedFaceStencil.svg]]

You find the opposing faces of `f` and then find the faces that share vertices with the original face, `f`, or the opposing faces.  I'm not sure what polynomial I'd want to fit to this stencil.  It looks like we have 5 locations in each direction so we could fit a quartic?  But a tensor product of a quartic would have 16 terms and our stencil above only has 12 points, so something would have to be dropped.  Could a stability analysis help us again?

# Idea #2

We found that [the reconstruction and interpolation of `b_f` was highly inaccurate](https://github.com/hertzsprung/charney-phillips/wiki/Progress#advection-of-theta_f).  So let's not do that, let's change the gradient reconstruction to include values on horizontal faces and ignore values on vertical faces.  Let's also not bother doing any advection on vertical faces.  A simple stencil might look like this:

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/centredStencil.svg]]

For a target face `f` that is oriented horizontally, find faces that share a vertex with `f`.  Also find faces that border cells that `f` connects.  I've drawn vertical face values with grey crosses because they contain no useful information.  This should let us fit `phi = a_1 + a_2 x + a_3 y`.  I've set the origin of the stencil to be the centroid of `f`, but I haven't rotated the coordinate system.  Hence, I don't think adding the cross term `a_4 x y` would make any difference because, when differentiated, the value of the cross term is always zero at the face centroid.

I've tested this in Python on a structured mesh.  I only store values on horizontal faces.  The results are comparable to [Durran and Blossey](https://github.com/hertzsprung/charney-phillips/wiki/Progress#durran--blossey-2012-theta-advection):

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/interim-results/bilinear-leastsquares-b_error.svg]]

I've calculated errors just by `sum(abs(b_error))` which doesn't account for face dimensions.  The errors are:

    Durran and Blossey              6.321
    5-point stencil no cross term   6.893
    4-point stencil no cross term   6.841
    5-point stencil with cross term 6.893
    4-point stencil with corss term 6.841

Removing the centre point from the gradient calculation appears to reduce errors slightly in this horizontal advection test.

I will have to think about to generalise this approach to arbitrarily-structured meshes.