We have demonstrated the Lorenz computational mode and have a Charney--Phillips model that is giving reasonable results in the Arakawa & Konor 1996 stripes test, and in the Schär mountain waves test.  I really want to test the Charney--Phillips model on more exotic meshes.  It would be great if I could trigger the computational mode on a non-uniform mesh and show that it is absent with the Charney--Phillips model.  First with cells aligned in columns, second with diagonal side walls.  I must also revist the `fvSchemes` configuration for the Arakawa & Konor test case because the Schär waves test shows that this configuration is crucial for obtaining a reasonable solution.

## Advection-related

* Compare `interpGrad` with `fcfBilinearFit`, and compare reconstruction methods
* How to [[reconstruct cell centre values from surrounding faces|Cell centre reconstruction]]?
* How to [[reconstruct values on vertical faces|Improving advection on faces#treatment-of-side-walls]]?

Some questions about advection schemes:

* Is it inconsistent to advect values on vertical faces?  Is it consistent to reconstruct vertical face values instead?
* If I choose to reconstruct them, I will be reconstructing both vertical face values and cell centre values using different stencils.  Is this OK?  Or is this inconsistent, too?

## Long-term

We must address [[our original motivation|Proposal]] by considering two aspects:

1. demonstrate a lack of a computational mode in the dynamical model
2. demonstrate accurate solutions on non-trivial meshes

Suggested tests that we could use include:

* [Arakawa and Konor 1996](https://doi.org/10.1175/1520-0493(1996)124%3C0511:VDOTPE%3E2.0.CO;2) tests
  * 1D/2D radiative heating tests
  * 3D baroclinic instability? (perhaps too ambitious and less relevant because the mesh is trivial)
* Schär 2002 mountain waves test on BTF/cut cells/slanted cells
* 2D advection-only tests on meshes with conforming (and maybe non-conforming) refinement
  * 2D solid body rotation?
  * 2D deformational flow?

Some questions about dynamics:

* Charney--Phillips is all about obtaining the correct number of degrees-of-freedom (DoF).  In our generalisation we want the correct number of DoF, too.  How can we analyse this?  Via matrix decompositions?  I like to think about this as having a matrix equation that has a unique solution which is close to/converges on the truth.  Look at what [Thuburn and Woolings 2005](https://doi.org/10.1016/j.jcp.2004.08.018) do.