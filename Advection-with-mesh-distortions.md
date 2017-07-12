On an orthogonal mesh with or without cell-to-face interpolation, conservation is perfect:

No cell-to-face interpolation: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfSimpleGradingInterpGradNoReconstruct.png]]

With fvcReconstructCP: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfSimpleGradingInterpGradFvcReconstructCP.png]]

On a non-orthogonal mesh with edgeGrading, conservation is not perfect but still very good without any cell-to-face interpolation:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfEdgeGradingInterpGradNoReconstruct.png]]

Conservation is worse again with fvcReconstructCP but, perhaps strangely, we lose mass instead of gaining mass as occurs in the exnerFoamCPinterpGrad test:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfEdgeGradingInterpGradFvcReconstructCP.png]]

Non-conservation is twice as bad when I halve the timestep from dt=25s to dt=12.5s.

## `linearCP` versus `fvcReconstructCP`

Results with `linearCP` are identical to those with `fvcReconstructCP`, at least for meshes without off-vertical faces.  I won't pursue linearCP any further for now.

## `fcfBilinearFit`

fcfBilinearFit ignores values on vertical faces, hence it isn't affected by the cell-to-face reconstruction step.  Although fcfBilinearFit might be more accurate than interpGrad (looks like it in the eyeball norm) it is perhaps not as good at conservation.

Orthogonal mesh: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfSimpleGradingFcfBilinearFitFvcReconstructCP.png]]

edgeGrading mesh: [[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/sumTfEdgeGradingFcfBilinearFitFvcReconstructCP.png]]