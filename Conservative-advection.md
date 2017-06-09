On non-orthogonal, rectangular domains we saw theta increasing in ExnerFoamCPinterpGrad and advectiveFoamF (with the equivalent numerics).  This points towards non-conservation being a problem.  Hilary suggested trying a conservative scheme:

    Tf^n+1 = (Tf*rhof)^n - dt*(div(Uf*rhof*Tf)^lag)_F/rhof^lag

First, I'll implement this for pure advection, then for dynamics.

## advectionConservativeF

We can forget about `rhof` for pure advection.  I've implemented the scheme in advectionConservativeF and checked that it is indeed conservative by checking that the time series of sum(T_diff) ~= 0 for all time.

Result on orthogonal mesh:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/advectionConservativeFortho.png]]

and non-orthogonal mesh:

[[https://github.com/hertzsprung/charney-phillips/blob/master/src/interim-results/advectionConservativeFnonortho.png]]

However, this scheme prognoses `Tf` on all faces.  If I add the line

    Tf = mag(Tf * g.unitFaceNormal()) + (1.0 - mag(g.unitFaceNormal()))*fvc::interpolate(T);

to fix the prognosed faces then we lose conservation again.