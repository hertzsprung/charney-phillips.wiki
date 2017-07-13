I've run the same [[Arakawa & Konor tests|Arakawa & Konor 1996 with mesh distortions]] with edgeGraded meshes but without the initial theta perturbation.  I tried 2x and 4x edgeGrading using ExnerFoamH and ExnerFoamCPinterpGrad.

Lorenz 4x edgeGrading: 
[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/restingLorenzEdgeGrading4.png]]

Lorenz 2x edgeGrading:
[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/restingLorenzEdgeGrading2.png]]

Charney--Phillips 4x edgeGrading:
[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/restingCPEdgeGrading4.png]]

Charney--Phillips 2x edgeGrading:
[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/restingCPEdgeGrading2.png]]

Notice again that the domain has warmed up slightly.  But now let's look at the initial theta_diff for Charney--Phillips:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/restingCPEdgeGrading2initial.png]]

And we see that there is a small amount of warming before integration starts!  I think that 0/theta (and maybe 0/thetaf) are both overwritten by exnerFoamCPinterpGrad before integration proceeds.  