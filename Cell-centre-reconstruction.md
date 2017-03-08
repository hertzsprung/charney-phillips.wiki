`ExnerFoamCP` uses values of theta at faces and at cell centres.  Hence, cell centre values will need to be reconstructed from surrounding face values.  I suggest using a least squares reconstruction to calculate the cell centre value.  I propose three possible stencils, ranging from small/simple to large/complex.  I will try to find the simplest stencil that works on a uniform structured mesh by prototyping in Python.  Then I'll move to OpenFOAM to see if the technique holds on other meshes.

## cell-to-face 1D reconstruction

This is the simplest technique which is equivalent to a two-point average.  I can only fit `theta = a_1 + a_2 z` with this stencil since there is no variation in the `x` direction.

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/cellToFace1Dstencil.svg]]

This reduces to a simple two-point average on a structured mesh.  The errors on such a mesh are small:

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/interim-results/1DreconstructionError.svg]]

Results from OpenFOAM implementation on a BTF mesh with a 3000m mountain:

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/interim-results/cellCentre1DReconstructionErrorBTF3000m.png]]


## cell-to-face-and-point-faces bilinear reconstruction

This stencil is big enough to fit `theta = a_1 + a_2 x + a_3 z` but it is asymmetric.

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/cellToFaceWithPointFacesStencil.svg]]

## cell-to-cell-to-face bilinear reconstruction

This stencil is larger still and is symmetric.

[[https://rawgit.com/hertzsprung/charney-phillips/master/src/cellToCellToFaceStencil.svg]]
