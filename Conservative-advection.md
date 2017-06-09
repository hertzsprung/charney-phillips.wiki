On non-orthogonal, rectangular domains we saw theta increasing in ExnerFoamCPinterpGrad and advectiveFoamF (with the equivalent numerics).  This points towards non-conservation being a problem.  Hilary suggested trying a conservative scheme:

    Tf^n+1 = (Tf*rhof)^n - dt*(div(Uf*rhof*Tf)^lag)_F/rhof^lag

First, I'll implement this in advectiveFoamF, then in ExnerFoamCP(interpGrad?).