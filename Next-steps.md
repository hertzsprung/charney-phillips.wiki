## Short-term

1. How to [[reconstruct cell centre values from surrounding faces|Cell centre reconstruction]]?
2. How to [[reconstruct values on vertical faces|Improving advection on faces#treatment-of-side-walls]]?  How are these used in ExnerFoam?
3. Plug the advection scheme into ExnerFoamCP and see if it works.  Does it avoid the grid-scale oscillations seen in ExnerFoamH?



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