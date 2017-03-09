## Short-term

1. How to [[reconstruct cell centre values from surrounding faces|Cell centre reconstruction]]?
2. How to [[reconstruct values on vertical faces|Improving advection on faces#treatment-of-side-walls]]?  How are these used in ExnerFoam?
3. Using the rising bubble case, compare [[original ExnerFoamCP|Original generalised Charney Phillips formulation]] with the [[variant with improved advection|Dynamics with improved advection]].  Does the new version appear to be more accurate?
4. How to excite the Lorenz computational mode?  Persevere with Arakawa and Konor heating test case?

Some questions arise regarding the advection scheme:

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