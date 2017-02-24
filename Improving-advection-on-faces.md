#  Idea #1

I was thinking of using the cubicFit code to approximate gradients at faces rather than using it to approximate (interpolation) values.  However, cubicFit uses cell-centre data (`T`) and we are using face data (`T_f`) for Charney--Phillips!  So we need a different stencil?  How about this upwind-biased stencil which has twelve points:

[[https://cdn.rawgit.com/hertzsprung/charney-phillips/8b2c9c32/src/upwindBiasedFaceStencil.svg]]

You find the opposing faces of `f` and then find the faces that share vertices with the original face, `f`, or the opposing faces.  I'm not sure what polynomial I'd want to fit to this stencil.  It looks like we have 5 locations in each direction so we could fit a quartic?  But a tensor product of a quartic would have 16 terms and our stencil above only has 12 points, so something would have to be dropped.  Could a stability analysis help us again?

# Idea #2

We found that [the reconstruction and interpolation of `b_f` was highly inaccurate](https://github.com/hertzsprung/charney-phillips/wiki/Progress#advection-of-theta_f).  So let's not do that, let's change the gradient reconstruction to include values on horizontal faces and ignore values on vertical faces.  Let's also not bother doing any advection on vertical faces.  A simple stencil might look like this:

For a target face `f` that is oriented horizontally, find faces that share a vertex with `f`.  Also find faces that border cells that `f` connects.  The resultant stencil looks like this:

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/centredStencil.svg]]

This should let us fit `phi = a_1 + a_2 x + a_3 y` (I'm not sure about the cross term).  I've drawn vertical face values with grey crosses because they contain no useful information.

If this is successful on uniform quad meshes I will have to think about to generalise it.